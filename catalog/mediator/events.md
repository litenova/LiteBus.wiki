# Events

**ID**: `mediator.events`  
**Name**: Events  
**Maturity**: GA  
**Summary**: Publishes in-process notifications to zero or many handlers with configurable routing and concurrency.

## What it does

Events describe facts that already happened. Publishing is fire-and-forget from the publisher's perspective: no return value, and zero handlers is valid unless `ThrowIfNoHandlerFound` is set. Handlers implement `IEventHandler<TEvent>`. Events may implement `IEvent` or remain plain POCOs published through `PublishAsync<TEvent>(TEvent)` where `TEvent : notnull`.

The event pipeline runs pre-handlers, all matching main handlers (grouped by priority), post-handlers, and error-handlers on failure. `EventMediationSettings.Execution` controls sequential versus parallel execution across priority groups and within a group, plus `ParallelFaultMode` for parallel stages. `AutoRegisterUnregisteredMessageTypes` can register plain event CLR types on first publish when enabled.

## Public surface

### Consumer contracts

- **`IEvent`** — optional marker interface for event messages. Plain POCOs work without it when auto-register is enabled.
- **`IEventHandler<TEvent>`** — main handler. Implement one or more per event type; zero handlers is valid by default.
- **`IEventPreHandler`**, **`IEventPostHandler`**, **`IEventErrorHandler`** — pipeline handlers for validation, enrichment, and failure handling.

### Invocation

- **`IEventMediator.PublishAsync`** — runtime entry point. Overloads for marker `IEvent` and generic `TEvent : notnull` POCOs. Accepts optional `EventMediationSettings` and `CancellationToken`. Blocks until selected handlers complete (unless cancelled). Typical call sites: command post-handlers, domain services, inbox replay adapters.
- **`EventMediatorExtensions`** — convenience overloads without settings or with a single tag.

### Registration

- **`IModuleRegistry.AddEventModule(Action<EventModuleBuilder>)`** — compose-time registration inside `AddLiteBus`.
- **`EventModuleBuilder.Register`**, **`RegisterFromAssembly`** — register event types and handlers.

### Configuration

- **`EventMediationSettings`** — per-call tuning. `Routing` (tags, predicate), `Execution` (concurrency modes, `ParallelFaultMode`), `ThrowIfNoHandlerFound`, `AutoRegisterUnregisteredMessageTypes`, and `Items`.
- **`EventExecutionSettings`** — nested under event settings; controls priority-group and within-group concurrency.
- **`EventRoutingSettings`** — tag and predicate filtering for one publish call.

### Extension points

- `[HandlerPriority]` with `EventExecutionSettings` for phased or parallel fan-out.
- `[HandlerTag]` / routing for selective handler subsets.
- Open generic event pipeline handlers.
- `HandlerPredicate` for descriptor-based filtering.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Events.Abstractions` | Contracts, settings, mediator interface |
| `LiteBus.Events` | `EventMediator`, broadcast strategy, `EventModule` |
| `LiteBus.Events.Extensions.Microsoft.DependencyInjection` | DI registration |

## Requires

- `mediator.module-registration`
- `mediator.handler-pipeline`
- `mediator.handler-priority` (for phased event processing)
- `mediator.handler-filtering` (for routing)

## Invariants

- Main handlers: zero to many; no `MultipleHandlerFoundException` for events.
- Default concurrency: sequential priority groups, sequential handlers within a group.
- When priority groups run in parallel, priority values are grouping metadata only; order across groups is not guaranteed.
- `Abort()` in event handlers is treated as an exception and routes to error-handlers; use filtering to skip handlers instead.
- In-process publish completes all selected handlers before `PublishAsync` returns (unless cancelled).

## Non-goals

- Does not deliver events across process or broker boundaries by itself; use outbox and transport adapters.
- Does not guarantee handler ordering when parallel concurrency modes are enabled.
- Does not provide saga or process-manager orchestration.
- Does not deduplicate duplicate handler registrations across assemblies (analyzer LB1012 warns on risk).

## Observability

No dedicated OpenTelemetry meters or activity sources for in-process event publish.

**What to use instead**

- Handler-level logging and metrics inside `IEventHandler` implementations.
- Outbox and inbox processor telemetry when events are replayed from durable storage (processor axis).
- Application counters on publish call sites (handler count, duration).

**Compile-time diagnostics** (package `LiteBus.Analyzers`)

| ID | Kind | When emitted | How to enable | Operational note |
| --- | --- | --- | --- | --- |
| LB1012 | Analyzer warning | Same handler simple name in two assemblies | Reference `LiteBus.Analyzers` | Risk of duplicate handler registration at runtime |

## Deep docs

- [Event Module](../../Event-Module.md)
- [Handler Priority](../../Handler-Priority.md)
- [Outbox](../../Outbox.md) (cross-process publish)

## Test coverage

### Covered use cases

#### `EventModuleTests.mediating_simple_event_goes_through_registered_handlers_correctly`

- **Use case**: When a fact is published, all registered handlers run through pre, main, and post stages.
- **Test kind**: Unit
- **Description**: Marker `IEvent` fixture with full handler chain registered via assembly scan.
- **Behavior**: `IEventMediator.PublishAsync` for marker `IEvent`.
- **Expected outcome**: Full handler chain executes in order.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_generic_event_goes_through_registered_handlers_correctly`

- **Use case**: When a generic event type is published, closed handlers resolve and run.
- **Test kind**: Unit
- **Description**: Closed generic `IEvent` with multiple handlers.
- **Behavior**: Generic `IEvent` publish.
- **Expected outcome**: Multiple handlers execute for closed generic event.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_priority_handlers_executes_in_correct_order`

- **Use case**: When handlers use priority values, lower numbers run before higher numbers within a stage.
- **Test kind**: Unit
- **Description**: Event handlers with `[HandlerPriority]` attributes.
- **Behavior**: `PublishAsync` with priority-ordered handlers.
- **Expected outcome**: Execution order matches ascending priority.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_no_handlers_should_not_throw_exception_when_ThrowIfNoHandlerFound_is_false`

- **Use case**: When no handler is registered and throw-if-no-handler is false, publish succeeds silently.
- **Test kind**: Unit
- **Description**: Event type with no handlers; default settings.
- **Behavior**: `PublishAsync` with `ThrowIfNoHandlerFound = false`.
- **Expected outcome**: `PublishAsync` completes without exception.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_no_handlers_should_throw_exception_when_ThrowIfNoHandlerFound_is_true`

- **Use case**: When no handler is registered and throw-if-no-handler is true, publish throws.
- **Test kind**: Unit
- **Description**: Same fixture with strict settings.
- **Behavior**: `ThrowIfNoHandlerFound = true`.
- **Expected outcome**: `NoHandlerFoundException`.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_filtered_out_handlers_should_throw_exception_when_ThrowIfNoHandlerFound_is_true`

- **Use case**: When routing tags filter out every handler and throw-if-no-handler is true, publish throws.
- **Test kind**: Unit
- **Description**: Tag filter excluding all handlers with strict flag.
- **Behavior**: Tags plus `ThrowIfNoHandlerFound = true`.
- **Expected outcome**: `NoHandlerFoundException`.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_exception_in_main_handler_goes_through_error_handlers`

- **Use case**: When a main event handler throws, error-handlers run before the exception propagates.
- **Test kind**: Unit
- **Description**: Event fixture with failing main handler and error-handler chain.
- **Behavior**: Event error-handler pipeline on main-stage failure.
- **Expected outcome**: Error-handlers execute; failure is observable.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `DuplicateHandlerAcrossAssembliesAnalyzerTests.DuplicateEventHandlerAcrossAssemblies_ShouldReportWhenNameExistsInTwoAssemblies`

- **Use case**: When duplicate handler type names exist in two assemblies, the cross-assembly analyzer warns.
- **Test kind**: Analyzer
- **Description**: Two assemblies with same handler simple name.
- **Behavior**: LB1012 on event handlers.
- **Expected outcome**: Diagnostic on duplicate simple name.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

#### `EventMediatorValidationTests.PublishAsync_WithNullEvent_ThrowsArgumentNullException`

- **Use case**: When `PublishAsync` receives null, argument validation fails before mediation.
- **Test kind**: Unit
- **Description**: Null marker event argument.
- **Behavior**: Null guard on marker overload.
- **Expected outcome**: `ArgumentNullException`.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When a POCO event with no `IEvent` marker is published after save, handlers still run | Yes | `PlainMessageTests` covers auto-register path in `MessageModule.UnitTests`, not `EventModule.UnitTests` | Unit | Low |
| When parallel event handlers fail, `ParallelFaultMode` controls whether one or all faults surface | Yes | Concurrency tests assert execution order/timing; explicit fault-mode matrix is thin | Unit | Medium |
| When `Abort()` is called inside an event handler, error-handlers treat it as failure | Yes | Documented invariant; no dedicated abort-in-event-handler test | Unit | Medium |

### Out-of-scope use cases

- No cross-process event delivery: broker semantics live in outbox and transport adapters.
- No guaranteed global handler ordering when parallel priority groups or within-group parallelism is enabled.
- No dead-letter store for failed in-process event handlers; failures propagate unless error-handlers swallow them.
- No event sourcing or aggregate event store in the mediator axis.
- No saga or process-manager orchestration on `IEventMediator`.
