# Inbox command scope re-attach

- **ID**: `saga.inbox-command-scope`
- **Name**: Inbox command scope re-attach
- **Maturity**: Extension
- **Summary**: Restores active saga scope inside nested command mediation scopes during in-process inbox dispatch.

## What it does

In-process inbox dispatch opens a nested dependency injection scope for command mediation. Values set in `SagaProcessorHook.BeforeDispatchAsync` do not always flow to handler continuations on the same async flow. `SagaInboxCommandScopePreHandler` implements `ICommandPreHandler` and runs before command handlers during inbox execution.

The pre-handler reads correlation id, contract name, and tenant id from `AmbientExecutionContext` inbox keys, resolves the saga definition from `ISagaStateTypeRegistry`, and calls `SagaExecutionContext.TryAttach` to re-bind the correlation-keyed scope created by the hook.

`SagaInboxCommandScopeModule` registers the pre-handler on the message registry and requires `MessageModule`.

## Public surface

### `SagaInboxCommandScopePreHandler.PreHandleAsync`

Global command pre-handler (registered on all commands). No-ops when: ambient execution context is missing, execution is not inbox-marked, correlation or contract name is absent, or contract is unmapped. Otherwise calls `TryAttach` with tenant-aware `SagaCorrelation`. Does not load state from store (hook already loaded in `BeforeDispatchAsync`).

### Registration

Registered automatically by `EnableSaga()` through `SagaInboxCommandScopeModule`. Requires `MessageModule` and `SagaExecutionContext` singleton from `SagaModule`.

## Packages

- `LiteBus.Saga.InboxIntegration`
- `LiteBus.Saga`

## Requires

- `saga.inbox-integration`
- `saga.processor-hook` (creates scope in `BeforeDispatchAsync`)
- In-process inbox dispatch (`inbox.dispatch.in-process` or equivalent)

## Invariants

- No-op when not inbox execution, missing correlation, or unmapped contract.
- Does not load state from store (hook already loaded in `BeforeDispatchAsync`).
- Parallel dispatches with distinct correlations use separate scope keys on the singleton execution context.

## Non-goals

- Does not apply to AMQP or other remote dispatch paths where handlers run outside the host process.
- Does not replace `PrepareDispatchScopeAsync` on the processor hook (both exist for different scope boundaries).

## Observability

None on the pre-handler itself.

**What to use instead**

- If handlers see `IsActive == false` during inbox dispatch, verify in-process dispatch and `EnableSaga()` registration before adding custom telemetry.
- Inbox processor success/failure counters for dispatch outcomes.

## Deep docs

- [Saga — Failure semantics and concurrency](../../Saga.md)
- [Architecture — Saga orchestration](../../Architecture.md)

## Test coverage

### Covered use cases

#### `SagaProcessorHookTests.ProcessPendingAsync_PersistsSagaStateAfterSuccessfulDispatch`

- **Use case**: Pre-handler re-attaches scope so handler can mutate saga state during in-process inbox dispatch.
- **Test kind**: Unit
- **Description**: Full processor path with `SagaInboxCommandScopeModule` equivalent wiring via manual hook registration; handler uses `ISagaContext`.
- **Behavior**: In-process dispatch with ambient inbox execution context.
- **Expected outcome**: State persisted after handler mutation.
- **Remarks**: `tests/LiteBus.Saga.UnitTests`; pre-handler registered when using `EnableSaga()` in integration tests.

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: Scope re-attach works in full PostgreSQL integration composition.
- **Test kind**: Integration
- **Description**: `EnableSaga()` registers pre-handler module automatically.
- **Behavior**: Handler receives active context during inbox command mediation.
- **Expected outcome**: PostgreSQL saga row updated.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Sample composition pre-handler enables handler saga mutations.
- **Test kind**: Composition
- **Description**: Sample v6 `EnableSaga()` wiring.
- **Behavior**: Two correlated commands through in-process dispatch.
- **Expected outcome**: Saga step advanced to 2.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Pre-handler no-op outside inbox execution | Yes | No direct test on `PreHandleAsync` guards | Unit | Medium |
| Pre-handler no-op when correlation or contract mapping missing | Yes | Not isolated | Unit | Medium |
| Tenant id forwarded from ambient context to `TryAttach` | Yes | No tenant-scoped saga test | Integration | Medium |

### Out-of-scope use cases

- Remote broker inbox dispatch scope propagation.
- Outbox command mediation scope re-attach.
- Replacing processor hook `PrepareDispatchScopeAsync` behavior.
