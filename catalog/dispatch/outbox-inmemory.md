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

```csharp
services.AddLiteBus(litebus =>
{
    litebus.AddOutboxModule(outbox =>
    {
        outbox.EnableOutboxProcessor();
        outbox.UseInMemoryDispatch(options =>
        {
            options.DefaultDestination = "orders.events";
        });
    });
});
```

| API | Role |
| --- | --- |
| `OutboxModuleBuilder.UseInMemoryDispatch(Action<TransportOutboxDispatcherOptions>? configure = null)` | Registers outbox transport dispatcher and in-memory transport |
| `TransportOutboxDispatchModule.DefaultHookFailurePolicy` | Defaults to `CompleteDespiteHookFailure` |
| `TransportOutboxDispatcher.DispatchAsync(OutboxEnvelope, CancellationToken)` | Shared outbox publish flow over in-process channel transport |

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

### Covered

| Test method | Project |
| --- | --- |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.Durable.IntegrationTests` (`Registration/`) |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/InMemory/`) |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/InMemory/`) |
| `ProcessPendingAsync_WhenPersistSkippedAfterPublish_ShouldRepublishOnRetry` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/InMemory/`) |

### Untested

- Hook failure path with `CompleteDespiteHookFailure`.
- Tenant routing strategy and route resolver overrides.
- Cross-process outbox to inbox topology (adapter is in-process only).

### Out-of-scope

- Production message bus role
- Cross-process delivery
