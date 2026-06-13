# Module dependency ordering

## Header

- **ID**: `runtime.module-dependencies`
- **Name**: Module dependency ordering (`IRequires`)
- **Maturity**: GA
- **Summary**: Marker interfaces declare module prerequisites; the registry topologically sorts before `Build()`.

## What it does

Modules declare dependencies by implementing `IRequires<TModule>` where `TModule` is another `IModule` type. `ModuleDescriptor.Create` reflects implemented `IRequires<>` interfaces into a dependency list. During `BuildOrder()`, the registry ensures every dependency's module appears before the dependent in the sorted output.

Multiple `IRequires<>` interfaces on one module are all honored. Circular chains (A requires B requires A) throw at compose time.

## Public surface

### Consumer contracts

- **`IRequires<TModule> where TModule : IModule`**: Marker interface with no members. Implement on modules that must build after `TModule`.

### Invocation

- **`ModuleDescriptor.Dependencies`**: Read-only list of required module types computed at descriptor creation.

### Registration

Declare `IRequires<MessageModule>` (or other prerequisites) on custom module types. Register all required module types before `BuildOrder()`.

## Packages

- `LiteBus.Runtime.Abstractions`
- `LiteBus.Runtime`

## Requires

- [runtime.module-registry](module-registry.md)

## Invariants

- Dependencies are matched by exact module **type**, not by interface inheritance.
- A required module type must be registered; missing dependencies throw `LiteBusConfigurationException`.
- `IRequires<MessageModule>` is the common pattern for semantic and durable modules that need the message registry and mediator services.

## Non-goals

- Does not express optional or soft dependencies. Either the type is registered or compose fails.
- Does not order handlers or messages; only module `Build()` invocation order.
- Does not replace composite parent/child registration for adapter sub-modules.

## Observability

No dedicated meters or activities.

**Alternatives**

- Missing or circular dependencies surface as `LiteBusConfigurationException` at `BuildOrder()` with module type names in the message.

## Deep docs

- [Dependency graph](../../Dependency-Graph.md)
- [Extensibility](../../Extensibility.md)

## Test coverage

### Covered

#### `ModuleRegistryTests.Enumerate_WithDependencyChain_ShouldOrderDependenciesFirst`

- **Use case**: Prerequisites build before dependents in the sorted module list.
- **Test kind**: Unit
- **Description**: Linear `IRequires<>` chain across three modules.
- **Behavior**: `BuildOrder()`.
- **Expected outcome**: Dependency-first ordering.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.Enumerate_WithCircularDependency_ShouldThrowLiteBusConfigurationException`

- **Use case**: Circular module dependencies fail at compose time.
- **Test kind**: Unit
- **Description**: Two modules requiring each other.
- **Behavior**: `BuildOrder()`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.Enumerate_WithMissingRequiredModule_ShouldThrowLiteBusConfigurationException`

- **Use case**: Unregistered prerequisite type fails at compose time.
- **Test kind**: Unit
- **Description**: Module declares `IRequires<>` for absent type.
- **Behavior**: `BuildOrder()`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.ModuleDescriptor_Create_ShouldCollectIRequiresDependencies`

- **Use case**: All implemented `IRequires<>` markers appear on the descriptor.
- **Test kind**: Unit
- **Description**: Module with multiple marker interfaces.
- **Behavior**: `ModuleDescriptor.Create`.
- **Expected outcome**: Complete dependency list.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Multiple `IRequires<>` on one module with overlapping dependency graphs | Yes | Only linear chain tested | Unit | Low |
| Diamond dependency (A requires B and C; both require D) | Yes | No diamond fixture | Unit | Low |

### Out-of-scope use cases

- Semantic module `IRequires<MessageModule>` end-to-end wiring (`CommandModuleTests`; mediator axis).
- Optional soft dependencies or versioned module references.
