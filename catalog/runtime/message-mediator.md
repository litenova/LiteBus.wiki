# Core message mediator

## Header

- **ID**: `runtime.message-mediator`
- **Name**: Core message mediator
- **Maturity**: GA
- **Summary**: Routes messages through resolve strategies and mediation strategies with pre/post/error handler pipelines.

## What it does

`IMessageMediator` is the shared execution engine behind command, query, and event mediators. Each call creates an execution context, resolves the message descriptor through the configured `IMessageResolveStrategy`, opens a dispatch DI scope, builds `IMessageDependencies`, and delegates to the supplied `IMessageMediationStrategy`. Nested mediations preserve outer execution context state.

`MediateAsync` is preferred when strategies return `Task` or `Task<TResult>` so callers avoid blocking. Optional on-the-spot message registration exists for advanced scenarios when enabled in the request.

Semantic mediators construct `MessageMediationRequest<TMessage, TMessageResult>` with axis-specific strategies and settings, then delegate here.

## Public surface

### Invocation

- **`IMessageMediator.Mediate<TMessage, TMessageResult>(MessageMediationRequest<...>, TMessage message, CancellationToken)`**: Synchronous-wait mediation path.
- **`IMessageMediator.MediateAsync<TMessage, TMessageResult>(...)`**: Preferred async path; returns strategy task without extra blocking when strategy supports it.
- **`MessageMediationRequest<TMessage, TMessageResult>`**: Carries `IMessageMediationStrategy`, `IMessageResolveStrategy`, optional on-the-spot registration flag.

### Extension points

Custom modules implement alternative strategies or resolve strategies and pass them per request (see [mediation-strategies](mediation-strategies.md), [message-resolution](message-resolution.md)).

## Packages

- `LiteBus.Messaging.Abstractions`
- `LiteBus.Messaging`

## Requires

- [runtime.message-registry](message-registry.md)
- [runtime.handler-descriptors](handler-descriptors.md)
- [runtime.mediation-strategies](mediation-strategies.md)
- [runtime.message-resolution](message-resolution.md)
- [runtime.dispatch-scopes](dispatch-scopes.md)

## Invariants

- Each mediation creates a dispatch scope; scoped handlers (for example EF `DbContext`) resolve per operation.
- Cancellation flows through the final `CancellationToken` parameter, not through request bags.
- Missing handlers throw `NoHandlerFoundException` when on-the-spot registration is disabled.
- Missing descriptors throw `MessageDescriptorNotFoundException`.
- The mediator does not interpret command vs event semantics without the strategy supplied in the request.

## Non-goals

- Does not expose application-facing `SendAsync` / `PublishAsync` APIs. Semantic mediators do.
- Does not persist messages or interact with inbox/outbox stores directly.
- Does not choose default strategies without caller input in the request object.

## Observability

No built-in OpenTelemetry meters or activities on `MessageMediator` itself.

**Alternatives**

- Execution context items propagate correlation and custom diagnostics to handlers (see [trace-metadata](trace-metadata.md) and mediator execution-context).
- Semantic modules and hosting OpenTelemetry packages may wrap mediation at layer 5.

## Deep docs

- [Extensibility](../../Extensibility.md) (custom mediators delegate here)
- [The handler pipeline](../../The-Handler-Pipeline.md) (mediator axis)
- [Execution context](../../Execution-Context.md) (mediator axis)

## Test coverage

### Covered

#### `MessageMediatorTests.Mediate_WhenDescriptorCannotBeResolvedAfterOnTheSpotRegistration_ShouldThrowMessageDescriptorNotFoundException`

- **Use case**: When on-the-spot registration is enabled but descriptor still missing, mediation fails with descriptor-not-found.
- **Test kind**: Unit
- **Description**: Request with on-the-spot flag; unresolvable message type.
- **Behavior**: `Mediate`.
- **Expected outcome**: `MessageDescriptorNotFoundException`.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediateAsyncTests.MediateAsync_WhenStrategyReturnsTask_ShouldReturnSameTaskInstance`

- **Use case**: `MediateAsync` returns the same task instance from async strategy without wrapping.
- **Test kind**: Unit
- **Description**: Strategy returning concrete `Task`.
- **Behavior**: `MediateAsync`.
- **Expected outcome**: Reference-equal task returned to caller.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_ShouldRetainAmbientScopeUntilHandlerContinuationCompletes`

- **Use case**: Dispatch scope and ambient context remain until async handler continuation completes.
- **Test kind**: Unit
- **Description**: Handler schedules deferred work before returning.
- **Behavior**: Command mediation with scoped dependency.
- **Expected outcome**: Scoped service available in continuation.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_ShouldPassCancellationTokenExplicitlyToHandler`

- **Use case**: Cancellation token passed to `Mediate` reaches handler unchanged.
- **Test kind**: Unit
- **Description**: Handler records token instance.
- **Behavior**: `SendAsync` with explicit token.
- **Expected outcome**: Same token instance on handler.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_WithSwallowingErrorHandler_ShouldRethrowByDefault`

- **Use case**: Error-handler without suppress outcome rethrows by default.
- **Test kind**: Unit
- **Description**: Failing command with default error-handler.
- **Behavior**: Error pipeline.
- **Expected outcome**: Exception reaches caller.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_WithHandledErrorOutcome_ShouldSuppressException`

- **Use case**: Error-handler with handled outcome suppresses exception for caller.
- **Test kind**: Unit
- **Description**: Error-handler sets handled outcome on failure.
- **Behavior**: Error pipeline swallow path.
- **Expected outcome**: `SendAsync` completes without throw.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_CommandWithResult_WhenErrorHandlerSetsHandledResult_ShouldReturnFallbackResult`

- **Use case**: Error-handler can supply fallback result for result commands.
- **Test kind**: Unit
- **Description**: Failing result command; error-handler sets result.
- **Behavior**: Error pipeline with result fallback.
- **Expected outcome**: Caller receives fallback value.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_WhenCancelled_ShouldNotInvokeErrorHandler`

- **Use case**: Cancellation skips error-handler stage.
- **Test kind**: Unit
- **Description**: Cancelled token before handler completes.
- **Behavior**: `OperationCanceledException` path.
- **Expected outcome**: Error-handlers not invoked.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `PlainMessageTests.Send_FakeCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: End-to-end pre/main/post pipeline through core mediator.
- **Test kind**: Unit
- **Description**: Plain message with full handler chain.
- **Behavior**: Mediation request with single-handler strategy.
- **Expected outcome**: All stages execute in order.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `ContextPropagationTests.Send_Command_ShouldPropagateContextItemsToAllHandlers`

- **Use case**: Execution context items propagate to pre, main, and post handlers.
- **Test kind**: Unit
- **Description**: Context items set on mediation settings.
- **Behavior**: Pipeline stages read shared items.
- **Expected outcome**: All handlers see same item values.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `AmbientExecutionContextTests.CreateScope_dispose_and_ResetForTesting_should_restore_and_clear_context`

- **Use case**: Nested execution context scopes restore outer state on dispose.
- **Test kind**: Unit
- **Description**: Create nested ambient scopes, dispose inner.
- **Behavior**: `LiteBusExecutionContext` scope API.
- **Expected outcome**: Outer context restored; test reset clears state.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `NoHandlerFoundException` when on-the-spot registration disabled | Yes | Only descriptor-not-found path tested | Unit | Medium |
| Nested mediation preserves outer context items | Yes | Scope test exists; nested item merge not isolated | Unit | Low |

### Out-of-scope use cases

- Semantic mediator entry points (`CommandModuleTests`, `QueryModuleTests`, `EventModuleTests`; mediator axis).
- Durable inbox/outbox processor dispatch into mediator (durable-core axis).
