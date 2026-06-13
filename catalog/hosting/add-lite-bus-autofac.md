# AddLiteBus (Autofac)

## Header

- **ID**: `hosting.add-lite-bus-autofac`
- **Name**: AddLiteBus for Autofac
- **Maturity**: GA
- **Summary**: Autofac container builder entry point with the same module build and manifest wiring as the Microsoft DI adapter.

## What it does

`ContainerBuilderExtensions.AddLiteBus` mirrors the Microsoft DI flow on Autofac's `ContainerBuilder`. It registers a service-provider adapter, builds modules in dependency order, registers `LiteBusHostManifest`, registers diagnostic probe types, and registers startup tasks plus `LiteBusHostOrchestrator` as `IHostedService`.

Both `Action<IModuleRegistry>` and `Action<ILiteBusBuilder>` overloads are supported.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `ContainerBuilderExtensions` | `AddLiteBus(Action<IModuleRegistry>)` | Module-only compose path |
| `ContainerBuilderExtensions` | `AddLiteBus(Action<ILiteBusBuilder>)` | Shared contracts plus modules (builder overload exists; limited test coverage) |
| `AutofacDependencyRegistryAdapter` | (internal) | Maps `IDependencyRegistry` to Autofac registrations |
| `LiteBusHostManifest` | singleton | Snapshot after all modules build |
| `AutofacDiagnosticHostingExtensions.RegisterDiagnosticChecks` | (called internally) | Registers probe types as single-instance components |
| `AutofacBackgroundServiceHostingExtensions.RegisterBackgroundServices` | (called internally) | Registers orchestrator `IHostedService` |

Namespace: `LiteBus.Extensions.Autofac`.

## Packages

- `LiteBus.Runtime.Extensions.Autofac` (entry extension)
- Transitive: `LiteBus.Runtime.Extensions.Autofac.Hosting`, `LiteBus.Runtime.Extensions.Hosting`, `LiteBus.Runtime`, `LiteBus.Runtime.Abstractions`

## Requires

- `hosting.module-registry`
- `hosting.autofac-hosting-bridge`
- `hosting.host-manifest`

## Invariants

- Same compose-time rules as the Microsoft DI path: one module type per registry, frozen after `BuildOrder()`.
- Manifest registration stays on `IModuleConfiguration`; Autofac adapters do not expose manifest methods on `IDependencyRegistry`.

## Non-goals

- Does not configure Autofac modules unrelated to LiteBus.
- Does not ship ASP.NET-specific Autofac integration; ASP.NET management and health packages still target `IServiceCollection` in typical hybrid setups.

## Observability

| Surface | Role |
| --- | --- |
| `LiteBusHostManifest` singleton | Probe resolution after container build |
| Diagnostic probe types | Registered for `DiagnosticCheckRunner` and ASP.NET adapters when hybrid-hosted |

No OpenTelemetry registration at the Autofac `AddLiteBus` layer.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `AddLiteBus_should_register_lite_bus_host_manifest` | `LiteBus.Extensions.Autofac.UnitTests` |
| `AddLiteBus_WithModuleRegistryOverload_ShouldRegisterLiteBusHostManifest` | `LiteBus.Extensions.Autofac.UnitTests` |
| `AddLiteBus_WithCommandModule_ResolvesAndExecutesHandlersCorrectly` | `LiteBus.Extensions.Autofac.UnitTests` |
| `AutofacAddLiteBus_RegisterBackgroundServiceTwice_ShouldResolveSingleHostedService` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenImplementationTypeRepeated_ShouldResolveSingleHostedService` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService` | `LiteBus.Runtime.UnitTests` |

### Untested

- `Action<ILiteBusBuilder>` overload with shared contracts on Autofac.
- Diagnostic probe type registration through full Autofac `AddLiteBus` plus `RegisterDiagnosticChecks`.
- Parity test against Microsoft DI for identical manifest contents.

### Out-of-scope

- ASP.NET-specific Autofac integration (management and health target `IServiceCollection` in typical hybrid setups).
- Non-LiteBus Autofac module partitioning.

## Deep docs

- [Hosted services (Autofac note)](../../Hosted-services.md)
- [Architecture (startup model)](../../Architecture.md)
