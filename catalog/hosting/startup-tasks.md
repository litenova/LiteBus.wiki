# One-shot startup tasks

## Header

- **ID**: `hosting.startup-tasks`
- **Name**: One-shot startup tasks
- **Maturity**: GA
- **Summary**: Compose-time registration for work that runs once during host start before background loops begin.

## What it does

`IStartupTask` defines `RunAsync(CancellationToken)`. Modules register implementation types through `IModuleConfiguration.RegisterStartupTask(Type)`. Examples include PostgreSQL schema initializers when `EnsureSchemaCreationOnStartup` is enabled.

The generic host orchestrator runs all startup tasks sequentially during `IHostedService.StartAsync`. If any task throws, host startup fails and background services never start.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `IStartupTask` | `RunAsync(CancellationToken)` | One-shot host startup work |
| `IModuleConfiguration` | `RegisterStartupTask(Type)` | Compose-time registration; deduplicates by type |
| `IModuleConfiguration` | `StartupTasks` | Ordered list collected during module `Build()` |
| `LiteBusHostOrchestrator` | (internal) | Awaits each `IStartupTask` before starting loops |

Built-in registrations (when enabled by storage modules):

| Type | Package |
| --- | --- |
| `PostgreSqlInboxSchemaInitializer` | `LiteBus.Inbox.Storage.PostgreSql` |
| `PostgreSqlOutboxSchemaInitializer` | `LiteBus.Outbox.Storage.PostgreSql` |

Namespace: `LiteBus.Runtime.Abstractions` (`IStartupTask`, `IModuleConfiguration`).

## Packages

- `LiteBus.Runtime.Abstractions` (contract)
- `LiteBus.Runtime` (`ModuleConfiguration` collection)
- Storage modules register concrete initializers (for example `LiteBus.Inbox.Storage.PostgreSql`)

## Requires

- `hosting.generic-host-orchestrator` (execution)
- Feature modules that register startup tasks (often `storage.*` capabilities)

## Invariants

- Startup tasks run before any `IBackgroundService.ExecuteAsync` loop starts.
- A type cannot register as both startup task and background service; `RegisterBackgroundService` rejects `IStartupTask` implementers.
- Register storage modules before processors when ordering matters; manifest preserves first registration order.
- Manifest-registered tasks resolve as singletons from the root service provider.

## Non-goals

- Not for long-running loops (use `IBackgroundService`).
- Not a general-purpose `IHostedService` registration API for application code outside the manifest model.
- Does not retry failed startup tasks automatically.

## Observability

| Signal | Behavior |
| --- | --- |
| Host `StartAsync` | Failed startup tasks throw; host does not reach running state |
| OpenTelemetry | No dedicated startup-task meters; schema initializers may log failures |
| Health checks | Startup failure prevents probe execution until host is healthy |

Failed startup tasks propagate exceptions from host `StartAsync` (fail-closed).

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `RegisterStartupTask_ShouldPreserveFirstRegistrationOrderAndDeduplicate` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundService_WhenTypeImplementsStartupTask_ShouldThrow` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenStartupTaskThrows_ShouldNotStartBackgroundServices` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenStartupTaskRegisteredFirst_ShouldCompleteStartupBeforeContinuousLoop` | `LiteBus.Runtime.UnitTests` |
| `InboxSchemaInitializer_WhenEnabled_ShouldCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InboxSchemaInitializer_WhenValidateOnly_ShouldValidateWithoutEnsure` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InboxSchemaInitializer_WhenDisabled_ShouldNotCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InboxSchemaInitializer_WhenValidationEnabled_ShouldValidateAfterEnsure` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `OutboxSchemaInitializer_WhenEnabled_ShouldCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `OutboxSchemaInitializer_WhenValidateOnly_ShouldValidateWithoutEnsure` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `OutboxSchemaInitializer_WhenDisabled_ShouldNotCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `SchemaInitializer_SecondRun_ShouldRemainIdempotent` | `LiteBus.Storage.PostgreSql.IntegrationTests` |

### Untested

- Startup task execution through full `Host.CreateDefaultBuilder` generic host (orchestrator tests use bridge directly).
- Automatic retry of failed startup tasks.
- Startup task registration order across multiple feature modules in one `AddLiteBus` call.

### Out-of-scope

- Long-running processor loops (`IBackgroundService` capability).
- General-purpose `IHostedService` registration for application code outside the manifest model.
- Production DDL ownership when host-owned schema initialization is disabled (storage and operations concern).

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [PostgreSQL schema management](../../PostgreSQL-Schema-Management.md)
