# Processor envelope hooks

**ID:** `durable-core.processor-hooks`  
**Maturity:** GA / Extension (Saga)

## Summary

Run custom logic before and after durable dispatch for each leased envelope, with configurable failure policy for post-dispatch hook errors.

## What it does

Processors resolve registered `IProcessorEnvelopeHook` implementations and invoke `BeforeDispatchAsync`, optional `PrepareDispatchScopeAsync`, and `AfterDispatchAsync` around each dispatcher invocation. Hook failures before dispatch fail the attempt. Hook failures after dispatch follow `ProcessorHookFailurePolicy`.

## Public surface

### Consumer contracts

- **`IProcessorEnvelopeHook`**: Axis-neutral hook contract.
- **`IProcessorEnvelope`**: Hook view over durable envelope metadata.
- **`ProcessorHookFailurePolicy`**: `DeadLetter` or `CompleteDespiteHookFailure`.
- **`ProcessorOptions.HookFailurePolicy`**: Per-axis hook failure behavior.

### Invocation

- Hooks run in registration order per envelope.
- `BeforeDispatchAsync` executes before dispatch.
- `PrepareDispatchScopeAsync` can re-establish hook-owned state before dispatch.
- `AfterDispatchAsync` executes after successful dispatch and before terminal persist.

### Registration

- Register hooks through DI as `IProcessorEnvelopeHook` implementations.
- Inbox and outbox processors consume hooks automatically from DI.
- Outbox dispatch modules apply default hook-failure policy unless overridden with explicit `UseProcessorOptions(...)`.

### Configuration

- `DeadLetter`: post-dispatch hook failure moves message to dead letter.
- `CompleteDespiteHookFailure`: post-dispatch hook failure is logged and successful dispatch outcome is persisted.
- Inbox defaults to `DeadLetter`.
- Outbox defaults depend on dispatcher module (transport often defaults to `CompleteDespiteHookFailure`, in-process to `DeadLetter`).

### Extension points

- Saga integration registers a hook via `EnableSaga(...)` on inbox module builder.
- Additional cross-cutting hooks can implement audit, state hydration, or policy checks.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Orchestration.Abstractions` | Hook and envelope contracts |
| `LiteBus.Messaging.Abstractions` | Hook failure policy enum |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Hook runners and processor integration |
| `LiteBus.Saga` | Extension-tier saga hook implementation |
| `LiteBus.Saga.InboxIntegration` | Saga registration extensions |

## Requires

- Processor enabled for hook execution.
- Hook implementations registered in DI.
- Envelope metadata contract compatibility with hook logic.

## Invariants

- Hooks run per envelope, not per processor pass.
- Post-dispatch hooks run before terminal persist while lease is still active.
- Hook behavior does not bypass lease ownership checks during terminal persist.

## Non-goals

- Arbitrary mutation of persisted payload bytes after dispatch.
- Global transactional guarantee between hook side effects and external broker acknowledgments.
- Reordering of dispatcher and hook execution phases.

## Observability

No hook-specific meter exists.

### Hook failure signals

- **Kind**: Logs + processor counters
- **When emitted**: Hook throws before or after dispatch
- **Operational note**: Correlate hook errors with `failed` and `dead_lettered` counter spikes

## Deep docs

- [Inbox](../../Inbox.md)
- [Outbox](../../Outbox.md)
- [Architecture](../../Architecture.md)

## Test coverage

### Consolidated test projects

- `LiteBus.Inbox.UnitTests`
- `LiteBus.Outbox.UnitTests`
- `LiteBus.Saga.UnitTests`
- `LiteBus.Durable.IntegrationTests`

### Covered use cases

- Before and after hook invocation order around dispatch.
- Dead-letter behavior when post-dispatch hook fails under `DeadLetter` policy.
- Complete-despite behavior under `CompleteDespiteHookFailure` policy.
- Saga hook registration through `EnableSaga(...)` and inbox integration.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Multiple independent hook implementations with complex state handoff | Yes | Baseline ordering and failure cases covered; composite scenario matrix is limited | Unit | Low |

### Out-of-scope use cases

- Hook orchestration as a general workflow engine.
# Processor envelope hooks

**ID:** `durable-core.processor-hooks`  
**Maturity:** GA (hooks); Extension (Saga integration)

## Summary

Run application and framework code around each leased envelope before and after dispatch through `IProcessorEnvelopeHook`, including saga state load/persist without inbox referencing saga types directly.

## What it does

Inbox and outbox processors adapt envelopes to orchestration hooks from `LiteBus.Orchestration.Abstractions`. Hooks run in the processor pipeline around `DispatchAsync`. Hook failures interact with `HookFailurePolicy` on processor options: inbox defaults to dead letter; transport outbox defaults to complete despite hook failure. `EnableSaga()` on inbox module builder registers saga hook via `LiteBus.Saga.InboxIntegration`.

## Public surface

### Consumer contracts

- **`IProcessorEnvelopeHook`**: Before/after dispatch hook contract. Implement for custom orchestration around leased envelopes.
- **`IProcessorEnvelope`**: Axis-neutral leased envelope view passed to hooks (not raw store entities).
- **`ProcessorHookFailurePolicy`**: `DeadLetter` (terminal DLQ on after-dispatch hook failure) or `CompleteDespiteHookFailure` (log and persist successful dispatch outcome).

### Hook lifecycle

| Method | When invoked |
| --- | --- |
| `BeforeDispatchAsync` | Before axis dispatcher runs; load external state (for example saga) |
| `PrepareDispatchScopeAsync` | After before-hook, before dispatch; re-establish DI scope (default no-op) |
| `AfterDispatchAsync` | After dispatch succeeds, before terminal persist while lease is active |

Hook failures after successful dispatch do not re-run the handler or re-publish to the broker.

### Configuration

- **`InboxProcessorOptions.HookFailurePolicy` / `OutboxProcessorOptions.HookFailurePolicy`**: Override per axis via **`UseProcessorOptions`**.
- **Default inbox**: `DeadLetter`.
- **Default in-process outbox**: `DeadLetter`.
- **Transport outbox dispatch module**: Defaults to **`CompleteDespiteHookFailure`** to avoid duplicate broker send when publish already succeeded.

### Registration

- Register one or more **`IProcessorEnvelopeHook`** implementations through module **`DependencyRegistry`** (DI). Processors resolve **`IEnumerable<IProcessorEnvelopeHook>`** and invoke in registration order.
- **`InboxModuleBuilder.EnableSaga(configure?)`** (`LiteBus.Saga.InboxIntegration`): Registers saga modules and **`SagaProcessorHook`** on the inbox axis. Requires saga storage when persisting state.

### Extension (Saga)

- **`SagaProcessorHook`**: Framework hook loading and persisting saga state around inbox command dispatch.
- **`SagaInboxCommandScopeModule`**: Scopes saga correlation on inbox command mediation.

Saga integration does not expose inbox types on saga public surfaces.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Orchestration.Abstractions` | Hook interfaces |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Hook runners and envelope adapters |
| `LiteBus.Saga.InboxIntegration` | Saga processor hook (extension) |
| `LiteBus.Saga`, `LiteBus.Saga.Storage.PostgreSql` | Saga state persistence |

## Requires

- Enabled processor with dispatch registered
- Saga storage configured when using `EnableSaga`
- Conscious hook policy choice on transport outbox vs in-process paths

## Invariants

- Hooks receive adapted envelope context, not raw store entities
- Saga integration does not expose inbox types on saga public surface
- Hook failure after successful dispatch may dead-letter inbox rows by default
- Transport outbox may mark published despite hook failure to avoid duplicate broker send

## Non-goals

- Mediator pipeline behaviors as processor hooks (separate concern)
- Automatic hook ordering documentation beyond registration order
- Cross-axis hooks (one hook for both inbox and outbox)

## Observability

Hook instrumentation reuses processor meters and logging; there is no separate hook meter.

### Logging

- Hook exceptions log with envelope id, contract name, and lease context at Error before terminal persist decision.
- **`CompleteDespiteHookFailure`**: Error logged; row still moves to completed/published terminal state.

### Processor counters (inbox)

| Instrument | When incremented |
| --- | --- |
| `litebus.inbox.processor.dead_lettered` | After-dispatch hook throws with `DeadLetter` policy |
| `litebus.inbox.processor.succeeded` | Hook completes or policy is `CompleteDespiteHookFailure` |
| `litebus.inbox.processor.failed` | Before-dispatch hook or dispatch failure (retry path) |

Register via **`AddLiteBusInboxMetrics()`**. Counter names are stable in processor telemetry code.

### Processor counters (outbox)

| Instrument | When incremented |
| --- | --- |
| `litebus.outbox.processor.dead_lettered` | Hook failure with `DeadLetter` policy (in-process default) |
| Published terminal state | Hook failure with transport default `CompleteDespiteHookFailure` |
| `litebus.outbox.processor.failed` | Dispatch failure before terminal publish |

### Activity tags

Processor pass activities may include succeeded, failed, and dead-lettered counts on the pass span when hooks influence terminal outcomes. Saga persistence failures surface through hook error paths and the same counters.

### Operational signals

- Inbox dead-letter spike after deploy: check after-dispatch hooks (saga persist, outbox fan-out) before blaming handlers.
- Transport outbox completed despite hook error: expected when publish succeeded; monitor hook logs for data loss in side effects.
- Compare **`HookFailurePolicy`** on in-process vs transport outbox dispatch modules before changing defaults.

## Deep docs

- [Saga](../../Saga.md)
- [Inbox](../../Inbox.md) (saga orchestration, hook policy)
- [Outbox](../../Outbox.md) (hook policy)
- [Extensibility](../../Extensibility.md)

## Test coverage

### Covered use cases

#### `InboxProcessorCorrectnessTests.PipelinedProcessor_when_after_dispatch_hook_fails_should_persist_dead_letter_without_completed`

- **Use case**: When an after-dispatch inbox hook fails under default policy, the row dead-letters even though dispatch succeeded.
- **Test kind**: Unit
- **Description**: Pipelined processor with failing after-dispatch hook and default `DeadLetter` policy.
- **Behavior**: Successful dispatch then hook throws.
- **Expected outcome**: DeadLettered status; not completed.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `InboxProcessorCorrectnessTests.PipelinedProcessor_when_after_dispatch_hook_fails_should_not_redispatch_handler`

- **Use case**: When an after-dispatch hook fails, the handler is not invoked a second time.
- **Test kind**: Unit
- **Description**: Handler invocation counter with failing after-dispatch hook.
- **Behavior**: Hook failure after successful dispatch.
- **Expected outcome**: Handler called exactly once.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `InboxProcessorCorrectnessTests.PipelinedProcessor_when_hook_failure_policy_is_complete_despite_hook_failure_should_mark_completed`

- **Use case**: When inbox hook failure policy is `CompleteDespiteHookFailure`, the row completes despite hook error.
- **Test kind**: Unit
- **Description**: Processor options override to complete-despite-failure.
- **Behavior**: After-dispatch hook throws with overridden policy.
- **Expected outcome**: Completed terminal state persisted.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `OutboxProcessorCorrectnessTests.PipelinedProcessor_when_after_dispatch_hook_fails_should_not_redispatch`

- **Use case**: When an outbox after-dispatch hook fails, publication is not attempted again in the same pass.
- **Test kind**: Unit
- **Description**: Transport-style outbox processor with failing hook.
- **Behavior**: Hook failure after successful publish dispatch.
- **Expected outcome**: No second publish attempt.
- **Remarks**: `tests/LiteBus.Outbox.UnitTests`

#### `OutboxProcessorCorrectnessTests.PipelinedProcessor_when_hook_failure_policy_is_complete_despite_hook_failure_should_mark_published`

- **Use case**: When transport outbox uses complete-despite-failure policy, published state persists despite hook error.
- **Test kind**: Unit
- **Description**: Default transport hook policy on outbox processor test host.
- **Behavior**: After-dispatch hook throws after publish succeeds.
- **Expected outcome**: Published terminal state.
- **Remarks**: `tests/LiteBus.Outbox.UnitTests`

#### `OutboxProcessorCorrectnessTests.PipelinedProcessor_when_after_dispatch_hook_fails_should_persist_dead_letter_without_published`

- **Use case**: When in-process outbox hook fails under dead-letter policy, row dead-letters without published state.
- **Test kind**: Unit
- **Description**: In-process outbox default `DeadLetter` policy.
- **Behavior**: After-dispatch hook throws.
- **Expected outcome**: DeadLettered; not published.
- **Remarks**: `tests/LiteBus.Outbox.UnitTests`

#### `EfCoreInboxProcessorAfterDispatchIntegrationTests.ProcessPendingAsync_when_after_dispatch_hook_fails_should_dead_letter_from_processing`

- **Use case**: When after-dispatch hook fails against a real EF store, processing rows transition to dead-letter in the database.
- **Test kind**: Integration
- **Description**: EF Core inbox processor with failing hook.
- **Behavior**: Full process pass with hook failure after dispatch.
- **Expected outcome**: DeadLettered row persisted from processing state.
- **Remarks**: EF Core inbox integration tests

#### `EfCoreInboxProcessorAfterDispatchIntegrationTests.PersistAsync_when_completed_already_persisted_should_skip_dead_letter_transition`

- **Use case**: When completed state was already persisted, a subsequent dead-letter transition is skipped idempotently.
- **Test kind**: Integration
- **Description**: EF store with race/idempotent persist scenario.
- **Behavior**: Persist after completed already written.
- **Expected outcome**: No erroneous dead-letter transition.
- **Remarks**: EF Core inbox integration tests

#### `PostgreSqlInboxProcessorAfterDispatchIntegrationTests.ProcessPendingAsync_when_after_dispatch_hook_fails_should_dead_letter_from_processing`

- **Use case**: When after-dispatch hook fails on PostgreSQL, processing rows dead-letter in the live schema.
- **Test kind**: Integration
- **Description**: PostgreSQL inbox processor with failing hook.
- **Behavior**: Process pass against PostgreSQL store.
- **Expected outcome**: DeadLettered status in database.
- **Remarks**: PostgreSQL inbox integration tests

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: When inbox saga is enabled, saga state persists in PostgreSQL during command processing.
- **Test kind**: Integration
- **Description**: Inbox module with `EnableSaga()` and PostgreSQL saga storage.
- **Behavior**: Process inbox command participating in saga.
- **Expected outcome**: Saga state row present in PostgreSQL.
- **Remarks**: Extension; PostgreSQL saga E2E tests

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: When a two-step saga workflow runs through inbox, a single saga instance advances across messages.
- **Test kind**: Integration
- **Description**: Multi-message saga workflow on PostgreSQL.
- **Behavior**: Two sequential inbox commands for one saga.
- **Expected outcome**: Single saga instance state advanced through both steps.
- **Remarks**: PostgreSQL saga orchestration depth tests

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_when_capture_fails_compensation_should_restore_prior_saga_state`

- **Use case**: When saga state capture fails, compensation restores the prior saga version.
- **Test kind**: Integration
- **Description**: Simulated capture failure with compensation path.
- **Behavior**: Hook/persist failure during saga update.
- **Expected outcome**: Prior saga state restored.
- **Remarks**: PostgreSQL saga orchestration depth tests

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment`

- **Use case**: When parallel inbox workers process saga messages, optimistic concurrency preserves a single version increment.
- **Test kind**: Integration
- **Description**: Parallel processor workers against one saga instance.
- **Behavior**: Concurrent process passes with version checks.
- **Expected outcome**: Single saga version increment; no lost updates.
- **Remarks**: PostgreSQL saga orchestration depth tests

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Custom `IProcessorEnvelopeHook` registration order | Yes | Saga and failure paths tested; generic custom hook not isolated | Unit | Low |
| Cross-axis hook (inbox + outbox) | No (by design) | N/A | — | — |
| Mediator pipeline as processor hook | No | Separate concern | — | — |

### Out-of-scope use cases

- Mediator pre/post-handlers as processor hooks
- Single hook spanning inbox and outbox axes
- Automatic hook ordering beyond registration order
