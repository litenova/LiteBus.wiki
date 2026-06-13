# Handler pipeline

**ID**: `mediator.handler-pipeline`  
**Name**: Handler pipeline  
**Maturity**: GA  
**Summary**: Runs every mediated message through pre-handlers, main handler(s), post-handlers, and error-handlers in a fixed order.

## What it does

All three semantic modules share one pipeline shape. Pre-handlers validate, authorize, or prepare. Main handlers perform the core work (one for commands and queries, many for events). Post-handlers react to success with access to the message and result. Error-handlers run when any earlier stage throws (except abort), receiving the message, partial result, and exception.

Handlers registered against a base type or interface run as indirect (global) handlers; handlers registered against the concrete message type run as direct (specific) handlers. Pre-handlers run indirect then direct. Post-handlers run direct then indirect. Error-handlers run indirect then direct. Within each bucket, `[HandlerPriority]` orders handlers ascending (lower number first).

Post-handlers can replace the caller-visible result by setting `MessageResult` on the execution context. Error-handlers that omit rethrow swallow failures.

## Public surface

### Consumer contracts

- **`IAsyncMessagePreHandler<TMessage>`**, **`IAsyncMessagePostHandler<...>`**, **`IAsyncMessageErrorHandler<...>`** — cross-module pipeline contracts in `LiteBus.Messaging.Abstractions`. Implement for behavior shared across message kinds.
- **`ICommandPreHandler`**, **`IQueryPreHandler`**, **`IEventPreHandler`** (and Post, Error variants) — semantic aliases scoped to one module. Prefer these in application code for clarity.

### Invocation

Pipeline stages run automatically inside **`ICommandMediator.SendAsync`**, **`IQueryMediator.QueryAsync`** / **`StreamAsync`**, and **`IEventMediator.PublishAsync`**. Callers do not invoke stages directly.

### Registration

Handlers register through **`MessageModuleBuilder`** or semantic module builders (`Register`, `RegisterFromAssembly`). Indirect handlers link when registered against a base type or interface assignable from concrete messages.

### Configuration

- **`CommandMediationSettings`**, **`QueryMediationSettings`**, **`EventMediationSettings`** — per-call routing filters which pipeline handlers participate.
- **`EventExecutionSettings`** — per-call event concurrency only; does not change stage order.

### Extension points

- Pre/post/error handlers on concrete or base message types.
- Open generic pipeline handlers closed at registration.
- **`MessageContextExtensions`** — stage iteration helpers (indirect/direct ordering).
- **`MediationExceptionFilters`** — abort versus error classification inside mediators.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | Pipeline interfaces, error context types |
| `LiteBus.Messaging` | Registry linking, mediation strategies |
| `LiteBus.Commands.Abstractions`, `LiteBus.Queries.Abstractions`, `LiteBus.Events.Abstractions` | Semantic handler interfaces |

## Requires

- `mediator.module-registration`

## Invariants

- Commands and queries: exactly one main handler or mediation fails before pipeline execution.
- Events: post-handlers run only when at least one main handler ran (or pipeline completed main stage); no handlers still runs pre-handlers then returns unless configured to throw.
- `LiteBusExecutionAbortedException` from `Abort()` is not routed to error-handlers for single-handler messages.
- Cancellation token passed to `SendAsync` / `QueryAsync` / `PublishAsync` is the same instance on `IExecutionContext.CancellationToken`.
- LiteBus does not forcibly interrupt handlers; they must observe the token.

## Non-goals

- Does not define middleware as a separate plug-in model beyond pre/post/error handler interfaces.
- Does not retry failed stages automatically within one mediation call.
- Does not run post-handlers after a main handler failure (error-handlers replace that path).
- Does not apply polymorphic dispatch to main handlers (base-type main handlers are not supported).

## Observability

No built-in OpenTelemetry meters, activities, or log categories for pipeline stage timing or stage-level counters.

**What to use instead**

- Open generic pre/post-handlers that record duration and outcome per stage.
- Application logging inside individual pipeline handlers.
- ASP.NET diagnostic middleware around mediator calls for end-to-end request timing.

## Deep docs

- [The Handler Pipeline](../../The-Handler-Pipeline.md)
- [Command Module](../../Command-Module.md) (pipeline sections)
- [Handler Resolution Internals](../../Handler-Resolution-Internals.md) (direct vs indirect)

## Test coverage

### Covered use cases

#### `CommandModuleTests.Send_CreateProductCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When a command is sent, global pre-handlers run before specific pre-handlers, then main, then specific post, then global post.
- **Test kind**: Unit
- **Description**: `CreateProductCommand` fixture with global and specific pipeline handlers.
- **Behavior**: Indirect-then-direct ordering for commands via `SendAsync`.
- **Expected outcome**: Six stages in documented order.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`; command-axis fixture.

#### `QueryModuleTests.mediating_a_query_with_exception_in_pre_handler_goes_through_error_handlers`

- **Use case**: When a query main handler throws, post-handlers are skipped and error-handlers run.
- **Test kind**: Unit
- **Description**: Query fixture where pre-handler throws before main stage.
- **Behavior**: Error path on query pipeline.
- **Expected outcome**: Error-handlers execute; main handler skipped after pre failure.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`; pre-handler throws in fixture.

#### `CommandModuleTests.mediating_a_command_with_exception_in_post_global_handler_goes_through_error_handlers`

- **Use case**: When a post-handler throws on a command, error-handlers run indirect then direct.
- **Test kind**: Unit
- **Description**: Command with failing global post-handler.
- **Behavior**: Post-stage failure routing.
- **Expected outcome**: Eight handlers including error stages.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `MediationCorrectnessTests.Send_Command_WithHandledErrorOutcome_ShouldSuppressException`

- **Use case**: When an error-handler does not rethrow, the caller does not see the original exception.
- **Test kind**: Unit
- **Description**: Error-handler that swallows without rethrow.
- **Behavior**: Error-handler swallow semantics on command.
- **Expected outcome**: `SendAsync` completes.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MediationCorrectnessTests.Send_Command_WithSwallowingErrorHandler_ShouldRethrowByDefault`

- **Use case**: When an error-handler rethrows by default, the original exception propagates.
- **Test kind**: Unit
- **Description**: Default error-handler behavior without explicit swallow.
- **Behavior**: Failing command with standard error-handler.
- **Expected outcome**: Exception reaches caller.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MediationCorrectnessTests.Send_Command_WhenCancelled_ShouldNotInvokeErrorHandler`

- **Use case**: When cancellation is requested, error-handlers are not invoked.
- **Test kind**: Unit
- **Description**: Command mediation with cancelled token.
- **Behavior**: `OperationCanceledException` path.
- **Expected outcome**: Error-handlers skipped.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_exception_in_pre_handler_goes_through_error_handlers`

- **Use case**: When an event pre-handler throws, event error-handlers run.
- **Test kind**: Unit
- **Description**: Event fixture with failing pre-handler.
- **Behavior**: Event pipeline error routing.
- **Expected outcome**: Error-handlers recorded in execution trace.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `QueryModuleTests.mediating_a_query_with_exception_in_post_global_handler_goes_through_error_handlers`

- **Use case**: When a query post-handler throws, error-handlers run and post-handlers after the fault are skipped.
- **Test kind**: Unit
- **Description**: Query with failing global post-handler.
- **Behavior**: Post-stage failure on query pipeline.
- **Expected outcome**: Error-handlers execute after post failure.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When a query main handler throws after pre-handlers succeed, post-handlers are skipped | Yes | Query tests cover pre-handler failure; main-handler failure post-skip is not isolated | Unit | Medium |
| When an event publish has zero main handlers, post-handlers still run after pre-handlers | Yes | No-handler tests assert no throw; post-handler behavior with zero mains is not asserted | Unit | Low |
| When `LiteBusExecutionAbortedException` is thrown on a command, error-handlers are not invoked | Yes | Abort path tested for outcome; explicit "no error-handler on abort" assertion is indirect | Unit | Low |

### Out-of-scope use cases

- No separate middleware plug-in model beyond pre, post, and error handler interfaces.
- No automatic retry of failed stages within one mediation call.
- No polymorphic main handlers: exactly one concrete main handler per command or query type.
- Post-handlers do not run after main handler failure; error-handlers replace that path.
