# Long-running background services

## Header

- **ID**: `hosting.background-services`
- **Name**: Long-running background services
- **Maturity**: GA
- **Summary**: Manifest registration contract for continuous loops that run until host shutdown.

## What it does

`IBackgroundService` defines the host-independent loop contract: `ExecuteAsync(CancellationToken)`. Modules register implementation types through `IModuleConfiguration.RegisterBackgroundService(Type)`. Host bridges resolve and run these through a single orchestrator.

Inbox/outbox processors and ingress consumers are the main implementations.

## Public surface

### Consumer contracts

- `IBackgroundService.ExecuteAsync(CancellationToken)`
- `IModuleConfiguration.RegisterBackgroundService(Type)`
- `IModuleConfiguration.BackgroundServices`

### Registration

- Registered during module `Build(...)`.
- Resolved by hosting bridges as singleton implementations.

## Packages

- `LiteBus.Runtime.Abstractions`
- `LiteBus.Runtime` (module configuration implementation)

## Requires

- `hosting.generic-host-orchestrator`
- `hosting.microsoft-hosting-bridge` or `hosting.autofac-hosting-bridge`

## Invariants

- Types registered as startup tasks cannot also register as background services.
- Duplicate registrations are deduplicated while preserving first-seen order.
- Loops are canceled through host shutdown token.

## Non-goals

- Independent restart policy per background service.
- Scheduler/cron semantics.

## Observability

No generic background-service meter exists. Service-specific metrics are emitted by feature axes (inbox, outbox, ingress, transport).

## Test coverage

### Covered use cases

#### `ModuleConfigurationTests.RegisterBackgroundService_ShouldPreserveFirstRegistrationOrderAndDeduplicate`

- **Use case**: deduplicated background-service registration
- **Test kind**: Unit
- **Description**: registers same implementation twice
- **Behavior**: reads `BackgroundServices`
- **Expected outcome**: one entry in first-registration order
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/ModuleConfigurationTests.cs`

#### `ModuleConfigurationTests.RegisterBackgroundService_WhenTypeImplementsStartupTask_ShouldThrow`

- **Use case**: startup-task type blocked from background registration
- **Test kind**: Unit
- **Description**: attempts to register an `IStartupTask` implementation as background service
- **Behavior**: calls `RegisterBackgroundService`
- **Expected outcome**: argument exception
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/ModuleConfigurationTests.cs`

#### `MicrosoftBackgroundServiceHostingExtensionsTests.RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService`

- **Use case**: hosted adapter executes underlying LiteBus loop
- **Test kind**: Unit
- **Description**: registers one recording background service through Microsoft bridge
- **Behavior**: starts/stops hosted service
- **Expected outcome**: loop execute counter increments
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/MicrosoftBackgroundServiceHostingExtensionsTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Unified failure policy when one of multiple loops faults after startup | Medium | Covered indirectly by axis-specific processor tests. |

### Out-of-scope use cases

- Per-loop retry strategy in the hosting layer.

## Deep docs

- [Hosted services](../../Hosted-services.md)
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
