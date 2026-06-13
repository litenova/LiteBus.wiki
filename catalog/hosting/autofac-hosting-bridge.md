# Autofac hosting bridge

## Header

- **ID**: `hosting.autofac-hosting-bridge`
- **Name**: Autofac hosting bridge
- **Maturity**: GA
- **Summary**: Maps manifest startup tasks, background services, and diagnostic probes onto Autofac `ContainerBuilder` and a single orchestrator `IHostedService`.

## What it does

`AutofacBackgroundServiceHostingExtensions.RegisterBackgroundServices` registers startup tasks and background services as single-instance Autofac components, then registers `LiteBusHostOrchestrator` as `IHostedService`.

`AutofacDiagnosticHostingExtensions.RegisterDiagnosticChecks` registers probe implementation types as self, single instance, with deduplication by type.

Behavior matches the Microsoft DI bridge; only the container API differs.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `AutofacBackgroundServiceHostingExtensions` | `RegisterBackgroundServices(builder, startupTasks, backgroundServices)` | Single-instance components + orchestrator `IHostedService` |
| `AutofacDiagnosticHostingExtensions` | `RegisterDiagnosticChecks(builder, descriptors)` | Single-instance probe types deduplicated by implementation type |
| `AutofacDependencyRegistryAdapter` | `Register(DependencyDescriptor)` | Maps LiteBus DI descriptors to Autofac |
| `ContainerBuilderExtensions.AddLiteBus` | (entry) | Invokes bridge methods after module build |

Called internally from Autofac `AddLiteBus`; not typically invoked by applications directly.

Namespace: `LiteBus.Runtime.Extensions.Autofac.Hosting`, `LiteBus.Extensions.Autofac`.

## Packages

- `LiteBus.Runtime.Extensions.Autofac.Hosting`
- Transitive: `LiteBus.Runtime.Extensions.Hosting`

## Requires

- `hosting.generic-host-orchestrator`
- `hosting.add-lite-bus-autofac`

## Invariants

- Same orchestration semantics as the Microsoft DI bridge.
- Manifest methods stay on `IModuleConfiguration`, not on Autofac registration APIs directly.

## Non-goals

- Does not provide Autofac-specific management endpoint integration.
- Does not replace Autofac module partitioning for non-LiteBus services.

## Observability

Same probe resolution model as Microsoft DI once the Autofac container is built. No OpenTelemetry registration at the bridge layer.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `RegisterBackgroundServices_WhenImplementationTypeRepeated_ShouldResolveSingleHostedService` | `LiteBus.Runtime.UnitTests` |
| `AutofacAddLiteBus_RegisterBackgroundServiceTwice_ShouldResolveSingleHostedService` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenBuilderNull_ShouldThrow` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenBackgroundServicesNull_ShouldThrow` | `LiteBus.Runtime.UnitTests` |
| `AutofacAdapter_RegisterDuplicateTypeDescriptor_ShouldRegisterOnce` | `LiteBus.Runtime.UnitTests` |
| `AutofacAdapter_RegisterConflictingBindingForSameServiceType_ShouldThrowLiteBusConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `AutofacAdapter_RegisterScopedFactory_ShouldResolveOncePerLifetimeScope` | `LiteBus.Runtime.UnitTests` |
| `AutofacAdapter_RegisterCollection_ShouldAllowMultipleImplementations` | `LiteBus.Runtime.UnitTests` |

### Untested

- `RegisterDiagnosticChecks` on Autofac `ContainerBuilder`.
- Skipping orchestrator registration when manifest lists are empty.
- Startup task null argument validation (Microsoft bridge tests cover equivalent throws).

### Out-of-scope

- Autofac-specific management endpoint integration.
- Autofac module partitioning for non-LiteBus services.

## Deep docs

- [Hosted services (Autofac)](../../Hosted-services.md)
- [Dependency graph](../../Dependency-Graph.md)
