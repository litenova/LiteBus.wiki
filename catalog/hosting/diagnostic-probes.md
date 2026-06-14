# Framework-neutral diagnostic probes

## Header

- **ID**: `hosting.diagnostic-probes`
- **Name**: Framework-neutral diagnostic probes
- **Maturity**: GA
- **Summary**: Probe contract and runner used by health checks and management endpoints.

## What it does

`IDiagnosticCheck` gives LiteBus a host-neutral readiness probe abstraction. Modules register probes with `IModuleConfiguration.RegisterDiagnosticCheck(Type, string)`, and adapters execute them through `DiagnosticCheckRunner`.

`DiagnosticCheckRunner.RunAsync(...)` aggregates status and handles zero-probe policy (`failHealthWhenNoProbes`).

## Public surface

### Consumer contracts

- `IDiagnosticCheck`
- `DiagnosticResult`
- `DiagnosticCheckDescriptor`
- `DiagnosticCheckRunner.RunAsync(...)`

### Registration

- `IModuleConfiguration.RegisterDiagnosticCheck(Type implementationType, string name)`
- Inbox/outbox builder sugar: `AddDiagnosticCheck<TCheck>(string name)`

## Packages

- `LiteBus.Runtime.Abstractions`
- `LiteBus.Runtime` (module configuration implementation)

## Requires

- `hosting.host-manifest`
- `hosting.aspnet-health-checks` or `hosting.aspnet-management-endpoints` for HTTP surfaces

## Invariants

- Descriptor name is the operator-facing probe name.
- Descriptor implementation type must resolve to `IDiagnosticCheck` from DI.
- Duplicate probe type registrations are deduplicated by implementation type.

## Non-goals

- Automatic probe retries.
- Built-in policy engine for probe-specific thresholds.

## Observability

Probe results include:

- aggregate status: healthy, degraded, unhealthy
- per-probe name, status, description
- optional structured `Data` payload

When no probes are registered and fail-on-empty is true, runner returns degraded with synthetic `litebus.probes` result.

## Test coverage

### Covered use cases

#### `DiagnosticCheckRunnerTests.RunAsync_WhenNoProbesAndFailHealthWhenNoProbesIsTrue_ShouldReportDegraded`

- **Use case**: fail-on-empty policy
- **Test kind**: Unit
- **Description**: executes runner with empty manifest
- **Behavior**: sets `failHealthWhenNoProbes` to true
- **Expected outcome**: degraded aggregate and synthetic `litebus.probes`
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/DiagnosticCheckRunnerTests.cs`

#### `DiagnosticCheckRunnerTests.RunAsync_WhenProbeIsUnhealthy_ShouldReportUnhealthy`

- **Use case**: unhealthy probe aggregation
- **Test kind**: Unit
- **Description**: one probe returns unhealthy
- **Behavior**: runs diagnostic runner
- **Expected outcome**: aggregate status is unhealthy
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/DiagnosticCheckRunnerTests.cs`

#### `ModuleConfigurationDiagnosticCheckTests.RegisterDiagnosticCheck_SameTypeTwice_ShouldIgnoreSecondRegistration`

- **Use case**: duplicate probe type deduplication
- **Test kind**: Unit
- **Description**: registers same probe type twice with different names
- **Behavior**: reads diagnostic check descriptors
- **Expected outcome**: only first registration persists
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/ModuleConfigurationDiagnosticCheckTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Parallel long-running probe execution behavior | Low | Current runner executes probes sequentially. |

### Out-of-scope use cases

- External probe orchestration across multiple services.

## Deep docs

- [Diagnostics and health](../../Diagnostics-and-Health.md)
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
