# Autofac hosting bridge

## Header

- **ID**: `hosting.autofac-hosting-bridge`
- **Name**: Autofac hosting bridge
- **Maturity**: GA
- **Summary**: Maps manifest task/check descriptors to Autofac singleton registrations and one orchestrator `IHostedService`.

## What it does

The Autofac hosting bridge mirrors Microsoft hosting behavior:

- `RegisterDiagnosticChecks(...)` registers unique probe types as singletons.
- `RegisterBackgroundServices(...)` registers startup and background service types as singletons and creates one `LiteBusHostOrchestrator` as `IHostedService`.

## Public surface

### Registration

- `ContainerBuilder RegisterDiagnosticChecks(IReadOnlyList<DiagnosticCheckDescriptor>)`
- `ContainerBuilder RegisterBackgroundServices(IReadOnlyList<Type> startupTasks, IReadOnlyList<Type> backgroundServices)`

## Packages

- `LiteBus.Runtime.Extensions.Autofac.Hosting`

## Requires

- `hosting.host-manifest`
- `hosting.generic-host-orchestrator`

## Invariants

- Duplicate types are deduplicated before registration.
- All registered startup/background implementations are singletons.
- One orchestrator hosted service is registered for LiteBus-managed loops.

## Non-goals

- Multi-container bridge support in one package.
- Built-in policy for container lifetime scopes beyond singleton host services.

## Observability

No bridge-specific telemetry. Runtime behavior is visible through the same diagnostics, management endpoints, and axis-specific metrics.

## Test coverage

### Covered use cases

#### `AutofacBackgroundServiceHostingExtensionsTests.RegisterBackgroundServices_WhenImplementationTypeRepeated_ShouldResolveSingleHostedService`

- **Use case**: duplicate registration deduplication
- **Test kind**: Unit
- **Description**: registers same background type twice
- **Behavior**: resolves hosted services from container
- **Expected outcome**: one hosted service registration
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/AutofacBackgroundServiceHostingExtensionsTests.cs`

#### `AutofacBackgroundServiceHostingExtensionsTests.RegisterBackgroundServices_WhenBuilderNull_ShouldThrow`

- **Use case**: null guard
- **Test kind**: Unit
- **Description**: invokes extension with null builder
- **Behavior**: registration call
- **Expected outcome**: argument null exception
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/AutofacBackgroundServiceHostingExtensionsTests.cs`

#### `AutofacBackgroundServiceHostingExtensionsTests.RegisterBackgroundServices_ShouldExecuteUnderlyingBackgroundService`

- **Use case**: orchestrator execution through Autofac bridge
- **Test kind**: Unit
- **Description**: registers one background service and resolves hosted services
- **Behavior**: start and stop host
- **Expected outcome**: background execute count increments
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/AutofacBackgroundServiceHostingExtensionsTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Dedicated tests for diagnostic-check registration dedup path in Autofac bridge | Low | Covered by composition tests that resolve manifest and checks. |

### Out-of-scope use cases

- ASP.NET endpoint and auth mapping.

## Deep docs

- [Hosted services](../../Hosted-services.md)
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
