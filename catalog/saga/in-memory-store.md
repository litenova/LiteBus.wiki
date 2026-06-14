# In-memory saga store

- **ID**: `saga.in-memory-store`
- **Name**: In-memory saga store
- **Maturity**: Extension
- **Summary**: Thread-safe default saga store for unit tests and local development.

## What it does

`InMemorySagaStore` implements `ISagaStore` using a concurrent dictionary keyed by tenant, saga definition, and correlation. State serializes through `IMessageSerializer` to JSON in memory. It registers automatically when `EnableSaga()` runs unless another module sets `SagaStoreRegisteredMarker` (for example PostgreSQL registration).

The store enforces the same optimistic concurrency rules as durable implementations: version mismatch throws `SagaConcurrencyException`.

## Public surface

| Surface | Package | Role |
| --- | --- | --- |
| `InMemorySagaStore` | `LiteBus.Saga` | Default in-process `ISagaStore` implementation |
| `LoadAsync`, `SaveAsync`, `CompleteAsync` | `LiteBus.Saga` | Correlation-keyed load/save/complete with optimistic version checks |
| `QueryAsync`, `PurgeAsync` | `LiteBus.Saga` | Operational inspection and retention operations |
| `SagaModule` default registration | `LiteBus.Saga` | Registers `InMemorySagaStore` when no custom store marker exists |

## Packages

- `LiteBus.Saga`

## Requires

- `saga.store` (implements contract)
- `saga.inbox-integration` (default registration path)

## Invariants

- Process-local only; data is lost on restart.
- Same storage key algorithm as PostgreSQL store via `SagaCorrelationKey`.
- Replaced when `UsePostgreSqlSagaStorage` registers a custom store marker.

## Non-goals

- Not for production multi-instance deployments.
- No schema migration or backup story.

## Observability

None.

**What to use instead**

- Use PostgreSQL store for production multi-instance hosts (`saga.postgresql-storage`).
- Unit and composition tests assert store outcomes via `LoadAsync` rather than internal dictionary metrics.

## Deep docs

- [README](README.md)
- [store](store.md)
- [postgresql-storage](postgresql-storage.md)

## Test coverage

### Covered use cases

#### `SagaProcessorHookTests.ProcessPendingAsync_PersistsSagaStateAfterSuccessfulDispatch`

- **Use case**: Default in-memory store persists state through hook-mediated save.
- **Test kind**: Unit
- **Description**: Explicit `InMemorySagaStore` registered in test service collection.
- **Behavior**: Hook `SaveAsync` after handler mutation.
- **Expected outcome**: Load returns `Step == 1`.
- **Remarks**: `tests/LiteBus.Storage.UnitTests/Saga/`.

#### `SagaProcessorHookTests.AfterDispatch_WhenDirtyAndComplete_ThrowsInvalidOperationException`

- **Use case**: In-memory store not written when hook rejects invalid scope flags.
- **Test kind**: Unit
- **Description**: `InMemorySagaStore` behind hook; exception before save.
- **Behavior**: Invalid dirty+complete combination.
- **Expected outcome**: Exception; no row created.
- **Remarks**: `tests/LiteBus.Storage.UnitTests/Saga/`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Sample composition uses default in-memory store for correlated workflow.
- **Test kind**: Composition
- **Description**: `AddLiteBusV6` without PostgreSQL saga storage.
- **Behavior**: Two saves through hook.
- **Expected outcome**: `Step == 2` on load.
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/Runtime/Composition/`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `InMemorySagaStore` optimistic concurrency in isolation | Yes | Conflicts tested via PostgreSQL parallel test only | Unit | Medium |
| `QueryAsync` and `PurgeAsync` on in-memory store | Yes | No direct tests | Unit | Low |
| Store replaced after `UsePostgreSqlSagaStorage` marker | Yes | Integration tests use PostgreSQL directly | Unit | Low |

### Out-of-scope use cases

- Production multi-instance durability.
- Cross-process or cross-host state sharing.
- Backup and restore semantics.
