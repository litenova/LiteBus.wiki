# Mediation settings

**ID**: `mediator.mediation-settings`  
**Name**: Mediation settings  
**Maturity**: GA  
**Summary**: Tunes a single mediation call with routing filters, event execution modes, and contextual items.

## What it does

Each semantic mediator accepts an optional `*MediationSettings` object as the parameter before `CancellationToken`. Settings are per invocation, not host configuration. All three modules expose an `Items` dictionary to seed execution context data. Command and query settings center on `Routing` (tags and handler predicate). Event settings add `Execution` (concurrency and fault aggregation), `ThrowIfNoHandlerFound`, and `AutoRegisterUnregisteredMessageTypes`.

Tag convenience overloads on mediator extension methods construct settings internally.

## Public surface

### Consumer contracts

No application-implemented interfaces. Settings are immutable-ish configuration records passed at call time.

### Invocation

Pass settings as the second argument to mediator methods (before `CancellationToken`):

- **`ICommandMediator.SendAsync(command, CommandMediationSettings?, cancellationToken)`**
- **`IQueryMediator.QueryAsync` / `StreamAsync`** with **`QueryMediationSettings`**
- **`IEventMediator.PublishAsync`** with **`EventMediationSettings`**

Extension methods that accept a single tag string build routing settings internally.

### Registration

Not applicable. Settings are not registered in DI or the message registry.

### Configuration

| Type | Scope | What it tunes |
| --- | --- | --- |
| `CommandMediationSettings`, `QueryMediationSettings` | Per call | `Routing` (tags, predicate), `Items` |
| `EventMediationSettings` | Per call | `Routing`, `Execution`, `ThrowIfNoHandlerFound`, `AutoRegisterUnregisteredMessageTypes`, `Items` |
| `CommandRoutingSettings`, `QueryRoutingSettings`, `EventRoutingSettings` | Per call | Tag lists and `HandlerPredicate` |
| `EventExecutionSettings` | Per call | `PriorityGroupsConcurrencyMode`, `HandlersWithinSamePriorityConcurrencyMode`, `ParallelFaultMode` |
| `ConcurrencyMode`, `ParallelFaultMode` | Per call | Shared execution enums |

Module-level `*Options` (processors, stores) are compose-time and live outside this capability.

### Extension points

- Custom `HandlerPredicate` delegates for descriptor-based handler selection.
- `Items` dictionary for cross-handler context seeding without changing message contracts.
- Event flags (`ThrowIfNoHandlerFound`, `AutoRegisterUnregisteredMessageTypes`) for strictness and POCO publish ergonomics.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Commands.Abstractions` | `CommandMediationSettings` |
| `LiteBus.Queries.Abstractions` | `QueryMediationSettings` |
| `LiteBus.Events.Abstractions` | `EventMediationSettings`, execution settings |
| `LiteBus.Messaging.Abstractions` | `ParallelFaultMode`, `ConcurrencyMode` |

## Requires

- `mediator.commands` or `mediator.queries` or `mediator.events` (consumer module)
- `mediator.handler-filtering` (routing portion)
- `mediator.handler-priority` (event execution portion)

## Invariants

- Settings apply to one call only; they are not stored on the registry or module options.
- `ThrowIfNoHandlerFound` defaults to false for events.
- `AutoRegisterUnregisteredMessageTypes` defaults to false and is independent of throw-if-no-handler.
- Cancellation token remains a separate method parameter, not embedded in settings (API design rule).

## Non-goals

- Does not replace module-level `*Options` types (processor, store, host configuration).
- Does not configure DI lifetimes or handler registration.
- Does not serialize settings into durable envelope metadata (durable axis uses `*Metadata` on accept/enqueue items).

## Observability

No telemetry instruments or log categories for mediation settings usage.

**What to use instead**

- Log active tags and flags at the call site when debugging routing.
- Application metrics on `ThrowIfNoHandlerFound` throws and auto-register paths.

## Deep docs

- [Event Module](../../Event-Module.md) (execution table)
- [Handler Filtering](../../Handler-Filtering.md)
- [API Design](../../API-Design.md) (`*Settings` suffix rules)

## Test coverage

### Covered use cases

#### `EventModuleTests.mediating_event_with_no_handlers_should_not_throw_exception_when_ThrowIfNoHandlerFound_is_false`

- **Use case**: When `ThrowIfNoHandlerFound` is false and no handlers match, publish completes.
- **Test kind**: Unit
- **Description**: Event with no handlers; default `EventMediationSettings`.
- **Behavior**: Default event routing flags.
- **Expected outcome**: No exception.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_no_handlers_should_throw_exception_when_ThrowIfNoHandlerFound_is_true`

- **Use case**: When `ThrowIfNoHandlerFound` is true and no handlers exist, publish throws.
- **Test kind**: Unit
- **Description**: Strict handler presence check via settings.
- **Behavior**: `ThrowIfNoHandlerFound = true`.
- **Expected outcome**: `NoHandlerFoundException`.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_filtered_out_handlers_should_throw_exception_when_ThrowIfNoHandlerFound_is_true`

- **Use case**: When routing filters eliminate all handlers and throw-if-no-handler is true, publish throws.
- **Test kind**: Unit
- **Description**: Tag filter with no matches plus strict flag.
- **Behavior**: Tags plus `ThrowIfNoHandlerFound` interaction.
- **Expected outcome**: `NoHandlerFoundException`.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_items_in_settings_propagates_context_correctly`

- **Use case**: When `Items` are set on event settings, handlers read them from execution context.
- **Test kind**: Unit
- **Description**: `EventMediationSettings.Items` seeded at publish.
- **Behavior**: Settings `Items` seeding into context.
- **Expected outcome**: Context items visible in handlers.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `PlainMessageTests.Send_FakeCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When `AutoRegisterUnregisteredMessageTypes` is true, a plain POCO event publishes without prior registration.
- **Test kind**: Unit
- **Description**: Unregistered CLR type with auto-register enabled in settings.
- **Behavior**: Auto-register on first publish.
- **Expected outcome**: Three handlers run for unregistered CLR type.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`; test method name references command shape but exercises event auto-register.

#### `EventModuleTests.mediating_event_with_sequential_priority_groups_parallel_handlers_executes_same_priority_concurrently`

- **Use case**: When sequential priority groups and parallel within-group execution are configured, handlers follow that plan.
- **Test kind**: Unit
- **Description**: `EventExecutionSettings` with sequential groups and parallel within-group mode.
- **Behavior**: `EventExecutionSettings` concurrency configuration.
- **Expected outcome**: Concurrent same-priority execution observed.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `CommandModuleTests.mediating_an_command_with_specified_tag_goes_through_handlers_with_that_tag_and_handlers_without_any_tag_correctly`

- **Use case**: When a command is sent with routing tags via settings, only matching handlers run.
- **Test kind**: Unit
- **Description**: `CommandMediationSettings` with active routing tags.
- **Behavior**: Command routing tag filtering.
- **Expected outcome**: Filtered pipeline execution.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When `AutoRegisterUnregisteredMessageTypes` is false and an unregistered POCO is published, behavior is defined | Yes | Positive auto-register path tested; explicit failure without auto-register not asserted | Unit | Medium |
| When query `QueryMediationSettings` carries execution-style flags, only routing and items apply | Yes | Query settings lack event execution knobs; no test documents query-only shape | Unit | Low |

### Out-of-scope use cases

- Mediation settings do not replace module-level `*Options` (processors, stores, host configuration).
- Settings are not serialized into durable envelope metadata (durable axis uses `*Metadata` on accept/enqueue).
- Cancellation token remains a separate method parameter, not embedded in settings.
