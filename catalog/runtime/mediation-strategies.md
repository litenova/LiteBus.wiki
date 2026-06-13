# Pluggable mediation strategies

## Header

- **ID**: `runtime.mediation-strategies`
- **Name**: Pluggable mediation strategies
- **Maturity**: GA
- **Summary**: Strategy objects control handler cardinality, async execution, and stream handling for a mediation call.

## What it does

`IMessageMediationStrategy<TMessage, TMessageResult>` defines how the mediator executes the handler pipeline for one message. The messaging core ships strategies for single async handlers (with and without results) and single stream handlers. Semantic modules select the strategy appropriate to the axis: commands and queries use single-handler strategies; events use broadcast strategies from the events package (mediator axis).

Custom modules and advanced scenarios implement their own strategies (retry wrappers, logging, alternate concurrency) and pass them through `MessageMediationRequest`.

## Public surface

### Consumer contracts

- **`IMessageMediationStrategy<TMessage, TMessageResult>`**: Implement for custom pipeline behavior (logging, retry wrappers, alternate concurrency).

### Invocation

Shipped implementations in `LiteBus.Messaging`:

- **`SingleAsyncHandlerMediationStrategy<TMessage>`**: Void single-handler async pipeline.
- **`SingleAsyncHandlerMediationStrategy<TMessage, TMessageResult>`**: Result single-handler async pipeline.
- **`SingleStreamHandlerMediationStrategy<TMessage, TMessageResult>`**: Async enumerable stream results.

Passed per call on **`MessageMediationRequest<TMessage, TMessageResult>.MessageMediationStrategy`**.

### Extension points

Event broadcast strategy lives in `LiteBus.Events` (mediator axis). Custom strategies wrap or replace shipped implementations without changing `IMessageMediator`.

## Packages

- `LiteBus.Messaging.Abstractions` (interface)
- `LiteBus.Messaging` (default strategies)
- `LiteBus.Events` (broadcast strategy; mediator axis)

## Requires

- [runtime.message-mediator](message-mediator.md)
- [runtime.handler-descriptors](handler-descriptors.md)

## Invariants

- Strategies invoke pre-handlers, main handler(s), post-handlers, and error handlers through `IMessageDependencies`; they do not bypass the pipeline unless a custom strategy intentionally does so.
- Single-handler strategies enforce one main handler; violating cardinality throws at execution time.
- Stream strategies target async enumerable handlers for query streaming scenarios.
- Strategy choice is per call via the request object, not a global host default.

## Non-goals

- Does not include durable retry policies for inbox/outbox processors (durable-core axis).
- Does not register strategies in DI by default; callers construct or inject them in semantic mediators.
- Does not replace broker-level redelivery semantics.

## Observability

Shipped strategies emit no dedicated telemetry.

**Alternatives**

- Wrap a shipped strategy to start Activities or record custom metrics.
- Execution context items carry correlation for downstream logging.

## Deep docs

- [Extensibility](../../Extensibility.md) (custom mediation strategies example)
- [Query module](../../Query-Module.md) (stream queries, mediator axis)

## Test coverage

### Covered

#### `MediateAsyncTests.MediateAsync_WhenStrategyReturnsTask_ShouldReturnSameTaskInstance`

- **Use case**: `SingleAsyncHandlerMediationStrategy` task passthrough via `MediateAsync`.
- **Test kind**: Unit
- **Description**: Async void command through single-handler strategy.
- **Behavior**: `MediateAsync`.
- **Expected outcome**: Same `Task` instance returned.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationScopeRetentionTests.Mediate_delayed_task_retains_dispatch_scope_until_task_completes`

- **Use case**: Single async handler strategy retains dispatch scope until deferred work completes.
- **Test kind**: Unit
- **Description**: Handler returns before async work finishes.
- **Behavior**: Strategy scope lifetime.
- **Expected outcome**: Scoped dependency alive until task completes.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationScopeRetentionTests.Mediate_stream_result_retains_dispatch_scope_until_enumeration_completes`

- **Use case**: `SingleStreamHandlerMediationStrategy` retains scope until async enumeration completes.
- **Test kind**: Unit
- **Description**: Stream query handler yielding multiple items.
- **Behavior**: Stream enumeration lifetime.
- **Expected outcome**: Scope disposed only after enumeration ends.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `PlainMessageTests.Send_FakeCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: Single async handler strategy runs full pre/main/post pipeline.
- **Test kind**: Unit
- **Description**: Plain message handler chain.
- **Behavior**: Single-handler strategy mediation.
- **Expected outcome**: Ordered pipeline execution.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `PostHandlerResultOverrideTests.Send_CommandWithResult_PostHandlerOverridesResult`

- **Use case**: Post-handler result override in single-handler result strategy path.
- **Test kind**: Unit
- **Description**: Result command with overriding post-handler.
- **Behavior**: Post stage `MessageResult` substitution.
- **Expected outcome**: Caller receives post-handler value.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_WithSwallowingErrorHandler_ShouldRethrowByDefault`

- **Use case**: Error-handler integration in single-handler strategy path.
- **Test kind**: Unit
- **Description**: Failing command with default error-handler behavior.
- **Behavior**: Error stage in strategy.
- **Expected outcome**: Exception propagates.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Custom third-party `IMessageMediationStrategy` implementation | Yes | No sample custom strategy test in runtime suite | Unit | Low |
| Single-handler strategy throws `MultipleHandlerFoundException` at runtime | Yes | Cardinality enforced; no isolated strategy unit test | Unit | Low |

### Out-of-scope use cases

- Event broadcast strategy (`EventModuleTests`, `ParallelExecutionContextTests`; mediator axis).
- Durable processor retry wrappers (durable-core axis).
