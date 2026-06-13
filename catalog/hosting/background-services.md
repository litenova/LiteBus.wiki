# Long-running background services

## Header

- **ID**: `hosting.background-services`
- **Name**: Long-running background services
- **Maturity**: GA
- **Summary**: Compose-time registration for loops that run until host shutdown after startup tasks succeed.

## What it does

`IBackgroundService` defines `ExecuteAsync(CancellationToken stoppingToken)`. Modules register types with `IModuleConfiguration.RegisterBackgroundService(Type)`. Inbox and outbox processors, ingress consumers, and retention cleanup loops use this contract.

The host orchestrator starts all background services concurrently after startup tasks complete. On shutdown, it cancels a linked token and waits for loops to exit, suppressing expected `OperationCanceledException` when shutdown triggered cancellation.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `IBackgroundService` | `ExecuteAsync(CancellationToken stoppingToken)` | Long-running loop until cancellation |
| `IModuleConfiguration` | `RegisterBackgroundService(Type)` | Compose-time registration; rejects `IStartupTask` types |
| `IModuleConfiguration` | `BackgroundServices` | Ordered list collected during module `Build()` |
| `LiteBusHostOrchestrator` | (internal) | Starts all `ExecuteAsync` tasks after startup phase |

Common implementation types:

| Type | Package |
| --- | --- |
| `InboxProcessorBackgroundService` | `LiteBus.Inbox` |
| `OutboxProcessorBackgroundService` | `LiteBus.Outbox` |
| `AmqpInboxConsumer` (ingress) | `LiteBus.Inbox.Ingress.Amqp` |
| `InboxCleanupBackgroundService`, `OutboxCleanupBackgroundService` | Retention loops |

Feature builders: `EnableInboxProcessor`, `EnableOutboxProcessor`, ingress consumer registration.

Namespace: `LiteBus.Runtime.Abstractions` (`IBackgroundService`).

## Packages

- `LiteBus.Runtime.Abstractions` (contract)
- Feature packages register concrete services (for example `LiteBus.Inbox`, `LiteBus.Outbox`, `LiteBus.Inbox.Ingress.Amqp`)

## Requires

- `hosting.generic-host-orchestrator`
- `hosting.startup-tasks` (ordering: startup before loops)
- Dispatch and storage modules for processor loops

## Invariants

- Background services start only after every startup task succeeds.
- Services run concurrently; there is no cross-service ordering guarantee among loops.
- Manifest registrations compose as singleton host adapters; do not inject scoped services directly into singleton processor services without opening a scope inside the loop.
- Handlers may remain scoped; `IMessageDispatchScopeFactory` opens per-envelope scopes during processing.

## Non-goals

- Not for one-shot initialization (use `IStartupTask`).
- Does not replace ASP.NET request hosting or `BackgroundService` base class for non-LiteBus work (application choice).
- LiteBus does not register duplicate `IHostedService` entries per background service; one orchestrator runs all manifest loops.

## Observability

Processor loops emit metrics when OpenTelemetry packages are registered (`hosting.opentelemetry-inbox`, `hosting.opentelemetry-outbox`). Representative signals while loops run:

| Meter | Instruments (when OTL registered) |
| --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.processor.state`, `litebus.inbox.processor.passes`, `litebus.inbox.processor.loop_errors`, queue depth gauges |
| `LiteBus.Outbox` | `litebus.outbox.processor.state`, `litebus.outbox.processor.published`, `litebus.outbox.processor.loop_errors`, queue depth gauges |

Health checks do not directly observe background service liveness; use diagnostic probes or processor state metrics.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `RegisterBackgroundService_ShouldPreserveFirstRegistrationOrderAndDeduplicate` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAddLiteBus_RegisterBackgroundServiceWithDifferentTypes_ShouldRegisterOrchestratorAndManifestEntries` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService` | `LiteBus.Runtime.UnitTests` (`MicrosoftBackgroundServiceHostingExtensionsTests`) |
| `RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService` | `LiteBus.Runtime.UnitTests` (`AutofacBackgroundServiceHostingExtensionsTests`) |
| `ExecuteAsync_when_processor_throws_should_increment_loop_errors_counter` | `LiteBus.Inbox.UnitTests` |
| `ExecuteAsync_ShouldDeleteCompletedRowsOlderThanRetention` | `LiteBus.Inbox.UnitTests` |

### Untested

- Multiple manifest background services started concurrently through full `AddLiteBus` plus generic host.
- Processor pause or drain gates while the orchestrator loop remains registered.
- Ingress consumer as a manifest background service through end-to-end host start.

### Out-of-scope

- One-shot initialization (`IStartupTask` capability).
- ASP.NET `BackgroundService` base class for non-LiteBus application work.
- Duplicate `IHostedService` entries per background service (orchestrator deduplicates to one host adapter).

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture (service lifetime constraint)](../../Hosted-services.md#service-lifetime-constraint)
