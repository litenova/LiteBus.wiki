# Optimistic concurrency

- **ID**: `saga.optimistic-concurrency`
- **Name**: Optimistic concurrency
- **Maturity**: Extension
- **Summary**: Versioned saga saves with conflict detection, hook-level retry, and explicit concurrency exceptions.

## What it does

Every saga instance carries an optimistic lock version observed on load. `ISagaStore.SaveAsync` and `CompleteAsync` require `ExpectedVersion` on `SagaSaveItem` and `SagaCompleteItem`. Mismatch throws `SagaConcurrencyException` with the failing `SagaCorrelation`.

After successful handler dispatch, `SagaProcessorHook` retries persistence up to three times on concurrency conflict. On retry it captures handler shadow state (`CaptureDispatchShadow`), reloads the latest row, re-applies dirty state or completion intent, and attempts save again. If a concurrent worker completed the saga while this handler had dirty state, reload throws `SagaConcurrencyException`. Completion-only shadow against an already completed saga is a no-op reset.

Raising inbox `DispatcherConcurrency` above one increases concurrent updates to the same correlation; handlers must stay idempotent and expect hook retries or inbox redelivery.

## Public surface

### `SagaConcurrencyException`

Thrown when stored version does not match `ExpectedVersion` on save or complete. Carries failing `SagaCorrelation` for logging.

### `SagaSaveItem<TState>.ExpectedVersion`

Version observed on load; hook supplies current scope version on save.

### `SagaCompleteItem.ExpectedVersion`

Version observed on load; hook supplies current scope version on complete.

### Hook retry loop (`SagaProcessorHook.AfterDispatchAsync`)

Up to three attempts (`MaxConcurrencyRetries = 3`). On `SagaConcurrencyException`, reloads row, re-applies dispatch shadow, retries save or complete. Propagates exception after exhaustion (inbox may retry message per inbox rules).

### Store implementations

`InMemorySagaStore` and `PostgreSqlSagaStore` both compare version on update. PostgreSQL uses `optimistic_lock_version` column.

## Packages

- `LiteBus.Saga.Abstractions`
- `LiteBus.Saga`
- `LiteBus.Saga.Storage.PostgreSql` (durable version column)

## Requires

- `saga.processor-hook`
- `saga.store` (version-aware implementation)

## Invariants

- Handler failure before `AfterDispatchAsync` does not increment stored version for that attempt.
- Insert uses expected version 0 on first save from hook after new saga scope.
- Hook exhausts three attempts then propagates `SagaConcurrencyException` (inbox message may retry per inbox rules).

## Non-goals

- No distributed lock or lease on saga rows.
- No automatic merge of conflicting handler mutations beyond re-applying the current dispatch shadow.
- No saga-specific dead-letter reason separate from inbox hook failure semantics.

## Observability

No concurrency-specific meters in v6.

**What to use instead**

- Log `SagaConcurrencyException` at hook retry exhaustion with message id and saga definition id.
- Monitor inbox failed/dead-letter counts when concurrency conflicts exhaust hook retries.
- Compare `optimistic_lock_version` in PostgreSQL support queries after parallel worker incidents.

## Deep docs

- [Saga — Failure semantics and concurrency](../../Saga.md)

## Test coverage

### Covered use cases

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment`

- **Use case**: Concurrent workers racing on same correlation produce bounded version increment under optimistic locking.
- **Test kind**: Integration
- **Description**: Four parallel processors, two increment messages, handler delay gate.
- **Behavior**: Hook retry reload/re-apply on `SagaConcurrencyException`.
- **Expected outcome**: Final version in `[1, 2]`; single saga row; inbox statuses consistent with lost update semantics.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: Sequential saves advance version monotonically without conflict.
- **Test kind**: Integration
- **Description**: Two-step workflow on one correlation.
- **Behavior**: Save at version 0 then version 1.
- **Expected outcome**: Final version 2; table column matches loaded instance.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaStoreConnectionTests.SaveAndLoad_under_load_should_not_exhaust_connection_pool`

- **Use case**: Repeated optimistic saves succeed under sequential load without version conflicts.
- **Test kind**: Integration
- **Description**: 40 sequential load/save cycles with incrementing expected version.
- **Behavior**: Direct store API optimistic updates.
- **Expected outcome**: Counter 40; no `SagaConcurrencyException`.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Hook retry exhaustion after third `SagaConcurrencyException` | Yes | Parallel test may retry; exhaustion not forced | Unit | Medium |
| `CompleteAsync` concurrency conflict | Yes | No test calls `Complete()` under contention | Integration | Medium |
| Stale dirty state when concurrent worker completed saga | Yes | Documented throw path; not tested | Unit | Medium |
| `SagaConcurrencyException` from in-memory store in isolation | Yes | Only PostgreSQL contention tested | Unit | Low |

### Out-of-scope use cases

- Distributed lock or lease on saga rows.
- Automatic three-way merge beyond dispatch shadow re-apply.
- Saga-specific dead-letter reason codes separate from inbox hook failure policy.
