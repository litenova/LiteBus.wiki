# Handler descriptor model

## Header

- **ID**: `runtime.handler-descriptors`
- **Name**: Handler descriptor model
- **Maturity**: GA
- **Summary**: Metadata records for main, pre-, post-, and error-handlers discovered from registered CLR types.

## What it does

When types register with `IMessageRegistry`, builder components (`HandlerDescriptorBuilder`, `PreHandlerDescriptorBuilder`, `PostHandlerDescriptorBuilder`, `ErrorHandlerDescriptorBuilder`) inspect implemented handler interfaces and produce `IHandlerDescriptor` entries. Each descriptor captures message type, handler implementation type, priority, registration sequence, and optional tags.

The message mediator uses descriptors to assemble the handler pipeline. Semantic mediators choose strategies that enforce command vs event rules (single handler vs broadcast) on top of this metadata.

## Public surface

### Consumer contracts

- **`IAsyncMessageHandler<TMessage>`**, **`IAsyncMessagePreHandler<T>`**, **`IAsyncMessagePostHandler<...>`**, **`IAsyncMessageErrorHandler<...>`**: Cross-module pipeline handler interfaces in messaging abstractions.
- Semantic aliases in command/query/event abstractions (`ICommandHandler`, `IQueryPreHandler`, and similar; mediator axis).

### Invocation

- **`IHandlerDescriptor`**: `MessageType`, `HandlerType`, `Priority`, `RegistrationSequence`, `Tags` exposed to strategies and DI registration.

### Extension points

- **`[HandlerPriority]`**: Lower numeric values run earlier within the same pipeline stage.
- **Handler tags**: Optional strings for predicate filtering (mediator axis).

## Packages

- `LiteBus.Messaging.Abstractions`
- `LiteBus.Messaging`

## Requires

- [runtime.message-registry](message-registry.md)

## Invariants

- Main handlers, pre-handlers, post-handlers, and error handlers are discovered through separate builder pipelines.
- Lower `Priority` values run earlier among handlers of the same pipeline stage.
- When priorities tie, lower `RegistrationSequence` (earlier module registration) wins.
- Handler types must be concrete classes to receive scoped DI registration from `MessageModule`.
- Generic handler interfaces produce descriptors keyed by generic type definition for lookup.

## Non-goals

- Does not execute handlers; execution belongs to [runtime.message-mediator](message-mediator.md) and mediation strategies.
- Does not define command/query/event cardinality rules. Semantic mediators and strategies enforce those.
- Does not filter handlers by tags at the descriptor layer unless a strategy or filter reads `Tags` (see mediator axis).

## Observability

No dedicated meters or activities at descriptor level.

**Alternatives**

- Pipeline ordering is observable through test execution traces and custom open generic pre/post-handlers with application logging.

## Deep docs

- [The handler pipeline](../../The-Handler-Pipeline.md) (mediator axis)
- [Handler priority](../../Handler-Priority.md) (mediator axis)

## Test coverage

### Covered

#### `MessageRegistryTests.Register_Handler_ShouldRegisterHandlerAndMessage`

- **Use case**: Main handler descriptor links to message descriptor on registration.
- **Test kind**: Unit
- **Description**: Register concrete handler type.
- **Behavior**: Descriptor builder pipeline.
- **Expected outcome**: Handler descriptor with correct `MessageType` and `HandlerType`.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `OpenGenericHandlerTests.Send_WithOpenGenericPreHandler_ShouldExecuteForConcreteCommand`

- **Use case**: Open generic pre-handler descriptor executes for concrete command.
- **Test kind**: Unit
- **Description**: Open generic pre-handler registered with concrete command.
- **Behavior**: Mediation through discovered pre-handler descriptor.
- **Expected outcome**: Pre-handler runs for concrete message.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `OpenGenericHandlerTests.Send_WithOpenGenericPostHandler_ShouldExecuteForConcreteCommand`

- **Use case**: Open generic post-handler descriptor executes for concrete command.
- **Test kind**: Unit
- **Description**: Open generic post-handler with concrete command.
- **Behavior**: Post stage execution.
- **Expected outcome**: Post-handler invoked.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `OpenGenericHandlerTests.Send_WithOpenGenericPreAndPostHandler_ShouldExecuteInCorrectOrder`

- **Use case**: Pre- and post-handler descriptors run in pipeline order.
- **Test kind**: Unit
- **Description**: Open generic pre and post on same command.
- **Behavior**: Full pipeline ordering.
- **Expected outcome**: Pre before main before post.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `PostHandlerResultOverrideTests.Send_CommandWithMultiplePostHandlers_LastWriteWins`

- **Use case**: Multiple post-handler descriptors ordered by `[HandlerPriority]`; last write to `MessageResult` wins.
- **Test kind**: Unit
- **Description**: Two post-handlers with different priorities override result.
- **Behavior**: Post stage with priority ordering.
- **Expected outcome**: Caller receives highest-priority override value.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_WithSwallowingErrorHandler_ShouldRethrowByDefault`

- **Use case**: Error-handler descriptor default behavior rethrows unless outcome suppresses.
- **Test kind**: Unit
- **Description**: Error-handler without swallow outcome on failing command.
- **Behavior**: Error pipeline stage.
- **Expected outcome**: Original exception propagates to caller.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Direct assertions on `Priority` field without mediation | Yes | Only indirect via priority-ordered execution | Unit | Low |
| Direct assertions on `RegistrationSequence` tie-breaking | Yes | No isolated descriptor field test | Unit | Low |
| Handler `Tags` populated from attributes | Yes | Tag filtering tested in mediator axis only | Unit | Low |

### Out-of-scope use cases

- Event broadcast cardinality (`EventModuleTests`; mediator axis).
- Tag predicate filtering (`PredicateFilteringTests`; mediator axis).
