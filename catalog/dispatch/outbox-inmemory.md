# Outbox InMemory transport dispatch

## Header

- **ID**: `dispatch.outbox.inmemory`
- **Name**: Outbox InMemory transport dispatch
- **Maturity**: GA
- **Summary**: Publish leased outbox envelopes through in-process channels for tests and local pipelines without external brokers.

## What it does

`UseInMemoryDispatch` on `OutboxModuleBuilder` registers shared transport outbox dispatch with `InMemoryTransportModule`. Simulates broker publication for integration tests and sample multi-module hosts running in one process.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Dispatch.InMemory` | Registration glue |
| `LiteBus.Outbox.Dispatch` | Shared dispatcher |
| `LiteBus.Transport.InMemory` | Channel-based transport |

## Requires

- `dispatch.transport-core`
- `transport.inmemory`
- `durable-core.outbox`

## Invariants

- Default hook failure policy: `CompleteDespiteHookFailure`.
- Same at-least-once processor semantics as broker outbox dispatch.
- Destination name must align with consumer/InMemory ingress configuration in tests.

## Non-goals

- Not a production message bus.
- Does not provide cross-process delivery.

## Public surface

### `OutboxModuleBuilder.UseInMemoryDispatch(Action<TransportOutboxDispatcherOptions>? configure = null)`

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Dispatch.InMemory` |
| Registers | `TransportOutboxDispatchModule` + `InMemoryTransportModule` |

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | InMemory publisher span per simulated broker send |
| `litebus.outbox.processor.published` / `failed` | Terminal store outcomes |
| `litebus.outbox.processor.persist_skipped` | Relevant when testing at-least-once republication scenarios |

`InMemoryOutboxAtLeastOnceIntegrationTests` documents crash-between-publish-and-persist behavior at the processor layer.

## Deep docs

- [Outbox.md](../../Outbox.md)
- [Integration-Tests.md](../../Integration-Tests.md)

## Test coverage

### `UseInMemoryDispatch(...)`

| Test method | Project |
| --- | --- |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` (InMemory Theory case) |

### `TransportOutboxDispatcher.DispatchAsync` (InMemory)

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_WhenPersistSkippedAfterPublish_ShouldRepublishOnRetry` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Transport.InMemory.IntegrationTests` |

**Untested:** Two logical services with outbox on A and inbox ingress on B (covered in ingress suites); hook failure with `CompleteDespiteHookFailure` under InMemory publish.

### Out-of-scope

- Production message bus role
- Cross-process delivery
