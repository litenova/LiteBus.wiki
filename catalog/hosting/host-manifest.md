# Host manifest snapshot

## Header

- **ID**: `hosting.host-manifest`
- **Name**: Host manifest snapshot
- **Maturity**: GA
- **Summary**: Immutable snapshot of startup tasks, background services, and diagnostic probes collected during module composition.

## What it does

After all modules build, `AddLiteBus` registers `LiteBusHostManifest` as a singleton. The manifest lists:

- Startup task implementation types (registration order preserved)
- Background service implementation types (registration order preserved)
- Diagnostic probe descriptors (implementation type plus stable name)

Health checks, management endpoints, and custom operators resolve the manifest to discover what the host registered without scanning DI directly.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `LiteBusHostManifest` | `StartupTasks` | `IReadOnlyList<Type>` of `IStartupTask` implementations |
| `LiteBusHostManifest` | `BackgroundServices` | `IReadOnlyList<Type>` of `IBackgroundService` implementations |
| `LiteBusHostManifest` | `DiagnosticChecks` | `IReadOnlyList<DiagnosticCheckDescriptor>` |
| `LiteBusHostManifest` | `FromConfiguration(IModuleConfiguration)` | Builds snapshot from compose-time collections |
| `DiagnosticCheckDescriptor` | `ImplementationType`, `Name` | Probe identity for runner and DI |
| `IModuleConfiguration` | `StartupTasks`, `BackgroundServices`, `DiagnosticChecks` | Mutable compose-time lists before snapshot |

Namespace: `LiteBus.Runtime.Abstractions.Hosting`, `LiteBus.Runtime.Abstractions.Diagnostics`.

## Packages

- `LiteBus.Runtime.Abstractions`

## Requires

- `hosting.startup-tasks`
- `hosting.background-services`
- `hosting.diagnostic-probes`
- Modules that call `IModuleConfiguration` manifest registration methods

## Invariants

- Manifest content reflects compose-time registration only; it is not updated at runtime when processors pause or drain.
- Duplicate manifest type registrations are deduplicated at DI bridge registration while preserving first-seen order for orchestration.

## Non-goals

- Does not execute probes or startup work itself.
- Does not expose handler or message registry contents (those are separate singletons).

## Observability

| Consumer | Behavior |
| --- | --- |
| `DiagnosticCheckRunner.RunAsync` | Reads `DiagnosticChecks`; aggregates probe outcomes |
| `LiteBusHealthCheck` | Maps runner result to `HealthStatus` |
| `GET /litebus/health` | Same runner with `LiteBusManagementOptions.FailHealthWhenNoProbes` |
| `LiteBusHostOrchestrator` | Uses startup task and background service type lists indirectly via DI bridge resolution |

The manifest does not emit OpenTelemetry metrics. It is the configuration input for health and operator surfaces.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `AddLiteBus_ShouldRegisterLiteBusHostManifestWithDiagnosticChecks` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAddLiteBus_RegisterBackgroundServiceWithDifferentTypes_ShouldRegisterOrchestratorAndManifestEntries` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_WithModuleRegistryOverload_ShouldRegisterLiteBusHostManifest` | `LiteBus.Extensions.Autofac.UnitTests` |
| `AddLiteBus_should_register_lite_bus_host_manifest` | `LiteBus.Extensions.Autofac.UnitTests` |
| `Health_IncludesRegisteredDiagnosticProbe` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |

### Untested

- Manifest startup task list ordering matches orchestrator execution order end-to-end.
- Manifest background service list when inbox processor and ingress consumer both register.
- `LiteBusHostManifest.FromConfiguration` in isolation (covered through `AddLiteBus` only).

### Out-of-scope

- Runtime mutation of manifest when processors pause or drain.
- Handler or message registry contents on the manifest.
- Remote manifest introspection without HTTP (management capability when ASP.NET is present).

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture (startup model)](../../Architecture.md)
