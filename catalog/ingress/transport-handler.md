# ingress.transport-handler

- **ID**: `ingress.transport-handler`
- **Name**: Transport-to-inbox accept handler
- **Maturity**: GA
- **Summary**: Maps one `TransportMessage` delivery into `IInbox.AcceptAsync` or `AcceptBatchAsync`.

## What it does

`TransportInboxIngressHandler` is the broker-neutral accept path. For each delivery it validates body size and optional authorization, reads contract name and version from LiteBus transport headers, resolves the CLR type through `IContractReader`, deserializes the JSON body, maps headers to `InboxAcceptMetadata`, and calls `IInbox.AcceptAsync(InboxAcceptItem)`.

Batch mode delegates to `IInbox.AcceptBatchAsync` after building an `InboxAcceptItem` per message. Header mapping failures wrap `TransportHeaderMappingException` as `InboxIngressException`.

## Public surface

| API | Role |
| --- | --- |
| `TransportInboxIngressHandler.AcceptAsync(TransportMessage, CancellationToken)` | Single delivery accept |
| `TransportInboxIngressHandler.AcceptBatchAsync(IReadOnlyList<TransportMessage>, CancellationToken)` | Batch store round trip |
| `AmqpInboxIngressHandler.AcceptAsync(TransportMessage, CancellationToken)` | AMQP-shaped manual or test accept (delegates to inner handler) |
| `TransportInboxIngressMapper` | Internal; maps wire headers to `InboxAcceptMetadata` |
| `TransportInboxIngressMappingOptions` | `RequireStableIdentity`, `TrustApplicationHeaders` mapping policy |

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
| `AcceptAsync_ShouldWriteEnvelopeToInboxStore` | `LiteBus.Inbox.Ingress.UnitTests` |
| `AcceptAsync_WhenBrokerRedelivers_ShouldNotCreateDuplicateRows` | `LiteBus.Inbox.Ingress.UnitTests` |
| `AcceptAsync_WhenBodyExceedsMaxMessageBytes_ShouldThrow` | `LiteBus.Inbox.Ingress.UnitTests` |
| `AcceptBatchAsync_WithSingleMessage_ShouldWriteEnvelopeToInboxStore` | `LiteBus.Inbox.Ingress.UnitTests` |
| `AcceptAsync_ShouldDeserializeAndWriteToInboxWithMappedHeaders` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_WhenContractHeaderMissing_ShouldThrow` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_WhenContractVersionIsInvalid_ShouldThrow` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_WhenContractVersionIsZero_ShouldThrow` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_WhenMessageIsNull_ShouldThrow` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_ShouldConvertByteArrayAndMemoryHeaders` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_WhenMessageIdHeaderInvalid_ShouldLeaveInboxIdUnset` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_WhenVisibleAfterHeaderInvalid_ShouldIgnoreVisibleAfter` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `PublishThroughRabbitMq_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `PublishThroughLavinMq_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `PublishThroughServiceBus_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `PublishThroughSqs_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `UseInMemoryIngress_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `PublishThroughInMemoryTransport_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `PublishThroughRabbitMq_ShouldStoreInPostgreSqlAndDispatchCommand` | `LiteBus.Storage.PostgreSql.IntegrationTests` |

### Untested

- `AuthorizeDeliveryAsync` rejection before accept.
- `TransportHeaderMappingException` surfaced through the full consumer loop on live brokers.
- Multi-message `AcceptBatchAsync` through the handler alone (batch path exercised via consumer and AMQP integration).

### Out-of-scope

- Broker acknowledgement (owned by `ingress.transport-consumer`).
- Handler execution or inbox processor dispatch.
- Transactional accept coupled to domain database connections at the ingress edge.

## Deep docs

- [Inbox](../../Inbox.md)
- [AMQP transport — Wire headers](../../Amqp-Transport.md)
