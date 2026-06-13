# Composite modules

## Header

- **ID**: `runtime.composite-modules`
- **Name**: Composite parent/child modules
- **Maturity**: GA
- **Summary**: Parent modules declare child modules at registration time; children inherit ordered placement in the build graph.

## What it does

`ICompositeModule` extends `IModule` with `DeclareChildren(Action<IModule> registerChild)`. When the registry receives a composite module, it invokes `DeclareChildren` during `Register()` before adding the parent to the ordered list. Each child is registered recursively (including nested composites). The parent's user-facing builder action must run inside `DeclareChildren` so storage, dispatch, and ingress adapters are known before any `Build()` call.

Inbox, outbox, and similar feature modules use this pattern: the parent registers core services in `Build()` while children (storage, dispatch, ingress) validate a parent context marker as their first `Build()` step.

## Public surface

### Consumer contracts

- **`ICompositeModule`**: Implement on parent feature modules. Override `DeclareChildren` to register child adapter modules.

### Invocation

- **`ICompositeModule.DeclareChildren(Action<IModule> registerChild)`**: Invoked synchronously during `IModuleRegistry.Register(parent)`.

### Registration

Parent builder extensions (`UsePostgreSqlStorage`, `UseAmqpDispatch`, and similar on inbox/outbox builders) call `registerChild` inside `DeclareChildren`.

### Extension points

Nested composites: a child may itself implement `ICompositeModule` for deeper adapter trees.

## Packages

- `LiteBus.Runtime.Abstractions`
- Feature modules implementing the pattern: `LiteBus.Inbox`, `LiteBus.Outbox`, and adapter packages (layer 4)

## Requires

- [runtime.module-registry](module-registry.md)
- [runtime.modules](modules.md)

## Invariants

- Child modules are inserted depth-first immediately after registration of the parent begins, before topological sort.
- Duplicate child module types follow the same duplicate-type guard as top-level registration.
- Sub-modules must check for a parent context marker (for example `InboxCoreRegisteredMarker`) as the first operation in `Build()` to prevent orphan adapter registration.
- v6 removed flat top-level storage/dispatch registrars; adapters compose only through parent builders.

## Non-goals

- Does not auto-discover adapter packages. Callers must invoke explicit `Use*` extensions on the parent builder.
- Does not merge child DI graphs into the parent assembly; each child remains a separate `IModule` type.
- Does not bypass `IRequires` ordering for modules outside the composite tree.

## Observability

No dedicated meters or activities at the composite contract level.

**Alternatives**

- Orphan adapter registration fails at child `Build()` with `LiteBusConfigurationException` when parent context marker is absent.

## Deep docs

- [Architecture](../../Architecture.md) (module composition)
- AGENTS.md (composite module pattern)

## Test coverage

### Covered

#### `CompositeModuleRegistryTests.Register_CompositeModule_ShouldExpandChildrenImmediatelyAfterParent`

- **Use case**: Composite parent expands children during `Register()` before topological sort.
- **Test kind**: Unit
- **Description**: Parent module declaring two children in `DeclareChildren`.
- **Behavior**: `IModuleRegistry.Register(composite)`.
- **Expected outcome**: Children present in flattened registration list.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `CompositeModuleRegistryTests.Register_SameModuleTypeTwice_ShouldThrowConfigurationException`

- **Use case**: Duplicate child module type within composite tree is rejected.
- **Test kind**: Unit
- **Description**: `DeclareChildren` registers same child type twice.
- **Behavior**: `Register`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `CompositeModuleRegistryTests.Register_CompositeChildAlsoRegisteredAtTopLevel_ShouldThrowConfigurationException`

- **Use case**: Child cannot register both under composite and at top level.
- **Test kind**: Unit
- **Description**: Child expanded by composite also registered directly.
- **Behavior**: Second top-level `Register`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Nested composite modules more than two levels deep | Yes | Only single-level composite tested | Unit | Medium |
| `DeclareChildren` throws mid-registration | Yes | Partial child list rollback not tested | Unit | Low |

### Out-of-scope use cases

- Inbox/outbox parent context marker validation (`InboxCompositeModuleTests`, `OutboxCompositeModuleTests`; durable-core axis).
- Feature-specific `Use*` builder extensions (durable-core and storage axes).
