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
| Shared transport | Transport abstractions, circuit breaker, broker adapters | `modules.Transport.Abstractions`, `modules.Transport`, `modules.Transport.Amqp`, `modules.Transport.AzureServiceBus`, `modules.Transport.Aws`, `modules.Transport.InMemory`, `modules.Transport.Kafka` |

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

### Implementation invariants

- `IsAvailable` must guard `LeaseExpiresAt is not null` when status is processing or publishing.
- `trace_context` must be wired end-to-end when present in schema (envelopes, adapter mappings, SQL, lease rows).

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
| Query and purge rows | `IInboxMessageQuery`, `IInboxPurgeStore` | `IOutboxMessageQuery`, `IOutboxPurgeStore` |

Fine-grained interfaces remain for callers that depend on one concern. Composite roles group the slices processors and operator tooling need:

| Composite role | Extends | Used by |
| --- | --- | --- |
| `IInboxProcessingStore` | `IInboxStore`, `IInboxLeaseStore`, `IInboxStateWriter` | `PipelinedInboxProcessor`, `LegacySequentialInboxProcessor`, `IInbox.AcceptAsync` |
| `IInboxOperationsStore` | dead-letter, retention, diagnostics, query, purge roles | `IInboxManager`, retention and cleanup services |
| `IOutboxProcessingStore` | `IOutboxStore`, `IOutboxLeaseStore`, `IOutboxStateWriter` | `PipelinedOutboxProcessor`, `LegacySequentialOutboxProcessor`, `IOutbox.EnqueueAsync` |
| `IOutboxOperationsStore` | dead-letter, retention, diagnostics, query, purge roles | `IOutboxManager`, retention and cleanup services |

PostgreSQL and EF Core stores implement all roles on one implementation class. InMemory stores do the same for tests.

### Retention cutoff semantics

Cleanup services call `IInboxRetentionStore.DeleteCompletedOlderThanAsync` and `IOutboxRetentionStore.DeletePublishedOlderThanAsync` with a cutoff timestamp. Implementations compare the cutoff against the effective terminal timestamp:

| Store | Effective timestamp | SQL expression |
| --- | --- | --- |
| Inbox | Completion time when recorded, otherwise acceptance time | `COALESCE(completed_at, created_at)` |
| Outbox | Publication time when recorded, otherwise enqueue time | `COALESCE(published_at, created_at)` |

Schema version 5 adds `completed_at` and `published_at`. Retention deletes rows based on when work finished, not when it was first accepted. A message accepted long ago but completed recently stays until the cutoff passes its completion time.

### OpenTelemetry metric catalog

Instrument names are stable public constants on `LiteBusInboxTelemetry`, `LiteBusOutboxTelemetry`, `LiteBusTransportTelemetry`, `LiteBusAmqpTelemetry`, and adapter meter identity types such as `LiteBusAzureServiceBusTelemetry`. Register meters with `AddLiteBusInboxMetrics()`, `AddLiteBusOutboxMetrics()`, and `AddLiteBusTransportMetrics()` from the matching `*.Extensions.OpenTelemetry` packages.

| Meter | Instrument | Description |
| --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.queue.depth` | Observable gauge; tag `litebus.inbox.status` |
| `LiteBus.Inbox` | `litebus.inbox.processor.state` | `0` Running, `1` Paused, `2` Draining |
| `LiteBus.Inbox` | `litebus.inbox.processor.*` | Counters for passes, succeeded, failed, dead_lettered, loop_errors |
| `LiteBus.Outbox` | `litebus.outbox.queue.depth` | Observable gauge; tag `litebus.outbox.status` |
| `LiteBus.Outbox` | `litebus.outbox.processor.state` | Same encoding as inbox processor state |
| `LiteBus.Outbox` | `litebus.outbox.processor.*` | Counters for passes, published, failed, dead_lettered, loop_errors |
| `LiteBus.Transport` | `litebus.transport.circuit_breaker.open` | `1` when open, `0` when closed |
| `LiteBus.Transport` | `litebus.transport.circuit_breaker.failure_count` | Current consecutive failure count |
| `LiteBus.Transport.Amqp` | `litebus.amqp.circuit_breaker.open` | AMQP alias; same semantics as transport meter |
| `LiteBus.Transport.Amqp` | `litebus.amqp.circuit_breaker.failure_count` | AMQP alias for failure count |
| `LiteBus.Transport.AzureServiceBus` | (reserved) | Adapter meter identity; circuit breaker uses `LiteBus.Transport` |
| `LiteBus.Transport.Aws` | (reserved) | Adapter meter identity; circuit breaker uses `LiteBus.Transport` |
| `LiteBus.Transport.Kafka` | (reserved) | Adapter meter identity; circuit breaker uses `LiteBus.Transport` |
| `LiteBus.Transport.InMemory` | (reserved) | Adapter meter identity for test and CI transports |

Framework-neutral diagnostic probes use `IDiagnosticCheck` and `LiteBusHostManifest`. Applications map probe results to health endpoints or custom sinks.

## Transport Platform

Broker clients implement `IMessageTransport` and `IMessageConsumer` from `modules.Transport.Abstractions`. Dispatch and ingress adapters depend on those interfaces through `modules.Inbox.Dispatch.Transport`, `modules.Outbox.Dispatch.Transport`, and `modules.Inbox.Ingress.Transport`. Shared circuit breaker metrics and header value parsing live in `modules.Transport`; envelope header mapping lives in the dispatch and ingress transport adapter packages.

| Package | Layer | Broker | Destination mapping |
| --- | --- | --- | --- |
| `modules.Transport.Amqp` | 2 | RabbitMQ | `Destination` = exchange; `Route` = routing key |
| `modules.Transport.AzureServiceBus` | 2 | Azure Service Bus | `Destination` = queue or topic; `Route` = subject |
| `modules.Transport.Aws` | 2 | Amazon SQS | `Destination` = queue URL |
| `modules.Transport.InMemory` | 2 | `System.Threading.Channels` | `Destination` = logical queue name |
| `modules.Transport.Kafka` | 2 | Apache Kafka (Confluent) | `Destination` = topic; `Route` = record key |

Register one transport module per process. Each module registers `IMessageTransport`, `IMessageConsumer`, and the shared `LiteBus.Transport` circuit breaker metrics.

```csharp
inbox.UseTransport(
    o => o.Topic = "orders.commands",
    new AzureServiceBusTransportModule(new AzureServiceBusTransportOptions
    {
        ConnectionString = configuration["ServiceBus:ConnectionString"]!
    }));

outbox.UseTransport(
    o => o.Topic = "orders.events",
    new AwsSqsTransportModule(new AwsSqsTransportOptions
    {
        Region = "us-east-1"
    }));

// In-memory transport for pipeline tests without an external broker
inbox.UseTransport(
    o => o.Topic = "commands",
    new InMemoryTransportModule());
```

### Kafka at-least-once semantics

`modules.Transport.Kafka` uses manual offset commit. `TransportMessage.AcceptAsync` commits the consumed offset. `ReturnToQueueAsync` and `DiscardAsync` do not rewind partition offsets; uncommitted records are redelivered after consumer restart or rebalance. Kafka has no queue-style lease equivalent. Pair Kafka ingress with inbox idempotency keys and treat handlers as idempotent.

## Dispatch Axis

Dispatch adapters turn a leased envelope into a side effect. Core processors call `IInboxDispatcher.DispatchAsync` or `IOutboxDispatcher.DispatchAsync` and record success or failure based on thrown exceptions.

```text
Inbox processor
  -> IInboxDispatcher.DispatchAsync(InboxEnvelope)
     -> Inbox.Dispatch.InProcess: deserialize, require ICommand, ICommandMediator.SendAsync
     -> Inbox.Dispatch.Transport: publish via IMessageTransport (AMQP, Azure Service Bus, AWS SQS, Kafka, InMemory)

Outbox processor
  -> IOutboxDispatcher.DispatchAsync(OutboxEnvelope)
     -> Outbox.Dispatch.InProcess: deserialize, IEventMediator.PublishAsync
     -> Outbox.Dispatch.Transport: publish via IMessageTransport with contract headers
```

```mermaid
flowchart TB
  IP[IInboxProcessor]
  ID[IInboxDispatcher]
  INPROC[InProcessInboxDispatcher]
  AMQPI[TransportInboxDispatcher + AmqpTransport]
  IP --> ID
  ID --> INPROC
  ID --> AMQPI

  OP[IOutboxProcessor]
  OD[IOutboxDispatcher]
  OUTINPROC[InProcessOutboxDispatcher]
  AMQPO[TransportOutboxDispatcher + AmqpTransport]
  OP --> OD
  OD --> OUTINPROC
  OD --> AMQPO
```

Register exactly one dispatcher per durable path. Processor background services validate this at startup.

## Processor Architecture

Inbox and outbox processors select an execution model through `InboxProcessorOptions.Architecture` and `OutboxProcessorOptions.Architecture`. The default is `ProcessorArchitecture.Pipelined`.

| Architecture | Implementation | Behavior |
| --- | --- | --- |
| `Pipelined` | `PipelinedInboxProcessor`, `PipelinedOutboxProcessor` | Leases a batch, writes envelopes to a bounded channel, and dispatches with `DispatcherConcurrency` parallel workers. Lease heartbeat renewal runs while dispatch is in progress. |
| `Legacy` | `LegacySequentialInboxProcessor`, `LegacySequentialOutboxProcessor` | Original sequential foreach loop that dispatches one leased envelope at a time. |

`IInboxProcessorEnvelopeHook` implementations run around each leased envelope. `SagaProcessorHook` is the built-in hook that loads and persists correlated saga state (see Saga Orchestration). Hooks compose with pipelined and legacy processors without changing store contracts.

Set `DispatcherConcurrency` above `1` only when handlers are safe to run in parallel and the store supports guarded terminal writes. Keep the default of `1` when handlers must run strictly one at a time per processor instance.

## Ingress Axis

Ingress adapters accept messages from external transports and write them through `IInbox.AcceptAsync`. They do not execute handlers directly.

```text
AMQP queue
  -> AmqpInboxConsumer (BackgroundService)
  -> TransportInboxIngressHandler maps TransportMessage headers + body to InboxOptions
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

Ingress depends on inbox core and a registered `IMessageConsumer` implementation. It does not reference storage implementation types directly beyond what DI provides through `IInbox`.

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

## Saga Orchestration

Saga support is an inbox sub-module. `EnableSagaSupport()` registers `SagaProcessorHook` as an `IInboxProcessorEnvelopeHook` that loads correlated state before dispatch and persists or completes it afterward.

| Package | Layer | Responsibility |
| --- | --- | --- |
| `modules.Saga.Abstractions` | 1 | `ISagaStore`, `ISagaContext`, `SagaCorrelation`, state type registry |
| `modules.Saga` | 2 | Hook implementation, in-memory store, `EnableSagaSupport()` |
| `modules.Saga.Storage.PostgreSql` | 4 | PostgreSQL saga instance persistence |

```csharp
inbox.EnableSagaSupport(registry =>
{
    registry.Register<OrderSagaState>("process-order");
});
```

Handlers access ambient state through `ISagaContext` when the leased envelope carries a `CorrelationId` and the contract name maps to a registered saga state type. LiteBus ships no domain saga types; applications own state POCOs and completion rules.

## Payload Encryption and Tenant Isolation

`IPayloadEncryptor` protects serialized payload bodies at rest. Register it through `UsePayloadEncryption()` on inbox and outbox module builders. Contract name and version remain plaintext so leasing, routing, and diagnostics continue to work.

`ITenantRoutingStrategy` resolves transport destinations and optional processor lease filters for multi-tenant deployments. Set `TenantId` on accept/enqueue options or processor options to scope lease queries in PostgreSQL, EF Core, and InMemory stores.

```csharp
inbox.UsePayloadEncryption(myEncryptor);
outbox.UsePayloadEncryption(myEncryptor);

inbox.UseTransport(
    o => { o.Topic = "commands"; o.TenantId = "tenant-a"; },
    transportModule,
    tenantRoutingStrategy: myTenantStrategy);
```

## Processor pipeline

Inbox and outbox processors default to a pipelined architecture (`ProcessorArchitecture.Pipelined`). Each pass leases a batch, fans envelopes out to `DispatcherConcurrency` workers, renews leases on a heartbeat interval, and persists terminal outcomes immediately.

| Option | Default | Role |
| --- | --- | --- |
| `Architecture` | `Pipelined` | Select pipelined or legacy sequential loop |
| `DispatcherConcurrency` | `1` | Parallel dispatch workers per processor instance |
| `LeaseHeartbeatInterval` | 15 seconds | Renews active leases during slow handlers |
| `TenantId` | `null` | Limits leasing to one tenant partition |

Set `Architecture = Legacy` to restore the original foreach loop. Register dedicated processor instances with different `TenantId` values for per-tenant workers.

## Composite store roles

Fine-grained store interfaces remain public. Processors and managers depend on composite roles that storage adapters register on the same singleton instance:

| Composite | Combines | Used by |
| --- | --- | --- |
| `IInboxProcessingStore` | accept, lease, state writer | `IInboxProcessor` |
| `IInboxOperationsStore` | dead-letter, retention, diagnostics, query, purge | `IInboxManager` |
| `IOutboxProcessingStore` | enqueue, lease, state writer | `IOutboxProcessor` |
| `IOutboxOperationsStore` | dead-letter, retention, diagnostics, query, purge | `IOutboxManager` |

## Module composition

Parent modules with storage, dispatch, or ingress children implement `ICompositeModule`. Sub-modules validate a parent context marker (for example `InboxCoreRegisteredMarker`) as their first `Build()` step.

Register adapters inside the parent builder:

```csharp
modules.AddInboxModule(inbox =>
{
    inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    inbox.UseTransport(o => o.DefaultDestination = "commands", transportModule);
    inbox.EnableInboxProcessor();
});
```

Do not add top-level `IModuleRegistry` shortcuts that skip the parent builder or context markers. Obsolete shortcuts remain for migration only.

## Boundaries

- LiteBus mediates in process. Broker clients live in `modules.Transport.*` adapter packages and are consumed by dispatch/ingress transport adapters.
- Core inbox and outbox do not reference Commands, Events, Npgsql, EF, or RabbitMQ.
- DI adapters translate descriptors; mediator code does not depend on Microsoft DI or Autofac.
- `modules.Analyzers` validates registration patterns at compile time without runtime coupling.

## Next

Follow package boundaries in the [Dependency Graph](Dependency-Graph). For upgrade steps, read [Migration Guide v6](Migration-Guide-v6).
