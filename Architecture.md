LiteBus is an in-process mediator with semantic modules for commands, queries, and events. v6 adds durable messaging through orthogonal **Storage**, **Dispatch**, and **Ingress** adapters without turning the mediator into a broker.

## Core Layers

| Layer | Responsibility | Main packages |
| --- | --- | --- |
| Runtime | Container-neutral module and dependency registration | `modules.Runtime.Abstractions`, `modules.Runtime` |
| Messaging | Message registry, handler descriptors, mediation pipeline, contract registry | `modules.Messaging.Abstractions`, `modules.Messaging` |
| Semantic modules | Command, query, and event mediators | `modules.Commands`, `modules.Queries`, `modules.Events` |
| Durable core | Accept messages, lease rows, record state | `modules.Inbox`, `modules.Outbox` |
| Storage adapters | Persist envelopes (PostgreSQL, EF Core, InMemory) | `modules.Inbox.Storage.*`, `modules.Outbox.Storage.*`, `modules.Storage.PostgreSql` |
| Dispatch adapters | Execute or publish leased envelopes | `modules.Inbox.Dispatch.*`, `modules.Outbox.Dispatch.*` |
| Ingress adapters | External transport into inbox storage | `modules.Inbox.Ingress.*` |
| Shared transport | AMQP connection and messaging primitives | `modules.Transport.Amqp` |

## Startup Model

Applications call `AddLiteBus` and register modules. Each module contributes dependency descriptors to the runtime registry. The selected DI adapter translates descriptors into container registrations.

Core inbox and outbox modules register writers and processors only. Storage, dispatch, and ingress are separate registrations. Processor background services fail fast when no dispatcher is registered.

## Mediation Pipeline

Commands, queries, and events use the messaging layer with type-specific rules.

| Message kind | Entry point | Handler rule |
| --- | --- | --- |
| Command without result | `ICommandMediator.SendAsync(ICommand)` | exactly one main handler |
| Command with result | `ICommandMediator.SendAsync(ICommand<TResult>)` | exactly one main handler |
| Query | `IQueryMediator.QueryAsync` | exactly one main handler |
| Stream query | `IQueryMediator.StreamAsync` | exactly one stream handler |
| Event | `IEventMediator.PublishAsync` | zero or more handlers |

Pre-handlers, post-handlers, and error handlers wrap the main handler path. Event handlers can be ordered by priority and executed sequentially or concurrently.

## Storage Axis

Storage adapters implement narrow store roles against one logical table or DbSet. PostgreSQL, EF Core, and InMemory implementations register one singleton instance for all roles on that store.

```text
Accept path
  IInbox.AcceptAsync / IOutbox.EnqueueAsync
    -> IInboxStore / IOutboxStore
    -> persisted InboxEnvelope / OutboxEnvelope

Process path
  IInboxProcessor / IOutboxProcessor
    -> IInboxLeaseStore / IOutboxLeaseStore.LeasePendingAsync
    -> dispatch leased envelope
    -> IInboxStateWriter / IOutboxStateWriter.PersistAsync (completed, retry, dead-letter)

Operations path
  IInboxDeadLetterStore / IOutboxDeadLetterStore (manual replay)
  IInboxRetentionStore / IOutboxRetentionStore (delete aged terminal rows)
  IInboxDiagnosticsStore / IOutboxDiagnosticsStore (status counts)
```

```mermaid
flowchart LR
  subgraph accept [Accept]
    W[IInbox / IOutbox]
    S[(IInboxStore / IOutboxStore)]
    W --> S
  end

  subgraph process [Process]
    P[IInboxProcessor / IOutboxProcessor]
    L[IInboxLeaseStore / IOutboxLeaseStore]
    ST[IInboxStateWriter / IOutboxStateWriter]
    P --> L
    P --> ST
  end

  subgraph ops [Operations]
    DL[IInboxDeadLetterStore / IOutboxDeadLetterStore]
    RT[IInboxRetentionStore / IOutboxRetentionStore]
    DG[IInboxDiagnosticsStore / IOutboxDiagnosticsStore]
  end

  S --> L
```

| Capability | Inbox roles | Outbox roles |
| --- | --- | --- |
| Append accepted work | `IInboxStore` | `IOutboxStore` |
| Lease due work | `IInboxLeaseStore` | `IOutboxLeaseStore` |
| Persist processor outcomes | `IInboxStateWriter` | `IOutboxStateWriter` |
| Requeue dead-lettered rows | `IInboxDeadLetterStore` | `IOutboxDeadLetterStore` |
| Delete aged terminal rows | `IInboxRetentionStore` | `IOutboxRetentionStore` |
| Queue diagnostics | `IInboxDiagnosticsStore` | `IOutboxDiagnosticsStore` |

PostgreSQL and EF Core stores implement all roles on one implementation class. InMemory stores do the same for tests.

### OpenTelemetry metric catalog

Instrument names are stable public constants on `LiteBusInboxTelemetry`, `LiteBusOutboxTelemetry`, and `LiteBusAmqpTelemetry`. Register meters with `AddLiteBusMetrics()`.

| Meter | Instrument | Description |
| --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.queue.depth` | Observable gauge; tag `litebus.inbox.status` |
| `LiteBus.Inbox` | `litebus.inbox.processor.state` | `0` Running, `1` Paused, `2` Draining |
| `LiteBus.Inbox` | `litebus.inbox.processor.*` | Counters for passes, succeeded, failed, dead_lettered, loop_errors |
| `LiteBus.Outbox` | `litebus.outbox.queue.depth` | Observable gauge; tag `litebus.outbox.status` |
| `LiteBus.Outbox` | `litebus.outbox.processor.state` | Same encoding as inbox processor state |
| `LiteBus.Outbox` | `litebus.outbox.processor.*` | Counters for passes, published, failed, dead_lettered, loop_errors |
| `LiteBus.Transport.Amqp` | `litebus.amqp.circuit_breaker.open` | `1` when open, `0` when closed |
| `LiteBus.Transport.Amqp` | `litebus.amqp.circuit_breaker.failure_count` | Current consecutive failure count |

Framework-neutral diagnostic probes use `IDiagnosticCheck` and `LiteBusHostManifest`. Applications map probe results to health endpoints or custom sinks.

## Dispatch Axis

Dispatch adapters turn a leased envelope into a side effect. Core processors call `IInboxDispatcher.DispatchAsync` or `IOutboxDispatcher.DispatchAsync` and record success or failure based on thrown exceptions.

```text
Inbox processor
  -> IInboxDispatcher.DispatchAsync(InboxEnvelope)
     -> Inbox.Dispatch.InProcess: deserialize, require ICommand, ICommandMediator.SendAsync
     -> Inbox.Dispatch.Amqp: publish payload to exchange/routing key

Outbox processor
  -> IOutboxDispatcher.DispatchAsync(OutboxEnvelope)
     -> Outbox.Dispatch.InProcess: deserialize, IEventMediator.PublishAsync
     -> Outbox.Dispatch.Amqp: publish payload with contract headers
```

```mermaid
flowchart TB
  IP[IInboxProcessor]
  ID[IInboxDispatcher]
  INPROC[InProcessInboxDispatcher]
  AMQPI[AmqpInboxDispatcher]
  IP --> ID
  ID --> INPROC
  ID --> AMQPI

  OP[IOutboxProcessor]
  OD[IOutboxDispatcher]
  OUTINPROC[InProcessOutboxDispatcher]
  AMQPO[AmqpOutboxDispatcher]
  OP --> OD
  OD --> OUTINPROC
  OD --> AMQPO
```

Register exactly one dispatcher per durable path. Processor background services validate this at startup.

## Ingress Axis

Ingress adapters accept messages from external transports and write them through `IInbox.AcceptAsync`. They do not execute handlers directly.

```text
AMQP queue
  -> AmqpInboxConsumer (BackgroundService)
    -> map headers + body to InboxOptions
    -> IInbox.AcceptAsync
    -> ack/nack on store acceptance

Later (same process or fleet)
  -> IInboxProcessor
    -> IInboxDispatcher (typically InProcess)
    -> handler execution
```

```mermaid
flowchart LR
  Q[AMQP queue]
  IG[Inbox.Ingress.Amqp]
  IB[IInbox.AcceptAsync]
  ST[(Inbox store)]
  PR[IInboxProcessor]
  DS[IInboxDispatcher]

  Q --> IG --> IB --> ST
  ST --> PR --> DS
```

Ingress depends on inbox core and `modules.Transport.Amqp`. It does not reference storage implementation types directly beyond what DI provides through `IInbox`.

## End-to-End Pipeline Example

A common integration flow combines ingress, command dispatch, domain logic, outbox storage, and AMQP publication:

```text
External producer
  -> AMQP -> Ingress -> IInbox -> store
  -> InboxProcessor -> Command dispatcher -> command handler
  -> handler writes domain state + IOutbox.EnqueueAsync in same DB transaction
  -> OutboxProcessor -> Amqp dispatcher -> integration exchange
```

Handlers and dispatch targets must be idempotent. Inbox and outbox provide at-least-once behavior, not exactly-once side effects.

## Durable Messaging Glossary

| Term | Meaning |
| --- | --- |
| `InboxStatus.Pending` | Accepted and waiting for a processor lease. |
| `InboxStatus.Processing` | Leased by one worker; dispatch is in progress or the lease has not yet expired. |
| `InboxStatus.Completed` | Handler finished successfully; row is terminal until retention deletes it. |
| `InboxStatus.Failed` | Dispatch threw; eligible for retry after the visible-after timestamp. |
| `InboxStatus.DeadLettered` | Retry policy exhausted or manually moved aside; use `IInboxDeadLetterStore.RequeueAsync` to replay. |
| `OutboxStatus.Pending` | Enqueued and waiting for a publisher lease. |
| `OutboxStatus.Publishing` | Leased by one publisher; dispatch is in progress or the lease has not yet expired. |
| `OutboxStatus.Published` | Published successfully; row is terminal until retention deletes it. |
| `OutboxStatus.Failed` | Publication threw; eligible for retry after the visible-after timestamp. |
| `OutboxStatus.DeadLettered` | Retry policy exhausted or manually moved aside; use `IOutboxDeadLetterStore.RequeueAsync` to replay. |
| Lease | Temporary row ownership recorded by `IInboxLeaseStore` or `IOutboxLeaseStore`. A lease sets owner identity, expiration time, and attempt count. Other workers must not receive the same envelope while the lease is active. Expired leases become eligible again, which gives crash recovery without exactly-once guarantees. |
| At-least-once | Inbox and outbox may deliver the same logical message more than once after worker failure, lease expiry, or broker redelivery. Handlers, dispatchers, and downstream consumers must be idempotent or deduplicate with application keys such as `InboxOptions.IdempotencyKey`. |

## Contracts and Serialization

Stored rows contain contract name, contract version, and serialized payload. The default registry maps concrete CLR types to names and versions. The default serializer uses `System.Text.Json` with web defaults.

Closed generic messages are supported when each closed type has a registered contract. Open generic contracts are rejected.

## Boundaries

- LiteBus mediates in process. Broker clients live in `modules.Transport.Amqp` and dispatch/ingress packages.
- Core inbox and outbox do not reference Commands, Events, Npgsql, EF, or RabbitMQ.
- DI adapters translate descriptors; mediator code does not depend on Microsoft DI or Autofac.
- `modules.Analyzers` validates registration patterns at compile time without runtime coupling.

## Next

Follow package boundaries in the [Dependency Graph](Dependency-Graph). For upgrade steps, read [Migration Guide v6](Migration-Guide-v6).
