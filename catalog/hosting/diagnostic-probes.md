# Framework-neutral diagnostic probes

## Header

- **ID**: `hosting.diagnostic-probes`
- **Name**: Framework-neutral diagnostic probes
- **Maturity**: GA
- **Summary**: Pluggable readiness checks registered on the host manifest and executed by shared runner logic.

## What it does

`IDiagnosticCheck` exposes a stable `Name` and `CheckAsync` returning `DiagnosticResult` (status, description, optional data). Modules register probes with `IModuleConfiguration.RegisterDiagnosticCheck(Type, string)`. Inbox and outbox module builders expose `AddDiagnosticCheck<TCheck>(string name)` sugar.

`DiagnosticCheckRunner` resolves probes from the manifest, validates that `IDiagnosticCheck.Name` matches the descriptor name, aggregates status (healthy, degraded, unhealthy), and supports a zero-probe policy via `failHealthWhenNoProbes`.

Built-in probes include PostgreSQL schema checks and AMQP connectivity checks when those modules are installed.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `IDiagnosticCheck` | `Name`, `CheckAsync` | Probe contract |
| `IModuleConfiguration` | `RegisterDiagnosticCheck(Type, string)` | Compose-time registration |
| `DiagnosticCheckDescriptor` | `ImplementationType`, `Name` | Manifest entry |
| `DiagnosticCheckRunner` | `RunAsync(manifest, services, failHealthWhenNoProbes, ct)` | Aggregates probe outcomes |
| `DiagnosticCheckExecution` | `CheckAsync(descriptor, check, ct)` | Name validation wrapper |
| `DiagnosticResult` | `Status`, `Description`, `Data` | Single probe outcome |
| `DiagnosticCheckRunResult` | `Status`, `Probes` | Aggregate outcome |
| `DiagnosticAggregateStatus` | `Healthy`, `Degraded`, `Unhealthy` | Roll-up enum |
| `DiagnosticStatus` | `Healthy`, `Degraded`, `Unhealthy` | Per-probe enum |
| `DiagnosticCheckNameMismatchException` | | Thrown when `Name` disagrees with descriptor |
| `InboxModuleBuilder.AddDiagnosticCheck<T>(name)` | | Inbox registration sugar |
| `OutboxModuleBuilder.AddDiagnosticCheck<T>(name)` | | Outbox registration sugar |

Namespace: `LiteBus.Runtime.Abstractions.Diagnostics`.

## Packages

- `LiteBus.Runtime.Abstractions`
- Feature modules ship probe implementations (for example `LiteBus.Inbox.Storage.PostgreSql`, `LiteBus.Transport.Amqp`)

## Requires

- `hosting.host-manifest`
- DI registration of probe implementation types (`hosting.microsoft-hosting-bridge` or `hosting.autofac-hosting-bridge`)

## Invariants

- `IDiagnosticCheck.Name` must match the name passed to `RegisterDiagnosticCheck`; mismatch throws `DiagnosticCheckNameMismatchException` at runtime.
- Duplicate probe implementation types register once in DI (deduplicated by type).
- Aggregate status: any unhealthy probe makes the run unhealthy; degraded probes without unhealthy yield degraded; all healthy yields healthy.

## Non-goals

- Does not ship authentication, rate limiting, or external alert routing.
- Does not replace liveness checks unrelated to LiteBus (application-owned).
- Not a substitute for migration-owned schema validation in production deploy pipelines (probes complement, not replace, DDL ownership).

## Observability

### Probe execution (framework-neutral)

| Outcome | Aggregate status |
| --- | --- |
| All probes healthy | `Healthy` |
| Any unhealthy | `Unhealthy` |
| Degraded without unhealthy | `Degraded` |
| Zero probes + `failHealthWhenNoProbes=true` | `Degraded` with synthetic `litebus.probes` entry |
| Zero probes + `failHealthWhenNoProbes=false` | `Healthy` with empty probe list |

### Health check mapping (`hosting.aspnet-health-checks`)

| `DiagnosticAggregateStatus` | ASP.NET `HealthStatus` |
| --- | --- |
| `Healthy` | `Healthy` |
| `Degraded` | `Degraded` |
| `Unhealthy` | `Unhealthy` |

Health and management JSON include per-probe `status`, `description`, and optional `data` dictionaries from `DiagnosticResult.Data`.

### OpenTelemetry

Diagnostic probes do not emit dedicated meters. Complement probes with axis metrics (queue depth, circuit breaker) from `hosting.opentelemetry-*` capabilities.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `RegisterDiagnosticCheck_SameTypeTwice_ShouldIgnoreSecondRegistration` | `LiteBus.Runtime.UnitTests` |
| `RunAsync_WhenNoProbesAndFailHealthWhenNoProbesIsTrue_ShouldReportDegraded` | `LiteBus.Runtime.UnitTests` |
| `RunAsync_WhenProbeIsUnhealthy_ShouldReportUnhealthy` | `LiteBus.Runtime.UnitTests` |
| `RunAsync_WhenProbeIsDegraded_ShouldReportDegraded` | `LiteBus.Runtime.UnitTests` |
| `CheckAsync_WhenProbeNameDiffersFromDescriptor_ShouldThrowDiagnosticCheckNameMismatchException` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_ShouldRegisterLiteBusHostManifestWithDiagnosticChecks` | `LiteBus.Runtime.UnitTests` |
| `Health_IncludesProbeData_WhenProbeFails` | `LiteBus.Extensions.AspNetCore.UnitTests` |
| `Health_IncludesRegisteredDiagnosticProbe` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |

### Untested

- Built-in `PostgreSqlInboxSchemaDiagnosticCheck` through `DiagnosticCheckRunner` without HTTP (integration test uses management health route).
- AMQP connectivity probe registration and execution.
- `InboxModuleBuilder.AddDiagnosticCheck` sugar distinct from `RegisterDiagnosticCheck` (same code path; no isolated test).

### Out-of-scope

- Authentication, rate limiting, or external alert routing for probe results.
- Liveness checks unrelated to LiteBus registrations.
- Migration-owned schema validation replacing probes in production deploy pipelines.

## Deep docs

- [Hosted services (diagnostics)](../../Hosted-services.md)
- [Architecture (OpenTelemetry and diagnostics)](../../Architecture.md)
