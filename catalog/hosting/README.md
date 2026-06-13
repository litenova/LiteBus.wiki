# Hosting and operations capability catalog

LiteBus separates dependency registration from host execution. Modules register services and manifest entries during composition; hosting adapters map those entries onto Microsoft.Extensions.Hosting, ASP.NET Core health checks, operator HTTP endpoints, and OpenTelemetry export.

This axis covers composition entry points (`AddLiteBus`), the module registry, the manifest model (`IStartupTask`, `IBackgroundService`, `IDiagnosticCheck`), generic-host orchestration, framework bridges, and application-owned observability wiring.

## How hosting fits LiteBus

```text
AddLiteBus(builder => ...)
  -> IModuleRegistry (topological build order)
  -> IModule.Build(IModuleConfiguration)
       -> IDependencyRegistry (services)
       -> manifest: startup tasks, background services, diagnostic probes
  -> LiteBusHostManifest (singleton snapshot)
  -> DI bridge registers probe types + LiteBusHostOrchestrator (single IHostedService)
  -> optional: AddLiteBus health check, AddLiteBusManagement endpoints, OTLP meters
```

Startup tasks run sequentially before any background service loop starts. A startup task failure aborts host startup and leaves background services unstarted.

## Capability page template

Each capability file under this axis includes:

| Section | Content |
| --- | --- |
| **Public surface** | Types, members, routes, and constants consumers reference |
| **Observability** | OpenTelemetry meters and activity sources, health check mapping, probe semantics |
| **Test coverage** | Per-method **Covered**, **Untested**, and **Out-of-scope** tables citing `LiteBus.Runtime*`, `LiteBus.Extensions*`, and OpenTelemetry integration tests |

## Capabilities

| ID | Name | Maturity | Package(s) |
| --- | --- | --- | --- |
| [hosting.module-registry](module-registry.md) | Module registry and build order | GA | `LiteBus.Runtime`, `LiteBus.Runtime.Abstractions` |
| [hosting.add-lite-bus-microsoft-di](add-lite-bus-microsoft-di.md) | AddLiteBus (Microsoft DI) | GA | `LiteBus.Runtime.Extensions.Microsoft.DependencyInjection` |
| [hosting.add-lite-bus-autofac](add-lite-bus-autofac.md) | AddLiteBus (Autofac) | GA | `LiteBus.Runtime.Extensions.Autofac` |
| [hosting.shared-contract-builder](shared-contract-builder.md) | Shared contract builder (`ILiteBusBuilder`) | GA | `LiteBus.Runtime` |
| [hosting.host-manifest](host-manifest.md) | Host manifest snapshot | GA | `LiteBus.Runtime.Abstractions` |
| [hosting.startup-tasks](startup-tasks.md) | One-shot startup tasks | GA | `LiteBus.Runtime.Abstractions` |
| [hosting.background-services](background-services.md) | Long-running background services | GA | `LiteBus.Runtime.Abstractions` |
| [hosting.diagnostic-probes](diagnostic-probes.md) | Framework-neutral diagnostic probes | GA | `LiteBus.Runtime.Abstractions` |
| [hosting.generic-host-orchestrator](generic-host-orchestrator.md) | Generic host orchestrator | GA | `LiteBus.Runtime.Extensions.Hosting` |
| [hosting.microsoft-hosting-bridge](microsoft-hosting-bridge.md) | Microsoft DI hosting bridge | GA | `LiteBus.Runtime.Extensions.Microsoft.Hosting` |
| [hosting.autofac-hosting-bridge](autofac-hosting-bridge.md) | Autofac hosting bridge | GA | `LiteBus.Runtime.Extensions.Autofac.Hosting` |
| [hosting.aspnet-health-checks](aspnet-health-checks.md) | ASP.NET Core health checks | GA | `LiteBus.Extensions.Diagnostics.HealthChecks` |
| [hosting.aspnet-management-endpoints](aspnet-management-endpoints.md) | ASP.NET Core management endpoints | GA | `LiteBus.Extensions.AspNetCore` |
| [hosting.opentelemetry-inbox](opentelemetry-inbox.md) | Inbox OpenTelemetry registration | GA | `LiteBus.Inbox.Extensions.OpenTelemetry` |
| [hosting.opentelemetry-outbox](opentelemetry-outbox.md) | Outbox OpenTelemetry registration | GA | `LiteBus.Outbox.Extensions.OpenTelemetry` |
| [hosting.opentelemetry-transport](opentelemetry-transport.md) | Transport OpenTelemetry registration | GA | `LiteBus.Transport.Extensions.OpenTelemetry`, `LiteBus.Transport.Amqp.Extensions.OpenTelemetry` |
| [hosting.manual-host-execution](manual-host-execution.md) | Manual startup and loop execution | GA | `LiteBus.Runtime.Abstractions`, `LiteBus.Runtime.Extensions.Hosting` |

## Test coverage

Primary test projects for this axis:

| Project | Role |
| --- | --- |
| `LiteBus.Runtime.UnitTests` | Module registry, manifest configuration, orchestrator, DI bridges, diagnostic runner |
| `LiteBus.Extensions.Autofac.UnitTests` | Autofac `AddLiteBus` and manifest resolution |
| `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` | ASP.NET `AddLiteBus` health check |
| `LiteBus.Extensions.AspNetCore.UnitTests` | Management HTTP routes (unit) |
| `LiteBus.Extensions.AspNetCore.IntegrationTests` | Management authorization and PostgreSQL HTTP |
| `LiteBus.Extensions.OpenTelemetry.IntegrationTests` | Inbox and outbox meter and trace registration |
| `LiteBus.Storage.PostgreSql.IntegrationTests` | PostgreSQL schema startup tasks (manual `RunAsync`) |
| `LiteBus.Inbox.UnitTests` | Direct `IBackgroundService.ExecuteAsync` processor and retention loops |

### Axis out-of-scope

Honest limits of hosting in v6. These are intentional boundaries or application-owned concerns.

| Limit | Notes |
| --- | --- |
| Worker Service template or hosted-service code generation | Applications compose `AddLiteBus` manually; no official project template ships in-repo. |
| Non-generic-host production lifecycle | Manual resolution is supported for tests; production expects `IHost` and the orchestrator. |
| Per-background-service worker roles or restart policies | One orchestrator runs all manifest loops with shared shutdown semantics. |
| Built-in authentication for management endpoints | ASP.NET Core auth is required; LiteBus does not ship an identity provider. |
| Audit logging, rate limiting, per-route RBAC on `/litebus/*` | Documented as application responsibility in Hosted-services.md. |
| Split liveness vs readiness health check registrations | One LiteBus health check; apps duplicate with tags if needed. |
| Built-in OTLP exporters or dashboard bundles | OpenTelemetry packages register sources and meters only. |
| Health checks without ASP.NET Core | Console hosts use `DiagnosticCheckRunner` directly or custom sinks. |
| Cluster-wide processor pause/drain or multi-tenant operator scoping | Management control is in-process; store scope is registration-time. |
| Dynamic module registration after host start | Registry freezes at `BuildOrder()`. |
| Hosting bridge for DI containers other than MS DI and Autofac | Only Microsoft DI and Autofac adapters exist. |
| Aggregate OpenTelemetry meta-package | v6 registers inbox, outbox, and transport meters separately by design. |
| Transport OpenTelemetry registration tests | No dedicated test project; inbox/outbox registration tests exist. |

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture (startup model)](../../Architecture.md)
- [Dependency graph](../../Dependency-Graph.md)
