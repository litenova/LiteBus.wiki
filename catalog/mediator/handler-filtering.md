# Handler filtering

**ID**: `mediator.handler-filtering`  
**Name**: Handler filtering  
**Maturity**: GA  
**Summary**: Selects which registered handlers run for a specific mediation call using tags and optional predicates.

## What it does

Handlers declare static tags with `[HandlerTag("name")]` or `[HandlerTags("a", "b")]`. At call time, mediation settings supply active tags. Untagged handlers always run. Tagged handlers run only when at least one of their tags matches an active tag (OR logic between handler tags; OR logic between supplied tags).

After tag filtering, an optional `HandlerPredicate` on routing settings refines the candidate set using `IHandlerDescriptor` metadata (handler type, message type, priority, tags). Tags and predicates compose: tags first, then predicate.

Commands and queries expose routing through `CommandRoutingSettings` and `QueryRoutingSettings`. Events use `EventRoutingSettings` with the same semantics. Extension methods accept a single tag string for convenience.

## Public surface

### Consumer contracts

- **`[HandlerTag]`**, **`[HandlerTags]`** — declarative metadata on handler classes. Apply when a handler should run only for tagged mediation calls.

### Invocation

Set active tags and optional predicate on per-call routing settings, or use extension-method tag overloads:

- **`CommandRoutingSettings.Tags`**, **`HandlerPredicate`**
- **`QueryRoutingSettings.Tags`**, **`HandlerPredicate`**
- **`EventRoutingSettings.Tags`**, **`HandlerPredicate`**
- **`CommandMediatorExtensions.SendAsync(..., string tag)`** and query/event analogs

### Registration

Tags are discovered at compose time via handler registration. No separate tag registry.

### Configuration

Routing settings are per-call (see `mediator.mediation-settings`). Empty tag collection means no tag filter. Predicate defaults to `_ => true`.

### Extension points

- **`HandlerPredicate`** — `Func<IHandlerDescriptor, bool>` for descriptor-based filtering beyond tags.
- **`IHandlerDescriptor`** — predicate input exposing handler type, message type, priority, and tags.
- Active tags surface on **`IExecutionContext.Tags`** during the call.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | Tag attributes, `IHandlerDescriptor` |
| `LiteBus.Commands.Abstractions`, `LiteBus.Queries.Abstractions`, `LiteBus.Events.Abstractions` | Routing settings per module |

## Requires

- `mediator.handler-pipeline`
- `mediator.mediation-settings`

## Invariants

- Untagged handlers are universal: they participate regardless of active tags.
- Empty tag collection in settings means no tag filter (all handlers considered before predicate).
- Predicate default accepts all descriptors (`_ => true`).
- Active tags are visible on `IExecutionContext.Tags` during the call.
- Analyzer LB1011 warns when a handler tag is never referenced by mediation tag filters in the compilation.

## Non-goals

- Does not filter main handler resolution for commands or queries by tag (tags affect pipeline handlers; main handler is always the single registered handler unless predicate excludes it from pipeline stages).
- Does not provide per-handler enable/disable flags without tags or custom predicates.
- Does not hot-reload tag definitions at runtime (attributes are compile-time).

## Observability

**Compile-time diagnostic** (package `LiteBus.Analyzers`)

| ID | Kind | When emitted | Tags / dimensions | How to enable | Operational note |
| --- | --- | --- | --- | --- | --- |
| LB1011 | Analyzer warning | Handler tag attribute never referenced in routing settings or extension tag overloads | Tag name, handler type | Reference `LiteBus.Analyzers` | Remove dead tags or wire call-site filters |

No runtime counters for filtered versus skipped handlers.

**What to use instead**

- Log active tags at the mediator call site.
- Count executed handlers in test fixtures or application wrappers.

## Deep docs

- [Handler Filtering](../../Handler-Filtering.md)
- [Analyzers](../../Analyzers.md) (LB1011)

## Test coverage

### Covered use cases

#### `CommandModuleTests.mediating_an_command_with_specified_tag_goes_through_handlers_with_that_tag_and_handlers_without_any_tag_correctly`

- **Use case**: When a command is sent with one active tag, untagged handlers and matching tagged handlers run.
- **Test kind**: Unit
- **Description**: Command fixture with tagged and untagged pipeline handlers.
- **Behavior**: Command routing tags via settings.
- **Expected outcome**: Only universal and matching tagged pipeline handlers execute.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `QueryModuleTests.mediating_an_query_with_specified_tag_goes_through_handlers_with_that_tag_and_handlers_without_any_tag_correctly`

- **Use case**: When a query is sent with one active tag, untagged and matching tagged handlers run.
- **Test kind**: Unit
- **Description**: Query fixture with tag-filtered handlers.
- **Behavior**: Query routing tags.
- **Expected outcome**: Filtered handler chain matches tag rules.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_specified_tag_goes_through_handlers_with_that_tag_and_handlers_without_any_tag_correctly`

- **Use case**: When an event is published with one tag, untagged and matching tagged handlers run.
- **Test kind**: Unit
- **Description**: Event fixture with tagged handlers.
- **Behavior**: Event routing tags.
- **Expected outcome**: Tagged and untagged handlers selected correctly.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_multiple_tags_executes_handlers_matching_any_tag`

- **Use case**: When multiple active tags are supplied, handlers matching any tag run.
- **Test kind**: Unit
- **Description**: Event settings with multiple routing tags.
- **Behavior**: OR semantics across supplied tags.
- **Expected outcome**: Union of matching handlers executes.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_handler_predicate_filter_executes_only_matching_handlers`

- **Use case**: When a handler predicate is set, only descriptors satisfying the predicate run.
- **Test kind**: Unit
- **Description**: `HandlerPredicate` on event routing settings.
- **Behavior**: Descriptor predicate filtering.
- **Expected outcome**: Non-matching handlers skipped.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `PredicateFilteringTests.Publish_Event_WithPredicate_ShouldExecuteOnlyMatchingHandlers`

- **Use case**: When a predicate filters plain POCO events, only matching handlers run.
- **Test kind**: Unit
- **Description**: Auto-registered event type with predicate on routing settings.
- **Behavior**: Predicate on auto-registered event type.
- **Expected outcome**: Single matching handler executes.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `OrphanHandlerTagAnalyzerTests.OrphanHandlerTag_ShouldReportWhenTagIsNotReferenced`

- **Use case**: When a handler tag is never referenced by any call site, the orphan-tag analyzer warns.
- **Test kind**: Analyzer
- **Description**: Handler with tag not used in any routing settings in compilation.
- **Behavior**: LB1011 orphan tag detection.
- **Expected outcome**: Diagnostic on unused tag.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

#### `OrphanHandlerTagAnalyzerTests.OrphanHandlerTag_ShouldNotReportWhenTagIsReferenced`

- **Use case**: When a tag is referenced in command routing settings, no orphan warning is emitted.
- **Test kind**: Analyzer
- **Description**: Handler tag referenced in command mediation routing.
- **Behavior**: LB1011 negative path for commands.
- **Expected outcome**: No diagnostic.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When a command `HandlerPredicate` excludes pipeline handlers, only the remaining stages run | Yes | `MediationCorrectnessTests.Query_CommandHandlerPredicate_ShouldFilterHandlers` covers queries; no command-module-local predicate test | Unit | Low |
| When extension-method single-tag overloads are used, filtering matches explicit routing settings | Yes | Analyzer tests reference extension tags; runtime equivalence not asserted end-to-end | Unit | Low |
| When an event handler predicate combines with tags, both filters apply in sequence | Yes | Tag and predicate tested separately; combined composition not isolated | Unit | Medium |

### Out-of-scope use cases

- Tags do not replace main-handler resolution rules for commands and queries (one main handler remains).
- No per-handler enable/disable flags without tags or custom predicates.
- Tag definitions are compile-time attributes; no hot reload at runtime.
