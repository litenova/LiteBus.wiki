# Module registry and build order

## Header

- **ID**: `runtime.module-registry`
- **Name**: Module registry and build order
- **Maturity**: GA
- **Summary**: Collects module instances, expands composite children, topologically sorts by `IRequires`, and freezes registration.

## What it does

`IModuleRegistry` stores modules in registration order. When a module implements `ICompositeModule`, its `DeclareChildren` callback runs immediately during `Register()`, inserting child modules depth-first before the parent's position is finalized. `BuildOrder()` computes a dependency-safe sequence from `IRequires<T>` markers, caches the result, and rejects further `Register()` calls.

Missing dependencies and circular dependency chains throw `LiteBusConfigurationException` at compose time rather than at runtime.

## Public surface

### Invocation

- **`IModuleRegistry.Register(IModule module)`**: Adds a module; expands composite children inline.
- **`IModuleRegistry.IsModuleRegistered<T>()`**: Returns whether a module type is already registered.
- **`IModuleRegistry.BuildOrder()`**: Returns frozen `IReadOnlyList<ModuleDescriptor>` in dependency-safe order.

### Registration

Called from `ILiteBusBuilder.Modules` or directly on `IModuleRegistry` inside the `AddLiteBus` callback. First `BuildOrder()` freezes further registration.

### Extension points

`ICompositeModule.DeclareChildren` inserts child modules during parent `Register()` (see [composite-modules](composite-modules.md)).

## Packages

- `LiteBus.Runtime.Abstractions`
- `LiteBus.Runtime`

## Requires

- [runtime.modules](modules.md)

## Invariants

- Registration is frozen after the first successful `BuildOrder()` call.
- The same module **CLR type** cannot be registered twice (for example two `MessageModule` instances).
- Topological sort visits dependencies before dependents; cycles are detected during DFS.
- Child modules from `ICompositeModule` are registered before topological sort runs on the flattened list.

## Non-goals

- Does not invoke `IModule.Build()`. Callers (typically `AddLiteBus`) iterate `BuildOrder()` and call `Build()` on each descriptor.
- Does not validate that required modules are functionally correct, only that their types appear in the registry.
- Does not support unregistering or replacing modules after registration.

## Observability

No dedicated meters or activities.

**Alternatives**

- Compose-time failures throw `LiteBusConfigurationException` with dependency or cycle context; log the exception at the `AddLiteBus` call site.

## Deep docs

- [Architecture](../../Architecture.md) (startup model)
- [Dependency graph](../../Dependency-Graph.md)

## Test coverage

### Covered

#### `ModuleRegistryTests.Register_DuplicateModuleType_ShouldThrowLiteBusConfigurationException`

- **Use case**: When the same module type registers twice, compose fails before build.
- **Test kind**: Unit
- **Description**: Two instances of the same `IModule` type.
- **Behavior**: Second `Register` call.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.Register_WithNullModule_ShouldThrowArgumentNullException`

- **Use case**: Null module guard on registration.
- **Test kind**: Unit
- **Description**: `Register(null)`.
- **Behavior**: Argument validation.
- **Expected outcome**: `ArgumentNullException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.IsModuleRegistered_WithExactTypeMatch_ShouldReturnTrue`

- **Use case**: After registration, type lookup confirms presence.
- **Test kind**: Unit
- **Description**: Register module, query `IsModuleRegistered<T>()`.
- **Behavior**: Exact type match lookup.
- **Expected outcome**: `true`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.Enumerate_WithDependencyChain_ShouldOrderDependenciesFirst`

- **Use case**: When modules declare `IRequires<>`, prerequisites appear before dependents in build order.
- **Test kind**: Unit
- **Description**: Chain A requires B requires C.
- **Behavior**: `BuildOrder()` enumeration.
- **Expected outcome**: C, B, A order.
- **Remarks**: `LiteBus.Runtime.UnitTests`; shared with module-dependencies.

#### `ModuleRegistryTests.Enumerate_WithCircularDependency_ShouldThrowLiteBusConfigurationException`

- **Use case**: Circular `IRequires<>` chains fail at compose time.
- **Test kind**: Unit
- **Description**: A requires B requires A fixture.
- **Behavior**: `BuildOrder()`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.Enumerate_WithMissingRequiredModule_ShouldThrowLiteBusConfigurationException`

- **Use case**: Declared prerequisite type not registered fails at compose time.
- **Test kind**: Unit
- **Description**: Module requires missing type.
- **Behavior**: `BuildOrder()`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.Register_AfterBuildOrder_ShouldThrowLiteBusConfigurationException`

- **Use case**: Registration after freeze is rejected.
- **Test kind**: Unit
- **Description**: Call `BuildOrder()`, then `Register`.
- **Behavior**: Post-freeze registration.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.BuildOrder_ShouldFreezeFurtherRegistration`

- **Use case**: First `BuildOrder()` locks the registry.
- **Test kind**: Unit
- **Description**: Build order invoked once; second register attempted.
- **Behavior**: Freeze semantics.
- **Expected outcome**: Registration blocked.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleRegistryTests.ModuleDescriptor_Create_ShouldCollectIRequiresDependencies`

- **Use case**: `ModuleDescriptor` reflects implemented `IRequires<>` markers.
- **Test kind**: Unit
- **Description**: Module implementing multiple `IRequires<>` interfaces.
- **Behavior**: `ModuleDescriptor.Create`.
- **Expected outcome**: Dependency list contains all required module types.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `CompositeModuleRegistryTests.Register_CompositeModule_ShouldExpandChildrenImmediatelyAfterParent`

- **Use case**: Composite parent expands children during `Register()` before sort.
- **Test kind**: Unit
- **Description**: Parent with two child modules.
- **Behavior**: `Register(composite)`.
- **Expected outcome**: Children present in flattened list adjacent to parent expansion order.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `CompositeModuleRegistryTests.Register_SameModuleTypeTwice_ShouldThrowConfigurationException`

- **Use case**: Duplicate child module type inside composite tree is rejected.
- **Test kind**: Unit
- **Description**: Composite declares same child type twice.
- **Behavior**: `Register`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `CompositeModuleRegistryTests.Register_CompositeChildAlsoRegisteredAtTopLevel_ShouldThrowConfigurationException`

- **Use case**: Child registered both under composite and top-level is rejected.
- **Test kind**: Unit
- **Description**: Same child type at two registration paths.
- **Behavior**: Top-level register after composite expansion.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Large module graphs (50+ modules) performance | Yes | No stress test | Performance | Low |
| `IsModuleRegistered` for base type when only derived module registered | Yes | Exact type match only; no inheritance lookup test | Unit | Low |

### Out-of-scope use cases

- `AddLiteBus` orchestration and `Build()` invocation loop (hosting axis).
- Functional validation of module `Build()` output.
