# Outbox enqueue

**ID:** `durable-core.outbox-enqueue`  
**Maturity:** GA

## Summary

Accept integration events into durable outbox storage for later publication by a processor, returning a storage receipt instead of a broker acknowledgment.

## What it does

`IOutbox` resolves the runtime event contract, serializes payload plus metadata, and appends an `OutboxEnvelope` to storage. The enqueue call commits durability only. `PipelinedOutboxProcessor` performs publication later through the registered dispatcher. Batch enqueue writes multiple rows in one store round trip.

## Public surface

### Consumer contracts

- **`IOutbox`**: Primary non-transactional writer used at API edges, integration boundaries, and tooling.
- **`OutboxEnqueueItem<TEvent>` / `OutboxEnqueueItem`**: Command input carrying payload plus `OutboxEnqueueMetadata`.
- **`OutboxEnqueueMetadata`**: Identity, idempotency, visibility, trace, tenant, and publication target variants.
- **`OutboxReceipt<TEvent>` / `OutboxReceipt`**: Storage receipt with message id, contract reference, enqueue time, and trace metadata.

### Invocation

- **`EnqueueAsync<TEvent>(OutboxEnqueueItem<TEvent>, CancellationToken)`**: Typed enqueue with full metadata.
- **`EnqueueAsync<TEvent>(TEvent, CancellationToken)`**: Body-only helper equivalent to `OutboxEnqueueItem<TEvent>.From(message)`.
- **`EnqueueAsync(OutboxEnqueueItem, CancellationToken)`**: Runtime-type enqueue for heterogeneous payloads.
- **`EnqueueBatchAsync<TEvent>(IReadOnlyList<OutboxEnqueueItem<TEvent>>, CancellationToken)`** and **`EnqueueBatchAsync(IReadOnlyList<OutboxEnqueueItem>, CancellationToken)`**: Batch enqueue.
- Helper factories include `ScheduledAt`, `ScheduledAfter`, `WithIdempotency`, `WithIdentity`, and `WithTopic`.

### Registration

- Register outbox through `AddOutboxModule(...)`.
- Add storage via one `Use*Storage()` call.
- Register message contracts via `outbox.Contracts.Register<TEvent>(name, version)` or `RegisterFromAssembly`.
- Add one dispatcher via `Use*Dispatch()` when processor execution is required.

### Configuration

- Per-call metadata lives on `OutboxEnqueueMetadata`, not in module options.
- Compose-time options live on `OutboxProcessorOptions` and storage/dispatch module options.
- Optional payload protection uses `UsePayloadEncryption(IPayloadEncryptor)`.

### Extension points

- Custom stores implement `IOutboxStore`.
- Custom dispatchers implement `IOutboxDispatcher` and register through outbox dispatcher modules.
- `ITransactionalOutbox` supports same-transaction domain plus outbox writes (see `transactional-writes`).

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Abstractions` | `IOutbox`, enqueue items and metadata, receipts |
| `LiteBus.Outbox` | Default outbox writer implementation |
| `LiteBus.Outbox.Storage.*` | Durable persistence adapters |
| `LiteBus.Messaging.Abstractions` | Shared metadata value objects |

## Requires

- `AddOutboxModule` plus one `Use*Storage()` registration.
- Contract registration for each stored event type.
- Processor and dispatcher registration if publication is required.

## Invariants

- Contract lookup always uses runtime message type (`event.GetType()`).
- Receipts confirm persistence only, not publication success.
- Open generic message contracts are rejected.
- Non-transactional `IOutbox` commits immediately using the singleton store path.

## Non-goals

- Synchronous enqueue-and-publish API.
- Exactly-once publication guarantees.
- Multi-dispatcher registration on one outbox builder.

## Observability

No enqueue-specific counter exists. Enqueue visibility is inferred from queue depth and writer exceptions.

### `litebus.outbox.queue.depth`

- **Kind**: Observable gauge (`LiteBusOutboxTelemetry.QueueDepthInstrumentName`)
- **When emitted**: Diagnostics scrape grouped by status
- **Tags**: `litebus.outbox.status`
- **Enablement**: `AddLiteBusOutboxMetrics()`

### Writer failures

- **Kind**: Exception + logs
- **When emitted**: Contract resolution failures, store errors, strict idempotency conflicts
- **Operational note**: Alert on sustained enqueue exception rates at application boundaries

## Deep docs

- [Outbox](../../Outbox.md)
- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)
- [Domain events and unit of work](../../Domain-Events-and-Unit-of-Work.md)

## Test coverage

### Consolidated test projects

- `LiteBus.Outbox.UnitTests`
- `LiteBus.Outbox.Storage.InMemory.UnitTests`
- `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`
- `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`
- `LiteBus.Storage.IntegrationTests`
- `LiteBus.Durable.IntegrationTests`

### Covered use cases

- Typed and untyped enqueue paths persist expected contract and metadata.
- Batch enqueue preserves item order and result mapping.
- Duplicate idempotency key and message id return existing rows on non-transactional stores.
- Deferred visibility metadata persists and delays processor leasing.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| High-volume enqueue latency profiling with encryption | Yes | Functional coverage exists; no perf benchmark in this catalog | Manual/CI-only | Low |

### Out-of-scope use cases

- Immediate broker acknowledgment from enqueue calls.
# Outbox enqueue

**ID:** `durable-core.outbox-enqueue`  
**Maturity:** GA

## Summary

Enqueue integration events and other registered message types into durable storage for later publication, returning a receipt instead of publishing immediately.

## What it does

`IOutbox` serializes the event, resolves contract metadata, and appends an `OutboxEnvelope`. Publication happens later when `PipelinedOutboxProcessor` leases the row and calls `IOutboxDispatcher`. Batch enqueue stores multiple envelopes in one round trip with parallel serialization inside the envelope factory.

## Public surface

### Consumer contracts

- **`IOutbox`**: Application-facing writer for enqueue operations. Inject at command handlers, domain-event drains, or tools that need immediate store commit.
- **`OutboxEnqueueItem<TEvent>` / `OutboxEnqueueItem`**: Command input carrying payload plus `OutboxEnqueueMetadata`. Use the untyped variant when the runtime type varies in a batch.
- **`OutboxEnqueueMetadata`**: Per-message identity, idempotency, visibility, trace, tenant, and publication target variants. Start from `OutboxEnqueueMetadata.Immediate` and compose with `with`.
- **`OutboxReceipt`**: Enqueue result confirming storage. Not a publish acknowledgment.
- **`PublicationTarget`**: Routing metadata (topic, exchange, or default) stored on the envelope for dispatch.

### Invocation

- **`EnqueueAsync<TEvent>(OutboxEnqueueItem<TEvent>, CancellationToken)`**: Primary typed enqueue with full metadata.
- **`EnqueueAsync<TEvent>(TEvent, CancellationToken)`**: Body-only sugar equivalent to `OutboxEnqueueItem<T>.From(message)`.
- **`EnqueueAsync(OutboxEnqueueItem, CancellationToken)`**: Runtime-type enqueue for heterogeneous payloads; contract lookup uses `event.GetType()`.
- **`EnqueueBatchAsync(IReadOnlyList<OutboxEnqueueItem>, CancellationToken)`**: Batch enqueue in one store round trip (homogeneous or heterogeneous).
- **`OutboxEnqueueItem<T>.From(message)`**: Static factory for body-only construction.

Typical call sites: command post-handlers draining domain events, application services publishing integration events, operational replay tools.

### Registration

- **`AddOutboxModule()`** with **`Use*Storage()`** registered inside the same outbox module builder (required before first enqueue).
- **`Contracts.Register<TEvent>(name, version)`** or **`RegisterFromAssembly`** for each stored event type.
- Default **`IOutbox`** registers as singleton against the non-transactional store.

### Configuration

- Per-call: metadata on **`OutboxEnqueueItem`** (`MessageIdentity`, `Idempotency`, `MessageVisibility`, trace, `TenantScope`, `PublicationTarget`).
- Compose-time: storage adapter options on the outbox builder (see durable-storage capability); not mixed into enqueue item metadata.

### Extension points

- Custom storage implements **`IOutboxStore`** append role (storage axis).
- For domain-transaction alignment use **`ITransactionalOutbox`** or **`ITransactionalOutbox<TContext>`** instead of **`IOutbox`** (transactional-writes capability).
- **`IOutboxEnvelopeFactory`** controls serialization and field mapping inside the writer pipeline.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Abstractions` | `IOutbox`, `OutboxEnqueueItem`, `OutboxReceipt`, `PublicationTarget` |
| `LiteBus.Outbox` | Default `Outbox` writer |
| `LiteBus.Outbox.Storage.*` | Persistence (required at runtime) |

## Requires

- `AddOutboxModule` with `Use*Storage` inside the same builder
- Contract registration for each stored event type
- Exactly one `IOutboxDispatcher` when the processor is enabled

## Invariants

- Contract lookup uses `event.GetType()` for each instance
- Default `IOutbox` commits immediately (separate from open domain transactions)
- Do not call `IEventMediator.PublishAsync` for cross-process notifications that must survive crash or commit with domain state

## Non-goals

- Immediate in-process fan-out (use `IEventMediator.PublishAsync`)
- Two-phase broker acknowledgment before terminal persist (not shipped in v6)
- Guaranteed exactly-once publication to downstream consumers

## Observability

No dedicated enqueue counter. Writer failures surface as store or contract-resolution exceptions. Committed rows appear in queue depth after the next observable scrape.

### `litebus.outbox.queue.depth`

- **Kind**: Observable gauge (`LiteBusOutboxTelemetry.QueueDepthInstrumentName`)
- **When emitted**: Periodic observation (10-second cache) after processor registration reads `IOutboxDiagnosticsStore`
- **Tags/dimensions**: `litebus.outbox.status` (`LiteBusOutboxTelemetry.QueueStatusAttributeName`) groups `Pending`, `Publishing`, `Published`, `Failed`, `DeadLettered`
- **How to enable**: `AddLiteBusOutboxMetrics()` from `LiteBus.Outbox.Extensions.OpenTelemetry`
- **Operational note**: Rising `Pending` depth after enqueue bursts signals processor lag; enqueue itself does not increment a counter

### `litebus.outbox.processor.published`

- **Kind**: Counter (internal name; not on public telemetry type)
- **When emitted**: After a processor pass marks one or more rows published
- **Tags/dimensions**: None on the counter; pass-level activity may carry envelope context
- **How to enable**: `AddLiteBusOutboxMetrics()` subscribes meter `LiteBus.Outbox` (`LiteBusOutboxTelemetry.MeterName`)
- **Operational note**: Compare published rate to enqueue rate (via pending depth delta) to detect publication backlog

### `litebus.outbox.processor.failed`

- **Kind**: Counter
- **When emitted**: After dispatch throws and the row is scheduled for retry with updated `visible_after`
- **Tags/dimensions**: None
- **How to enable**: `AddLiteBusOutboxMetrics()`
- **Operational note**: Sustained failures often indicate broker or dispatcher misconfiguration, not writer errors

### `litebus.outbox.processor.dead_lettered`

- **Kind**: Counter
- **When emitted**: When retry attempts exceed `MaxAttempts` and the row moves to dead-letter status
- **Tags/dimensions**: None
- **How to enable**: `AddLiteBusOutboxMetrics()`
- **Operational note**: Dead-letter growth after successful enqueue means downstream dispatch or handler failure, not enqueue rejection

## Deep docs

- [Outbox](../../Outbox.md)
- [Domain events and unit of work](../../Domain-Events-and-Unit-of-Work.md)

## Test coverage

### Covered use cases

#### `OutboxTests.OutboxWriter_ShouldStoreEventWithExplicitMessageId`

- **Use case**: Enqueue with explicit message id
- **Test kind**: Unit
- **Description**: In-memory outbox module with registered contract
- **Behavior**: `MessageIdentity.Supplied` on enqueue item
- **Expected outcome**: Row stored with supplied id
- **Remarks**:

#### `OutboxProcessorEdgeCaseTests.AddAsync_WhenDuplicateMessageId_ShouldReturnExistingEnvelope`

- **Use case**: Duplicate message id returns existing envelope
- **Test kind**: Unit
- **Description**: Retry enqueue with same supplied message id
- **Behavior**: Second enqueue with duplicate id
- **Expected outcome**: Existing row returned
- **Remarks**:

#### `OutboxProcessorEdgeCaseTests.AddAsync_WhenMessageIdOmitted_ShouldGenerateId`

- **Use case**: Generated message id when omitted
- **Test kind**: Unit
- **Description**: Enqueue with default identity metadata
- **Behavior**: `MessageIdentity.Generated` path
- **Expected outcome**: New guid assigned
- **Remarks**:

#### `OutboxProcessorEdgeCaseTests.AddAsync_WhenContractNotRegistered_ShouldThrowMessageContractNotRegisteredException`

- **Use case**: Enqueue rejects unregistered contract
- **Test kind**: Unit
- **Description**: Enqueue of unregistered event type
- **Behavior**: Missing contract registration
- **Expected outcome**: Typed exception
- **Remarks**:

#### `OutboxTests.AddAsync_ShouldPersistVisibleAfterFromOptions`

- **Use case**: Enqueue persists visibility metadata
- **Test kind**: Unit
- **Description**: Enqueue with deferred publication metadata
- **Behavior**: `MessageVisibility.At` or `After` on metadata
- **Expected outcome**: `visible_after` set
- **Remarks**:

#### `OutboxTests.EnqueueBatchAsync_ShouldStoreAllEventsWithRuntimeTypes`

- **Use case**: Batch enqueue with runtime types
- **Test kind**: Unit
- **Description**: Heterogeneous batch of event types
- **Behavior**: `EnqueueBatchAsync` with mixed items
- **Expected outcome**: All rows stored with correct contracts
- **Remarks**:

#### `OutboxEnvelopeFactoryTests.CreateAsync_should_match_outbox_writer_fields`

- **Use case**: Envelope factory matches writer fields
- **Test kind**: Unit
- **Description**: Factory output compared to writer-produced envelope
- **Behavior**: `CreateAsync` on envelope factory
- **Expected outcome**: Fields aligned
- **Remarks**:

#### `OutboxTests.Register_ShouldRejectOpenGenericDurableContracts`

- **Use case**: Open generic contract registration rejected
- **Test kind**: Unit
- **Description**: Module builder register open generic
- **Behavior**: `Contracts.Register` with open generic type
- **Expected outcome**: Configuration exception
- **Remarks**:

#### `OutboxStoreContractTests.AddAsync_ShouldReturnExistingMessageForDuplicateIdempotencyKey`

- **Use case**: Store duplicate idempotency key dedup
- **Test kind**: Contract
- **Description**: Store-level append dedup (shared contract suite across backends)
- **Behavior**: Insert dedup on tenant-scoped idempotency key
- **Expected outcome**: Existing envelope
- **Remarks**: Shared contract suite

#### `OutboxStoreContractTests.AddAsync_ShouldPersistTopicMetadataAndVisibleAfter`

- **Use case**: Store persists topic and visibility
- **Test kind**: Contract
- **Description**: Publication target and visibility metadata at store layer
- **Behavior**: Enqueue with topic and `visible_after`
- **Expected outcome**: Columns populated
- **Remarks**:

#### `TransactionalOutboxEnqueueTests.EnqueueAsync_should_stage_envelope_with_contract_and_metadata`

- **Use case**: EF transactional enqueue stages envelope
- **Test kind**: Unit
- **Description**: Shared DbContext transactional writer
- **Behavior**: `ITransactionalOutbox<TContext>` enqueue before SaveChanges
- **Expected outcome**: Row staged until SaveChanges
- **Remarks**:

#### `StoreBoundTransactionalOutboxTests.EnqueueAsync_should_write_to_bound_store_only`

- **Use case**: Manual bind transactional enqueue
- **Test kind**: Integration
- **Description**: PostgreSQL manual store bind
- **Behavior**: `CreateTransactionalStore` bind
- **Expected outcome**: Writes only on bound connection
- **Remarks**:

#### `EfCoreOutboxFindExistingTests.EnqueueAsync_when_id_and_idempotency_key_match_different_rows_should_prefer_message_id_row`

- **Use case**: Id and idempotency collision resolution
- **Test kind**: Unit
- **Description**: Conflicting message id and idempotency key on EF path
- **Behavior**: Enqueue with keys pointing at different existing rows
- **Expected outcome**: Message id row wins
- **Remarks**: EF-specific

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Enqueue with AMQP topic routing in production topology | Yes | Topic routing covered in dispatch tests, not writer | Integration | Low |
| Enqueue batch of 1000+ events | Yes | No stress test for batch serialization | Integration | Low |
| Cross-process enqueue without storage | No | N/A | — | — |

### Out-of-scope use cases

- Immediate `IEventMediator.PublishAsync` fan-out
- Two-phase broker acknowledgment before terminal persist
- Exactly-once publication to downstream consumers
