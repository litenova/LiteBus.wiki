# Message resolve strategies

## Header

- **ID**: `runtime.message-resolution`
- **Name**: Message resolve strategies
- **Maturity**: GA
- **Summary**: Pluggable rules for mapping a runtime message instance to a registered message descriptor.

## What it does

`IMessageResolveStrategy` answers which `IMessageDescriptor` handles a given message type at mediation time. The default `ActualTypeOrFirstAssignableTypeMessageResolveStrategy` tries exact type match first, then the most-derived registered assignable type using an inheritance depth score. When two assignable candidates tie on depth, `AmbiguousMessageResolveException` is thrown.

This enables interface-based commands, base-class events, and polymorphic dispatch without registering handlers for every concrete derived type, while keeping deterministic resolution.

## Public surface

### Consumer contracts

- **`IMessageResolveStrategy`**: Implement for custom polymorphic or version-aware lookup rules.

### Invocation

- **`IMessageResolveStrategy.Find(Type messageType, IMessageReader messageReader)`**: Returns `IMessageDescriptor` or throws when ambiguous or missing.
- **`ActualTypeOrFirstAssignableTypeMessageResolveStrategy`**: Default shipped implementation used by semantic mediators.
- **`MessageMediationRequest<TMessage, TMessageResult>.MessageResolveStrategy`**: Per-call strategy override.

## Packages

- `LiteBus.Messaging.Abstractions`
- `LiteBus.Messaging`

## Requires

- [runtime.message-registry](message-registry.md)

## Invariants

- Generic runtime types normalize to generic type definitions before lookup, matching registry storage.
- Exact type match always wins over assignable matches.
- Assignable resolution uses inheritance depth; ties are errors, not arbitrary picks.
- Custom strategies may replace the default entirely per mediation request.

## Non-goals

- Does not perform handler selection among multiple main handlers for the same descriptor (strategy layer enforces cardinality).
- Does not load types from persisted contract names; contract resolution is separate.
- Does not implement versioning-aware handler selection (advanced scenarios need custom strategies).

## Observability

No dedicated meters or activities.

**Alternatives**

- `AmbiguousMessageResolveException` and missing descriptor exceptions surface resolution failures at mediation time with message type context.

## Deep docs

- [Polymorphic dispatch](../../Polymorphic-Dispatch.md) (mediator axis)
- [Extensibility](../../Extensibility.md) (custom resolve strategies)

## Test coverage

### Covered

#### `MessageResolveStrategyTests.Find_WhenMidTypeAndBaseTypeAreRegistered_ShouldPreferMostDerivedAssignableDescriptor`

- **Use case**: Assignable resolution prefers most-derived registered type by inheritance depth.
- **Test kind**: Unit
- **Description**: Base and mid event types registered; resolve concrete mid instance type.
- **Behavior**: `Find` on default strategy.
- **Expected outcome**: Mid type descriptor selected over base.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageResolveStrategyTests.Find_WhenMultipleAssignableDescriptorsShareDepth_ShouldThrowAmbiguousMessageResolveException`

- **Use case**: Tied inheritance depth among assignable candidates throws ambiguity error.
- **Test kind**: Unit
- **Description**: Two interfaces at same depth both assignable from message type.
- **Behavior**: `Find`.
- **Expected outcome**: `AmbiguousMessageResolveException`.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `PolymorphicDispatchTests.Send_SpecializedCommand_ShouldBeHandledByBaseCommandHandler`

- **Use case**: Default resolve strategy enables base-class handler for derived command at mediation time.
- **Test kind**: Unit
- **Description**: Handler on base command; send derived command instance.
- **Behavior**: End-to-end polymorphic dispatch.
- **Expected outcome**: Base handler executes for derived message.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Custom `IMessageResolveStrategy` per `MessageMediationRequest` | Yes | No custom strategy fixture | Unit | Low |
| Exact type match short-circuits before assignable scan | Yes | Implied by mid/base test; not isolated | Unit | Low |

### Out-of-scope use cases

- Contract name to CLR type resolution ([contract-registry](contract-registry.md)).
- Version-aware handler selection by persisted contract version.
