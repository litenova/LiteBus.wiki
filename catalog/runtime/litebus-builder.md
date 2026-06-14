# runtime.litebus-builder

- **ID**: `runtime.litebus-builder`
- **Name**: Composition builder surface
- **Maturity**: GA
- **Summary**: Exposes `Modules` and deferred `Contracts` registration through `ILiteBusBuilder`.

## What it does

`ILiteBusBuilder` is the root compose callback surface. `Modules` registers runtime and feature modules. `Contracts` captures shared contract registrations and replays them when `MessageModule` builds.

## Public surface

| API | Role |
| --- | --- |
| `ILiteBusBuilder.Modules` | `IModuleRegistry` access |
| `ILiteBusBuilder.Contracts` | Shared `IContractWriter` |
| `LiteBusBuilder(IModuleRegistry, MessageContractBuilder)` | Runtime implementation |

## Packages

- `LiteBus.Runtime`

## Requires

- `runtime.module-registry`
- `runtime.contract-registry`

## Invariants

- Builder constructor rejects null dependencies.
- Shared contract registrations are deferred until message module build.

## Non-goals

- Host adapter wiring.

## Observability

No dedicated telemetry.

## Test coverage

### Covered use cases

#### `LiteBusBuilderTests.AddLiteBus_WithSharedContracts_ShouldRegisterContractsInResolvedRegistry`
- **Test kind**: Unit
- **Expected outcome**: shared contracts are replayed into live contract registry

#### `LiteBusBuilderTests.AddLiteBus_WithSharedAndModuleContracts_ShouldApplyBothWithoutConflict`
- **Test kind**: Unit
- **Expected outcome**: both registration paths succeed when compatible

### Untested use cases

| Use case | Priority | Notes |
| --- | --- | --- |
| Very large shared contract lists | Low | Functional replay is covered |

### Out-of-scope use cases

- Builder mutation after container build.
