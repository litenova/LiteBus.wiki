# ASP.NET Core health checks

## Header

- **ID**: `hosting.aspnet-health-checks`
- **Name**: ASP.NET Core health checks
- **Maturity**: GA
- **Summary**: Bridges LiteBus diagnostic probes into `IHealthCheck` through `AddHealthChecks().AddLiteBus()`.

## What it does

`LiteBus.Extensions.Diagnostics.HealthChecks` registers `LiteBusHealthCheck` that executes manifest probes using `DiagnosticCheckRunner`. The option `FailHealthWhenNoProbes` controls whether empty probe lists report degraded or healthy.

The health check maps aggregated diagnostic status into ASP.NET health statuses and includes probe details in health data payload.

## Public surface

### Registration

- `IHealthChecksBuilder AddLiteBus(Action<LiteBusHealthCheckOptions>? configure = null, string name = "litebus")`

### Configuration

- `LiteBusHealthCheckOptions.FailHealthWhenNoProbes` (default `true`)

### Consumer contracts

- `LiteBusHealthCheck` (`IHealthCheck` implementation)

## Packages

- `LiteBus.Extensions.Diagnostics.HealthChecks`

## Requires

- `hosting.host-manifest`
- `hosting.diagnostic-probes`

## Invariants

- Default registration name is `litebus`.
- Default failure status configured in `AddCheck` is unhealthy.
- Empty-probe behavior follows configured `FailHealthWhenNoProbes`.

## Non-goals

- Readiness and liveness split into separate built-in checks.
- Exporter setup for health results.

## Observability

- Health check data contains a `probes` array with per-probe status, description, and data.
- Aggregate mapping:
  - all healthy -> healthy
  - any unhealthy -> unhealthy
  - degraded-only or fail-on-empty path -> degraded

## Test coverage

### Covered use cases

#### `LiteBusHealthCheckIntegrationTests.AddLiteBus_WhenDiagnosticProbeIsUnhealthy_ShouldReportUnhealthyHealthCheck`

- **Use case**: unhealthy probe maps to unhealthy health report
- **Test kind**: Integration
- **Description**: registers one unhealthy diagnostic probe and `AddHealthChecks().AddLiteBus()`
- **Behavior**: executes health check service
- **Expected outcome**: report and `litebus` entry are unhealthy with probe data
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/HealthChecks/LiteBusHealthCheckIntegrationTests.cs`

#### `LiteBusHealthCheckIntegrationTests.AddLiteBus_WhenNoDiagnosticProbesAreRegistered_ShouldReportDegradedHealthCheck`

- **Use case**: default empty-probe policy
- **Test kind**: Integration
- **Description**: health checks configured without diagnostic probes
- **Behavior**: executes health check service
- **Expected outcome**: degraded status with "No LiteBus diagnostic probes are registered."
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/HealthChecks/LiteBusHealthCheckIntegrationTests.cs`

#### `LiteBusHealthCheckIntegrationTests.AddLiteBus_WhenNoDiagnosticProbesAndFailHealthWhenNoProbesIsFalse_ShouldReportHealthyHealthCheck`

- **Use case**: opt-out empty-probe failure policy
- **Test kind**: Integration
- **Description**: sets `FailHealthWhenNoProbes = false`
- **Behavior**: executes health check service
- **Expected outcome**: healthy status and no-probe description
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/HealthChecks/LiteBusHealthCheckIntegrationTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Custom health check registration name collisions | Low | Extension accepts custom name but collision behavior relies on ASP.NET health-check registry. |

### Out-of-scope use cases

- Prometheus/Grafana dashboards for health checks.

## Deep docs

- [Diagnostics and health](../../Diagnostics-and-Health.md)
# ASP.NET Core health checks

## Header

- **ID**: `hosting.aspnet-health-checks`
- **Name**: ASP.NET Core health checks
- **Maturity**: GA
- **Summary**: Registers an ASP.NET Core health check that runs manifest diagnostic probes and maps aggregate status to `HealthStatus`.

## What it does

`LiteBusHealthCheckExtensions.AddLiteBus` adds a named health check (default `litebus`) tagged `litebus`. `LiteBusHealthCheck` resolves `LiteBusHostManifest`, invokes `DiagnosticCheckRunner`, and maps aggregate status to healthy, degraded, or unhealthy results with structured probe data.

`LiteBusHealthCheckOptions.FailHealthWhenNoProbes` defaults to `true`, matching production expectations for `GET /litebus/health` when no probes register.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `LiteBusHealthCheckExtensions` | `AddLiteBus(builder, configure?, name = "litebus")` | Registers `LiteBusHealthCheck` with tag `litebus` |
| `LiteBusHealthCheckOptions` | `FailHealthWhenNoProbes` | Default `true`; zero probes → degraded |
| `LiteBusHealthCheck` | `CheckHealthAsync` | `IHealthCheck` implementation; calls `DiagnosticCheckRunner` |

Application wiring (not LiteBus API): `services.AddHealthChecks().AddLiteBus()` and `app.MapHealthChecks("/health")`.

Namespace: `LiteBus.Extensions.Diagnostics.HealthChecks`.

## Packages

- `LiteBus.Extensions.Diagnostics.HealthChecks`

## Requires

- `hosting.diagnostic-probes`
- `hosting.host-manifest`
- `hosting.add-lite-bus-microsoft-di` (typical; manifest must be registered)
- ASP.NET Core health checks middleware (`MapHealthChecks`) in the application

## Invariants

- Uses the same `DiagnosticCheckRunner` logic as management health endpoint for consistent probe outcomes.
- Zero probes with `FailHealthWhenNoProbes = false` reports healthy with no probe data.
- Zero probes with default `true` reports degraded via synthetic `litebus.probes` semantics in the runner.

## Non-goals

- Does not register probes; modules and application code register probes on the manifest.
- Does not expose inbox/outbox queue depth directly in the health check (use metrics or custom probes).
- Does not ship a dedicated liveness vs readiness split; applications map tags and endpoints themselves.

## Observability

### Health check contract

| Registration | Default |
| --- | --- |
| Check name | `litebus` |
| Tags | `litebus` |
| Failure status registration | `HealthStatus.Unhealthy` (check can still return Degraded) |

### Status mapping (`LiteBusHealthCheck` → ASP.NET)

| `DiagnosticAggregateStatus` | `HealthStatus` | Typical description |
| --- | --- | --- |
| `Healthy` (no probes) | `Healthy` | "No LiteBus diagnostic probes are registered." |
| `Healthy` (with probes) | `Healthy` | "All LiteBus diagnostic probes succeeded." |
| `Degraded` | `Degraded` | Zero probes or degraded probe |
| `Unhealthy` | `Unhealthy` | One or more unhealthy probes |

### Result `Data` shape

```text
probes: [
  { status, description, data }  // per DiagnosticProbeOutcome
]
```

### OpenTelemetry

Health checks do not emit LiteBus meters. Pair with `hosting.opentelemetry-*` for queue depth and processor metrics on dashboards.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `AddLiteBus_WhenDiagnosticProbeIsUnhealthy_ShouldReportUnhealthyHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |
| `AddLiteBus_WhenAllDiagnosticProbesAreHealthy_ShouldReportHealthyHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |
| `AddLiteBus_WhenNoDiagnosticProbesAndFailHealthWhenNoProbesIsFalse_ShouldReportHealthyHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |
| `AddLiteBus_WhenNoDiagnosticProbesAreRegistered_ShouldReportDegradedHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |

### Untested

- Degraded probe status maps to `HealthStatus.Degraded` in ASP.NET health report.
- Per-probe `Data` dictionary on healthy aggregate result.
- Custom health check name and tag configuration beyond default `litebus`.

### Out-of-scope

- Probe registration on the manifest (diagnostic-probes capability).
- Inbox or outbox queue depth in the health check payload.
- Dedicated liveness vs readiness split (applications map tags and endpoints).

## Deep docs

- [Hosted services (health endpoint behavior)](../../Hosted-services.md)
