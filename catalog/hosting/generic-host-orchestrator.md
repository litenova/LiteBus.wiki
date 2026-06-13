# Generic host orchestrator

## Header

- **ID**: `hosting.generic-host-orchestrator`
- **Name**: Generic host orchestrator
- **Maturity**: GA
- **Summary**: Single `IHostedService` that runs manifest startup tasks sequentially, then all background service loops concurrently.

## What it does

`LiteBusHostOrchestrator` implements `Microsoft.Extensions.Hosting.IHostedService`. On `StartAsync`, it awaits each resolved `IStartupTask` in order. After all succeed, it starts each `IBackgroundService.ExecuteAsync` on a linked cancellation token without awaiting completion (fire-and-forget task tracked for shutdown).

On `StopAsync`, it cancels the linked token and waits for background tasks to complete. Expected cancellation during shutdown is swallowed per service.

Only one orchestrator registers per host even when multiple background services exist.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `LiteBusHostOrchestrator` | `StartAsync`, `StopAsync` | `IHostedService` implementation (internal type) |
| `BackgroundServiceHostWrapper` | (internal) | Adapts one `IBackgroundService` to `IHostedService` for isolated tests |
| `BackgroundServiceHostedServiceIndex` | `Register`, resolve | Maps background service type to instance for test helpers |
| `HostingRegistrationHelpers.DeduplicatePreserveOrder` | (internal) | First-seen deduplication for manifest type lists |

Registered as factory-backed `IHostedService` singleton by Microsoft and Autofac hosting bridges. Skipped when both startup task and background service lists are empty after deduplication.

Package: `LiteBus.Runtime.Extensions.Hosting` (internal orchestrator). Wired by layer-5 bridge packages.

## Packages

- `LiteBus.Runtime.Extensions.Hosting` (shared orchestrator)
- Wired by `LiteBus.Runtime.Extensions.Microsoft.Hosting` and `LiteBus.Runtime.Extensions.Autofac.Hosting`

## Requires

- `hosting.startup-tasks`
- `hosting.background-services`
- `hosting.microsoft-hosting-bridge` or `hosting.autofac-hosting-bridge`

## Invariants

- Startup task failure prevents background service start.
- Background services run in parallel after startup phase completes.
- If no startup tasks and no background services register, no orchestrator `IHostedService` is added.

## Non-goals

- Does not host non-LiteBus `IHostedService` instances.
- Does not implement per-background-service isolation or supervisor restarts beyond host-level cancellation.
- Does not order background services relative to each other.

## Observability

| Signal | Source |
| --- | --- |
| Host start failure | Exception from `StartAsync` when startup task throws |
| Background loop errors | Per-service logging and axis metrics (`litebus.*.processor.loop_errors`) |
| Orchestrator-level OTel | None; orchestrator does not emit its own meter or trace |

Alert on sustained `loop_errors` or processor state stuck in `Draining` via inbox/outbox OpenTelemetry registration.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `RegisterBackgroundServices_WhenStartupTaskThrows_ShouldNotStartBackgroundServices` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenStartupTaskRegisteredFirst_ShouldCompleteStartupBeforeContinuousLoop` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService` | `LiteBus.Runtime.UnitTests` (`MicrosoftBackgroundServiceHostingExtensionsTests`) |
| `RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService` | `LiteBus.Runtime.UnitTests` (`AutofacBackgroundServiceHostingExtensionsTests`) |

### Untested

- `StopAsync` waits for all background tasks and swallows expected `OperationCanceledException` (behavior documented; not asserted).
- No orchestrator `IHostedService` when manifest has zero startup tasks and zero background services.
- Multiple concurrent background services relative ordering (parallel start only; no cross-service order guarantee).

### Out-of-scope

- Hosting non-LiteBus `IHostedService` instances.
- Per-background-service isolation, supervisor restarts, or worker-role policies.
- Ordering among background services (only startup-before-loops is guaranteed).

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture](../../Architecture.md)
