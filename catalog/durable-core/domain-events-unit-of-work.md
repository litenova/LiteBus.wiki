# Domain events and unit of work

**ID:** `durable-core.domain-events-unit-of-work`  
**Maturity:** GA

## Summary

Map aggregate-level domain events to integration events and enqueue them through transactional outbox writes inside the same unit of work as domain persistence.

## What it does

The pattern collects domain events from changed aggregates during command handling, transforms them into integration contracts, and enqueues through `ITransactionalOutbox` before transaction commit. This keeps domain state and durable event records consistent under crash or rollback conditions.

## Public surface

### Consumer contracts

- **Application-level domain event interfaces** such as `IDomainEvent` and aggregate event buffers (`IHasDomainEvents`) are application-owned.
- **`ITransactionalOutbox` / `ITransactionalOutbox<TContext>`**: Durable event enqueue API inside command unit-of-work boundaries.
- **`OutboxEnqueueItem<TEvent>`** and `OutboxEnqueueMetadata`: Integration event payload plus durable metadata.

### Invocation

- Collect domain events from aggregate roots near commit boundaries.
- Map domain events to integration contracts.
- Enqueue mapped integration events through transactional outbox writer.
- Commit once through `SaveChangesAsync` or explicit transaction commit.

### Registration

- Register outbox module with storage and dispatch.
- Register contract names and versions for integration event types.
- Configure transactional outbox path (EF or PostgreSQL ambient/manual binding).

### Configuration

- Publication routing uses `OutboxEnqueueMetadata.Target`.
- Trace and tenant metadata can be propagated from command context onto enqueue metadata.
- Idempotency metadata can deduplicate repeated unit-of-work retries.

### Extension points

- Application-specific domain event collectors and mappers.
- Command pre/post handlers can own begin/commit orchestration for UoW lifecycle.
- Custom outbox dispatchers can shape publish behavior without changing UoW semantics.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Abstractions` | Transactional outbox API, enqueue contracts |
| `LiteBus.Outbox` | Outbox orchestration and processor path |
| `LiteBus.Outbox.Storage.*` | Durable outbox storage backends |
| Application project | Domain event contracts and mapping logic |

## Requires

- Transactional outbox writer in command handling flow.
- Domain transaction boundary owned by application unit of work.
- Contract registration for mapped integration event types.

## Invariants

- `IOutbox` is not a substitute for transactional writes inside a command UoW.
- Domain events are application concepts; LiteBus stores mapped integration contracts.
- Processor publication remains asynchronous and at-least-once.

## Non-goals

- Built-in aggregate event collection framework.
- Automatic domain-event-to-integration-event mapping generation.
- Synchronous publish in the request transaction.

## Observability

Observability follows outbox enqueue and processor signals; no dedicated "domain event" meter exists.

### Enqueue and processor signals

- **Metrics**: `litebus.outbox.queue.depth`, `litebus.outbox.processor.published`, `failed`, `dead_lettered`
- **When useful**: Validate mapping and enqueue throughput, plus downstream publication health

### Unit-of-work failures

- **Kind**: Transaction rollback exceptions
- **When emitted**: Domain or enqueue persistence conflicts before commit

## Deep docs

- [Domain events and unit of work](../../Domain-Events-and-Unit-of-Work.md)
- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)
- [Outbox](../../Outbox.md)

## Test coverage

### Consolidated test projects

- `LiteBus.Outbox.UnitTests`
- `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`
- `LiteBus.Storage.IntegrationTests`
- `LiteBus.Durable.IntegrationTests`

### Covered use cases

- Transactional outbox enqueue succeeds in the same commit boundary as domain writes.
- Outbox processor later publishes stored events through configured dispatcher.
- Failure scenarios preserve atomic rollback behavior for transactional writes.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Full sample with explicit domain-event collector and mapper class | Yes | Pattern is documented but not represented as one canonical sample fixture | Integration | Medium |

### Out-of-scope use cases

- Automatic domain event extraction from all ORMs without application code.
# Domain events and unit of work

**ID:** `durable-core.domain-events-unit-of-work`  
**Maturity:** GA

## Summary

Collect domain facts on aggregates during command handling, then map and enqueue integration events at the transaction boundary so publication aligns with persisted state.

## What it does

Aggregates implement `IHasDomainEvents` and record `IDomainEvent` instances during business logic. Application code drains events near commit, maps them to integration contracts, and enqueues through the transactional outbox when publication must survive process failure. In-process reactions can use `IEventMediator.PublishAsync` after commit when durability is not required.

## Public surface

### Consumer contracts

- **`IHasDomainEvents` / `AggregateRoot`**: Domain-side event collection on aggregates; application-owned types, not LiteBus-specific.
- **`IDomainEvent`**: In-process domain fact marker; stays in the domain layer until mapped to an integration contract.
- **`ITransactionalOutbox` / `ITransactionalOutbox<TContext>`**: Durable enqueue that commits with aggregate persistence (transactional-writes capability).
- **`OutboxEnqueueItem<TIntegrationEvent>`**: Integration event payload plus metadata for cross-process publication.
- **`IEventMediator`**: In-process fan-out after commit when durability is not required.

### Invocation

- **Collect during handler**: Aggregate methods call `AddDomainEvent` while mutating state inside a command handler.
- **Drain at boundary**: Application code (often a post-handler or UoW commit hook) reads `GetDomainEvents()`, maps each domain event to an integration contract, and calls `ITransactionalOutbox.EnqueueAsync(OutboxEnqueueItem.From(...))`.
- **Commit atomically**: Single `SaveChangesAsync` or PostgreSQL commit persists aggregate changes and staged outbox rows together.
- **In-process after commit**: `IEventMediator.PublishAsync` for projections or local reactions that do not require outbox durability.

### Registration

- **Outbox module**: `AddOutboxModule()` with storage, processor, and dispatch when integration events leave the process.
- **Transactional writer**: EF `ITransactionalOutbox<TContext>` or PostgreSQL transactional outbox registered for UoW-aligned enqueue.
- **Command pipeline hooks**: Application registers `ICommandPreHandler` / `ICommandPostHandler` for transaction open, drain, and commit orchestration.

### Configuration

- **Outbox metadata per integration event**: Identity, idempotency, trace, tenant, and publication target on `OutboxEnqueueItem` at drain time.
- **Processor and dispatch**: Background publication configured on outbox module builder (outbox-processor capability); not part of domain event collection.

### Extension points

- **Mapping**: Application owns domain-event-to-integration-contract mapping; LiteBus does not auto-map.
- **UoW hooks**: Application-owned pre/post handlers coordinate transaction scope and event drain.
- **In-process path**: `IEventMediator` and event handlers for same-process reactions without outbox storage.

## Packages

| Package | Role |
| --- | --- |
| Application layer | Domain types (`IDomainEvent`, aggregates) |
| `LiteBus.Outbox.Abstractions` | Transactional enqueue |
| `LiteBus.Commands` | Command pipeline hooks |
| `LiteBus.Events` | In-process event mediator |

## Requires

- Outbox module with storage and processor when integration events leave the process
- Transactional writer when enqueue must commit with aggregate persistence
- Idempotent event handlers when retries or durability apply

## Invariants

- Command handlers may change state; query handlers must not write or publish
- Do not use `IOutbox` inside a handler that already holds an open domain transaction
- Domain events stay in-process until mapped to integration contracts for outbox storage
- POCO events are supported; aggregates need not reference LiteBus types

## Non-goals

- Automatic domain-event-to-outbox mapping (application owns mapping)
- Distributed saga compensation (see Saga extension)
- Event sourcing storage (application concern)

## Observability

Domain event collection has no LiteBus-specific telemetry. Integration events become visible through outbox metrics only after transactional commit.

### `litebus.outbox.queue.depth`

- **Kind**: Observable gauge (`LiteBusOutboxTelemetry.QueueDepthInstrumentName`)
- **When emitted**: After UoW commit; staged-but-uncommitted integration events do not appear until SaveChanges or PostgreSQL commit succeeds
- **Tags/dimensions**: `litebus.outbox.status` (`LiteBusOutboxTelemetry.QueueStatusAttributeName`); newly committed events appear under `Pending`
- **How to enable**: `AddLiteBusOutboxMetrics()` from `LiteBus.Outbox.Extensions.OpenTelemetry`
- **Operational note**: Compare pending depth growth to command commit rate; divergence may indicate drain omitted at UoW boundary or processor lag after successful commits

### `litebus.outbox.processor.published`

- **Kind**: Counter
- **When emitted**: After outbox processor publishes drained integration events to dispatcher
- **Tags/dimensions**: None
- **How to enable**: `AddLiteBusOutboxMetrics()`
- **Operational note**: Confirms integration events reached dispatch path post-commit; does not reflect in-process `IEventMediator` reactions

### Domain event collection

- **Kind**: None (application concern)
- **When emitted**: N/A
- **Tags/dimensions**: N/A
- **How to enable**: Application logging or custom metrics on aggregate drain if needed
- **Operational note**: Unmapped domain events never reach outbox depth; monitor application drain logic separately

## Deep docs

- [Domain events and unit of work](../../Domain-Events-and-Unit-of-Work.md)
- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)
- [Event module](../../Event-Module.md)

## Test coverage

### Covered use cases

#### `EfCoreOutboxTransactionalIntegrationTests.UseExistingDbContext_ShouldCommitDomainAndOutboxTogether`

- **Use case**: Domain change and outbox commit atomically (EF)
- **Test kind**: Integration
- **Description**: Handler saves aggregate and enqueues integration event on shared DbContext
- **Behavior**: Single SaveChanges commits domain and outbox rows
- **Expected outcome**: Single commit persists both
- **Remarks**: Pattern proxy for UoW + outbox

#### `EfCoreOutboxTransactionalIntegrationTests.UseExistingDbContext_ShouldRollbackDomainAndOutboxTogether`

- **Use case**: Domain change and outbox rollback atomically (EF)
- **Test kind**: Integration
- **Description**: Failed SaveChanges after aggregate mutation and outbox enqueue
- **Behavior**: Transaction abort on shared DbContext
- **Expected outcome**: Neither domain nor outbox row
- **Remarks**:

#### `PostgreSqlOutboxTransactionalIntegrationTests.UseExistingConnection_ShouldCommitDomainAndOutboxTogether`

- **Use case**: PostgreSQL domain + outbox same transaction
- **Test kind**: Integration
- **Description**: Non-EF transactional path with domain persistence
- **Behavior**: Shared PostgreSQL transaction commit
- **Expected outcome**: Both committed
- **Remarks**:

#### `InProcessOutboxDispatcherTests.ProcessPendingAsync_ShouldPublishThroughInProcessOutboxDispatcherAndMarkPublished`

- **Use case**: In-process event publish after outbox processor
- **Test kind**: Unit
- **Description**: Processor publishes to in-process event mediator
- **Behavior**: Outbox processor pass with in-process dispatcher
- **Expected outcome**: Handlers invoked post-commit path
- **Remarks**: In-process integration events

#### `EfCoreOutboxProcessorEndToEndTests.ProcessPendingAsync_ShouldPublishEventThroughEfCoreStore`

- **Use case**: Outbox E2E event handler receives integration event
- **Test kind**: Integration
- **Description**: Full enqueue, processor, and handler chain on EF store
- **Behavior**: Enqueue integration event, run processor, assert handler side effect
- **Expected outcome**: Event recorded by handler
- **Remarks**:

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `IHasDomainEvents` drain and map to outbox in one handler | Yes | No test with explicit aggregate + domain event collector | Unit | Medium |
| Pre-handler opens transaction; post-handler commits after outbox enqueue | Yes | Pattern in docs/samples only | Integration | Low |
| After-commit in-process projection via mediator | Yes | No dedicated domain-event-to-projection test | Unit | Low |
| Automatic domain-event-to-outbox mapping | No (by design) | Application-owned | — | — |

### Out-of-scope use cases

- Event sourcing storage
- Distributed saga compensation (Saga extension)
- Automatic mapping from `IDomainEvent` to integration contracts
