LiteBus is an in-process mediator with semantic modules for commands, queries, and events. v6 adds durable messaging through orthogonal **Storage**, **Dispatch**, and **Ingress** adapters without turning the mediator into a broker.

## Core Layers

| Layer | Responsibility | Main packages |
| --- | --- | --- |
| Runtime | Container-neutral module and dependency registration | `LiteBus.Runtime.Abstractions`, `LiteBus.Runtime` |
| Messaging | Message registry, handler descriptors, mediation pipeline, contract registry | `LiteBus.Messaging.Abstractions`, `LiteBus.Messaging` |
| Semantic modules | Command, query, and event mediators | `LiteBus.Commands`, `LiteBus.Queries`, `LiteBus.Events` |
| Durable core | Accept messages, lease rows, record state | `LiteBus.Inbox`, `LiteBus.Outbox` |
| Storage adapters | Persist envelopes (PostgreSQL, EF Core, InMemory) | `LiteBus.Inbox.Storage.*`, `LiteBus.Outbox.Storage.*`, `LiteBus.Storage.PostgreSql` |
| Dispatch adapters | Execute or publish leased envelopes | `LiteBus.Inbox.Dispatch.*`, `LiteBus.Outbox.Dispatch.*` |
| Ingress adapters | External transport into inbox storage | `LiteBus.Inbox.Ingress.*` |
| Shared transport | AMQP connection and messaging primitives | `LiteBus.Transport.Amqp` |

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
| Event | `IEventPublisher.PublishAsync` | zero or more handlers |

Pre-handlers, post-handlers, and error handlers wrap the main handler path. Event handlers can be ordered by priority and executed sequentially or concurrently.

## Storage Axis

Storage adapters implement three narrow roles against one logical table or DbSet.

```text
Accept path
  IInbox.AddAsync / IOutbox.AddAsync
    -> IInboxStore.AddAsync / IOutboxStore.AddAsync
    -> persisted InboxEnvelope / OutboxEnvelope

Process path
  IInboxProcessor / IOutboxProcessor
    -> IInboxLeaseStore / IOutboxLeaseStore.LeasePendingAsync
    -> dispatch leased envelope
    -> IInboxStateStore / IOutboxStateStore (complete, retry, dead-letter)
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
    ST[IInboxStateStore / IOutboxStateStore]
    P --> L
    P --> ST
  end

  S --> L
```

| Capability | Inbox roles | Outbox roles |
| --- | --- | --- |
| Append accepted work | `IInboxStore` | `IOutboxStore` |
| Lease due work | `IInboxLeaseStore` | `IOutboxLeaseStore` |
| Record result state | `IInboxStateStore` | `IOutboxStateStore` |

PostgreSQL and EF Core stores implement all three roles on one implementation class. InMemory stores do the same for tests.

## Dispatch Axis

Dispatch adapters turn a leased envelope into a side effect. Core processors call `IInboxDispatcher.DispatchAsync` or `IOutboxDispatcher.DispatchAsync` and record success or failure based on thrown exceptions.

```text
Inbox processor
  -> IInboxDispatcher.DispatchAsync(InboxEnvelope)
     -> Inbox.Dispatch.InProcess: deserialize, require ICommand, ICommandMediator.SendAsync
     -> Inbox.Dispatch.Amqp: publish payload to exchange/routing key

Outbox processor
  -> IOutboxDispatcher.DispatchAsync(OutboxEnvelope)
     -> Outbox.Dispatch.InProcess: deserialize, IEventPublisher.PublishAsync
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

Ingress adapters accept messages from external transports and write them through `IInbox.AddAsync`. They do not execute handlers directly.

```text
AMQP queue
  -> AmqpInboxConsumer (BackgroundService)
    -> map headers + body to InboxOptions
    -> IInbox.AddAsync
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
  IB[IInbox.AddAsync]
  ST[(Inbox store)]
  PR[IInboxProcessor]
  DS[IInboxDispatcher]

  Q --> IG --> IB --> ST
  ST --> PR --> DS
```

Ingress depends on inbox core and `LiteBus.Transport.Amqp`. It does not reference storage implementation types directly beyond what DI provides through `IInbox`.

## End-to-End Pipeline Example

A common integration flow combines ingress, command dispatch, domain logic, outbox storage, and AMQP publication:

```text
External producer
  -> AMQP -> Ingress -> IInbox -> store
  -> InboxProcessor -> Command dispatcher -> command handler
  -> handler writes domain state + IOutbox.AddAsync in same DB transaction
  -> OutboxProcessor -> Amqp dispatcher -> integration exchange
```

Handlers and dispatch targets must be idempotent. Inbox and outbox provide at-least-once behavior, not exactly-once side effects.

## Contracts and Serialization

Stored rows contain contract name, contract version, and serialized payload. The default registry maps concrete CLR types to names and versions. The default serializer uses `System.Text.Json` with web defaults.

Closed generic messages are supported when each closed type has a registered contract. Open generic contracts are rejected.

## Boundaries

- LiteBus mediates in process. Broker clients live in `LiteBus.Transport.Amqp` and dispatch/ingress packages.
- Core inbox and outbox do not reference Commands, Events, Npgsql, EF, or RabbitMQ.
- DI adapters translate descriptors; mediator code does not depend on Microsoft DI or Autofac.
- `LiteBus.Analyzers` validates registration patterns at compile time without runtime coupling.

## Next

Follow package boundaries in the [Dependency Graph](Dependency-Graph). For upgrade steps, read [Migration Guide v6](Migration-Guide-v6).
