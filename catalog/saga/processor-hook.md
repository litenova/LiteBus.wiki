# Saga processor hook

- **ID**: `saga.processor-hook`
- **Name**: Saga processor hook
- **Maturity**: Extension
- **Summary**: Loads saga state before inbox dispatch and saves or completes it after successful dispatch.

## What it does

`SagaProcessorHook` implements `IProcessorEnvelopeHook` for saga. On `BeforeDispatchAsync` it resets ambient scope, resolves the saga definition from the message contract, builds a `SagaCorrelation`, loads existing state from `ISagaStore`, and begins an active scope. Completed sagas skip active scope so further correlated messages dispatch without saga mutation.

On `PrepareDispatchScopeAsync` and at the start of `AfterDispatchAsync`, the hook re-attaches scope for the envelope correlation (AsyncLocal and correlation-keyed bag on the singleton execution context).

On `AfterDispatchAsync`, if the handler marked state dirty, the hook saves with the observed version. If the handler called `Complete()`, the hook records completion. It retries up to three times on `SagaConcurrencyException` by reloading and re-applying handler shadow state. Handler-thrown exceptions skip save; saga state for that attempt is not persisted.

## Public surface

### `SagaProcessorHook.BeforeDispatchAsync`

Resets execution context. No-ops when correlation is missing, contract is unmapped, or state type is unknown. Loads existing row from `ISagaStore`; completed instances reset scope without activation. New instances start with default-activated state at version 0.

### `SagaProcessorHook.PrepareDispatchScopeAsync`

Calls `SagaExecutionContext.TryAttach` for the envelope correlation so scope survives between hook phases and dispatcher entry.

### `SagaProcessorHook.AfterDispatchAsync`

Re-attaches scope, then persists dirty state via `SaveAsync` or completion via `CompleteAsync`. Retries up to three times on `SagaConcurrencyException` by reloading and re-applying dispatch shadow. Resets context in `finally`. Throws `InvalidOperationException` when both dirty and complete flags are set.

### Registration

Registered automatically when `InboxModuleBuilder.EnableSaga()` runs. Requires `ISagaStore`, `ISagaStateTypeRegistry`, `IMessageSerializer`, and singleton `SagaExecutionContext`.

## Packages

- `LiteBus.Saga`
- `LiteBus.Orchestration.Abstractions` (implements `IProcessorEnvelopeHook`)
- `LiteBus.Saga.Abstractions` (store and registry dependencies)

## Requires

- `saga.processor-envelope-hooks`
- `saga.store` (or `saga.in-memory-store` / `saga.postgresql-storage`)
- `saga.state-registration`
- `saga.correlation-and-tenancy`
- Inbox processor with dispatch (`inbox.*` axis)

## Invariants

- No correlation id on envelope: hook no-ops; no saga scope.
- Unmapped contract name: hook no-ops; no saga scope.
- Handler throw: `AfterDispatchAsync` save path not reached for that failed dispatch attempt.
- `SetState` and `Complete` in the same dispatch throw `InvalidOperationException` before persist.
- Saga save runs after successful handler dispatch but before inbox terminal persistence.
- Inbox terminal state and saga rows are separate persistence steps in v6.

## Non-goals

- Does not dispatch the next saga step (application enqueues the next correlated inbox command).
- Does not compensate or roll back side effects.
- Does not participate in outbox event dispatch.

## Observability

No dedicated saga hook meters or activity sources in v6.

**What to use instead**

- Inbox processor metrics (`litebus.inbox.processor.succeeded`, `failed`, `dead_lettered`) for dispatch outcomes.
- Application logging on `SagaConcurrencyException` after retry exhaustion (include message id and saga definition id).
- PostgreSQL row growth and `QueryAsync` for operational visibility when using durable storage.

## Deep docs

- [Saga — Failure semantics and concurrency](../../Saga.md)
- [Saga — Durability model](../../Saga.md)

## Test coverage

### Covered use cases

#### `SagaProcessorHookTests.AfterDispatch_WhenDirtyAndComplete_ThrowsInvalidOperationException`

- **Use case**: Hook rejects simultaneous dirty state and completion in one dispatch.
- **Test kind**: Unit
- **Description**: Direct hook invocation after `BeforeDispatchAsync` with both `SetState` and `Complete` on active scope.
- **Behavior**: `AfterDispatchAsync` persist guard.
- **Expected outcome**: `InvalidOperationException`; no store write.
- **Remarks**: `tests/LiteBus.Saga.UnitTests`.

#### `SagaProcessorHookTests.ProcessPendingAsync_PersistsSagaStateAfterSuccessfulDispatch`

- **Use case**: Successful inbox dispatch persists handler mutations through hook after phase.
- **Test kind**: Unit
- **Description**: End-to-end inbox processor pass with `SagaProcessorHook` and in-memory stores.
- **Behavior**: Handler increments saga step via `ISagaContext`.
- **Expected outcome**: Store row with `Step == 1`.
- **Remarks**: `tests/LiteBus.Saga.UnitTests`.

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: Hook persists to PostgreSQL after in-process inbox dispatch.
- **Test kind**: Integration
- **Description**: `EnableSaga` + `UsePostgreSqlSagaStorage` composition.
- **Behavior**: Single correlated command through full hook pipeline.
- **Expected outcome**: PostgreSQL saga row with expected state snapshot.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: Hook load/save advances one saga instance across two correlated inbox messages.
- **Test kind**: Integration
- **Description**: Reserve then capture workflow commands sharing correlation id.
- **Behavior**: Two processor passes; hook reloads version 1 state before second dispatch.
- **Expected outcome**: Version 2 row; both workflow flags true; single physical row.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_when_capture_fails_compensation_should_restore_prior_saga_state`

- **Use case**: Handler failure skips hook save; compensation message restores prior saga snapshot.
- **Test kind**: Integration
- **Description**: Failure gate on capture step; later compensate command.
- **Behavior**: Failed capture leaves saga at version 1; compensation reloads and saves rollback state.
- **Expected outcome**: `Compensated == true`; inventory released; capture inbox row failed.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment`

- **Use case**: Hook concurrency retry preserves at-most-one-lost update under parallel workers.
- **Test kind**: Integration
- **Description**: Four processors, two correlated increment messages, delayed handler.
- **Behavior**: Hook reload/re-apply shadow on `SagaConcurrencyException`.
- **Expected outcome**: Final version in `[1, 2]`; single saga row; consistent inbox terminal mix.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Sample composition hook persists saga state across two correlated commands.
- **Test kind**: Composition
- **Description**: `AddLiteBusV6` smoke with sample saga handlers.
- **Behavior**: Two accepts, two processor passes.
- **Expected outcome**: `Step == 2` on loaded instance.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Completed saga skips active scope on later correlated dispatch | Yes | Behavior documented; no dedicated test | Unit | Medium |
| Unmapped contract or missing correlation no-op paths | Yes | Implicit in passing tests; not asserted in isolation | Unit | Low |
| Handler `Complete()` marks saga row completed in store | Yes | No test calls `Complete()` and asserts `IsCompleted` | Integration | Medium |
| Hook retry exhaustion after third `SagaConcurrencyException` | Yes | Parallel test may hit retries; exhaustion not forced | Unit | Low |

### Out-of-scope use cases

- Outbox saga processor hook.
- Automatic next-step dispatch.
- Transactional inbox terminal + saga save in one database transaction (v6).
