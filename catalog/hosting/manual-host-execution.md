# Manual host execution

## Header

- **ID**: `hosting.manual-host-execution`
- **Name**: Manual startup and loop execution
- **Maturity**: GA
- **Summary**: Run manifest startup tasks and background service loops without the generic host orchestrator.

## What it does

LiteBus does not require `IHost` for all test and tooling scenarios. After `AddLiteBus` builds DI, callers may:

- Resolve any registered `IStartupTask` and call `RunAsync` directly for one-shot work (schema ensure, validation).
- Resolve a manifest `IBackgroundService` (for example `InboxProcessorBackgroundService`) and call `ExecuteAsync` with a cancellation token they control.
- Use test helpers such as `LiteBus.Testing.InboxOutboxTestHost` patterns where documented.

This bypasses `LiteBusHostOrchestrator` ordering guarantees unless the caller reproduces startup-then-background sequencing manually.

## Public surface

| Pattern | API | Role |
| --- | --- | --- |
| Direct startup | `serviceProvider.GetRequiredService<TStartupTask>().RunAsync(ct)` | One-shot without orchestrator |
| Direct loop | `GetRequiredService<TBackgroundService>().ExecuteAsync(ct)` | Long-running until cancellation |
| Orchestrator bypass | No public API | Caller owns ordering |
| Test adapter | `BackgroundServiceHostWrapper` (internal) | Single-service `IHostedService` wrapper |
| Test resolution | `GetHostedServiceForBackgroundService<T>()` | MS DI bridge test helper |
| Testing package | `LiteBus.Testing` helpers | Documented inbox/outbox test host patterns |

Documented in [Hosted services (manual execution)](../../Hosted-services.md).

## Packages

- `LiteBus.Runtime.Abstractions` (contracts)
- `LiteBus.Testing` (test host helpers where applicable)

## Requires

- `hosting.add-lite-bus-microsoft-di` or Autofac equivalent to register services and manifest types

## Invariants

- Manual execution does not automatically run startup tasks before background loops; callers must order work explicitly when both are needed.
- Singleton lifetime constraints still apply when resolving from root provider.

## Non-goals

- Not a supported production hosting model when processors must run reliably with generic host lifecycle.
- Does not provide a public API to invoke individual startup tasks through management HTTP endpoints.

## Observability

Same logging and axis metrics as orchestrated execution once loops run. No orchestrator-level start/stop logging or dedicated manual-execution meters.

Pair manual `ExecuteAsync` tests with inbox unit tests that assert `litebus.inbox.processor.loop_errors` when processors throw.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `InboxSchemaInitializer_WhenEnabled_ShouldCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InboxSchemaInitializer_WhenValidateOnly_ShouldValidateWithoutEnsure` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InboxSchemaInitializer_WhenDisabled_ShouldNotCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InboxSchemaInitializer_WhenValidationEnabled_ShouldValidateAfterEnsure` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `OutboxSchemaInitializer_WhenEnabled_ShouldCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `OutboxSchemaInitializer_WhenValidateOnly_ShouldValidateWithoutEnsure` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `OutboxSchemaInitializer_WhenDisabled_ShouldNotCreateSchemaOnStartup` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `SchemaInitializer_SecondRun_ShouldRemainIdempotent` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `ExecuteAsync_when_processor_throws_should_increment_loop_errors_counter` | `LiteBus.Inbox.UnitTests` |
| `ExecuteAsync_ShouldDeleteCompletedRowsOlderThanRetention` | `LiteBus.Inbox.UnitTests` |

### Untested

- `BackgroundServiceHostWrapper` single-service `IHostedService` adapter.
- `LiteBus.Testing.InboxOutboxTestHost` helper patterns.
- Explicit manual ordering: startup tasks before background loops without orchestrator.
- Outbox processor `ExecuteAsync` direct invocation test (inbox processor covered).

### Out-of-scope

- Supported production hosting model without `IHost` and orchestrator lifecycle.
- Management HTTP endpoints for invoking startup tasks or loops.
- Generic host shutdown coordination when bypassing the orchestrator.

## Deep docs

- [Hosted services](../../Hosted-services.md)
