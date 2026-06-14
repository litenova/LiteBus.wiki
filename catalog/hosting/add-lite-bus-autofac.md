# AddLiteBus for Autofac

## Header

- **ID**: `hosting.add-lite-bus-autofac`
- **Name**: AddLiteBus (Autofac)
- **Maturity**: GA
- **Summary**: Composes LiteBus modules through `ContainerBuilder` and publishes a host manifest for Autofac hosts.

## What it does

`ContainerBuilder.AddLiteBus(...)` is the Autofac composition entry point. Like the Microsoft DI adapter, it supports `Action<IModuleRegistry>` and `Action<ILiteBusBuilder>` overloads. It builds module order, executes module `Build(...)`, publishes `LiteBusHostManifest`, and wires diagnostic/background hosting bridges for Autofac.

The adapter also registers an `IServiceProvider` wrapper so factory registrations can resolve dependencies during composition.

## Public surface

### Invocation

- `ContainerBuilder AddLiteBus(Action<IModuleRegistry> configureRegistry)`
- `ContainerBuilder AddLiteBus(Action<ILiteBusBuilder> configure)`

### Registration

- Registers `LiteBusHostManifest` as Autofac single instance.
- Applies `RegisterDiagnosticChecks(...)` from `LiteBus.Runtime.Extensions.Autofac.Hosting`.
- Applies `RegisterBackgroundServices(...)` from `LiteBus.Runtime.Extensions.Autofac.Hosting`.
- Registers `IServiceProvider` adapter backed by Autofac `ILifetimeScope`.

### Configuration

- `Action<IModuleRegistry>` for module-only setup.
- `Action<ILiteBusBuilder>` for shared contract + module setup.

## Packages

- `LiteBus.Runtime.Extensions.Autofac`
- `LiteBus.Runtime.Extensions.Autofac.Hosting` (transitive hosting bridge registration)

## Requires

- `hosting.module-registry`
- `hosting.host-manifest`
- `hosting.autofac-hosting-bridge`

## Invariants

- Duplicate module registration throws configuration exception.
- Manifest output is created once and registered as singleton in the Autofac container.
- Shared contracts on `ILiteBusBuilder.Contracts` are applied during message-module build.

## Non-goals

- Not a Microsoft DI adapter.
- Does not configure ASP.NET Core health endpoints or management endpoints.
- Does not configure OpenTelemetry exporters.

## Observability

No direct telemetry is emitted by this composition API. Probe and metrics behavior is handled by downstream hosting and telemetry capabilities.

## Test coverage

### Covered use cases

#### `AutofacIntegrationTests.AddLiteBus_WithCommandModule_ResolvesAndExecutesHandlersCorrectly`

- **Use case**: command pipeline handlers resolve from Autofac after AddLiteBus composition
- **Test kind**: Unit
- **Description**: composes message and command modules, then resolves `ICommandMediator`
- **Behavior**: sends a command with pre/main/post handlers
- **Expected outcome**: all handlers execute in expected order
- **Remarks**: `tests/LiteBus.Extensions.UnitTests/Autofac/AutofacIntegrationTests.cs`

#### `AutofacIntegrationTests.AddLiteBus_WithModuleRegistryOverload_ShouldRegisterLiteBusHostManifest`

- **Use case**: Autofac AddLiteBus publishes host manifest including diagnostic checks
- **Test kind**: Unit
- **Description**: registers inbox module with in-memory storage and diagnostic check
- **Behavior**: resolves `LiteBusHostManifest` from Autofac container
- **Expected outcome**: manifest contains expected diagnostic check name
- **Remarks**: `tests/LiteBus.Extensions.UnitTests/Autofac/AutofacIntegrationTests.cs`

#### `AutofacHostManifestTests.AddLiteBus_should_register_lite_bus_host_manifest`

- **Use case**: base Autofac composition registers host manifest even without durable modules
- **Test kind**: Unit
- **Description**: composes message module only
- **Behavior**: checks `LiteBusHostManifest` registration
- **Expected outcome**: manifest registration exists
- **Remarks**: `tests/LiteBus.Extensions.UnitTests/Autofac/AutofacHostManifestTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Very large Autofac module graphs with deep dependency chains | Low | Core ordering is covered by module registry tests. |
| Autofac composition with all hosting extensions enabled in one integration host | Medium | Covered by pieces, not one end-to-end host test. |

### Out-of-scope use cases

- Per-request authorization policy mapping for HTTP endpoints.
- Health endpoint behavior outside ASP.NET Core health and management bridges.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Dependency graph](../../Dependency-Graph.md)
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
