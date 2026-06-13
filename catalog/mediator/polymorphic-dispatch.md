# Polymorphic dispatch

**ID**: `mediator.polymorphic-dispatch`  
**Name**: Polymorphic dispatch  
**Maturity**: GA  
**Summary**: Applies one pipeline handler to a family of messages by targeting a shared base type or interface.

## What it does

Handler interfaces use contravariant message type parameters (`in TMessage`). A pre-handler, post-handler, or error-handler registered for `IAuditableCommand` runs for every concrete command implementing that interface. LiteBus links such handlers as indirect handlers on each matching message descriptor. At mediation time, indirect handlers run in the global-then-specific order defined by the handler pipeline.

Main handlers do not use polymorphic dispatch: each concrete command, query, or event resolves to exactly one most-specific main handler. Message descriptor resolution picks exact registration first, then the most-derived assignable match; tied depth scores throw `AmbiguousMessageResolveException`.

## Public surface

### Consumer contracts

- **`ICommandPreHandler<in TCommand>`**, post and error variants — command polymorphic pipeline handlers. Register against a base interface or class shared by multiple commands.
- **`IQueryPreHandler<in TQuery>`**, post and error variants — query polymorphic pipeline.
- **`IEventPreHandler<in TEvent>`**, post and error variants — event polymorphic pipeline.
- **`IAsyncMessagePreHandler<in TMessage>`** (messaging) — shared contravariant contract across modules.

Main handlers (`ICommandHandler<T>`, and similar) target concrete message types only.

### Invocation

Indirect handlers run automatically when a concrete message assignable to the registered base type is mediated. No separate API to invoke polymorphic handlers.

### Registration

Register pipeline handlers against the base type or interface via `Register` or `RegisterFromAssembly`. LiteBus links them as indirect handlers on each matching message descriptor during the registration pass.

### Configuration

Per-call routing settings filter which indirect handlers participate (tags, predicate). No polymorphism-specific settings type.

### Extension points

- Shared cross-cutting behavior on marker interfaces (`IAuditableCommand`, `IPaginatedQuery`, and similar).
- **`ActualTypeOrFirstAssignableTypeMessageResolveStrategy`** — main handler message descriptor resolution (exact type first, then most-derived assignable).

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | Contravariant pipeline interfaces |
| `LiteBus.Messaging` | Indirect handler linking, resolve strategy |
| Semantic `*.Abstractions` packages | Module-specific handler aliases |

## Requires

- `mediator.handler-pipeline`
- `mediator.module-registration`

## Invariants

- Polymorphic dispatch applies to pre-handlers, post-handlers, and error-handlers only, not main handlers.
- Messages must explicitly implement the base interface or derive from the base type to participate (opt-in).
- Handler method receives the base type; shared properties are available without casting.
- Indirect pre-handlers run before direct pre-handlers; indirect post-handlers run after direct post-handlers.

## Non-goals

- Does not replace open generic handlers for universal logging or metrics that need the concrete type.
- Does not resolve ambiguous main-handler inheritance hierarchies automatically (throws instead).
- Does not apply to multi-parameter generic handler shapes.

## Observability

No dedicated telemetry for indirect versus direct handler selection.

**What to use instead**

- Logging inside indirect handlers with message type name from `message.GetType()`.
- Test fixtures that record `ExecutedTypes` (as in command module tests) for order verification.

## Deep docs

- [Polymorphic Dispatch](../../Polymorphic-Dispatch.md)
- [Open Generic Handlers](../../Open-Generic-Handlers.md) (comparison table)
- [Handler Resolution Internals](../../Handler-Resolution-Internals.md)

## Test coverage

### Covered use cases

#### `PolymorphicDispatchTests.Send_SpecializedCommand_ShouldBeHandledByBaseCommandHandler`

- **Use case**: When only a base command handler is registered, a derived command routes to that handler.
- **Test kind**: Unit
- **Description**: Derived command type with main handler registered on base assignable type.
- **Behavior**: Main-handler assignable-type resolution.
- **Expected outcome**: Base handler executes for derived command.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `QueryModuleTests.Mediating_StreamQuery_WithIndirectHandler_ShouldUseBaseTypeHandler`

- **Use case**: When a stream query uses an indirect handler on a base query type, the base handler participates.
- **Test kind**: Unit
- **Description**: Stream query with pipeline handler on base query interface.
- **Behavior**: Indirect pipeline handler linking for queries.
- **Expected outcome**: Base-type handler in execution trace.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`; pipeline polymorphism, not main handler.

#### `MessageResolveStrategyTests.Find_WhenMultipleAssignableDescriptorsShareDepth_ShouldThrowAmbiguousMessageResolveException`

- **Use case**: When multiple assignable message descriptors tie on depth, resolution throws.
- **Test kind**: Unit
- **Description**: Registry with two assignable descriptors at same inheritance depth.
- **Behavior**: `AmbiguousMessageResolveException` on resolve.
- **Expected outcome**: Ambiguity fails fast.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MessageResolveStrategyTests.Find_WhenMidTypeAndBaseTypeAreRegistered_ShouldPreferMostDerivedAssignableDescriptor`

- **Use case**: When mid-type and base-type descriptors exist, the most derived assignable match wins.
- **Test kind**: Unit
- **Description**: Registry with mid-type and base-type message registrations.
- **Behavior**: Most-derived main handler selection.
- **Expected outcome**: Mid-type descriptor chosen over base.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `CommandModuleTests.Send_CreateProductCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When auditable commands run, global pre and post handlers keyed on `IAuditableCommand` participate.
- **Test kind**: Unit
- **Description**: `CreateProductCommand` implementing auditable interface with global handlers.
- **Behavior**: Indirect handlers on shared interface.
- **Expected outcome**: `GlobalCommandPreHandler` and `GlobalCommandPostHandler` in chain.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`; interface-based pipeline dispatch.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When a polymorphic error-handler is registered on a base interface, it runs for implementing command types | Yes | Error-handler indirect path implied by command error tests; base-interface error handler not isolated | Unit | Low |
| When a pagination family implements `IPaginatedQuery`, one pre-handler validates all members | Yes | Scenario from old catalog; no `IPaginatedQuery` fixture test | Unit | Medium |
| When indirect pre-handlers run before direct pre-handlers for events, order is preserved | Yes | Command and query fixtures cover ordering; event indirect ordering not dedicated | Unit | Low |

### Out-of-scope use cases

- Polymorphic dispatch applies to pipeline handlers only, not main handlers (exactly one concrete main per command or query).
- Does not resolve ambiguous main-handler inheritance hierarchies automatically (throws instead).
- Does not support multi-parameter generic handler shapes for polymorphic pipeline registration.
