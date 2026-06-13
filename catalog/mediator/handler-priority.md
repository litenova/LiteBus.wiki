# Handler priority

**ID**: `mediator.handler-priority`  
**Name**: Handler priority  
**Maturity**: GA  
**Summary**: Orders handlers within a pipeline stage using ascending numeric priority values.

## What it does

Apply `[HandlerPriority(n)]` to handler classes. Lower numbers run first. Default priority is `0` when the attribute is omitted. Handlers sharing the same priority are ordered by registration order when execution is sequential; parallel event execution does not guarantee within-group order.

For events, equal priority values form a priority group. `EventExecutionSettings` controls whether groups run sequentially (default) or in parallel, and whether handlers inside a group run sequentially or in parallel. Sequential groups enable phased processing (persist at priority 1, notify at priority 2).

Priority orders handlers within a stage; it does not reorder the four pipeline stages themselves.

## Public surface

### Consumer contracts

No interfaces to implement. Priority is declarative metadata on handler classes.

### Invocation

Priority is evaluated automatically when mediators run pipeline stages. No per-call priority override exists outside `EventExecutionSettings` concurrency modes.

### Registration

Apply **`[HandlerPriority(int priority)]`** on handler classes at compile time. Discovered via `Register` or `RegisterFromAssembly`. Open generic definitions propagate priority to every closed instance.

### Configuration

- **`EventExecutionSettings.PriorityGroupsConcurrencyMode`** — per-call: sequential (default) or parallel across priority groups.
- **`EventExecutionSettings.HandlersWithinSamePriorityConcurrencyMode`** — per-call: sequential or parallel within one priority value.
- **`IHandlerDescriptor.Priority`** — runtime metadata exposed to `HandlerPredicate` filters; not a configuration type.

### Extension points

- Phased event processing by assigning different priority values to handler groups.
- Predicate filters can read `IHandlerDescriptor.Priority` for advanced routing.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | `HandlerPriorityAttribute`, `ConcurrencyMode`, `ParallelFaultMode` |
| `LiteBus.Events.Abstractions` | Event execution settings |

## Requires

- `mediator.handler-pipeline`
- `mediator.events` (for priority group concurrency semantics)

## Invariants

- Lower priority number means earlier execution within the same stage and bucket (direct or indirect).
- `[HandlerOrder]` from LiteBus v3 and earlier is replaced by `[HandlerPriority]` (v4+).
- Parallel priority groups remove cross-group ordering guarantees.
- Sequential pipeline stages always stop at the first unhandled fault regardless of `ParallelFaultMode`.

## Non-goals

- Does not prioritize main handlers against each other for commands or queries (only one main handler exists).
- Does not provide dynamic priority changes at runtime (compile-time attribute only).
- Does not integrate with OS thread priority.

## Observability

No telemetry for priority ordering or concurrency mode selection.

**What to use instead**

- Execution trace fixtures (as in event module tests) that record handler order.
- Application logging at handler entry with priority value from custom base classes.

## Deep docs

- [Handler Priority](../../Handler-Priority.md)
- [Event Module](../../Event-Module.md) (concurrency decision table)

## Test coverage

### Covered use cases

#### `EventModuleTests.mediating_event_with_priority_handlers_executes_in_correct_order`

- **Use case**: When event handlers declare different priorities, lower values run first within the stage.
- **Test kind**: Unit
- **Description**: Event handlers with distinct `[HandlerPriority]` values.
- **Behavior**: Ascending priority ordering on events.
- **Expected outcome**: Handler order matches priority values.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_sequential_priority_groups_sequential_handlers_maintains_strict_order`

- **Use case**: When priority groups are sequential and handlers within a group are sequential, strict global order is preserved.
- **Test kind**: Unit
- **Description**: Default sequential concurrency for groups and within-group.
- **Behavior**: Sequential groups and within-group mode.
- **Expected outcome**: Total order matches priority and registration.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_sequential_priority_groups_parallel_handlers_executes_same_priority_concurrently`

- **Use case**: When groups are sequential but handlers within a group are parallel, same-priority handlers run concurrently.
- **Test kind**: Unit
- **Description**: Within-group `Parallel` concurrency mode.
- **Behavior**: Same-priority parallel execution.
- **Expected outcome**: Same-priority handlers overlap in time.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_parallel_priority_groups_executes_all_handlers_concurrently`

- **Use case**: When priority groups run in parallel, all groups start without cross-group ordering.
- **Test kind**: Unit
- **Description**: `PriorityGroupsConcurrencyMode.Parallel`.
- **Behavior**: Parallel priority groups.
- **Expected outcome**: Cross-group order not guaranteed.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `EventModuleTests.mediating_event_with_all_parallel_executes_all_handlers_concurrently`

- **Use case**: When both groups and within-group execution are parallel, all handlers may run concurrently.
- **Test kind**: Unit
- **Description**: Full parallel event execution settings.
- **Behavior**: Maximum concurrency path.
- **Expected outcome**: All handlers may overlap in time.
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`.

#### `CommandModuleTests.Send_CreateProductCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When command pre and post handlers are registered, pipeline fixtures reflect stable stage ordering.
- **Test kind**: Unit
- **Description**: Command fixture with priority attributes on pipeline handlers.
- **Behavior**: Pre/main/post ordering for commands.
- **Expected outcome**: Six handlers in documented sequence.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`; priority attributes on fixture handlers.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When two pipeline handlers share priority zero, registration order breaks ties under sequential execution | Yes | Documented invariant; no test asserts tie-break explicitly | Unit | Low |
| When `ParallelFaultMode` is set on event execution settings, fault aggregation follows the configured mode | Yes | Parallel timing tests exist; fault-mode matrix not covered | Unit | Medium |
| When `[HandlerPriority]` differs on command pre-handlers, lower priority runs first | Yes | CreateProduct chain implies order; priorities not varied in a dedicated test | Unit | Low |

### Out-of-scope use cases

- Priority does not order main handlers against each other for commands or queries (only one main handler exists).
- No runtime priority changes; `[HandlerPriority]` is compile-time only.
- No integration with OS thread priority.
