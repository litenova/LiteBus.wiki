# ingress.header-mapping

- **ID**: `ingress.header-mapping`
- **Name**: Wire header to accept metadata
- **Maturity**: GA
- **Summary**: Translates LiteBus transport headers and broker delivery ids into `InboxAcceptMetadata` on each accept.

## What it does

`TransportInboxIngressMapper` builds `InboxAcceptMetadata` from `TransportMessage` headers and properties:

| Concern | Source | Default behavior |
| --- | --- | --- |
| Identity | Broker delivery id or `litebus-message-id` when trusted | Supplied identity from broker id; deterministic GUID when id is not a GUID |
| Idempotency | Broker-scoped key or `litebus-idempotency-key` when trusted | `ingress:{destination}:{brokerMessageId}` |
| Visibility | `litebus-visible-after`, `litebus-visible-after-delay` | Immediate; relative delay wins when both present |
| Trace | `correlation-id`, `litebus-causation-id`, `litebus-trace-context` | None, correlated, workflow, or distributed variants |
| Tenant | `litebus-tenant-id` when trusted | Unscoped unless trusted headers enabled |

Contract headers are validated separately: name required, version must be a positive integer.

## Public surface

Internal mapper used by `TransportInboxIngressHandler`. Policy flags on `TransportInboxIngressMappingOptions` (from `TransportInboxIngressOptions`):

| Property | Default | Role |
| --- | --- | --- |
| `RequireStableIdentity` | `true` | Fail when broker delivery id is missing |
| `TrustApplicationHeaders` | `false` | Honor app idempotency, tenant, and message id headers |

Canonical wire header names on `TransportHeaders` (`LiteBus.Transport.Abstractions`): `litebus-contract-name`, `litebus-contract-version`, `litebus-message-id`, `litebus-idempotency-key`, `litebus-visible-after`, `litebus-visible-after-delay`, `litebus-tenant-id`, `litebus-causation-id`, `litebus-trace-context`, `correlation-id`.

## Packages

- `LiteBus.Inbox.Ingress`
- `LiteBus.Transport.Abstractions` (header constants)

## Requires

- `ingress.safety-options` (mapping policy flags)
- Publishers that emit LiteBus wire headers on dispatch or external producers

## Invariants

- Missing broker delivery id fails closed when `RequireStableIdentity` is true (default).
- Untrusted mode ignores application idempotency and tenant headers; broker delivery id drives deduplication.
- Broker-scoped idempotency keys include destination so the same broker id on different queues does not collide.

## Non-goals

- Payload schema validation beyond contract registration and JSON deserialization.
- Cross-broker identity federation.
- Outbox header mapping (dispatch axis).

## Observability

No mapping-specific metrics or activities. Failures surface as exceptions (`InboxIngressException`, `TransportHeaderMappingException`) logged by `ingress.transport-consumer` when discard or requeue runs.

Contract header validation (missing name, non-positive version) throws before mapping completes; poison paths are classified by `ingress.ack-policy` and appear in consumer logs without dedicated mapping counters.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `ToInboxAcceptMetadata_ShouldRoundTripDispatchHeaders` | `LiteBus.Inbox.Ingress.UnitTests` |
| `ToInboxAcceptMetadata_ShouldMapOptionalHeadersWhenTrusted` | `LiteBus.Inbox.Ingress.UnitTests` |
| `ToInboxAcceptMetadata_ShouldMapVisibleAfterDelayHeader` | `LiteBus.Inbox.Ingress.UnitTests` |
| `ToInboxAcceptMetadata_ShouldDefaultToBrokerScopedIdempotency` | `LiteBus.Inbox.Ingress.UnitTests` |
| `ToInboxAcceptMetadata_WhenBrokerIdMissingAndRequired_ShouldThrow` | `LiteBus.Inbox.Ingress.UnitTests` |
| `AcceptAsync_WhenMessageIdHeaderInvalid_ShouldLeaveInboxIdUnset` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_WhenVisibleAfterHeaderInvalid_ShouldIgnoreVisibleAfter` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `DuplicateMessageId_ShouldCreateSingleInboxRow` | `LiteBus.DurableTransport.IntegrationTests` (InMemory, Kafka, AWS) |
| `DuplicateBrokerDelivery_ShouldExecuteHandlerOnce` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `MissingContractName_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory, Kafka, AWS) |
| `MissingContractVersion_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |
| `WrongContractVersion_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory, Kafka, AWS) |
| `InvalidMessageId_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |
| `InvalidMessageId_ShouldAcceptWithGeneratedInboxId` | `LiteBus.DurableTransport.IntegrationTests` (Kafka, AWS) |
| `WrongClrShape_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |

### Untested

- `litebus-trace-context` distributed variant through a live broker round trip.
- Correlation and causation headers asserted on persisted envelope fields in integration tests (mapper unit tests cover mapping only).
- Azure Service Bus header edge cases on the wire.

### Out-of-scope

- Payload schema validation beyond contract registration and JSON deserialization.
- Cross-broker identity federation.
- Outbox header mapping (dispatch axis).

## Deep docs

- [Inbox — Ingress](../../Inbox.md)
- [AMQP transport — Wire headers](../../Amqp-Transport.md)
