# Saga store contract

- **ID**: `saga.store`
- **Name**: Saga store contract
- **Maturity**: Extension
- **Summary**: Persistence abstraction for load, optimistic save, completion, query, and purge of saga instances.

## What it does

`ISagaStore` is the durable boundary for saga. `LoadAsync` returns null when no row exists (new saga starts with default state in the hook). `SaveAsync` persists state JSON with expected version for optimistic locking. `CompleteAsync` marks an instance completed without creating phantom rows when version matches.

Operational APIs `QueryAsync` and `PurgeAsync` accept `SagaQueryFilter` and `SagaPurgeFilter` for retention jobs and support tooling. Value objects `SagaSaveItem<TState>`, `SagaCompleteItem`, `SagaInstance<TState>`, and `SagaInstanceSummary` model store inputs and query results.

Custom stores implement `ISagaStore` and register through module configuration, replacing the default in-memory implementation.

## Public surface

### `ISagaStore.LoadAsync<TState>`

Loads saga instance for correlation. Returns null when no row exists (hook starts new saga at version 0). Returns instance with `IsCompleted == true` when workflow finished.

### `ISagaStore.SaveAsync<TState>`

Persists state JSON with optimistic concurrency on `SagaSaveItem.ExpectedVersion`. Throws `SagaConcurrencyException` on version mismatch. Insert uses expected version 0 from hook on first save.

### `ISagaStore.CompleteAsync`

Marks instance completed at expected version. Throws `SagaConcurrencyException` on mismatch. Does not require prior dirty save when handler called `Complete()` only.

### `ISagaStore.QueryAsync`

Returns up to `SagaQueryFilter.Take` (default 100) matching summaries for operational inspection.

### `ISagaStore.PurgeAsync`

Deletes rows matching `SagaPurgeFilter`; returns removed count for retention jobs.

### Value objects

- **`SagaSaveItem<TState>.From`** — factory for save commands.
- **`SagaCompleteItem.From`** — factory for completion commands.
- **`SagaInstance<TState>`** — load result with state, version, completion flag.
- **`SagaInstanceSummary`** — query result without full state payload.

## Packages

- `LiteBus.Saga.Abstractions`

## Requires

- `LiteBus.Messaging.Abstractions` (`IMessageSerializer` for JSON state in shipped stores)

## Invariants

- Save and complete throw `SagaConcurrencyException` when stored version does not match expected version.
- Load of completed instance returns `IsCompleted` true; hook resets scope without activating handlers for mutation.
- Query default `Take` is 100 rows.

## Non-goals

- EF Core saga storage is not shipped (PostgreSQL or custom store).
- Store does not participate in inbox terminal transactions in v6.
- No built-in encryption of saga state JSON (use application-level sensitive field handling or future platform features).

## Observability

No store-level OpenTelemetry instruments in v6.

**What to use instead**

- Log `PurgeAsync` return value in retention jobs.
- Application metrics around custom store implementations.
- PostgreSQL table row counts and `QueryAsync` for support dashboards.

## Deep docs

- [Saga — Store API](../../Saga.md)
- [Saga — Operations](../../Saga.md)

## Test coverage

### Covered use cases

#### `SagaProcessorHookTests.ProcessPendingAsync_PersistsSagaStateAfterSuccessfulDispatch`

- **Use case**: `LoadAsync` and `SaveAsync` invoked through hook after handler dispatch (in-memory store).
- **Test kind**: Unit
- **Description**: Direct store load after processor pass.
- **Behavior**: First save from hook at version 0.
- **Expected outcome**: Instance with `Step == 1`.
- **Remarks**: `tests/LiteBus.Saga.UnitTests`.

#### `PostgreSqlSagaStoreConnectionTests.SaveAndLoad_under_load_should_not_exhaust_connection_pool`

- **Use case**: Repeated `LoadAsync`/`SaveAsync` cycles do not exhaust connection pool.
- **Test kind**: Integration
- **Description**: Direct `PostgreSqlSagaStore` with `MaxPoolSize = 4`; 40 iterations.
- **Behavior**: Optimistic save with reload each iteration.
- **Expected outcome**: Final counter 40; no pool exhaustion.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: Store versioning advances across two saves for one correlation.
- **Test kind**: Integration
- **Description**: End-to-end via hook; direct `LoadAsync` assertions.
- **Behavior**: Version 0 insert then version 1 update.
- **Expected outcome**: `Version == 2`; single row in table.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment`

- **Use case**: `SaveAsync` optimistic conflicts under concurrent writers.
- **Test kind**: Integration
- **Description**: Parallel processors racing on same correlation.
- **Behavior**: Hook-mediated saves with version checks.
- **Expected outcome**: Final version in `[1, 2]`.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Default in-memory store satisfies contract through composition.
- **Test kind**: Composition
- **Description**: `ISagaStore.LoadAsync` after two correlated dispatches.
- **Behavior**: Two sequential saves via hook.
- **Expected outcome**: `Step == 2`.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `QueryAsync` operational API | Yes | No saga test calls `QueryAsync` | Unit | Medium |
| `PurgeAsync` retention API | Yes | No saga test calls `PurgeAsync` | Unit | Medium |
| `CompleteAsync` without prior dirty save | Yes | No test uses `Complete()` through store | Integration | Medium |
| Direct `SaveAsync` version mismatch throws `SagaConcurrencyException` | Yes | Conflicts tested via hook retry, not direct store API | Unit | Low |

### Out-of-scope use cases

- EF Core saga storage adapter.
- Transactional inbox plus saga commit in one transaction.
- Custom store implementations (Cosmos DB, SQL Server, and similar) beyond contract documentation.
