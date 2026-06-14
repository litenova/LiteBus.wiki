# ingress.transport-handler

- **ID**: `ingress.transport-handler`
- **Name**: Transport-to-inbox accept handler
- **Maturity**: GA
- **Summary**: Maps one `TransportMessage` delivery into `IInbox.AcceptAsync` or `AcceptBatchAsync`.

## Purpose and scope

`TransportInboxIngressHandler` is the broker-neutral accept path. For each delivery it validates body size and optional authorization, reads contract name and version from LiteBus transport headers, resolves the CLR type through `IContractReader`, deserializes the JSON body, maps headers to `InboxAcceptMetadata`, and calls `IInbox.AcceptAsync(InboxAcceptItem)`.

Batch mode delegates to `IInbox.AcceptBatchAsync` after building an `InboxAcceptItem` per message. Header mapping failures wrap `TransportHeaderMappingException` as `InboxIngressException`.

## Accept pipeline

```mermaid
flowchart TD
  M[TransportMessage] --> L{Body size within MaxMessageBytes?}
  L -- no --> E1[Throw InboxIngressException]
  L -- yes --> A{AuthorizeDeliveryAsync configured?}
  A -- yes --> AU[Invoke authorization callback]
  A -- no --> H[Read required contract headers]
  AU --> H
  H --> C[Resolve contract type from IContractReader]
  C --> D[Deserialize body with IMessageSerializer]
  D --> X[Map metadata with TransportInboxIngressMapper]
  X --> I[Call IInbox Accept]
```

## Public surface

| API | Role |
| --- | --- |
| `TransportInboxIngressHandler.AcceptAsync(TransportMessage, CancellationToken)` | Single delivery accept |
| `TransportInboxIngressHandler.AcceptBatchAsync(IReadOnlyList<TransportMessage>, CancellationToken)` | Batch store round trip |
| `AmqpInboxIngressHandler.AcceptAsync(TransportMessage, CancellationToken)` | AMQP-shaped manual or test accept (delegates to inner handler) |
| `TransportInboxIngressMapper` | Internal; maps wire headers to `InboxAcceptMetadata` |
| `TransportInboxIngressMappingOptions` | `RequireStableIdentity`, `TrustApplicationHeaders` mapping policy |

## Validation behavior

| Check | Failure type | Policy impact |
| --- | --- | --- |
| Missing `litebus-contract-name` | `InboxIngressException` (wrapped mapping exception) | Non-requeue class by default policy |
| Invalid or non-positive `litebus-contract-version` | `InboxIngressException` (wrapped mapping exception) | Non-requeue class by default policy |
| Body exceeds `MaxMessageBytes` | `InboxIngressException` | Non-requeue class by default policy |
| Unknown registered contract | `MessageContractNotRegisteredException` | Non-requeue class by default policy |
| Invalid JSON payload | `JsonException` | Non-requeue class by default policy |
| Authorization callback throws | Callback exception type | Requeue or discard based on `IngressAckPolicy` |

## Packages

- `LiteBus.Inbox.Ingress`
- `LiteBus.Inbox.Ingress.Amqp` (`AmqpInboxIngressHandler` only)

## Requires

- `ingress.header-mapping`
- `ingress.safety-options`
- `durable-core.inbox.accept`
- `runtime.contract-registry`
- `runtime.message-serialization` ( `IMessageSerializer` )

## Invariants

- Required wire headers: `litebus-contract-name`, `litebus-contract-version` (positive integer).
- Accept commits through the singleton inbox writer unless the host replaces store behavior.
- Deserialization uses UTF-8 body text from `TransportMessage.Body`.
- Consume tracing starts a transport activity per delivery via `TransportTracing.StartConsumeActivity`.
- Handler does not perform broker ack, ack remains owned by the consumer loop.

## Non-goals

- Broker acknowledgement (owned by `ingress.transport-consumer`).
- Handler execution or dispatch (inbox processor).
- Transactional accept in the same database connection as domain writes at the ingress edge.

## Observability

### Tracing

| Activity | Activity source | Kind | Started by | Tags |
| --- | --- | --- | --- | --- |
| `transport.consume` | `LiteBus.Transport` | Consumer | `TransportTracing.StartConsumeActivity` in `AcceptAsync` and per message in `AcceptBatchAsync` | `messaging.destination.name`, `messaging.message.id` when present |

Constant: `LiteBusTransportTelemetry.ConsumeActivityName`. Register with `TracerProviderBuilder.AddLiteBusTransportInstrumentation()` (`LiteBus.Transport.Extensions.OpenTelemetry`) or a broker OpenTelemetry package.

### Metrics

The handler does not increment ingress counters. Store accept outcomes surface through inbox processor metrics after the processor leases the row. Ack failure after accept is recorded in `ingress.transport-consumer` (`ingress.ack_failed_after_accept`).

### Logs

Mapping and contract validation failures throw before accept; the consumer logs discard or requeue decisions. No handler-specific structured log event IDs.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `AcceptAsync_ShouldWriteEnvelopeToInboxStore` | `LiteBus.Inbox.UnitTests` (`Ingress/`) |
| `AcceptAsync_WhenBrokerRedelivers_ShouldNotCreateDuplicateRows` | `LiteBus.Inbox.UnitTests` (`Ingress/`) |
| `AcceptAsync_WhenBodyExceedsMaxMessageBytes_ShouldThrow` | `LiteBus.Inbox.UnitTests` (`Ingress/`) |
| `AcceptBatchAsync_WithSingleMessage_ShouldWriteEnvelopeToInboxStore` | `LiteBus.Inbox.UnitTests` (`Ingress/`) |
| `AcceptAsync_ShouldDeserializeAndWriteToInboxWithMappedHeaders` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `AcceptAsync_WhenContractHeaderMissing_ShouldThrow` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `AcceptAsync_WhenContractVersionIsInvalid_ShouldThrow` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `AcceptAsync_WhenContractVersionIsZero_ShouldThrow` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `AcceptAsync_WhenMessageIsNull_ShouldThrow` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `AcceptAsync_ShouldConvertByteArrayAndMemoryHeaders` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `AcceptAsync_WhenMessageIdHeaderInvalid_ShouldLeaveInboxIdUnset` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `AcceptAsync_WhenVisibleAfterHeaderInvalid_ShouldIgnoreVisibleAfter` | `LiteBus.Inbox.UnitTests` (`Ingress/Amqp/`) |
| `PublishThroughRabbitMq_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/Amqp/`) |
| `PublishThroughLavinMq_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/Amqp/`) |
| `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `PublishThroughServiceBus_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/AzureServiceBus/`) |
| `PublishThroughSqs_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/AwsSqs/`) |
| `UseInMemoryIngress_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/InMemory/`) |
| `PublishThroughInMemoryTransport_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/InMemory/`) |
| `PublishThroughRabbitMq_ShouldStoreInPostgreSqlAndDispatchCommand` | `LiteBus.Storage.IntegrationTests (`PostgreSql/`)` |

### Untested

- `AuthorizeDeliveryAsync` rejection before accept.
- `TransportHeaderMappingException` surfaced through the full consumer loop on live brokers.
- Multi-message `AcceptBatchAsync` through the handler alone (batch path exercised via consumer and AMQP integration).
- Header edge-case matrices on Kafka and Azure broker integration suites (InMemory suite carries the full matrix).

### Out-of-scope

- Broker acknowledgement (owned by `ingress.transport-consumer`).
- Handler execution or inbox processor dispatch.
- Transactional accept coupled to domain database connections at the ingress edge.

## Deep docs

- [Inbox](../../Inbox.md)
- [AMQP transport — Wire headers](../../Amqp-Transport.md)
