# Module registry and build order

## Header

- **ID**: `hosting.module-registry`
- **Name**: Module registry and build order
- **Maturity**: GA
- **Summary**: Collects `IModule` instances, expands composite children, and resolves dependency order before modules build.

## What it does

`IModuleRegistry` is the compose-time registry for LiteBus modules. Each `Register(IModule)` call records a module. Composite modules (`ICompositeModule`) declare child modules during registration; children are inserted depth-first before topological sorting runs.

`BuildOrder()` returns `ModuleDescriptor` entries sorted so `IRequires<T>` dependencies appear before dependents. The registry freezes after the first `BuildOrder()` call; further registration throws `LiteBusConfigurationException`. Duplicate registration of the same module type also throws at compose time.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `IModuleRegistry` | `Register(IModule)` | Records a module; throws when registry is frozen or type is duplicate |
| `IModuleRegistry` | `IsModuleRegistered<T>()` | Exact-type lookup (no inheritance) |
| `IModuleRegistry` | `BuildOrder()` | Topological sort; freezes registry |
| `ICompositeModule` | `DeclareChildren(Action<IModuleRegistry>)` | Inserts child modules depth-first after parent |
| `IRequires<TModule>` | (marker) | Declares compose-time dependency on `TModule` |
| `ModuleDescriptor` | `Module`, `Dependencies` | Output of `BuildOrder()` |
| `ModuleRegistry` | (internal) | Default `IModuleRegistry` implementation in `LiteBus.Runtime` |

Namespace: `LiteBus.Runtime.Abstractions` (contracts), `LiteBus.Runtime.Modules` (implementation).

## Packages

- `LiteBus.Runtime.Abstractions` (contracts)
- `LiteBus.Runtime` (internal `ModuleRegistry` implementation)

## Requires

- `runtime.modules` (module and configuration contracts)

## Invariants

- Module types register at most once per `AddLiteBus` call.
- Registration after `BuildOrder()` is forbidden.
- Circular `IRequires<T>` chains throw at compose time.
- Missing required module types throw at compose time.

## Non-goals

- Does not register services directly; modules use `IModuleConfiguration.DependencyRegistry` during `Build()`.
- Does not execute startup tasks or background services; that belongs to the manifest and host orchestrator.
- Does not replace feature module builders (`AddInboxModule`, `AddCommandModule`, and similar).

## Observability

None at the registry layer. Compose-time failures surface as `LiteBusConfigurationException` during `AddLiteBus`; they do not emit OpenTelemetry metrics or health probes.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `Register_DuplicateModuleType_ShouldThrowLiteBusConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `Register_WithNullModule_ShouldThrowArgumentNullException` | `LiteBus.Runtime.UnitTests` |
| `Register_AfterBuildOrder_ShouldThrowLiteBusConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `BuildOrder_ShouldFreezeFurtherRegistration` | `LiteBus.Runtime.UnitTests` |
| `Enumerate_WithDependencyChain_ShouldOrderDependenciesFirst` | `LiteBus.Runtime.UnitTests` |
| `Enumerate_WithCircularDependency_ShouldThrowLiteBusConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `Enumerate_WithMissingRequiredModule_ShouldThrowLiteBusConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `IsModuleRegistered_WithExactTypeMatch_ShouldReturnTrue` | `LiteBus.Runtime.UnitTests` |
| `ModuleDescriptor_Create_ShouldCollectIRequiresDependencies` | `LiteBus.Runtime.UnitTests` |
| `Register_CompositeModule_ShouldExpandChildrenImmediatelyAfterParent` | `LiteBus.Runtime.UnitTests` |
| `Register_SameModuleTypeTwice_ShouldThrowConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `Register_CompositeChildAlsoRegisteredAtTopLevel_ShouldThrowConfigurationException` | `LiteBus.Runtime.UnitTests` |

### Untested

- `AddLiteBus` compose-time duplicate module failure through the public entry point (registry unit tests only).
- Composite child ordering relative to `IRequires<T>` across real inbox/outbox module graphs.

### Out-of-scope

- Direct service registration on the registry (modules use `IModuleConfiguration.DependencyRegistry`).
- Startup task or background service execution (manifest and orchestrator capabilities).
- Dynamic module registration after `BuildOrder()`.

## Deep docs

- [Architecture (startup model)](../../Architecture.md)
- [Extensibility](../../Extensibility.md)
