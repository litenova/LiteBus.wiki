# runtime.module-dependencies

- **ID**: `runtime.module-dependencies`
- **Name**: Module dependency ordering
- **Maturity**: GA
- **Summary**: Uses `IRequires<TModule>` and `ModuleDescriptor.Create` to build dependency edges.

## What it does

Modules declare dependencies by implementing `IRequires<TModule>`. Descriptor creation reflects these markers and provides dependency sets for topological sort.

## Public surface

| API | Role |
| --- | --- |
| `IRequires<TModule>` | Dependency marker |
| `ModuleDescriptor.Create(IModule)` | Extracts dependencies |
| `ModuleDescriptor.Dependencies` | Required module types |

## Packages

- `LiteBus.Runtime.Abstractions`
- `LiteBus.Runtime`

## Requires

- `runtime.modules`
- `runtime.module-registry`

## Invariants

- Dependencies are exact module types.
- Multiple `IRequires<>` markers are supported.

## Non-goals

- Optional dependency negotiation.

## Observability

No direct telemetry; errors surface during registry ordering.

## Test coverage

### Covered use cases

#### `ModuleRegistryTests.ModuleDescriptor_Create_ShouldCollectIRequiresDependencies`
- **Test kind**: Unit
- **Expected outcome**: dependency set matches markers

#### `ModuleRegistryTests.Enumerate_WithMissingRequiredModule_ShouldThrowLiteBusConfigurationException`
- **Test kind**: Unit
- **Expected outcome**: missing dependency is rejected

### Untested use cases

| Use case | Priority | Notes |
| --- | --- | --- |
| Large fan-out dependency graphs | Low | Not benchmarked |

### Out-of-scope use cases

- Versioned dependency constraints.
