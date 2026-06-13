# AddLiteBus (Microsoft DI)

## Header

- **ID**: `hosting.add-lite-bus-microsoft-di`
- **Name**: AddLiteBus for Microsoft.Extensions.DependencyInjection
- **Maturity**: GA
- **Summary**: Primary host entry point that builds modules, registers services, and wires the LiteBus host manifest on `IServiceCollection`.

## What it does

`ServiceCollectionExtensions.AddLiteBus` is the Microsoft DI integration entry point. Two overloads exist:

1. `Action<IModuleRegistry>` for direct module registration.
2. `Action<ILiteBusBuilder>` for shared contract registration plus modules.

Both paths create a `ModuleRegistry`, invoke the callback, run `BuildOrder()`, call `IModule.Build()` on each module in order, register `LiteBusHostManifest`, register diagnostic probe types, and register startup tasks plus a single `LiteBusHostOrchestrator` as `IHostedService`.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `ServiceCollectionExtensions` | `AddLiteBus(Action<IModuleRegistry>)` | Module-only compose path |
| `ServiceCollectionExtensions` | `AddLiteBus(Action<ILiteBusBuilder>)` | Shared contracts plus modules |
| `MicrosoftDependencyRegistryAdapter` | (internal) | Maps `IDependencyRegistry` to `IServiceCollection` |
| `LiteBusHostManifest` | singleton | Snapshot after all modules build |
| `MicrosoftDiagnosticHostingExtensions.RegisterDiagnosticChecks` | (called internally) | Registers probe types as singletons |
| `MicrosoftBackgroundServiceHostingExtensions.RegisterBackgroundServices` | (called internally) | Registers orchestrator `IHostedService` |

Namespace: `LiteBus.Extensions.Microsoft.DependencyInjection`.

Aggregate convenience packages: `LiteBus.Extensions.Microsoft.DependencyInjection`, `LiteBus.Extensions.All`.

## Packages

- `LiteBus.Runtime.Extensions.Microsoft.DependencyInjection` (entry extension)
- Transitive: `LiteBus.Runtime.Extensions.Microsoft.Hosting`, `LiteBus.Runtime.Extensions.Hosting`, `LiteBus.Runtime`, `LiteBus.Runtime.Abstractions`

## Requires

- `hosting.module-registry`
- `hosting.microsoft-hosting-bridge`
- `hosting.host-manifest`

## Invariants

- `BuildOrder()` runs once per `AddLiteBus` call after the configuration callback returns.
- Manifest entries register only through `IModuleConfiguration`; `AddLiteBus` does not accept ad hoc `IHostedService` registrations for LiteBus processors.
- Each `AddLiteBus` call gets an isolated `MessageRegistry` and module configuration (not process-wide static state).

## Non-goals

- Does not register OpenTelemetry meters or ASP.NET management endpoints; applications add those separately.
- Does not reference `Microsoft.Extensions.Hosting` from core runtime packages; the hosting bridge package applies orchestrator wiring.
- Does not choose storage, dispatch, or ingress adapters; callers register feature modules inside the callback.

## Observability

| Surface | Role |
| --- | --- |
| `LiteBusHostManifest` singleton | Input for `DiagnosticCheckRunner`, `LiteBusHealthCheck`, and `GET /litebus/health` |
| Diagnostic probe types | Registered in DI for health and management adapters to resolve |
| OpenTelemetry | Not registered by `AddLiteBus`; use `hosting.opentelemetry-*` capabilities after compose |

No meters or activity sources are added at the `AddLiteBus` layer itself.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `AddLiteBus_WithSharedContracts_ShouldRegisterContractsInResolvedRegistry` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_WithSharedAndModuleContracts_ShouldApplyBothWithoutConflict` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_ShouldRegisterLiteBusHostManifestWithDiagnosticChecks` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAddLiteBus_RegisterBackgroundServiceTwice_ShouldRegisterSingleHostedService` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAddLiteBus_RegisterBackgroundServiceWithDifferentTypes_ShouldRegisterOrchestratorAndManifestEntries` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_WhenMessageAndCommandModulesRegisterSameHandler_ShouldRegisterHandlerAsScoped` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_WhenDiagnosticProbeIsUnhealthy_ShouldReportUnhealthyHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |
| `AddLiteBus_WhenAllDiagnosticProbesAreHealthy_ShouldReportHealthyHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |
| `AddLiteBus_WhenNoDiagnosticProbesAndFailHealthWhenNoProbesIsFalse_ShouldReportHealthyHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |
| `AddLiteBus_WhenNoDiagnosticProbesAreRegistered_ShouldReportDegradedHealthCheck` | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |

### Untested

- `Action<IModuleRegistry>` overload without `ILiteBusBuilder` (no dedicated test; exercised indirectly).
- Compose-time warning when `AddLiteBus` runs with an empty module registry.
- Isolated `MessageRegistry` per `AddLiteBus` call (no explicit assertion).

### Out-of-scope

- OpenTelemetry meter or ASP.NET management endpoint registration (separate capabilities).
- Storage, dispatch, or ingress adapter selection inside the callback.
- Reference to `Microsoft.Extensions.Hosting` from core runtime packages.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture (startup model)](../../Architecture.md)
