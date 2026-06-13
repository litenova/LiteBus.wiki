# Transport envelope mapping

## Header

- **ID**: `dispatch.transport-envelope-mapping`
- **Name**: Transport envelope mapping
- **Maturity**: GA
- **Summary**: Copy durable envelope metadata (contract, trace, tenant, idempotency) onto transport publish headers so downstream consumers and ingress can reconstruct context.

## What it does

`InboxTransportEnvelopeMapper` and `OutboxTransportEnvelopeMapper` (internal in dispatch packages) delegate to `TransportEnvelopeHeaderMapper` in `LiteBus.Transport`. They build a header dictionary from envelope fields: message id, contract name and version, correlation and causation ids, tenant id, trace context, idempotency key, and visible-after scheduling.

Ingress adapters on the receiving side read the same header conventions to populate `InboxAcceptMetadata` when accepting into a remote inbox. Symmetric headers let an outbox publish on one service become an ingress accept on another without ad hoc header names per team.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch` | Inbox-side mapper |
| `LiteBus.Outbox.Dispatch` | Outbox-side mapper |
| `LiteBus.Transport` | Shared header mapping |
| `LiteBus.Transport.Abstractions` | `TransportHeaders` name constants |

## Requires

- `dispatch.transport-core` (mappers run inside transport dispatchers)
- `runtime.contract-registry` (contract name/version on envelope)

## Invariants

- Contract identity on the wire uses stable contract name and version, not CLR type names.
- Message body remains the serialized payload from storage; headers carry metadata only.
- Header mapping lives in dispatch and ingress adapter packages, not in storage or core processors.

## Non-goals

- Does not define broker-specific property bags beyond what `IMessageTransport` abstracts.
- Does not validate header round-trip at dispatch time (consumer/ingress responsibility).
- Does not encrypt header values (payload protection applies to body only).

## Public surface

### `InboxTransportEnvelopeMapper.BuildHeaders(InboxEnvelope)` (internal)

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch` |
| Visibility | Internal; invoked from `TransportInboxDispatcher.DispatchAsync` |
| Returns | `Dictionary<string, object?>` passed to `TransportPublishRequest.Headers` |

### `OutboxTransportEnvelopeMapper.BuildHeaders(OutboxEnvelope)` (internal)

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Dispatch` |
| Visibility | Internal; invoked from `TransportOutboxDispatcher.DispatchAsync` |

### `TransportEnvelopeHeaderMapper.BuildHeaders(TransportEnvelopeHeaderSource)`

| | |
| --- | --- |
| Package | `LiteBus.Transport` |
| Visibility | Public shared mapper |
| Headers always set | `TransportHeaders.MessageId`, `ContractName`, `ContractVersion` |
| Headers when present | `CorrelationId`, `CausationId`, `TenantId`, `TraceContext`, `IdempotencyKey`, `VisibleAfter` (ISO 8601) |

### `TransportPublishRequest.Headers`

Wire carrier on publish; broker adapters map dictionary entries to AMQP properties, Kafka record headers, SQS message attributes, or Service Bus application properties.

## Observability

| Signal | Role |
| --- | --- |
| `transport.publish` activity tags | `messaging.message.id`, `messaging.destination.name`, route tag from publish request (not individual header keys) |
| Trace context header | `TransportHeaders.TraceContext` copied to wire; downstream `transport.consume` can link spans when ingress propagates |
| Correlation id | Set on `TransportPublishRequest.CorrelationId` and duplicated in headers when envelope carries a value |

No dedicated header-mapping counter or meter. Mapping failures surface as dispatch exceptions before publish.

## Deep docs

- [Architecture.md: Transport platform](../../Architecture.md#transport-platform)
- [Reliable-Messaging-Semantics.md](../../Reliable-Messaging-Semantics.md)
- [transport.canonical-headers](../transport/canonical-headers.md)

## Test coverage

### `InboxTransportEnvelopeMapper.BuildHeaders`

| Test method | Project |
| --- | --- |
| `BuildHeaders_ShouldMapAllMetadataFields` | `LiteBus.Inbox.Dispatch.UnitTests` |

**Indirect (full wire round-trip):**

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToAmqpQueue` | `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToServiceBusQueue` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToKafkaTopic` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToSqsQueue` | `LiteBus.DurableTransport.IntegrationTests` |
| `DispatchAsync_ShouldPublishEnvelopeThroughTransport` | `LiteBus.Inbox.Dispatch.UnitTests` |

### `OutboxTransportEnvelopeMapper.BuildHeaders`

| Test method | Project |
| --- | --- |
| `BuildHeaders_ShouldMapAllMetadataFields` | `LiteBus.Outbox.Dispatch.UnitTests` |

**Indirect:**

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishEnvelopeToAmqpQueue` | `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` |
| `DispatchAsync_ShouldPublishEnvelopeThroughTransport` | `LiteBus.Outbox.Dispatch.UnitTests` |

### `TransportEnvelopeHeaderMapper.BuildHeaders`

**Untested:** Direct unit tests on the public transport mapper (covered indirectly through inbox/outbox mapper tests).

**Untested gaps:**

- Idempotency key round-trip through full ingress accept on remote host
- `VisibleAfter` header interpretation on consumer side during dispatch-only tests
- Header mapping with encrypted payload bodies

### Out-of-scope

- Broker-specific property bags beyond `IMessageTransport` abstraction
- Dispatch-time validation of header round-trip (consumer and ingress responsibility)
- Encrypting header values (payload protection applies to body only)
