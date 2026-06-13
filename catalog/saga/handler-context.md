# Handler saga context

- **ID**: `saga.handler-context`
- **Name**: Handler saga context
- **Maturity**: Extension
- **Summary**: Injected ambient API for command handlers to read and mutate correlated saga state during inbox dispatch.

## What it does

`ISagaContext` is the handler-facing surface for saga. When a saga scope is active, handlers call `GetState<TState>()` to read the current snapshot, `SetState(state)` to mark dirty state for post-dispatch save, and `Complete()` to mark the workflow terminal after dispatch succeeds.

`IsActive` is false when the envelope has no correlation, the contract is unmapped, or the saga instance is already completed. Handlers should guard mutations with `IsActive`.

`SagaExecutionContext` implements `ISagaContext` as a singleton with per-dispatch scope keyed by correlation. The same instance serves the processor hook and handlers.

v6 removed `ISagaHandler<TCommand, TState>`. Saga handlers are standard `ICommandHandler<TCommand>` with optional `ISagaContext` injection.

## Public surface

### `ISagaContext.IsActive`

Read-only flag indicating whether a saga scope is active for the current dispatch. False when correlation is absent, contract is unmapped, saga is completed, or execution is outside inbox saga dispatch.

### `ISagaContext.Correlation`

Returns the active `SagaCorrelation` (correlation id, saga definition id, optional tenant id) when scope is active; otherwise null.

### `ISagaContext.GetState<TState>`

Returns the current state snapshot for the active correlation. Throws `InvalidOperationException` when no scope is active. State type must be `class` with parameterless constructor.

### `ISagaContext.SetState<TState>`

Replaces state and marks the scope dirty for post-dispatch save. Throws when inactive. Do not combine with `Complete()` in the same dispatch.

### `ISagaContext.Complete`

Marks the workflow terminal; hook persists completion after successful dispatch. Throws when inactive. Use on a separate correlated message from final state persistence.

### Registration

`SagaModule` registers `SagaExecutionContext` as singleton and exposes it as `ISagaContext` for handler injection.

## Packages

- `LiteBus.Saga.Abstractions`
- `LiteBus.Saga`

## Requires

- `saga.processor-hook` (activates scope)
- `saga.inbox-command-scope` (re-attaches scope in nested mediation scope)
- Command module and inbox dispatch

## Invariants

- `GetState`, `SetState`, and `Complete` throw when no scope is active.
- Do not call `Complete()` and `SetState()` in the same dispatch; persist final state on one message and complete on a later correlated message.
- Handlers must be idempotent under at-least-once inbox redelivery; always read current state before mutating.
- State types must be `class` with parameterless constructor (`new()` constraint).

## Non-goals

- Does not expose saga store directly to handlers (use `ISagaContext` only).
- Does not auto-advance workflow steps or schedule timers.
- Not available on outbox handlers or non-inbox mediator calls.

## Observability

No meters, activities, or structured logging on `ISagaContext` itself.

**What to use instead**

- Application logging inside handlers when `IsActive` is false unexpectedly.
- Inbox processor metrics for redelivery counts when handlers are not idempotent.
- Store `QueryAsync` for inspecting persisted state after dispatch.

## Deep docs

- [Saga — Handler pattern](../../Saga.md)

## Test coverage

### Covered use cases

#### `SagaProcessorHookTests.ProcessPendingAsync_PersistsSagaStateAfterSuccessfulDispatch`

- **Use case**: Handler reads and mutates state through `ISagaContext` during inbox dispatch.
- **Test kind**: Unit
- **Description**: `SagaMutatingDispatcher` handler checks `IsActive`, calls `GetState`/`SetState`.
- **Behavior**: In-process inbox dispatch with active saga scope.
- **Expected outcome**: Persisted state reflects handler increment.
- **Remarks**: `tests/LiteBus.Saga.UnitTests`.

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: Handler context works with PostgreSQL-backed saga store.
- **Test kind**: Integration
- **Description**: `AdvanceOrderSagaCommandHandler` uses `ISagaContext` in full composition.
- **Behavior**: Single correlated command dispatch.
- **Expected outcome**: PostgreSQL row matches handler mutation.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: Handler context accumulates state across two correlated dispatches.
- **Test kind**: Integration
- **Description**: Multi-step workflow handler mutates flags and step counter.
- **Behavior**: Two inbox messages, same correlation.
- **Expected outcome**: Final state has both workflow flags and `Step == 2`.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_when_capture_fails_compensation_should_restore_prior_saga_state`

- **Use case**: Handler failure leaves context mutations unpersisted; compensation handler rolls back via context.
- **Test kind**: Integration
- **Description**: Failure gate on capture; compensate command clears inventory flag.
- **Behavior**: Handler throws before hook save; later handler uses context for rollback.
- **Expected outcome**: Prior saga version restored then compensated flag set.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment`

- **Use case**: Handlers remain idempotent under concurrent dispatch on same correlation.
- **Test kind**: Integration
- **Description**: Increment handler with artificial delay under parallel processors.
- **Behavior**: Each handler reads current step before incrementing.
- **Expected outcome**: Final step count 1 or 2 with matching store version.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Sample handlers use injected `ISagaContext` across correlated commands.
- **Test kind**: Composition
- **Description**: Sample v6 `AdvanceOrderSagaCommandHandler`.
- **Behavior**: Two correlated accepts processed sequentially.
- **Expected outcome**: `Step == 2`.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `GetState` / `SetState` / `Complete` throw when scope inactive | Yes | No direct negative tests on `ISagaContext` | Unit | Medium |
| `IsActive` false for completed saga instances | Yes | Completed-saga skip path not asserted | Unit | Medium |
| Handler calls `Complete()` and hook marks instance completed | Yes | No test uses `Complete()` end-to-end | Integration | Medium |
| `Correlation` property returns expected values when active | Yes | Not asserted directly | Unit | Low |

### Out-of-scope use cases

- `ISagaContext` on outbox handlers or direct mediator calls.
- Automatic workflow advancement or timer scheduling.
- Direct `ISagaStore` access from handlers.
