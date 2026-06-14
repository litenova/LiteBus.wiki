# AddLiteBus for Microsoft DI

## Header

- **ID**: `hosting.add-lite-bus-microsoft-di`
- **Name**: AddLiteBus (Microsoft DI)
- **Maturity**: GA
- **Summary**: Composes LiteBus modules through `IServiceCollection` and publishes a host manifest for hosting bridges.

## What it does

`IServiceCollection.AddLiteBus(...)` is the Microsoft DI entry point for LiteBus composition. It accepts either `Action<IModuleRegistry>` or `Action<ILiteBusBuilder>`. Both overloads build module order, execute module `Build(...)`, register `LiteBusHostManifest`, and wire diagnostic checks and background hosting registrations.

This capability is composition only. It does not own ASP.NET routes, health checks, or exporters.

## Public surface

### Invocation

- `IServiceCollection AddLiteBus(Action<IModuleRegistry> configureRegistry)`
- `IServiceCollection AddLiteBus(Action<ILiteBusBuilder> configure)`

### Registration

- Registers `LiteBusHostManifest` as singleton.
- Applies `RegisterDiagnosticChecks(...)` from `LiteBus.Runtime.Extensions.Microsoft.Hosting`.
- Applies `RegisterBackgroundServices(...)` from `LiteBus.Runtime.Extensions.Microsoft.Hosting`.

### Configuration

- `Action<IModuleRegistry>` for module-only setup.
- `Action<ILiteBusBuilder>` for shared contracts plus modules.

## Packages

- `LiteBus.Runtime.Extensions.Microsoft.DependencyInjection`
- `LiteBus.Runtime.Extensions.Microsoft.Hosting` (transitive hosting bridge registration)

## Requires

- `hosting.module-registry`
- `hosting.host-manifest`
- `hosting.microsoft-hosting-bridge`

## Invariants

- Module build order is frozen after `BuildOrder()`.
- `LiteBusHostManifest` reflects startup tasks, background services, and diagnostic checks collected during composition.
- Shared contracts configured on `ILiteBusBuilder.Contracts` are replayed when message modules build.

## Non-goals

- Not an Autofac adapter.
- Not a runtime endpoint or management API.
- Does not register OpenTelemetry exporters.

## Observability

No direct telemetry is emitted by `AddLiteBus`. Operational visibility comes from downstream capabilities:

- `hosting.host-manifest` for resolved manifest contents
- `hosting.aspnet-health-checks` and `hosting.aspnet-management-endpoints` for probe output
- `hosting.opentelemetry-*` for meter and trace registration

## Test coverage

### Covered use cases

#### `LiteBusBuilderTests.AddLiteBus_WithSharedContracts_ShouldRegisterContractsInResolvedRegistry`

- **Use case**: shared contract registrations on the builder become available in resolved contract registry
- **Test kind**: Unit
- **Description**: configures `services.AddLiteBus(builder => ...)` with shared contracts and message module
- **Behavior**: resolves `IMessageContractRegistry` and looks up configured contract
- **Expected outcome**: contract name and version map to expected message type
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/LiteBusBuilderTests.cs`

#### `LiteBusBuilderTests.AddLiteBus_WithSharedAndModuleContracts_ShouldApplyBothWithoutConflict`

- **Use case**: shared and module-local contracts coexist in one composition
- **Test kind**: Unit
- **Description**: registers one shared contract and one module contract in a single builder callback
- **Behavior**: resolves registry and queries both contracts
- **Expected outcome**: both lookups succeed with expected types
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/LiteBusBuilderTests.cs`

#### `ModuleConfigurationDiagnosticCheckTests.AddLiteBus_ShouldRegisterLiteBusHostManifestWithDiagnosticChecks`

- **Use case**: manifest captures diagnostic checks from module builders
- **Test kind**: Unit
- **Description**: composes message plus inbox modules and registers a diagnostic check
- **Behavior**: resolves `LiteBusHostManifest`
- **Expected outcome**: manifest contains expected check type and name
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/ModuleConfigurationDiagnosticCheckTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Full Microsoft Generic Host startup using only `AddLiteBus` as integration entry | Medium | Runtime hosting behavior is covered mostly through bridge-level tests. |
| AddLiteBus overload parity under very large module graphs | Low | Build order logic is tested independently in module registry tests. |

### Out-of-scope use cases

- Runtime endpoint authorization and route policies.
- Exporter and sink configuration for observability backends.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Diagnostics and health](../../Diagnostics-and-Health.md)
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
