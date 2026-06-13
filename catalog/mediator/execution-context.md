# Execution context

**ID**: `mediator.execution-context`  
**Name**: Execution context  
**Maturity**: GA  
**Summary**: Provides ambient per-call state for sharing data, aborting the pipeline, and overriding results.

## What it does

Each `SendAsync`, `QueryAsync`, or `PublishAsync` call creates an `IExecutionContext` stored in `AsyncLocal<IExecutionContext>`. Handlers access it through `AmbientExecutionContext.Current` without threading parameters through every method. The context exposes `Items` (string-keyed bag), `Tags` (active mediation tags), `CancellationToken`, and `MessageResult` (result slot).

`Abort()` or `Abort(result)` terminates single-handler pipelines cleanly. `MessageResult` carries abort results out of pre-handlers and allows post-handlers to replace the value returned to the caller on the normal success path. Writing `MessageResult` from pre-handlers or the main handler on the normal path has no effect; only post-handlers and abort paths consume it for return value substitution.

## Public surface

### Consumer contracts

- **`IExecutionContext`** — per-call ambient state contract. Handlers read and write through `AmbientExecutionContext.Current`; applications rarely implement this type directly.

### Invocation

- **`AmbientExecutionContext.Current`** — static accessor during any handler or pipeline stage in an active mediation call.
- **`IExecutionContext.Abort()`**, **`Abort(object? result)`** — called from pre-handlers (or handlers) to short-circuit single-handler pipelines.
- **`IExecutionContext.MessageResult`** — set from post-handlers to override caller-visible results on commands and queries.

### Registration

No registration step. Mediators create and scope context per call inside `CommandMediator`, `QueryMediator`, and `EventMediator`.

### Configuration

- **`CommandMediationSettings.Items`**, **`QueryMediationSettings.Items`**, **`EventMediationSettings.Items`** — seed `IExecutionContext.Items` at the call site before handlers run.
- Active routing tags from mediation settings appear on **`IExecutionContext.Tags`** during the call.

### Extension points

- Cross-handler state via `Items` (authorization decisions, correlation helpers, feature flags).
- `Abort(result)` for cache-aside and authorization short-circuit in pre-handlers.
- `MessageResult` for post-handler enrichment without changing main handler return types.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | `IExecutionContext`, `AmbientExecutionContext` |
| `LiteBus.Messaging` | Context creation and scoping in mediators |

## Requires

- `mediator.handler-pipeline`

## Invariants

- Context is scoped to one mediation call; not shared across separate mediator invocations.
- Abort without a result is valid for void commands only; result commands and queries require `Abort(result)`.
- Last post-handler write to `MessageResult` wins when multiple post-handlers set it.
- `MessageResult` replacement applies to `ICommand<TResult>` and `IQuery<TResult>` only, not void commands or events.
- Tags on the context reflect routing tags from mediation settings for that call.

## Non-goals

- Does not replace message contracts for core business data.
- Does not propagate context across async calls that leave the mediation scope unless `AsyncLocal` flow continues on the same logical call.
- Does not provide typed slots or strongly typed item keys (string dictionary only).
- Does not support abort-as-skip for event broadcasts.

## Observability

No built-in telemetry exports execution context contents, `Items` keys, or `MessageResult` mutations.

**What to use instead**

- Explicit logging in handlers when reading or writing `Items`.
- OpenTelemetry baggage or activity tags set at the API boundary before calling the mediator.
- Application-owned correlation ids on message contracts rather than relying on ambient context for cross-service tracing.

## Deep docs

- [Execution Context](../../Execution-Context.md)
- [The Handler Pipeline](../../The-Handler-Pipeline.md) (abort and error propagation)

## Test coverage

### Covered use cases

#### `ContextPropagationTests.Send_Command_ShouldPropagateContextItemsToAllHandlers`

- **Use case**: When a pre-handler stores data in `Items`, later handlers in the same call can read it.
- **Test kind**: Unit
- **Description**: Command with pre-handler writing to `AmbientExecutionContext.Current.Items`.
- **Behavior**: `Items` propagation through command pipeline.
- **Expected outcome**: Main and post-handlers both read the pre-handler value.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_items_in_settings_propagates_context_correctly`

- **Use case**: When mediation settings seed `Items`, event handlers receive the values on the context.
- **Test kind**: Unit
- **Description**: `EventMediationSettings.Items` populated at publish call site.
- **Behavior**: Settings `Items` copied into execution context.
- **Expected outcome**: Handlers observe seeded entries.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `CommandModuleTests.mediating_a_command_that_is_aborted_in_pre_handler_goes_through_correct_handlers`

- **Use case**: When a command pre-handler aborts with a result, the mediator returns the abort payload.
- **Test kind**: Unit
- **Description**: Result command with `Abort(result)` in pre-handler.
- **Behavior**: Abort short-circuit on result command.
- **Expected outcome**: Main handler skipped; abort result returned.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `PostHandlerResultOverrideTests.Send_CommandWithResult_PostHandlerOverridesResult`

- **Use case**: When a post-handler sets `MessageResult`, the caller receives the overridden value.
- **Test kind**: Unit
- **Description**: Command with post-handler writing `MessageResult`.
- **Behavior**: Post-handler result substitution.
- **Expected outcome**: Overridden string returned.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `PostHandlerResultOverrideTests.Send_CommandWithResult_WhenPostHandlerDoesNotOverride_ReturnsOriginalResult`

- **Use case**: When a post-handler does not set `MessageResult`, the main handler result is returned.
- **Test kind**: Unit
- **Description**: Command with post-handler that leaves `MessageResult` unset.
- **Behavior**: Default result pass-through.
- **Expected outcome**: Original handler string returned.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `PostHandlerResultOverrideTests.Send_CommandWithMultiplePostHandlers_LastWriteWins`

- **Use case**: When multiple post-handlers set `MessageResult`, the last write wins.
- **Test kind**: Unit
- **Description**: Two post-handlers sequentially setting `MessageResult`.
- **Behavior**: Last-writer semantics on result slot.
- **Expected outcome**: Final post-handler value returned.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `PostHandlerResultOverrideTests.Send_TwoCommandsSequentially_OverrideDoesNotLeakBetweenCalls`

- **Use case**: When sequential commands run, `MessageResult` override does not leak between calls.
- **Test kind**: Unit
- **Description**: Two consecutive `SendAsync` calls with override on first only.
- **Behavior**: Per-call context isolation.
- **Expected outcome**: Second command unaffected by first.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `AmbientExecutionContextTests.CreateScope_dispose_and_ResetForTesting_should_restore_and_clear_context`

- **Use case**: When `CreateScope` is disposed, ambient context is cleared for testing.
- **Test kind**: Unit
- **Description**: `AmbientExecutionContext.CreateScope` lifecycle.
- **Behavior**: Scope dispose and `ResetForTesting`.
- **Expected outcome**: Context restored after dispose.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `ParallelExecutionContextTests.PublishAsync_WithParallelHandlers_PropagatesExecutionContextToEachHandler`

- **Use case**: When parallel event handlers run, each handler receives the shared execution context.
- **Test kind**: Unit
- **Description**: Parallel event execution with seeded `Items`.
- **Behavior**: Context visibility under parallel event execution.
- **Expected outcome**: All parallel handlers see context items.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When a query cache pre-handler aborts with a cached DTO, `QueryAsync` returns it without running the main handler | Yes | Command abort tested; single-result query abort not in query module tests | Unit | Medium |
| When a void command post-handler writes `MessageResult`, mediation still succeeds | Yes | `PostHandlerResultOverrideTests.Send_VoidCommand_PostHandlerWritingToMessageResult_DoesNotThrow` exists in MessageModule; not duplicated in semantic module tests | Unit | Low |
| When active routing tags are set, `IExecutionContext.Tags` reflects them during the call | Yes | Tag filtering tests assert handler selection; explicit `Tags` on context not asserted | Unit | Low |

### Out-of-scope use cases

- Context does not replace message contracts for core business data.
- No strongly typed item slots: only string-keyed `Items`.
- `Abort()` does not skip sibling event handlers; use filtering instead.
- Context is not exported to OpenTelemetry automatically.
