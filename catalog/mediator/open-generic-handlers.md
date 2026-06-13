# Open generic handlers

**ID**: `mediator.open-generic-handlers`  
**Name**: Open generic handlers  
**Maturity**: GA  
**Summary**: Closes a single generic pipeline handler class against every matching message type at registration time.

## What it does

Define `MyPreHandler<T> : ICommandPreHandler<T> where T : ICommand`. Register `typeof(MyPreHandler<>)`. During `Register`, LiteBus detects an unbound type parameter, stores the open definition, and closes it against each known message type that satisfies constraints using `MakeGenericType`. Closed descriptors join the same direct/indirect buckets as handwritten handlers. Closing happens at startup; the hot path has no per-call generic reflection.

Only single type-parameter open generics are supported. Shapes like `Handler<TCommand, TResult>` throw `UnsupportedOpenGenericHandlerException` at startup (LB1005). Registration order does not matter: messages registered after the open handler are closed when they appear.

## Public surface

### Consumer contracts

- **`ICommandPreHandler<T> where T : ICommand`** (and post/error) — command open generics.
- **`IQueryPreHandler<T> where T : IQuery<...>`** (and post/error) — query open generics.
- **`IEventPreHandler<T>`** (and post/error) — event open generics.

Implement one type parameter on the handler class. Constraints determine which messages receive a closed instance.

### Invocation

Closed instances run automatically in pipeline stages during normal mediation. No separate API.

### Registration

- **`MessageModuleBuilder.Register(typeof(Handler<>))`** — explicit open generic registration.
- **`RegisterFromAssembly`** — discovers open generics in scanned assemblies.
- Register open handlers in the same or a different assembly from messages; explicit `Register(typeof(Handler<>))` when scan order would miss them.

### Configuration

**`[HandlerPriority]`** on the open generic definition applies to every closed instance. Per-call routing settings filter closed instances like any other handler.

### Extension points

- Universal logging, validation, or metrics pre/post-handlers without per-message boilerplate.
- Combine with polymorphic dispatch when shared interface properties are needed without closing per message type.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging` | Open generic storage and closing |
| `LiteBus.Messaging.Abstractions` | `UnsupportedOpenGenericHandlerException` |
| Semantic module packages | Handler interface definitions |

## Requires

- `mediator.module-registration`
- `mediator.handler-pipeline`

## Invariants

- Exactly one generic type parameter on the handler class.
- Constraints determine applicability; a handler with `where T : ICommand` is not closed for events or queries.
- Closed handlers behave identically to explicit closed handler types for ordering, filtering, and DI resolution.
- `[HandlerPriority]` on the open generic definition applies to every closed instance.
- Multi-parameter open generic handlers fail at startup, not at first mediation.

## Non-goals

- Does not close open generic main handlers with multiple type parameters.
- Does not provide built-in FluentValidation or logging implementations (patterns only).
- Does not replace polymorphic dispatch when handlers need shared interface properties without generic constraints on every message.

## Observability

**Compile-time diagnostic** (package `LiteBus.Analyzers`)

| ID | Kind | When emitted | How to enable | Operational note |
| --- | --- | --- | --- | --- |
| LB1005 | Analyzer warning | Handler type has more than one unbound generic parameter | Reference `LiteBus.Analyzers` | Same rule as runtime `UnsupportedOpenGenericHandlerException` |

**Runtime failure**

| Exception | When thrown | Operational note |
| --- | --- | --- |
| `UnsupportedOpenGenericHandlerException` | Multi-parameter open generic registered at startup | Host fails to build; fix handler arity before deploy |

No counters for closed handler count or close-time duration.

## Deep docs

- [Open Generic Handlers](../../Open-Generic-Handlers.md)
- [Polymorphic Dispatch](../../Polymorphic-Dispatch.md) (decision flowchart)
- [Handler Resolution Internals](../../Handler-Resolution-Internals.md) (closing algorithm)
- [Troubleshooting](../../Troubleshooting.md) (`UnsupportedOpenGenericHandlerException`)

## Test coverage

### Covered use cases

#### `OpenGenericHandlerTests.Send_WithOpenGenericPreHandler_ShouldExecuteForConcreteCommand`

- **Use case**: When an open generic pre-handler is registered, it runs for a concrete command.
- **Test kind**: Unit
- **Description**: `Register(typeof(PreHandler<>))` with concrete command type.
- **Behavior**: Close `Handler<>` at registration; send concrete command.
- **Expected outcome**: Pre-handler recorded in execution trace.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `OpenGenericHandlerTests.Send_WithOpenGenericPostHandler_ShouldExecuteForConcreteCommand`

- **Use case**: When an open generic post-handler is registered, it runs after the main handler.
- **Test kind**: Unit
- **Description**: Open generic post-handler registered on message module.
- **Behavior**: Open generic post stage on concrete command.
- **Expected outcome**: Post-handler executes.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `OpenGenericHandlerTests.Send_WithOpenGenericPreAndPostHandler_ShouldExecuteInCorrectOrder`

- **Use case**: When open generic pre and post handlers are both registered, order is pre then main then post.
- **Test kind**: Unit
- **Description**: Both open generic pre and post handlers on same command family.
- **Behavior**: Pipeline order with open generics.
- **Expected outcome**: Three-stage order preserved.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `OpenGenericHandlerTests.Send_OpenGenericRegisteredBeforeCommand_ShouldStillApply`

- **Use case**: When the open handler is registered before the command type, closing still applies.
- **Test kind**: Unit
- **Description**: Registration order: open handler first, message second.
- **Behavior**: Registration order independence.
- **Expected outcome**: Handler runs after later message registration.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `OpenGenericHandlerTests.Send_OpenGenericRegisteredAfterCommand_ShouldStillApply`

- **Use case**: When the command is registered before the open handler, closing still applies.
- **Test kind**: Unit
- **Description**: Registration order: message first, open handler second.
- **Behavior**: Late open generic registration.
- **Expected outcome**: Handler runs at send time.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MessageRegistryTests.Register_ConcreteMessageAfterOpenGenericHandler_ShouldLinkOpenGenericHandler`

- **Use case**: When a concrete message is added after an open handler, the handler links retroactively.
- **Test kind**: Unit
- **Description**: Open handler registered first; concrete message added later.
- **Behavior**: Retroactive closing on new message registration.
- **Expected outcome**: Closed descriptor appears for new message.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MessageRegistryTests.Register_OpenGenericHandlerWithMultipleGenericParameters_ShouldThrowUnsupportedOpenGenericHandlerException`

- **Use case**: When an open handler has two generic parameters, registration throws at startup.
- **Test kind**: Unit
- **Description**: `Register(typeof(Handler<,>))` with two type parameters.
- **Behavior**: Unsupported arity guard at registration.
- **Expected outcome**: `UnsupportedOpenGenericHandlerException`.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `UnsupportedOpenGenericHandlerAnalyzerTests.UnsupportedOpenGenericHandler_ProducesDiagnostic`

- **Use case**: When a two-parameter open handler is registered in source, the analyzer reports LB1005.
- **Test kind**: Analyzer
- **Description**: Source with multi-parameter open generic handler class.
- **Behavior**: Compile-time unsupported shape detection.
- **Expected outcome**: LB1005 diagnostic.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

#### `OpenGenericAssemblyScanTests.RegisterFromAssembly_DiscoversOpenGenericHandlers_WithoutExplicitRegistration`

- **Use case**: When assembly scan discovers open generics, they execute without explicit `Register`.
- **Test kind**: Unit
- **Description**: Scan-only setup without explicit `Register(typeof(Handler<>))`.
- **Behavior**: Scan-time open generic discovery.
- **Expected outcome**: Handlers run after scan-only setup.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When an open generic error-handler is registered, it closes for every matching message type | Yes | Pre and post open generics tested; open generic error-handler not isolated | Unit | Low |
| When `[HandlerPriority]` is declared on an open generic definition, every closed instance inherits it | Yes | Documented invariant; no priority assertion on closed open-generic instances | Unit | Low |
| When an open generic main handler with one parameter is registered, it closes for all matching commands | Yes | Tests focus on pipeline handlers; open generic main handler closing not end-to-end | Unit | Medium |

### Out-of-scope use cases

- Multi-parameter open generic handlers fail at startup (LB1005), not at first mediation.
- No built-in FluentValidation or logging implementations; open generics are a registration pattern only.
- Open generics do not replace polymorphic dispatch when handlers need shared interface properties without generic constraints on every message.
