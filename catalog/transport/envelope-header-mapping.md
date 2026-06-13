# transport.envelope-header-mapping

- **ID**: `transport.envelope-header-mapping`
- **Name**: Envelope-to-header mapping
- **Maturity**: GA
- **Summary**: Maps transport-neutral durable envelope metadata into canonical application headers at publish time.

## What it does

`TransportEnvelopeHeaderMapper.BuildHeaders` accepts a `TransportEnvelopeHeaderSource` record (message id, contract name and version, correlation, causation, tenant, trace context, idempotency key, visible-after timestamp) and produces the header dictionary passed to `TransportPublishRequest`. Optional fields are omitted when absent.

Dispatch adapters (`TransportInboxDispatcher`, `TransportOutboxDispatcher`) call this mapper; ingress adapters read headers back through `TransportHeaderValues` and ingress-specific mapping. The mapper lives in `LiteBus.Transport` so both inbox and outbox dispatch share one translation path.

## Public surface

| API | Role |
| --- | --- |
| `TransportEnvelopeHeaderMapper.BuildHeaders(TransportEnvelopeHeaderSource)` | Build canonical header dictionary |
| `TransportEnvelopeHeaderSource` | Internal projection input from dispatch (message id, contract, trace, tenant, scheduling) |

Mapped headers use `TransportHeaders` constants (see `transport.canonical-headers`).

## Packages

- `LiteBus.Transport` (mapper)
- `LiteBus.Transport.Abstractions` (header names consumed by mapper)

## Requires

- `transport.canonical-headers`
- Used by dispatch axis (`dispatch.transport-core`); not invoked by raw publish hosts unless they call the mapper explicitly.

## Invariants

- Message id is formatted as `"D"` GUID string in `litebus-message-id`.
- Contract version is always written; contract name is required on the source.
- Visible-after uses ISO 8601 round-trip (`"O"`) format when present.

## Non-goals

- Reverse mapping from headers to inbox accept items (ingress axis owns ingress-side mapping).
- Header validation beyond presence checks at ingress.
- Custom header namespaces per tenant without extending dispatch.

## Observability

- Mapped trace context enables downstream trace continuation when ingress accepts the message.
- Mapped message id and correlation id flow to `transport.publish` span tags when dispatch publishes.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `BuildHeaders_ShouldMapAllMetadataFields` | `LiteBus.Transport.UnitTests` |
| `PublishAsync_WithLiteBusHeaders_PreservesHeaderValues` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToInMemoryDestination` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToKafkaTopic` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToSqsQueue` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToServiceBusQueue` | `LiteBus.DurableTransport.IntegrationTests` |

### Untested

- Partial `TransportEnvelopeHeaderSource` (only required fields) header omission assertions in unit tests beyond the all-fields case.
- Tenant id and idempotency key round-trip per broker in dedicated mapper tests.

### Out-of-scope

- Reverse mapping from headers to inbox accept items.
- Header validation beyond presence checks at ingress.
- Custom header namespaces per tenant without extending dispatch.

## Deep docs

- [Architecture.md](../../Architecture.md) (Dispatch tracing, transport headers)
- [Amqp-Transport.md](../../Amqp-Transport.md) (Wire headers)
