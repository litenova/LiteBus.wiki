### Start Here
* [Home](https://github.com/litenova/LiteBus/wiki)
* [LiteBus vs. MediatR](https://github.com/litenova/LiteBus/wiki/LiteBus-and-MediatR-Differences)
* [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started)
* [Cheat Sheet](https://github.com/litenova/LiteBus/wiki/LiteBus-Cheat-Sheet)

### Core Concepts
* [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module)
* [Query Module](https://github.com/litenova/LiteBus/wiki/Query-Module)
* [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module)
* [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline)
* [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context)

### Handler Composition
* [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority)
* [Handler Filtering (Tags & Predicates)](https://github.com/litenova/LiteBus/wiki/Handler-Filtering)
* [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch)
* [Generic Messages & Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers)
* [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers)

### Reliable Messaging
* [Reliable Messaging Overview](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging)
* [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox)
* [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox)
* [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work)
* [PostgreSQL Storage and Schema](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management)
* [Inbox EntityFrameworkCore Storage](https://github.com/litenova/LiteBus/wiki/Inbox-EntityFrameworkCore-Storage)
* [Outbox EntityFrameworkCore Storage](https://github.com/litenova/LiteBus/wiki/Outbox-EntityFrameworkCore-Storage)
* [AMQP Transport](https://github.com/litenova/LiteBus/wiki/Amqp-Transport)
* [Outbox AMQP Dispatch](https://github.com/litenova/LiteBus/wiki/Outbox-Amqp-Dispatch)
* [Inbox AMQP Ingress](https://github.com/litenova/LiteBus/wiki/Inbox-Amqp-Ingress)
* [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services)
* [Custom Stores and Dispatchers](https://github.com/litenova/LiteBus/wiki/Custom-Stores-and-Dispatchers)
* [Analyzers](https://github.com/litenova/LiteBus/wiki/Analyzers)

### Operating LiteBus
* [Testing](https://github.com/litenova/LiteBus/wiki/Testing)
* [Testing LiteBus](https://github.com/litenova/LiteBus/wiki/Testing-LiteBus)
* [Performance and Benchmarks](https://github.com/litenova/LiteBus/wiki/Performance-Considerations)
* [Troubleshooting and Error Reference](https://github.com/litenova/LiteBus/wiki/Troubleshooting)
* [Best Practices](https://github.com/litenova/LiteBus/wiki/Best-Practices)
* [Cookbook / Scenarios](https://github.com/litenova/LiteBus/wiki/Cookbook-and-Scenarios)

### Internals & Extending
* [Architecture](https://github.com/litenova/LiteBus/wiki/Architecture)
* [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals)
* [Dependency Graph](https://github.com/litenova/LiteBus/wiki/Dependency-Graph)
* [Extensibility](https://github.com/litenova/LiteBus/wiki/Extensibility)
* [Architecture Decisions](https://github.com/litenova/LiteBus/wiki/Architecture-Decisions)

### Reference & Project
* [Glossary](https://github.com/litenova/LiteBus/wiki/Glossary)
* [Migration Guides](https://github.com/litenova/LiteBus/wiki/Migration-Guides)
  * [v6.0 Migration Guide](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v6)
  * [v5.0 Migration Guide](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v5)
  * [v4.0 Migration Guide](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v4)
* [Roadmap](https://github.com/litenova/LiteBus/wiki/Roadmap)
* [Contributing](https://github.com/litenova/LiteBus/wiki/Contributing)
# AMQP transport

`LiteBus.Transport.Amqp` is the shared AMQP 0.9.1 transport layer used by LiteBus inbox and outbox adapters. It wraps `RabbitMQ.Client` and stays free of inbox/outbox abstractions so dispatch and ingress packages can compose it independently.

## Supported brokers

Both brokers speak AMQP 0.9.1 and work with the same client and wire format:

| Broker | Docker image | Notes |
| --- | --- | --- |
| RabbitMQ | `rabbitmq:4-management` | Management UI on port `15672` |
| LavinMQ | `cloudamqp/lavinmq` | Management UI on port `15672`; default user `guest` / `guest` |

LiteBus integration tests run the same transport suite against both images through Testcontainers.

## Package surface

| Type | Role |
| --- | --- |
| `AmqpConnectionOptions` | Host, port, credentials, URI, client name, automatic recovery |
| `IAmqpConnectionManager` | Reuses one connection; creates channels for publishers and consumers |
| `IAmqpPublisher` | Publishes `AmqpPublishRequest` messages |
| `IAmqpConsumer` | Starts a manual-ack consume loop on a queue |
| `AmqpPublishRequest` | Exchange, routing key, body, headers, persistence |
| `AmqpReceivedMessage` | Delivery body, headers, and ack/nack delegates |
| `AmqpHeaders` | Stable LiteBus header names |
| `AmqpHeaderValues` | Reads string and integer values from received headers |

## Wire headers

Transport adapters map envelope metadata to these application headers:

| Constant | Header name |
| --- | --- |
| `AmqpHeaders.MessageId` | `litebus-message-id` |
| `AmqpHeaders.ContractName` | `litebus-contract-name` |
| `AmqpHeaders.ContractVersion` | `litebus-contract-version` |
| `AmqpHeaders.CorrelationId` | `correlation-id` |
| `AmqpHeaders.CausationId` | `causation-id` |
| `AmqpHeaders.TenantId` | `tenant-id` |

Publishers also write `MessageId` and `CorrelationId` to standard AMQP message properties when those values are supplied on `AmqpPublishRequest`.

## Connection strings

Configure `AmqpConnectionOptions` with either a URI or discrete fields:

```csharp
var options = new AmqpConnectionOptions
{
    Uri = new Uri("amqp://guest:guest@localhost:5672/")
};
```

```csharp
var options = new AmqpConnectionOptions
{
    HostName = "localhost",
    Port = 5672,
    UserName = "guest",
    Password = "guest",
    VirtualHost = "/",
    ClientProvidedName = "orders-api",
    AutomaticRecoveryEnabled = true
};
```

LavinMQ local Docker:

```text
amqp://guest:guest@localhost:5672/
```

RabbitMQ local Docker with the management image:

```text
amqp://guest:guest@localhost:5672/
```

## Publish and consume

```csharp
await using var connectionManager = new AmqpConnectionManager(options);
var publisher = new AmqpPublisher(connectionManager);
await using var consumer = new AmqpConsumer(connectionManager);

await consumer.StartAsync(
    new AmqpConsumerOptions { QueueName = "orders.events" },
    async (message, cancellationToken) =>
    {
        // Copy or deserialize message.Body before returning.
        await message.AckAsync(multiple: false, cancellationToken).ConfigureAwait(false);
    });

await publisher.PublishAsync(
    new AmqpPublishRequest
    {
        Exchange = "orders.events",
        RoutingKey = "order-submitted",
        Body = Encoding.UTF8.GetBytes("{\"orderId\":\"42\"}"),
        Headers = new Dictionary<string, object?>
        {
            [AmqpHeaders.ContractName] = "orders.order-submitted",
            [AmqpHeaders.ContractVersion] = 1
        }
    });
```

Consumers use manual acknowledgement. Handlers must call `AckAsync` or `NackAsync` before returning. Copy or deserialize `AmqpReceivedMessage.Body` inside the handler; the client may reuse the delivery buffer after the handler completes.

## Related packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Dispatch.Amqp` | Publishes processed outbox envelopes to AMQP |
| `LiteBus.Inbox.Ingress.Amqp` | Consumes AMQP messages into `IInbox` |
| `LiteBus.Inbox.Dispatch.Amqp` | Optional remote command dispatch over AMQP |

## Testing

Integration tests live in `tests/LiteBus.Amqp.IntegrationTests/` and require Docker:

```powershell
dotnet test tests/LiteBus.Amqp.IntegrationTests/LiteBus.Amqp.IntegrationTests.csproj
```

The suite starts `rabbitmq:4-management` and `cloudamqp/lavinmq` containers and verifies publish, consume, ack, nack/requeue, header round-trip, consumer stop, publish cancellation, duplicate consumer start, unreachable broker connection failures, and connection or channel recreation after the broker closes the connection.
# LiteBus Analyzers

`LiteBus.Analyzers` is an optional Roslyn analyzer package that catches common LiteBus registration and handler design mistakes at compile time.

```xml
<ItemGroup>
  <PackageReference Include="LiteBus.Analyzers" PrivateAssets="all" />
</ItemGroup>
```

## Rule reference

| ID | Severity | Description |
|---|---|---|
| LB1001 | Error | More than one command handler is registered for the same command type. |
| LB1003 | Warning | A query handler depends on a side-effecting mediator or durable writer. |
| LB1004 | Error | A command that implements `ICommand<TResult>` is stored through `IInbox.AcceptAsync`. |
| LB1005 | Error | An open generic handler exposes an unsupported number of type parameters. |
| LB1007 | Warning | A handled command or event type lacks durable contract registration. |
| LB1008 | Error | A command type has no main command handler in the compilation. |
| LB1009 | Error | A query type has no main query handler in the compilation. |
| LB1010 | Error | More than one query handler is registered for the same query type. |

## LB1003 Query handler impurity

Query handlers should be side-effect free. The analyzer reports impure types injected through the handler constructor on:

- `ICommandMediator`
- `IEventMediator`
- `IInbox`
- `IOutbox`

## LB1004 Command with result accepted to inbox

`IInbox.AcceptAsync` stores commands for later execution and discards handler results.

**Invalid**

```csharp
await inbox.AcceptAsync(new CreateUserCommand("Ada"));
// where CreateUserCommand : ICommand<Guid>
```

**Fix:** Use a void command (`ICommand`) for inbox storage, or send immediately through `ICommandMediator`.

## LB1007 Missing message contract registration

Register durable contracts explicitly during module configuration or apply `[MessageContract]`. Runtime on-demand resolution still works; analyzers push explicit registration for production code.

```csharp
inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
```

## Related docs

- [Inbox](Inbox.md)
- [Outbox](Outbox.md)
These records capture design choices that should remain stable unless a future major version changes the project boundary.

## ADR-0001: Commands, Queries, and Events Stay Separate

Status: Accepted

LiteBus keeps `ICommand`, `IQuery`, and `IEvent` as separate concepts. Collapsing them into a single request abstraction would remove the semantic API that distinguishes LiteBus from generic mediator libraries.

## ADR-0002: Events Can Be POCOs

Status: Accepted

Events can be plain CLR objects. Domain projects can define events without referencing LiteBus.

## ADR-0003: LiteBus Is In-Process

Status: Accepted

LiteBus mediates work inside a process. Inbox and outbox packages store work and facts; LiteBus does not become a distributed message broker. Broker adapters live in optional `LiteBus.Transport.*` and dispatch/ingress packages.

## ADR-0004: The Inbox Defers Execution

Status: Accepted

The inbox stores messages for later execution. It does not return handler results and does not replace an outbox. Inbox submission uses `IInbox.AcceptAsync`; `ICommandMediator.SendAsync` always executes in process. `UseCommandInboxDispatcher` validates `ICommand` at execution time.

## ADR-0005: The Outbox Is Separate from Event Mediation

Status: Accepted

Event mediation dispatches handlers in process. An outbox records facts that must be published after a state change. `IEventMediator.PublishAsync` notifies in-process handlers now; `IOutbox.EnqueueAsync` stores a message for later publication through `IOutboxDispatcher`.

## ADR-0006: Ambient Context Uses AsyncLocal

Status: Accepted

The execution context uses ambient async flow so pipeline stages share cancellation, tags, and `Items` without extra handler parameters.

## ADR-0007: DI Integration Is Adapter-Based

Status: Accepted

The runtime owns a dependency registration abstraction. Microsoft DI and Autofac adapters translate LiteBus descriptors into container registrations.

## ADR-0008: Persisted Messages Use Stable Contracts

Status: Accepted

Inbox and outbox storage use stable contract names and integer versions, not assembly-qualified CLR names in persisted rows.

## ADR-0009: v6 Greenfield Schema

Status: Accepted

PostgreSQL inbox/outbox/saga schemas reset to version **1** with the full final column set in the initial create. No in-place upgrade from LiteBus v5 table shapes. Deployments drop legacy tables and apply v1 DDL.

## ADR-0010: Pipelined Processors Only

Status: Accepted

`PipelinedInboxProcessor` and `PipelinedOutboxProcessor` are the only processor implementations. Sequential legacy loops are removed.

## ADR-0011: Saga Decoupled via Orchestration

Status: Accepted

Saga hooks implement `IProcessorEnvelopeHook` from `LiteBus.Orchestration.Abstractions`. Registration stays on `inbox.EnableSaga()`; inbox maps envelopes through an adapter.

## Next

See [Glossary](Glossary.md) for vocabulary.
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
| Shared transport | Transport abstractions, circuit breaker, broker adapters | `LiteBus.Transport.Abstractions`, `LiteBus.Transport`, `LiteBus.Transport.Amqp`, `LiteBus.Transport.AzureServiceBus`, `LiteBus.Transport.Aws`, `LiteBus.Transport.InMemory`, `LiteBus.Transport.Kafka` |

## Startup Model

Applications call `AddLiteBus` and register LiteBus. Each module contributes dependency descriptors to the runtime registry. The selected DI adapter translates descriptors into container registrations.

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
| `IInboxProcessingStore` | `IInboxStore`, `IInboxLeaseStore`, `IInboxStateWriter` | `PipelinedInboxProcessor`, `IInbox.AcceptAsync` |
| `IInboxOperationsStore` | dead-letter, retention, diagnostics, query, purge roles | `IInboxManager`, retention and cleanup services |
| `IOutboxProcessingStore` | `IOutboxStore`, `IOutboxLeaseStore`, `IOutboxStateWriter` | `PipelinedOutboxProcessor`, `IOutbox.EnqueueAsync` |
| `IOutboxOperationsStore` | dead-letter, retention, diagnostics, query, purge roles | `IOutboxManager`, retention and cleanup services |

PostgreSQL and EF Core stores implement all roles on one implementation class. InMemory stores do the same for tests.

### Retention cutoff semantics

Cleanup services call `IInboxRetentionStore.DeleteCompletedOlderThanAsync` and `IOutboxRetentionStore.DeletePublishedOlderThanAsync` with a cutoff timestamp. Implementations compare the cutoff against the effective terminal timestamp:

| Store | Effective timestamp | SQL expression |
| --- | --- | --- |
| Inbox | Completion time when recorded, otherwise acceptance time | `COALESCE(completed_at, created_at)` |
| Outbox | Publication time when recorded, otherwise enqueue time | `COALESCE(published_at, created_at)` |

Schema version 1 includes `completed_at`, `published_at`, and operational history columns such as `last_attempted_at` and `dead_lettered_at`. Retention deletes rows based on when work finished, not when it was first accepted. A message accepted long ago but completed recently stays until the cutoff passes its completion time.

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

Broker clients implement `IMessageTransport` and `IMessageConsumer` from `LiteBus.Transport.Abstractions`. Shared dispatch logic lives in `LiteBus.Inbox.Dispatch` and `LiteBus.Outbox.Dispatch`. Broker-specific packages (`*.Dispatch.Amqp`, `*.Dispatch.InMemory`) register the matching transport module with the shared dispatcher. Ingress uses `LiteBus.Inbox.Ingress` with broker packages such as `LiteBus.Inbox.Ingress.Amqp`. Shared circuit breaker metrics and header value parsing live in `LiteBus.Transport`; envelope header mapping lives in the dispatch and ingress adapter packages.

| Package | Layer | Broker | Destination mapping |
| --- | --- | --- | --- |
| `LiteBus.Transport.Amqp` | 2 | RabbitMQ | `Destination` = exchange; `Route` = routing key |
| `LiteBus.Transport.AzureServiceBus` | 2 | Azure Service Bus | `Destination` = queue or topic; `Route` = subject |
| `LiteBus.Transport.Aws` | 2 | Amazon SQS | `Destination` = queue URL |
| `LiteBus.Transport.InMemory` | 2 | `System.Threading.Channels` | `Destination` = logical queue name |
| `LiteBus.Transport.Kafka` | 2 | Apache Kafka (Confluent) | `Destination` = topic; `Route` = record key |

Register one transport module per process. Each module registers `IMessageTransport`, `IMessageConsumer`, and the shared `LiteBus.Transport` circuit breaker metrics.

```csharp
inbox.UseAmqpDispatch(
    o => o.Topic = "orders.commands",
    new AmqpConnectionOptions { Uri = new Uri(configuration["Amqp:Uri"]!) });

outbox.UseAmqpDispatch(
    o => o.Topic = "orders.events",
    new AmqpConnectionOptions { Uri = new Uri(configuration["Amqp:Uri"]!) });

// In-memory transport for pipeline tests without an external broker
inbox.UseInMemoryDispatch(o => o.Topic = "commands");
outbox.UseInMemoryDispatch(o => o.Topic = "events");
```

### Kafka at-least-once semantics

`LiteBus.Transport.Kafka` uses manual offset commit. `TransportMessage.AcceptAsync` commits the consumed offset. `ReturnToQueueAsync` and `DiscardAsync` do not rewind partition offsets; uncommitted records are redelivered after consumer restart or rebalance. Kafka has no queue-style lease equivalent. Pair Kafka ingress with inbox idempotency keys and treat handlers as idempotent.

### Transport resilience capability matrix

Minimum acknowledgement and recovery behavior implemented by each adapter:

| Provider | Ack (`AcceptAsync`) | Requeue (`ReturnToQueueAsync`) | Handler throw | Consumer reconnect |
| --- | --- | --- | --- | --- |
| AMQP (RabbitMQ) | `basic.ack` | `basic.nack` with requeue | Auto-nack with requeue in `AmqpConsumer` | Channel shutdown signals stop; caller restarts consumer |
| InMemory | Remove from channel | Re-enqueue on channel | Re-enqueue by default | N/A (in-process) |
| Azure Service Bus | `CompleteMessage` | `AbandonMessage` | Abandon for retry | Exponential backoff restart loop in `AzureServiceBusConsumer` |
| AWS SQS | `DeleteMessage` | `ChangeMessageVisibility(0)` | Visibility reset to 0 for retry | Poll loop continues after receive errors |
| Kafka | Offset commit | No-op (documented) | Offset not committed when handler throws before ack | Consumer restart / rebalance redelivers uncommitted offsets |

Broker dispatch extensions register transport with the dispatcher. AMQP ingress bootstraps `AmqpTransportModule` from `AmqpInboxIngressOptions.Connection` when `IMessageConsumer` is not already registered.

### Dispatch tracing

Transport publish and consume paths emit OpenTelemetry activities from `LiteBus.Transport` using stable names `transport.publish` and `transport.consume`. Register the activity source with your tracer provider alongside processor spans.

## Dispatch Axis

Dispatch adapters turn a leased envelope into a side effect. Core processors call `IInboxDispatcher.DispatchAsync` or `IOutboxDispatcher.DispatchAsync` and record success or failure based on thrown exceptions.

```text
Inbox processor
  -> IInboxDispatcher.DispatchAsync(InboxEnvelope)
     -> Inbox.Dispatch.InProcess: deserialize, require ICommand, ICommandMediator.SendAsync
     -> Inbox.Dispatch + *.Dispatch.Amqp / *.Dispatch.InMemory: publish via IMessageTransport

Outbox processor
  -> IOutboxDispatcher.DispatchAsync(OutboxEnvelope)
     -> Outbox.Dispatch.InProcess: deserialize, IEventMediator.PublishAsync
     -> Outbox.Dispatch + *.Dispatch.Amqp / *.Dispatch.InMemory: publish via IMessageTransport with contract headers
```

```mermaid
flowchart TB
  IP[IInboxProcessor]
  ID[IInboxDispatcher]
  INPROC[CommandInboxDispatcher]
  AMQPI[TransportInboxDispatcher + AmqpTransport]
  IP --> ID
  ID --> INPROC
  ID --> AMQPI

  OP[IOutboxProcessor]
  OD[IOutboxDispatcher]
  OUTINPROC[EventOutboxDispatcher]
  AMQPO[TransportOutboxDispatcher + AmqpTransport]
  OP --> OD
  OD --> OUTINPROC
  OD --> AMQPO
```

Register exactly one dispatcher per durable path. Processor background services validate this at startup.

## Processor pipeline

Inbox and outbox use `PipelinedInboxProcessor` and `PipelinedOutboxProcessor` exclusively. Each pass leases a batch, fans envelopes to `DispatcherConcurrency` workers, renews leases on a heartbeat interval, and persists terminal outcomes immediately.

| Option | Default | Role |
| --- | --- | --- |
| `DispatcherConcurrency` | `1` | Parallel dispatch workers per processor instance |
| `LeaseHeartbeatInterval` | 15 seconds | Renews active leases during slow handlers (must be `<= LeaseDuration / 2`) |
| `HonorShutdownTokenOnPersist` | `false` | When `false`, terminal `PersistAsync` uses `CancellationToken.None`; when `true`, passes shutdown token (faster drain, duplicate-dispatch risk) |
| `TenantId` | `null` | Limits leasing to one tenant partition |

`IProcessorEnvelopeHook` implementations from `LiteBus.Orchestration.Abstractions` run around each leased envelope. Inbox and outbox map envelopes through adapters. `EnableSaga()` registers saga hooks without coupling `LiteBus.Saga` to inbox abstractions.

Set `DispatcherConcurrency` above `1` only when handlers are safe to run in parallel. Background services create a per-message DI scope so scoped handlers (for example `DbContext`) resolve correctly.

### Delivery semantics (at-least-once)

Durable paths guarantee **at-least-once** execution and publication, not exactly-once side effects. Handlers, dispatchers, and downstream consumers must be idempotent or deduplicate with `IdempotencyKey` and application logic. A crash between external side effect and terminal persist can produce duplicates.

### Transactional EF behavior

On the transactional EF path, duplicate `message_id` or `idempotency_key` conflicts cause `SaveChanges` to fail and roll back the entire unit of work. Provider-specific upsert for silent idempotent inserts is not shipped; see [Roadmap](Roadmap.md).

### Encryption rotation

`IPayloadEncryptor` key rotation is an application responsibility. LiteBus stores ciphertext as opaque bytes; plan re-encryption or multi-key decrypt outside the framework.

### Instrument stability (CR-96)

Public `const` instrument and activity names on `LiteBusInboxTelemetry`, `LiteBusOutboxTelemetry`, `LiteBusTransportTelemetry`, and adapter meter types are consumer contract. Renames or removals are breaking changes.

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

## Saga orchestration

Saga integrates through `inbox.EnableSaga()` from `LiteBus.Saga.InboxIntegration`. Saga depends on `LiteBus.Orchestration.Abstractions` (`IProcessorEnvelopeHook`), not inbox types on its public surface. The inbox core invokes hooks through an envelope adapter.

| Package | Layer | Responsibility |
| --- | --- | --- |
| `LiteBus.Orchestration.Abstractions` | 1 | `IProcessorEnvelopeHook`, orchestration-neutral envelope contract |
| `LiteBus.Saga.Abstractions` | 1 | `ISagaStore`, `ISagaContext`, saga state registry |
| `LiteBus.Saga` | 2 | `SagaProcessorHook` implementation |
| `LiteBus.Saga.InboxIntegration` | 4 | `EnableSaga()` on `InboxModuleBuilder` |
| `LiteBus.Saga.Storage.PostgreSql` | 4 | PostgreSQL saga instance persistence |

```csharp
inbox.EnableSaga(registry =>
{
    registry.Register<OrderSagaState>("process-order");
    inbox.UsePostgreSqlSagaStorage(pg => pg.UseDataSource(dataSource));
});
```

Saga state is command-centric today (`LiteBus.Saga.Abstractions` references command contracts). Applications own state POCOs and completion rules.

## Payload Encryption and Tenant Isolation

`IPayloadEncryptor` protects serialized payload bodies at rest. Register it through `UsePayloadEncryption()` on inbox and outbox module builders. Contract name and version remain plaintext so leasing, routing, and diagnostics continue to work.

`ITenantRoutingStrategy` resolves transport destinations and optional processor lease filters for multi-tenant deployments. Set `TenantId` on accept/enqueue options or processor options to scope lease queries in PostgreSQL, EF Core, and InMemory stores.

```csharp
inbox.UsePayloadEncryption(myEncryptor);
outbox.UsePayloadEncryption(myEncryptor);

inbox.UseAmqpDispatch(
    o => { o.Topic = "commands"; o.TenantId = "tenant-a"; },
    new AmqpConnectionOptions { Uri = new Uri(configuration["Amqp:Uri"]!) });
```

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
registry.AddInboxModule(inbox =>
{
    inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    inbox.UseAmqpDispatch(
        o => o.DefaultDestination = "commands",
        new AmqpConnectionOptions { Uri = new Uri(configuration["Amqp:Uri"]!) });
    inbox.EnableInboxProcessor();
});
```

Do not add top-level `IModuleRegistry` shortcuts that skip the parent builder or context markers. v6 removed flat storage and dispatcher registrars; use nested `Use*` extensions only.

### Deferred capabilities (not shipped)

Documented in [Roadmap](Roadmap.md): built-in idempotency consumer middleware, per-contract `IRetryClassifier`, SQS FIFO and broker DLQ integration, multi-bus named instances, schema drift CLI, payload compression, and aggregate validation/authorization/caching LiteBus. Store-side `visible_after` covers delayed processing; broker-native delayed delivery beyond that is not shipped.

## Boundaries

- LiteBus mediates in process. Broker clients live in `LiteBus.Transport.*` adapter packages and are consumed by dispatch/ingress transport adapters.
- Core inbox and outbox do not reference Commands, Events, Npgsql, EF, or RabbitMQ.
- DI adapters translate descriptors; mediator code does not depend on Microsoft DI or Autofac.
- `LiteBus.Analyzers` validates registration patterns at compile time without runtime coupling.

## Next

Follow package boundaries in the [Dependency Graph](Dependency-Graph). For upgrade steps, read [Migration Guide v6](Migration-Guide-v6).
These are the conventions that keep a LiteBus codebase readable as it grows: how to shape messages, where to put logic, and how to test. Each one links to the page that explains the mechanism in depth. Read this after you are comfortable with the [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module), [Query Module](https://github.com/litenova/LiteBus/wiki/Query-Module), and [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module).

## 1. Message Design

- **Immutability**: Design your command, query, and event objects to be immutable. Use C# records or classes with `init`-only properties. This prevents state from being accidentally modified during processing.
  ```csharp
  // Good: Immutable record
  public sealed record CreateProductCommand(string Name, decimal Price) : ICommand<Guid>;
  ```
- **Clarity and Focus**: Each message should represent a single, well-defined action or piece of information. Avoid creating generic "god" messages that do too many things.
- **Naming Conventions**:
  - **Commands**: Use imperative verbs in the present tense (e.g., `CreateUser`, `UpdateAddress`).
  - **Queries**: Use descriptive nouns (e.g., `GetProductById`, `FindUsersByRole`).
  - **Events**: Use verbs in the past tense (e.g., `OrderShipped`, `UserRegistered`).
- **Return DTOs, Not Domain Entities**: Query handlers should return Data Transfer Objects (DTOs) or view models, not your internal domain entities. This creates a clean public contract for your application layer and prevents leaking domain logic.

## 2. Handler Design

- **Single Responsibility**: A handler should do one thing well. A command handler should execute its business logic; a pre-handler should validate; a post-handler should handle side effects like notifications.
- **Idempotency**: For critical operations (especially with the Command Inbox or in distributed systems), design your handlers to be idempotent. This means they can be safely executed multiple times with the same input without causing incorrect results.
- **Dependency Injection**: Handlers should be stateless. All dependencies (repositories, services, etc.) should be injected via the constructor.
- **Avoid Chaining**: Avoid having one handler call the mediator to send another message. This creates "magic" action-at-a-distance and makes the control flow very difficult to follow. For complex workflows, use a Saga or Process Manager pattern instead.

## 3. Pipeline Management

- **Use Pre-Handlers for Guard Clauses**: Pre-handlers are the ideal place for validation, permission checks, and other "guard clauses" that should run before any business logic.
- **Use Post-Handlers for Side Effects**: Post-handlers are perfect for operations that should occur *after* the main transaction has completed, such as publishing integration events, sending notifications, or clearing caches.
- **Centralize Cross-Cutting Concerns**: Use polymorphic dispatch on base interfaces (e.g., `IAuditableCommand`) to implement cross-cutting concerns like auditing and authorization in a single place.
- **Use Open Generic Handlers for Universal Concerns**: For cross-cutting logic that should apply to *all* messages of a given type (e.g., logging every command, validating every command), use open generic handlers instead of polymorphic dispatch. This avoids requiring each message to implement a shared interface.
  ```csharp
  // Single handler that applies to ALL commands; no interface changes needed
  public sealed class CommandLogger<T> : ICommandPreHandler<T> where T : ICommand { /* ... */ }
  module.Register(typeof(CommandLogger<>));
  ```
- **Prefer Open Generics over Duplicate Handlers**: If you find yourself writing the same pre/post handler logic for multiple message types, consolidate into a single open generic handler.

## 4. Error Handling

- **Throw Specific Exceptions**: In your handlers, throw specific, custom exceptions (e.g., `ProductNotFoundException`) instead of generic ones.
- **Use Error Handlers for Cross-Cutting Error Logic**: Implement `ICommandErrorHandler` (or query/event equivalents) to handle logging, metrics, or transforming exceptions into user-friendly error responses in a centralized way.

## 5. Configuration and Testing

- **Register Handlers at Startup**: Configure all your LiteBus modules and register your handlers during application startup for optimal performance.
- **Isolate Tests**: Use a library like `LiteBus.Testing` or a separate `AddLiteBus` host (or new `MessageRegistry`) per test so handler registrations do not leak across tests.
- **Unit Test Logic, Integration Test Pipelines**: Write fine-grained unit tests for the business logic inside your handlers. Write a smaller number of integration tests to verify that your most important pipelines (including pre/post handlers) are wired correctly.

## Next

Read [Cookbook and Scenarios](https://github.com/litenova/LiteBus/wiki/Cookbook-and-Scenarios) for worked recipes, then [Troubleshooting](https://github.com/litenova/LiteBus/wiki/Troubleshooting) for the exceptions you may hit.This page moved to [Inbox](Inbox.md).

LiteBus v6 uses the neutral **inbox** module. Accept commands with `IInbox.AcceptAsync`, configure behavior through `InboxOptions`, and receive `InboxReceipt<T>` at the call site.

See [Inbox](Inbox.md) for the contract and registration reference, or [Migration Guide v6](Migration-Guide-v6.md) when moving an existing application to v6.
A command is a request to change state: create an order, update stock, cancel a subscription. This page covers the command side of LiteBus in full: the command contracts, the handler interfaces, the four pipeline stages a command passes through, and how to send one. It is for a developer writing command handlers. You should have read [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started) first.

A command in LiteBus has two defining rules. It is handled by exactly one handler, and it expresses an intent to change something. If zero handlers or more than one handler are registered for a command, mediation throws rather than guessing. Name commands as imperatives: `CreateProductCommand`, `UpdateStockLevelCommand`, `CancelSubscriptionCommand`.

## Command contracts

A command implements one of two interfaces depending on whether the caller needs a return value.

### `ICommand` (no result)

Use `ICommand` when the caller only needs to know the operation succeeded. Success is the absence of an exception; failure is an exception. Model the command as an immutable record or a class with `init`-only properties so it cannot change after construction.

```csharp
public sealed record UpdateStockLevelCommand(Guid ProductId, int NewQuantity) : ICommand;
```

### `ICommand<TResult>`

Use `ICommand<TResult>` when the caller needs a value back, most often the identity of something just created.

```csharp
public sealed record CreateProductCommand(string Name, decimal Price) : ICommand<ProductDto>;
```

Returning a result from a state-changing command is a deliberate exception to strict CQS. LiteBus allows it because returning a generated id or a created DTO from the same call is more practical than forcing a follow-up query. Keep the returned value small; a command is not a query.

## Command handlers

The handler holds the business logic and is the one place a command is processed. There is one handler interface per command shape.

| Command | Handler interface | Method |
| --- | --- | --- |
| `ICommand` | `ICommandHandler<TCommand>` | `Task HandleAsync(TCommand, CancellationToken)` |
| `ICommand<TResult>` | `ICommandHandler<TCommand, TResult>` | `Task<TResult> HandleAsync(TCommand, CancellationToken)` |

```csharp
public sealed class UpdateStockLevelCommandHandler : ICommandHandler<UpdateStockLevelCommand>
{
    private readonly IProductRepository _repository;

    public UpdateStockLevelCommandHandler(IProductRepository repository) => _repository = repository;

    public async Task HandleAsync(UpdateStockLevelCommand command, CancellationToken cancellationToken = default)
    {
        var product = await _repository.GetAsync(command.ProductId, cancellationToken);
        product.SetStock(command.NewQuantity);
        await _repository.SaveAsync(product, cancellationToken);
    }
}
```

```csharp
public sealed class CreateProductCommandHandler : ICommandHandler<CreateProductCommand, ProductDto>
{
    private readonly IProductRepository _repository;

    public CreateProductCommandHandler(IProductRepository repository) => _repository = repository;

    public async Task<ProductDto> HandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        var product = new Product(command.Name, command.Price);
        await _repository.SaveAsync(product, cancellationToken);
        return new ProductDto(product.Id, product.Name, product.Price);
    }
}
```

Inject dependencies through the constructor. Handlers resolve from the container per mediation, so a scoped `DbContext` works as expected inside a request scope.

## The command pipeline

Around that single main handler, a command passes through three optional stages. Each stage is a separate interface you implement and register; LiteBus discovers them during `RegisterFromAssembly`. The order for one command is: pre-handlers, main handler, post-handlers, with error-handlers invoked instead of post-handlers when any stage throws.

### Pre-handlers and validators

A pre-handler runs before the main handler. Throwing in a pre-handler stops the pipeline before any state changes, which makes pre-handlers the place for validation and authorization.

`ICommandValidator<TCommand>` is a pre-handler with a name that documents intent. It is identical in behavior to `ICommandPreHandler<TCommand>`; choose the validator interface when the step's only job is to reject bad input.

```csharp
public sealed class CreateProductValidator : ICommandValidator<CreateProductCommand>
{
    public Task ValidateAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        if (command.Price <= 0)
            throw new ValidationException("Price must be positive.");

        return Task.CompletedTask;
    }
}
```

```csharp
public sealed class EnsureNameIsUnique : ICommandPreHandler<CreateProductCommand>
{
    private readonly IProductRepository _repository;

    public EnsureNameIsUnique(IProductRepository repository) => _repository = repository;

    public async Task PreHandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        if (await _repository.NameExistsAsync(command.Name, cancellationToken))
            throw new ConflictException($"A product named '{command.Name}' already exists.");
    }
}
```

### Post-handlers

A post-handler runs after the main handler returns successfully. It receives the command and the result, which makes it the natural place to publish a follow-up event or invalidate a cache. Two shapes exist: `ICommandPostHandler<TCommand, TResult>` receives the typed result, `ICommandPostHandler<TCommand>` receives the result as `object?`.

```csharp
public sealed class PublishProductCreated : ICommandPostHandler<CreateProductCommand, ProductDto>
{
    private readonly IEventMediator _eventMediator;

    public PublishProductCreated(IEventMediator eventMediator) => _eventMediator = eventMediator;

    public Task PostHandleAsync(CreateProductCommand command, ProductDto? result, CancellationToken cancellationToken = default)
    {
        return result is null
            ? Task.CompletedTask
            : _eventMediator.PublishAsync(new ProductCreatedEvent(result.Id), cancellationToken);
    }
}
```

### Error-handlers

An error-handler runs when any stage throws. Implement `ICommandErrorHandler<TCommand>`; the method receives the command, the partial result if any, and the exception. If no error-handler is registered for the command, LiteBus rethrows the original exception to the caller with its stack trace intact. An error-handler that does not rethrow swallows the exception, so rethrow unless you intend to recover.

```csharp
public sealed class LogPaymentFailure : ICommandErrorHandler<ProcessPaymentCommand>
{
    private readonly ILogger<LogPaymentFailure> _logger;

    public LogPaymentFailure(ILogger<LogPaymentFailure> logger) => _logger = logger;

    public Task HandleErrorAsync(ProcessPaymentCommand command, object? result, Exception exception, CancellationToken cancellationToken = default)
    {
        _logger.LogError(exception, "Payment failed for order {OrderId}", command.OrderId);
        throw exception; // rethrow: this handler observes, it does not recover
    }
}
```

The exact ordering of these stages, including global versus specific handlers and how `Abort` short-circuits the pipeline, is on [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).

## Sending a command

Inject `ICommandMediator` and call `SendAsync`. The overload you call depends on whether the command returns a result.

```csharp
public interface ICommandMediator
{
    Task SendAsync(ICommand command, CommandMediationSettings? settings = null, CancellationToken cancellationToken = default);
    Task<TCommandResult> SendAsync<TCommandResult>(ICommand<TCommandResult> command, CommandMediationSettings? settings = null, CancellationToken cancellationToken = default);
}
```

```csharp
[ApiController]
[Route("products")]
public class ProductsController : ControllerBase
{
    private readonly ICommandMediator _commandMediator;

    public ProductsController(ICommandMediator commandMediator) => _commandMediator = commandMediator;

    [HttpPost]
    public async Task<ActionResult<ProductDto>> Create(CreateProductCommand command)
    {
        var product = await _commandMediator.SendAsync(command);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    [HttpPut("{id}/stock")]
    public async Task<IActionResult> UpdateStock(Guid id, UpdateStockLevelCommand command)
    {
        await _commandMediator.SendAsync(command);
        return NoContent();
    }
}
```

The optional `CommandMediationSettings` carries handler filter tags and per-call context items; see [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering).

## Deferring a command to the inbox

`SendAsync` always runs the command now, in the current process. When you instead want to accept a command, store it, and execute it later with at-least-once delivery, use `IInbox.AcceptAsync`. Only `ICommand` (no result) can be stored, because a future execution has no caller to return a result to.

```csharp
var receipt = await inbox.AcceptAsync(
    new ProcessPaymentCommand(orderId, amount),
    new InboxOptions { IdempotencyKey = $"payment:{orderId}" },
    cancellationToken);
```

The inbox, its stores, dispatch adapters, and the processor that drains it are covered in full on [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox).

## Shared features

The pipeline mechanics below apply to commands, queries, and events alike. Each has a dedicated page:

- [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority): order pre- and post-handlers with `[HandlerPriority]`.
- [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering): select handlers per call with tags or predicates.
- [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context): share state across handlers and override results.
- [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch): handle a base command type for all derived commands.
- [Generic Messages & Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers) and [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers): reusable command handlers and cross-cutting steps.
- [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work): raise domain events from aggregates near the transaction boundary.

## Best practices

- **Immutability.** Define commands as records or `init`-only classes. A command is a message, not a mutable buffer.
- **One operation.** A command should represent a single business action. Splitting unrelated changes keeps handlers and failures easy to reason about.
- **Validate in pre-handlers.** Reject bad input before the main handler runs, so state never changes on invalid commands.
- **Idempotency for retried work.** Commands processed through the inbox can be delivered more than once. Make their handlers safe to run twice, keyed on an idempotency value.

## Next

Read the [Query Module](https://github.com/litenova/LiteBus/wiki/Query-Module) for the read side, then the [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module) for publish-subscribe.This page explains how to build, test, and document LiteBus when contributing. It reflects the rules in the repository's `AGENTS.md`, which automated agents and human contributors both follow. Read it before opening a pull request.

## Build

The solution uses the `.slnx` format. Build the whole solution from the repository root:

```bash
dotnet build LiteBus.slnx
```

`StyleCop.Analyzers` is referenced from `src/Directory.Build.props`. Only documentation rule categories (SA1600 through SA1629) are warnings; layout and naming rules are disabled so existing code does not churn. Fix documentation analyzer warnings before finishing a change under `src/`. File header rules (SA1633 and related) are disabled, so do not add copyright or license banners.

## Test

Run all tests:

```bash
dotnet test LiteBus.slnx
```

`LiteBus.Storage.PostgreSql.IntegrationTests` uses Testcontainers and needs a running Docker daemon. Without Docker those tests are skipped with a message saying so. To run the unit tests only:

```bash
dotnet test LiteBus.slnx --filter "FullyQualifiedName!~PostgreSql"
```

See [Testing LiteBus](https://github.com/litenova/LiteBus/wiki/Testing-LiteBus) for the in-memory test patterns and the registry-clearing helper used in host-based tests.

## XML documentation

All C# under `src/` must carry XML documentation (`///`) on every construct, including `private` and `internal` members. This covers types, members, constructors, properties, and private and internal fields. The required tags per construct:

| Construct | Required tags |
| --- | --- |
| Type | `<summary>`; `<remarks>` when behavior is non-obvious |
| Member (any accessibility) | `<summary>`; `<param>` per parameter; `<returns>` when not void; `<typeparam>` per type parameter |
| Field (private and internal) | `<summary>` describing role and lifetime |
| Explicit interface implementation | `<inheritdoc />` or an explicit `<summary>` |
| Property | `<summary>`; `<value>` when the value's meaning is not obvious from the name |

Match the existing style: indent summary text with four spaces after the opening tag, use `<see cref="TypeName" />` for solution references, and use `<see langword="null" />`, `<see langword="true" />`, and `<see langword="false" />` where appropriate. Do not add documentation that only restates the identifier.

`tests/`, `samples/`, and `benchmarks/` are exempt unless a task says otherwise.

## Changelog

Update `Changelog.md` under `v5.0.0` when public API or documented behavior changes. Docs-only changes that do not alter behavior do not need a changelog entry.

## Pull request expectations

- Follow existing naming, project layout, and module patterns.
- Keep changes scoped to the task.
- Build the solution and fix documentation analyzer warnings before submitting.
- Run the test suite; if you cannot run Docker, say so in the pull request and rely on CI for the PostgreSQL integration tests.

## Next

To see where the project is headed and which packages are planned, read the [Roadmap](https://github.com/litenova/LiteBus/wiki/Roadmap).
This page collects recipe-style solutions to scenarios you hit when building with LiteBus: contextual handling, caching, result overriding, validation, durable wiring, and more. Each recipe is self-contained and links to the concept page behind it. Use it as a lookup once you know the basics from [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started).

## Recipe: Contextual Scenario Handling

**Problem**: You need to process the same command differently based on where the request came from. For example, a command from a public API needs stricter validation than one from an internal admin tool.

**Solution**: Use handler tags to create context-specific pipelines.

### 1. Define Your Contexts

Create a static class to hold your context tags. This avoids magic strings.

```csharp
public static class RequestContexts
{
    public const string PublicApi = "PublicAPI";
    public const string AdminPortal = "AdminPortal";
}
```

### 2. Tag Your Handlers

Apply the `[HandlerTag]` attribute to handlers that should only run in a specific context.

```csharp
// This validator only runs for requests from the public API.
[HandlerTag(RequestContexts.PublicApi)]
public class StrictUserUpdateValidator : ICommandValidator<UpdateUserCommand>
{
    public Task ValidateAsync(UpdateUserCommand command, CancellationToken cancellationToken)
    {
        // Public API cannot change a user's role.
        if (command.Role != null)
        {
            throw new ValidationException("Role cannot be changed via the public API.");
        }
        return Task.CompletedTask;
    }
}

// This handler is untagged, so it runs for ALL contexts.
public class CommonUserUpdateValidator : ICommandValidator<UpdateUserCommand>
{
    public Task ValidateAsync(UpdateUserCommand command, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(command.Email))
        {
            throw new ValidationException("Email is required.");
        }
        return Task.CompletedTask;
    }
}
```

### 3. Mediate with Context

When sending the command, specify the context tag.

```csharp
// In your Public API controller:
[HttpPut("{id}")]
public async Task<IActionResult> UpdateUser(Guid id, UpdateUserCommand command)
{
    // Send the command with the "PublicAPI" context.
    // This will trigger both the StrictUserUpdateValidator and the CommonUserUpdateValidator.
    await _commandMediator.SendAsync(command, RequestContexts.PublicApi);
    return NoContent();
}

// In your Admin Portal controller:
[HttpPut("{id}")]
public async Task<IActionResult> UpdateUserFromAdmin(Guid id, UpdateUserCommand command)
{
    // Send the command with the "AdminPortal" context.
    // This will ONLY trigger the CommonUserUpdateValidator, as the strict validator is not tagged for this context.
    await _commandMediator.SendAsync(command, RequestContexts.AdminPortal);
    return NoContent();
}
```

**Result**: You have successfully implemented different validation rules for the same command without `if/else` logic in your handlers, keeping them clean and focused.

---

## Recipe: Cross-Cutting Logging with Open Generic Handlers

**Problem**: You want every command in your application to be logged before and after execution, without modifying any existing command handlers.

**Solution**: Use open generic pre- and post-handlers that automatically apply to all commands.

### 1. Define the Open Generic Handlers

```csharp
public sealed class CommandLoggingPreHandler<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    private readonly ILogger<CommandLoggingPreHandler<TCommand>> _logger;

    public CommandLoggingPreHandler(ILogger<CommandLoggingPreHandler<TCommand>> logger)
    {
        _logger = logger;
    }

    public Task PreHandleAsync(TCommand message, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Starting command: {CommandType}", typeof(TCommand).Name);
        return Task.CompletedTask;
    }
}

public sealed class CommandLoggingPostHandler<TCommand> : ICommandPostHandler<TCommand>
    where TCommand : ICommand
{
    private readonly ILogger<CommandLoggingPostHandler<TCommand>> _logger;

    public CommandLoggingPostHandler(ILogger<CommandLoggingPostHandler<TCommand>> logger)
    {
        _logger = logger;
    }

    public Task PostHandleAsync(TCommand message, object? messageResult, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Completed command: {CommandType}", typeof(TCommand).Name);
        return Task.CompletedTask;
    }
}
```

### 2. Register

If the open generic handlers are in the same assembly you're scanning, `RegisterFromAssembly` discovers them automatically:

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddCommandModule(module =>
    {
        // Discovers both open generic and concrete handlers
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

If they're in a **different assembly** (e.g., a shared infrastructure library), register them explicitly:

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddCommandModule(module =>
    {
        // From external library
        module.Register(typeof(CommandLoggingPreHandler<>));
        module.Register(typeof(CommandLoggingPostHandler<>));

        // Scan this assembly for concrete command handlers
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

### 3. Result

Every command automatically gets logging:

```
Starting command: CreateProductCommand
Completed command: CreateProductCommand
Starting command: UpdateStockLevelCommand
Completed command: UpdateStockLevelCommand
```

No changes to existing handlers or commands are required. New commands added in the future will also be logged automatically.

---

## Recipe: Generic FluentValidation Integration

**Problem**: You have FluentValidation validators for your commands and want them to run automatically in the LiteBus pipeline without writing a pre-handler for each command.

**Solution**: Create a single open generic pre-handler that resolves the correct `IValidator<T>` from DI.

### 1. Define the Generic Validator

```csharp
public sealed class FluentValidationPreHandler<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    private readonly IEnumerable<IValidator<TCommand>> _validators;

    public FluentValidationPreHandler(IEnumerable<IValidator<TCommand>> validators)
    {
        _validators = validators;
    }

    public async Task PreHandleAsync(TCommand message, CancellationToken cancellationToken = default)
    {
        if (!_validators.Any()) return;

        var context = new ValidationContext<TCommand>(message);
        var results = await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(context, cancellationToken)));

        var failures = results
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count > 0)
        {
            throw new ValidationException(failures);
        }
    }
}
```

### 2. Register

If the open generic validator is in the same assembly you're scanning, `RegisterFromAssembly` discovers it automatically:

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddCommandModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly); // picks up FluentValidationPreHandler<> too
    });
});

// Register your FluentValidation validators
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

If the handler is in a **different assembly**, register it explicitly:

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddCommandModule(module =>
    {
        module.Register(typeof(FluentValidationPreHandler<>)); // from external library
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});

builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

**Result**: Every command is validated automatically. Commands without a registered `IValidator<T>` are passed through without validation. Commands with validators are validated before the main handler runs.

---

## Recipe: Overriding the Result from a Post-Handler

**Problem**: Your post-handler needs to replace the result returned to the caller, for example to enrich a result with data from a downstream service, or to transform an immutable result object (such as a `FluentResults` `Result<T>`). Post-handler methods return `Task`, so there is no return-value path for replacing the result directly.

**Solution**: Write the replacement result to `AmbientExecutionContext.Current.MessageResult`. After all post-handlers in the pipeline complete, the mediator inspects this property. If it is non-null, the value is cast to `TMessageResult` and returned to the caller in place of the main handler's original result.

### How It Works

1. The main handler runs and produces a result.
2. Post-handlers execute in priority order.
3. **After all post-handlers complete**, the mediator checks `AmbientExecutionContext.Current.MessageResult`.
4. If the property is non-null, its value is returned to the caller instead of the main handler's result.

> **Last Write Wins**: If multiple post-handlers each write to `MessageResult`, the value present after the _final_ post-handler in the chain is the one returned. This is by design: later post-handlers have the full picture and can correct earlier ones.

> **Scope**: This feature applies to commands with results (`ICommand<TResult>`) and queries (`IQuery<TResult>`). It does not apply to void commands (`ICommand`) or events. Writing to `MessageResult` in a void command pipeline is silently ignored.

### Example

```csharp
public class EnrichResultPostHandler(IDemoService demoService)
    : ICommandPostHandler<MyCommand, Result<MyResponse>>
{
    public async Task PostHandleAsync(
        MyCommand message,
        Result<MyResponse>? messageResult,
        CancellationToken cancellationToken = default)
    {
        if (messageResult is { IsSuccess: true })
        {
            var serviceResult = await demoService.DoWork(messageResult.Value, cancellationToken);

            if (serviceResult.IsFailed)
            {
                // Write the replacement result to the execution context.
                // The mediator will return this value to the caller instead of the original result.
                AmbientExecutionContext.Current.MessageResult =
                    messageResult.WithErrors(serviceResult.Errors);
            }
        }
    }
}
```

**Result**: The caller receives the enriched or transformed result without any changes to the command contract or the main handler.

---

## Recipe: PostgreSQL Inbox, command dispatch, and hosted processor

**Problem**: A payment workflow must survive process restarts. Commands accepted at the API should run later with at-least-once delivery through in-process handlers.

**Solution**: Register storage, `UseCommandInboxDispatcher`, and `EnableInboxProcessor` inside `AddInboxModule`. Accept commands with `IInbox.AcceptAsync`.

### 2. Wire modules

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(ProcessPaymentCommand).Assembly));

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseProcessorOptions(new InboxProcessorOptions { BatchSize = 50 });
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

### 3. Accept the command

```csharp
var receipt = await inbox.AcceptAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new InboxOptions
    {
        IdempotencyKey = $"payment:{paymentId}",
        CorrelationId = correlationId
    },
    cancellationToken);
```

---

## Recipe: PostgreSQL outbox with AMQP transport dispatch

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        outbox.UseAmqpDispatch(
            o => o.Topic = "orders.order-submitted", new AmqpConnectionOptions
            {
                Uri = new Uri(configuration.GetConnectionString("Amqp"!)
            }));
        outbox.EnableOutboxProcessor();
    });
});
```

```csharp
await outbox.EnqueueAsync(
    new OrderSubmitted { OrderId = orderId },
    new OutboxOptions { Topic = "orders.order-submitted", CorrelationId = correlationId },
    cancellationToken);
```

---

## Recipe: AMQP inbox ingress with command dispatch

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(ProcessPaymentCommand).Assembly));

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
        inbox.UseAmqpIngress(ingress =>
        {
            ingress.UseOptions(new AmqpInboxIngressOptions
            {
                QueueName = "commands.inbox",
                Connection = { Uri = new Uri(configuration.GetConnectionString("Amqp")!) }
            });
        });
        inbox.EnableInboxProcessor();
    });
});
```

---

## Recipe: EF Core outbox with in-process event dispatch

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddEventModule(e => e.RegisterFromAssembly(typeof(OrderSubmittedHandler).Assembly));

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.UseEfCoreStorage(ef => ef.UseDbContext<AppDbContext>());
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

---

## Recipe: InMemory inbox and outbox for unit tests

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.Register<ProcessPaymentCommandHandler>());
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
    });
});
```

---

## Recipe: Full ingress to inbox to handler to outbox to AMQP

```csharp
builder.Services.AddLiteBus(builder =>
{
    var amqp = new AmqpTransportModule(new AmqpConnectionOptions
    {
        Uri = new Uri(configuration.GetConnectionString("Amqp")!)
    });

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
        inbox.UseAmqpIngress(i => i.UseOptions(new AmqpInboxIngressOptions { QueueName = "commands.inbox" }));
        inbox.EnableInboxProcessor();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<PaymentProcessed>("payments.payment-processed", 1);
        outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        outbox.UseAmqpDispatch(o => o.Topic = "payments.events", amqp);
        outbox.EnableOutboxProcessor();
    });
});
```

Command handlers call `IOutbox.EnqueueAsync` inside the same database transaction as domain writes.

## Next

Read [Troubleshooting](https://github.com/litenova/LiteBus/wiki/Troubleshooting) for the exceptions these recipes can surface, then [Best Practices](https://github.com/litenova/LiteBus/wiki/Best-Practices) for conventions.
The inbox and outbox modules define storage as narrow interfaces and ship PostgreSQL, EF Core, and InMemory implementations. When you need a different database, or want the outbox to publish to a message broker instead of in-process handlers, you implement these roles yourself. Read [Reliable Messaging](Reliable-Messaging.md) first.

## Why the roles are split

Acceptance code, the leasing processor, and result recording are separated so callers depend on minimal surfaces. A single class may implement all roles against one table, which is what built-in stores do.

## Inbox store roles

| Role | Used by | Responsibility |
| --- | --- | --- |
| `IInboxStore` | `IInbox.AcceptAsync` | Append a pending inbox envelope. On duplicate idempotency key, return the existing row. |
| `IInboxLeaseStore` | `PipelinedInboxProcessor` | Atomically claim due envelopes for one worker. |
| `IInboxStateWriter` | `PipelinedInboxProcessor` | `PersistAsync` terminal outcomes (completed, retry, dead-letter). |

The writer receives envelopes with identifier, contract name and version, payload, visibility, idempotency key, and tracing metadata already assigned. Write inside the caller's transaction boundary when one exists.

## Outbox store roles

| Role | Used by | Responsibility |
| --- | --- | --- |
| `IOutboxStore` | `IOutbox.EnqueueAsync` | Append a pending outbox envelope. |
| `IOutboxLeaseStore` | `PipelinedOutboxProcessor` | Atomically claim due messages. |
| `IOutboxStateWriter` | `PipelinedOutboxProcessor` | `PersistAsync` published, retry, or dead-letter state. |

## Dispatchers

```csharp
public interface IInboxDispatcher
{
    Task DispatchAsync(InboxEnvelope envelope, CancellationToken cancellationToken = default);
}

public interface IOutboxDispatcher
{
    Task DispatchAsync(OutboxEnvelope envelope, CancellationToken cancellationToken = default);
}
```

Register built-in dispatchers through nested `Use*` extensions:

| Path | In-process | External broker |
| --- | --- | --- |
| Inbox | `UseCommandInboxDispatcher()` — `LiteBus.Inbox.Dispatch.InProcess` | `UseAmqpDispatch(..., connectionOptions)` — `LiteBus.Inbox.Dispatch.Amqp`; `UseInMemoryDispatch(...)` — `LiteBus.Inbox.Dispatch.InMemory` |
| Outbox | `UseEventOutboxDispatcher()` — `LiteBus.Outbox.Dispatch.InProcess` | `UseAmqpDispatch(..., connectionOptions)` — `LiteBus.Outbox.Dispatch.Amqp`; `UseInMemoryDispatch(...)` — `LiteBus.Outbox.Dispatch.InMemory` |

Throw when dispatch fails; the processor records retry or dead-letter state from the exception.

## Registering custom implementations

Register store roles and dispatchers in DI, then reference them from custom module code or replace built-in registrations:

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<MyCommand>("my.command", 1);
    // custom store modules register IInboxStore / IInboxLeaseStore / IInboxStateWriter
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor();
});
```

## Guarantees your implementation must hold

- **Idempotent append.** Repeated idempotency key returns the existing row.
- **Atomic lease.** Two workers must never hold the same row at once.
- **Reclaimable expiry.** Expired leases become claimable again.
- **Terminal persist.** `PersistAsync` returns explicit outcomes when lease is lost (see `PersistResult`).

## Next

Read [Hosted services](Hosted-services.md) and [Troubleshooting](Troubleshooting.md).
LiteBus v6 splits packages by concern: runtime, messaging, semantic modules, durable orchestration, storage adapters, dispatch adapters, ingress adapters, and shared transport helpers. Applications reference only the packages they compose.

## Layer assignment

| Layer | Number | Packages |
|---|---|---|
| Platform contracts | 0 | `Runtime.Abstractions`, `Transport.Abstractions` |
| Domain abstractions | 1 | `Messaging.Abstractions`, `Commands.Abstractions`, `Events.Abstractions`, `Queries.Abstractions`, `Inbox.Abstractions`, `Outbox.Abstractions`, `Orchestration.Abstractions`, `Saga.Abstractions` |
| Core implementations | 2 | `Runtime`, `Messaging`, `Commands`, `Events`, `Queries`, `Inbox`, `Outbox`, `Saga`, `Transport`, `Transport.Amqp`, `Transport.AzureServiceBus`, `Transport.Aws`, `Transport.InMemory`, `Transport.Kafka` |
| Shared storage infrastructure | 3 | `Storage.PostgreSql`, `Storage.EntityFrameworkCore` |
| Integration adapters | 4 | `Inbox.Storage.*`, `Inbox.Dispatch.*`, `Inbox.Ingress.*`, `Outbox.Storage.*`, `Outbox.Dispatch.*`, `Saga.Storage.*` |
| Hosting / composition | 5 | `Runtime.Extensions.Microsoft.DI`, `Runtime.Extensions.Autofac`, `Runtime.Extensions.*.Hosting`, `*.Extensions.Microsoft.DependencyInjection`, `*.Extensions.Autofac`, `Extensions.All`, `Extensions.Microsoft.DependencyInjection`, `Extensions.Diagnostics.HealthChecks`, `Saga.InboxIntegration`, `Inbox.Extensions.OpenTelemetry`, `Outbox.Extensions.OpenTelemetry`, `Transport.Extensions.OpenTelemetry`, `Extensions.AspNetCore` |

Only the `LiteBus` aggregate meta-package bundles core LiteBus. Storage, dispatch, ingress, transport brokers, and OpenTelemetry packages remain opt-in.

## Layer Map

```text
Runtime.Abstractions
  -> Runtime
    -> Runtime.Extensions.Microsoft.DependencyInjection (minimal AddLiteBus host bridge)
    -> Runtime.Extensions.Autofac

Transport.Abstractions (no LiteBus project references)

Messaging.Abstractions -> Runtime.Abstractions
  -> Messaging
    -> Messaging.Extensions.Microsoft.DependencyInjection
    -> Messaging.Extensions.Autofac

Commands.Abstractions -> Messaging.Abstractions
Queries.Abstractions  -> Messaging.Abstractions
Events.Abstractions   -> Messaging.Abstractions

Orchestration.Abstractions -> Messaging.Abstractions

Inbox.Abstractions -> Messaging.Abstractions, Runtime.Abstractions
Outbox.Abstractions -> Messaging.Abstractions, Runtime.Abstractions

Inbox -> Inbox.Abstractions, Messaging, Orchestration.Abstractions, Runtime.Abstractions
Outbox -> Outbox.Abstractions, Messaging, Orchestration.Abstractions, Runtime.Abstractions

Orchestration.Abstractions -> Saga (SagaProcessorHook implements IProcessorEnvelopeHook)
Saga.InboxIntegration -> Saga, Inbox.Abstractions (EnableSaga builder extension)
Saga.Storage.PostgreSql -> Saga, Saga.Abstractions, Storage.PostgreSql, Inbox (IRequires ordering only)

Storage.PostgreSql (shared PG helpers)
  -> Inbox.Storage.PostgreSql
  -> Outbox.Storage.PostgreSql

Transport.Abstractions -> Transport (circuit breaker, header parsing)
  -> Transport.Amqp / Transport.AzureServiceBus / Transport.Aws / Transport.InMemory / Transport.Kafka
     (each transport broker module -> Runtime.Abstractions for IModule registration)

Inbox.Dispatch.InProcess / Inbox.Dispatch (shared) / Inbox.Dispatch.* -> Messaging (PayloadProtection, trace helpers)
Outbox.Dispatch.InProcess / Outbox.Dispatch (shared) / Outbox.Dispatch.* -> Messaging (PayloadProtection, trace helpers)
Inbox.Dispatch.Amqp -> Inbox.Dispatch, Transport.Amqp
Inbox.Dispatch.AzureServiceBus -> Inbox.Dispatch, Transport.AzureServiceBus
Inbox.Dispatch.Aws -> Inbox.Dispatch, Transport.Aws
Inbox.Dispatch.Kafka -> Inbox.Dispatch, Transport.Kafka
Inbox.Dispatch.InMemory -> Inbox.Dispatch, Transport.InMemory
Outbox.Dispatch.Amqp -> Outbox.Dispatch, Transport.Amqp
Outbox.Dispatch.AzureServiceBus -> Outbox.Dispatch, Transport.AzureServiceBus
Outbox.Dispatch.Aws -> Outbox.Dispatch, Transport.Aws
Outbox.Dispatch.Kafka -> Outbox.Dispatch, Transport.Kafka
Outbox.Dispatch.InMemory -> Outbox.Dispatch, Transport.InMemory
Inbox.Ingress / Inbox.Ingress.* -> Messaging.Abstractions (contract + serializer)
Inbox.Ingress.Amqp -> Inbox.Ingress, Transport.Amqp (no Inbox core reference)
Inbox.Ingress.AzureServiceBus / Inbox.Ingress.Aws / Inbox.Ingress.Kafka / Inbox.Ingress.InMemory -> Inbox.Ingress, matching Transport.*

Extensions.All -> semantic *.Extensions.Microsoft.DependencyInjection packages
Extensions.Microsoft.DependencyInjection -> Extensions.All (meta-package entry point)
Extensions.Diagnostics.HealthChecks -> Runtime.Abstractions
Extensions.AspNetCore -> Inbox.Abstractions, Outbox.Abstractions, Runtime.Abstractions

Runtime.Extensions.Microsoft.Hosting / Runtime.Extensions.Autofac.Hosting -> Runtime.Abstractions

LiteBus.Analyzers (Roslyn, no runtime dependency)
```

Semantic modules and durable core packages depend on Messaging and Runtime.Abstractions. Storage packages depend on abstractions and their store SDK. Dispatch packages depend on abstractions and their execution target (Messaging core when payload protection or trace helpers are required). Ingress packages depend on inbox abstractions and transport helpers; AMQP ingress does not reference the inbox core assembly because child modules are registered through `InboxModuleBuilder` composite ordering.

## Runtime.Abstractions edges

`Runtime.Abstractions` is layer 0. Packages below reference it directly for `IModule`, `IModuleConfiguration`, `DependencyDescriptor`, and related composition contracts. `Transport.Abstractions` does **not** reference `Runtime.Abstractions` (transport contracts are broker-neutral).

| Package | Why `Runtime.Abstractions` |
| --- | --- |
| `Messaging.Abstractions` | Handler pipeline settings, execution context, module-neutral mediation contracts |
| `Inbox.Abstractions` | `InboxModuleBuilder`, store role modules, diagnostic registration |
| `Outbox.Abstractions` | `OutboxModuleBuilder`, store role modules, diagnostic registration |
| `Commands`, `Events`, `Queries`, `Messaging`, `Inbox`, `Outbox`, `Saga` | Core `IModule` implementations and `Build()` registration |
| `*.Storage.*` | Storage sub-module `IModule` implementations |
| `*.Dispatch.*` | Dispatcher sub-module `IModule` implementations |
| `Transport.Amqp`, `Transport.InMemory`, `Transport.Kafka`, `Transport.AzureServiceBus`, `Transport.Aws` | Transport `IModule` registration |
| `Transport` | Transport metrics module registration (`TransportMetricsRegistration`) |
| `Runtime.Extensions.Microsoft.Hosting`, `Runtime.Extensions.Autofac.Hosting` | `IBackgroundService` / `IStartupTask` manifest bridging |
| `Extensions.AspNetCore` | Management endpoints read `LiteBusHostManifest` |
| `Extensions.Diagnostics.HealthChecks` | Health check reads manifest diagnostic descriptors |
| `Saga.Storage.PostgreSql` | PostgreSQL saga storage module registration |

Orchestration and saga abstractions do **not** reference `Runtime.Abstractions` directly; saga core and inbox/outbox cores pull runtime composition types where needed.

## v6 Package Table

| Package | Role | Depends on | External |
| --- | --- | --- | --- |
| `LiteBus.Runtime.Abstractions` | DI-neutral module registration | none | none |
| `LiteBus.Runtime` | Module registry and dependency descriptors | `Runtime.Abstractions` | none |
| `LiteBus.Runtime.Extensions.Microsoft.DependencyInjection` | Minimal Microsoft DI adapter for `AddLiteBus` | `Runtime`, `Runtime.Extensions.Microsoft.Hosting`, `Messaging`, `Messaging.Abstractions` | `Microsoft.Extensions.DependencyInjection.Abstractions` |
| `LiteBus.Runtime.Extensions.Autofac` | Autofac adapter | `Runtime`, `Runtime.Extensions.Microsoft.DependencyInjection`, `Runtime.Extensions.Autofac.Hosting` | `Autofac` |
| `LiteBus.Extensions.All` | Meta-package referencing semantic mediator Microsoft DI extensions | `Commands`, `Events`, `Queries`, `Messaging` mediator `*.Extensions.Microsoft.DependencyInjection` packages | none |
| `LiteBus.Extensions.Microsoft.DependencyInjection` | Application entry point meta-package (`AddLiteBus` with all semantic modules) | `Extensions.All` | none |
| `LiteBus.Extensions.Diagnostics.HealthChecks` | ASP.NET Core `IHealthCheck` adapter for manifest diagnostics | `Runtime.Abstractions` | `Microsoft.Extensions.Diagnostics.HealthChecks` |
| `LiteBus.Extensions.AspNetCore` | Management HTTP endpoints (`/litebus/*`) | `Inbox.Abstractions`, `Outbox.Abstractions`, `Runtime.Abstractions` | ASP.NET Core |
| `LiteBus.Messaging.Abstractions` | Handler contracts, mediation, execution context | `Runtime.Abstractions` | none |
| `LiteBus.Messaging` | Registry, mediators, serializer, contract registry | `Messaging.Abstractions`, `Runtime.Abstractions` | BCL `System.Text.Json` |
| `LiteBus.Commands.Abstractions` | Command contracts and handlers | `Messaging.Abstractions` | none |
| `LiteBus.Commands` | Command mediator and module | `Commands.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `LiteBus.Queries.Abstractions` | Query and stream query contracts | `Messaging.Abstractions` | none |
| `LiteBus.Queries` | Query mediator and module | `Queries.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `LiteBus.Events.Abstractions` | Event contracts and handlers | `Messaging.Abstractions` | none |
| `LiteBus.Events` | Event mediator and module | `Events.Abstractions`, `Messaging`, `Messaging.Abstractions`, `Runtime.Abstractions` | none |
| `LiteBus.Inbox.Abstractions` | Inbox contracts, envelopes, store roles, dispatcher contract | `Messaging.Abstractions`, `Runtime.Abstractions` | none |
| `LiteBus.Orchestration.Abstractions` | Axis-neutral processor envelope hooks (`IProcessorEnvelopeHook`) | `Messaging.Abstractions` | none |
| `LiteBus.Inbox` | `InboxWriter`, `InboxProcessor`, module, processor options | `Inbox.Abstractions`, `Messaging`, `Orchestration.Abstractions`, `Runtime.Abstractions` | none |
| `LiteBus.Inbox.Storage.PostgreSql` | Npgsql inbox store (all three store roles), optional `PostgreSqlInboxSchemaInitializer` | `Inbox.Abstractions`, `Storage.PostgreSql` | `Npgsql` |
| `LiteBus.Inbox.Storage.EntityFrameworkCore` | EF Core inbox store | `Inbox.Abstractions` | EF Core |
| `LiteBus.Inbox.Storage.InMemory` | Thread-safe in-memory inbox store | `Inbox.Abstractions` | none |
| `LiteBus.Inbox.Dispatch.InProcess` | Default `IInboxDispatcher` via `ICommandMediator` | `Inbox.Abstractions`, `Inbox`, `Commands.Abstractions`, `Messaging` | none |
| `LiteBus.Inbox.Dispatch` | Shared `TransportInboxDispatcher` and envelope mapping | `Inbox.Abstractions`, `Inbox`, `Messaging`, `Transport.Abstractions`, `Transport` | none |
| `LiteBus.Inbox.Dispatch.Amqp` | `UseAmqpDispatch` — AMQP transport inbox dispatch | `Inbox.Dispatch`, `Transport.Amqp` | none |
| `LiteBus.Inbox.Dispatch.AzureServiceBus` | `UseAzureServiceBusDispatch` | `Inbox.Dispatch`, `Transport.AzureServiceBus` | none |
| `LiteBus.Inbox.Dispatch.Aws` | `UseAwsSqsDispatch` | `Inbox.Dispatch`, `Transport.Aws` | none |
| `LiteBus.Inbox.Dispatch.Kafka` | `UseKafkaDispatch` | `Inbox.Dispatch`, `Transport.Kafka` | none |
| `LiteBus.Inbox.Dispatch.InMemory` | `UseInMemoryDispatch` — in-memory transport inbox dispatch | `Inbox.Dispatch`, `Transport.InMemory` | none |
| `LiteBus.Inbox.Ingress` | Map transport deliveries to `IInbox.AcceptAsync` | `Inbox.Abstractions`, `Messaging.Abstractions`, `Transport.Abstractions`, `Transport` | none |
| `LiteBus.Inbox.Ingress.Amqp` | `UseAmqpIngress` — AMQP inbox ingress | `Inbox.Abstractions`, `Inbox.Ingress`, `Messaging.Abstractions`, `Transport.Amqp`, `Transport`, `Runtime.Abstractions` | `Microsoft.Extensions.Logging.Abstractions` |
| `LiteBus.Inbox.Ingress.AzureServiceBus` | `UseAzureServiceBusIngress` | `Inbox.Abstractions`, `Inbox.Ingress`, `Messaging.Abstractions`, `Transport.AzureServiceBus`, `Transport`, `Runtime.Abstractions` | none |
| `LiteBus.Inbox.Ingress.Aws` | `UseAwsSqsIngress` | `Inbox.Abstractions`, `Inbox.Ingress`, `Messaging.Abstractions`, `Transport.Aws`, `Transport`, `Runtime.Abstractions` | none |
| `LiteBus.Inbox.Ingress.Kafka` | `UseKafkaIngress` | `Inbox.Abstractions`, `Inbox.Ingress`, `Messaging.Abstractions`, `Transport.Kafka`, `Transport`, `Runtime.Abstractions` | none |
| `LiteBus.Inbox.Ingress.InMemory` | `UseInMemoryIngress` | `Inbox.Abstractions`, `Inbox.Ingress`, `Messaging.Abstractions`, `Transport.InMemory`, `Transport`, `Runtime.Abstractions` | none |
| `LiteBus.Outbox.Abstractions` | Outbox contracts, envelopes, store roles, dispatcher contract | `Messaging.Abstractions`, `Runtime.Abstractions` | none |
| `LiteBus.Outbox` | `OutboxWriter`, `OutboxProcessor`, module | `Outbox.Abstractions`, `Messaging`, `Orchestration.Abstractions`, `Runtime.Abstractions` | none |
| `LiteBus.Saga.Abstractions` | Saga instance contracts and store interfaces | `Commands.Abstractions`, `Messaging.Abstractions` | none |
| `LiteBus.Saga` | `SagaProcessorHook`, in-memory store, `SagaModule` | `Saga.Abstractions`, `Orchestration.Abstractions`, `Messaging.Abstractions`, `Runtime.Abstractions` | none |
| `LiteBus.Saga.InboxIntegration` | `EnableSaga()` on `InboxModuleBuilder` | `Saga`, `Inbox.Abstractions` | none |
| `LiteBus.Saga.Storage.PostgreSql` | PostgreSQL saga store and schema | `Saga`, `Saga.Abstractions`, `Storage.PostgreSql`, `Inbox`, `Messaging.Abstractions`, `Runtime.Abstractions` | `Npgsql` |
| `LiteBus.Outbox.Storage.PostgreSql` | Npgsql outbox store, optional `PostgreSqlOutboxSchemaInitializer` | `Outbox.Abstractions`, `Storage.PostgreSql` | `Npgsql` |
| `LiteBus.Outbox.Storage.EntityFrameworkCore` | EF Core outbox store | `Outbox.Abstractions` | EF Core |
| `LiteBus.Outbox.Storage.InMemory` | Thread-safe in-memory outbox store | `Outbox.Abstractions` | none |
| `LiteBus.Outbox.Dispatch.InProcess` | `UseEventOutboxDispatcher` via `IEventMediator` | `Outbox.Abstractions`, `Outbox`, `Events.Abstractions`, `Messaging` | none |
| `LiteBus.Outbox.Dispatch` | Shared `TransportOutboxDispatcher` and envelope mapping | `Outbox.Abstractions`, `Outbox`, `Messaging`, `Transport.Abstractions`, `Transport` | none |
| `LiteBus.Outbox.Dispatch.Amqp` | `UseAmqpDispatch` — AMQP transport outbox dispatch | `Outbox.Dispatch`, `Transport.Amqp` | none |
| `LiteBus.Outbox.Dispatch.AzureServiceBus` | `UseAzureServiceBusDispatch` | `Outbox.Dispatch`, `Transport.AzureServiceBus` | none |
| `LiteBus.Outbox.Dispatch.Aws` | `UseAwsSqsDispatch` | `Outbox.Dispatch`, `Transport.Aws` | none |
| `LiteBus.Outbox.Dispatch.Kafka` | `UseKafkaDispatch` | `Outbox.Dispatch`, `Transport.Kafka` | none |
| `LiteBus.Outbox.Dispatch.InMemory` | `UseInMemoryDispatch` — in-memory transport outbox dispatch | `Outbox.Dispatch`, `Transport.InMemory` | none |
| `LiteBus.Transport.Abstractions` | `IMessageTransport`, `IMessageConsumer`, transport headers | none | none |
| `LiteBus.Transport` | Circuit breaker metrics and header value parsing | `Transport.Abstractions`, `Runtime.Abstractions` | none |
| `LiteBus.Transport.Amqp` | RabbitMQ adapter | `Transport.Abstractions`, `Transport`, `Runtime.Abstractions` | `RabbitMQ.Client` |
| `LiteBus.Inbox.Extensions.OpenTelemetry` | Register inbox traces and metrics | `Inbox` | `OpenTelemetry` |
| `LiteBus.Outbox.Extensions.OpenTelemetry` | Register outbox traces and metrics | `Outbox` | `OpenTelemetry` |
| `LiteBus.Transport.Extensions.OpenTelemetry` | Register transport circuit breaker metrics | `Transport` | `OpenTelemetry` |
| `LiteBus.Storage.PostgreSql` | Shared PG quoting, schema version, advisory locks | none | `Npgsql` |
| `LiteBus.Analyzers` | Roslyn analyzers for handler and contract rules | Roslyn only | `Microsoft.CodeAnalysis.CSharp` |
| `LiteBus.*.Extensions.Microsoft.DependencyInjection` | Module registration for Microsoft DI | Module package, Microsoft DI runtime adapter | Microsoft DI |
| `LiteBus.Runtime.Extensions.Microsoft.Hosting` | Maps `IBackgroundService` to generic host `IHostedService` | `Runtime.Abstractions`, Microsoft hosting | none |
| `LiteBus.Runtime.Extensions.Autofac.Hosting` | Maps `IBackgroundService` to generic host `IHostedService` | `Runtime.Abstractions`, Autofac hosting | none |
| `LiteBus.*.Extensions.Autofac` | Module registration for Autofac | Module package, Autofac runtime adapter | Autofac |
| `LiteBus` | Aggregate meta-package (core modules; storage/dispatch remain opt-in) | Commands, Queries, Events, Messaging, Inbox, Outbox, abstractions | none |

## Dependency Rules

| From | May depend on | Must NOT depend on |
| --- | --- | --- |
| `*.Abstractions` (except `Transport.Abstractions`) | `Messaging.Abstractions` and, where noted below, `Runtime.Abstractions` | Commands, Events, Npgsql, EF, RabbitMQ, hosting |
| `Transport.Abstractions` | none | Any LiteBus project reference |
| `Inbox` / `Outbox` core | Abstractions, Messaging, Runtime.Abstractions | Commands, Events, Npgsql, EF, RabbitMQ, any Dispatch/Ingress |
| `*.Storage.*` | Abstractions, store SDK, `Storage.PostgreSql` when PG | Dispatch, Ingress, Commands, Events |
| `*.Dispatch.*` | Abstractions, axis core (`Inbox` / `Outbox` for `IRequires` ordering), `Messaging` when payload protection or trace helpers are required, `Transport.Abstractions` for transport dispatch | Storage, Ingress, broker SDKs |
| `*.Ingress.*` | Abstractions, `Messaging.Abstractions`, `Transport.Abstractions`, `Transport` for header mapping; `Transport.Amqp` for AMQP ingress | Inbox core, Storage, Dispatch |
| `LiteBus.Transport` | `Transport.Abstractions` | Inbox, Outbox, broker SDKs |
| `LiteBus.Transport.Amqp` | `Transport.Abstractions`, `Transport` | Inbox, Outbox abstractions |
| `*.Extensions.OpenTelemetry` | Matching core package (`Inbox`, `Outbox`, or `Transport`) | Storage, dispatch, ingress |
| `LiteBus.Analyzers` | Roslyn | runtime libraries |

Additional rules:

- Query packages do not depend on inbox or outbox packages.
- Core inbox and outbox modules register writers and processors only. They do not register dispatchers.
- Processor background services validate that exactly one dispatcher is registered.
- Stable contracts use names and versions, not assembly-qualified CLR names.
- Closed generic messages are supported when each closed type is registered. Open generic contracts are rejected.

## Registration Reference

### Naming schemes (folder, namespace, NuGet)

| Layer | Example |
| --- | --- |
| Repository folder / project | `LiteBus.Inbox.Storage.PostgreSql` |
| C# namespace | `LiteBus.Inbox.Storage.PostgreSql` |
| NuGet package ID | `LiteBus.Inbox.Storage.PostgreSql` (set in `src/Directory.Build.props`; only the `LiteBus` meta-package keeps the `LiteBus` ID) |
| Extension holder class | `InboxModuleBuilderPostgreSqlExtensions` |

### `Use*` extension to package map

| Extension | Package |
| --- | --- |
| `UseInMemoryStorage()` (inbox) | `LiteBus.Inbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` (inbox) | `LiteBus.Inbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` (inbox) | `LiteBus.Inbox.Storage.EntityFrameworkCore` |
| `UseCommandInboxDispatcher()` | `LiteBus.Inbox.Dispatch.InProcess` |
| `UseAmqpDispatch(...)` (inbox) | `LiteBus.Inbox.Dispatch.Amqp` |
| `UseAzureServiceBusDispatch(...)` (inbox) | `LiteBus.Inbox.Dispatch.AzureServiceBus` |
| `UseAwsSqsDispatch(...)` (inbox) | `LiteBus.Inbox.Dispatch.Aws` |
| `UseKafkaDispatch(...)` (inbox) | `LiteBus.Inbox.Dispatch.Kafka` |
| `UseInMemoryDispatch(...)` (inbox) | `LiteBus.Inbox.Dispatch.InMemory` |
| `UseAmqpIngress(...)` | `LiteBus.Inbox.Ingress.Amqp` |
| `UseAzureServiceBusIngress(...)` | `LiteBus.Inbox.Ingress.AzureServiceBus` |
| `UseAwsSqsIngress(...)` | `LiteBus.Inbox.Ingress.Aws` |
| `UseKafkaIngress(...)` | `LiteBus.Inbox.Ingress.Kafka` |
| `UseInMemoryIngress(...)` | `LiteBus.Inbox.Ingress.InMemory` |
| `EnableSaga(...)` | `LiteBus.Saga.InboxIntegration` |
| `UseInMemoryStorage()` (outbox) | `LiteBus.Outbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` (outbox) | `LiteBus.Outbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` (outbox) | `LiteBus.Outbox.Storage.EntityFrameworkCore` |
| `UseEventOutboxDispatcher()` | `LiteBus.Outbox.Dispatch.InProcess` |
| `UseAmqpDispatch(...)` (outbox) | `LiteBus.Outbox.Dispatch.Amqp` |
| `UseAzureServiceBusDispatch(...)` (outbox) | `LiteBus.Outbox.Dispatch.AzureServiceBus` |
| `UseAwsSqsDispatch(...)` (outbox) | `LiteBus.Outbox.Dispatch.Aws` |
| `UseKafkaDispatch(...)` (outbox) | `LiteBus.Outbox.Dispatch.Kafka` |
| `UseInMemoryDispatch(...)` (outbox) | `LiteBus.Outbox.Dispatch.InMemory` |

### Core mediators (`ILiteBusBuilder`)

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(Program).Assembly));
    builder.Modules.AddQueryModule(q => q.RegisterFromAssembly(typeof(Program).Assembly));
    builder.Modules.AddEventModule(e => e.RegisterFromAssembly(typeof(Program).Assembly));
});
```

### Inbox composition

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
    inbox.UseProcessorOptions(new InboxProcessorOptions { BatchSize = 50 });
    inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor();
});
```

### Outbox composition

```csharp
builder.Modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
    outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    outbox.UseEventOutboxDispatcher();
    outbox.EnableOutboxProcessor();
});
```

### Transport dispatch and ingress

```csharp
builder.Modules.AddOutboxModule(outbox =>
{
    outbox.UseAmqpDispatch(
        options => options.Topic = "orders.events", new AmqpConnectionOptions
        {
            Uri = new Uri(configuration.GetConnectionString("Amqp"!)
        }));
});

builder.Modules.AddInboxModule(inbox =>
{
    inbox.UseAmqpIngress(ingress => ingress.Queue = "commands.inbox");
});
```

`UseAmqpDispatch` registers `AmqpTransportModule` with the dispatcher. `UseAmqpIngress` bootstraps AMQP transport from ingress connection options when `IMessageConsumer` is not already registered.

## Test Dependencies

Test-only packages live under `tests/Directory.Packages.props`.

| Package | Used for |
| --- | --- |
| `xunit`, `xunit.runner.visualstudio` | Unit and integration test execution |
| `AwesomeAssertions` | Test assertions |
| `Microsoft.NET.Test.Sdk` | .NET test host |
| `coverlet.collector`, `coverlet.msbuild` | Coverage collection |
| `Testcontainers.PostgreSql` | PostgreSQL storage integration tests |
| `Testcontainers.RabbitMq` | AMQP dispatch and ingress integration tests |
| `Npgsql` | PostgreSQL integration tests |

PostgreSQL and AMQP integration tests require Docker. CI skips them gracefully when Docker is unavailable.

## Next

See [Architecture](Architecture) for Storage / Dispatch / Ingress flow diagrams, or [Migration Guide v6](Migration-Guide-v6) for v5 to v6 renames.
Domain events let an aggregate record facts ("order placed") that other parts of the system react to. The pattern is to collect events on the aggregate while handling a command, then dispatch them near the transaction boundary so publication and persistence agree. This page builds on [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) and the [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module). LiteBus supports POCO events, so domain projects can publish facts without referencing LiteBus abstractions. Keep the collection of events in the domain model and dispatch them from the application layer near the transaction boundary.

## Domain Event Contracts

```csharp
public interface IDomainEvent
{
    DateTime OccurredAtUtc { get; }
}

public interface IHasDomainEvents
{
    IReadOnlyCollection<IDomainEvent> DomainEvents { get; }
    void ClearDomainEvents();
}
```

Aggregates can expose read-only events and keep mutation methods private.

```csharp
public abstract class AggregateRoot : IHasDomainEvents
{
    private readonly List<IDomainEvent> _domainEvents = [];

    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents;

    protected void AddDomainEvent(IDomainEvent domainEvent)
    {
        _domainEvents.Add(domainEvent);
    }

    public void ClearDomainEvents()
    {
        _domainEvents.Clear();
    }
}

public sealed record OrderPlaced(Guid OrderId, DateTime OccurredAtUtc) : IDomainEvent;
```

## Dispatch Timing

There are three common timing choices.

| Timing | Use when | Trade-off |
| --- | --- | --- |
| Before commit | Handlers must join the same transaction | Handler failures roll back the command |
| After commit | Handlers can run after state is saved | Handler failures need retry logic |
| Outbox | Publication must survive process failure | Requires an outbox table and processor |

The outbox is the safest default for events that leave the process or update state outside the current aggregate. Store the outbox row in the same transaction as the aggregate change, then publish from a background worker.

## EF Core Interceptor Shape

The application layer can collect events from tracked aggregates in a `SaveChangesInterceptor` or in a unit-of-work wrapper.

```csharp
public sealed class DomainEventCollector
{
    public IReadOnlyCollection<IDomainEvent> Collect(DbContext dbContext)
    {
        var aggregates = dbContext.ChangeTracker
            .Entries<IHasDomainEvents>()
            .Select(entry => entry.Entity)
            .Where(entity => entity.DomainEvents.Count > 0)
            .ToArray();

        var events = aggregates.SelectMany(entity => entity.DomainEvents).ToArray();

        foreach (var aggregate in aggregates)
        {
            aggregate.ClearDomainEvents();
        }

        return events;
    }
}
```

For outbox use, map domain events to integration-shaped messages and store them through `IOutbox` before the transaction commits. For in-process dispatch, publish after `SaveChangesAsync` returns.

```csharp
await outbox.EnqueueAsync(
    new OrderSubmittedIntegrationEvent
    {
        OrderId = order.Id
    },
    new OutboxOptions
    {
        Id = Guid.NewGuid(),
        Topic = "orders"
    },
    cancellationToken);
```

## Command Pipeline Boundary

Use open generic command pre-handlers and post-handlers for unit-of-work concerns.

```csharp
public sealed class TransactionCommandPreHandler<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    public Task PreHandleAsync(TCommand command, CancellationToken cancellationToken)
    {
        return _unitOfWork.BeginAsync(cancellationToken);
    }
}

public sealed class TransactionCommandPostHandler<TCommand> : ICommandPostHandler<TCommand>
    where TCommand : ICommand
{
    public Task PostHandleAsync(TCommand command, object? result, CancellationToken cancellationToken)
    {
        return _unitOfWork.CommitAsync(cancellationToken);
    }
}
```

Run validation before opening a transaction when validation does not need database locks. Persist domain events to an outbox in the same transaction as the aggregate change when publication matters after a process crash.

## CQS Rules

Command handlers can change state and publish domain events. Query handlers should read state only. A query handler should not depend on `ICommandMediator`, publish events, or write through repositories. Event handlers should be idempotent when retries or durability are used.

## Next

Read [PostgreSQL Schema Management](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management) to create the store tables, then [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services) to run the background workers.
An event announces that something already happened: a product was created, an order shipped, a payment failed. This page covers the event side of LiteBus: how to define events (including without any interface), write handlers, publish, and control how many handlers run and in what concurrency. It is for a developer adding publish-subscribe behavior and assumes you have read the [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module) and [Query Module](https://github.com/litenova/LiteBus/wiki/Query-Module).

An event differs from a command in two ways. It can have zero, one, or many handlers, and it returns nothing. Publishing an event with no handlers is not an error; the publisher does not depend on who is listening. Name events in the past tense, because they describe facts: `ProductCreatedEvent`, `OrderShipped`, `PaymentFailedEvent`.

## Event contracts

An event can be a marked type or a plain object.

### `IEvent`

Implement the `IEvent` marker when the type lives in your application layer and you want it clearly labeled as an event.

```csharp
public sealed record ProductCreatedEvent(Guid ProductId, string Name) : IEvent;
```

### POCO events

LiteBus can publish any class or record without an interface. This matters for domain models: an aggregate can raise `OrderShipped` as a plain type, and the domain layer stays free of any reference to LiteBus.

```csharp
// Lives in the domain layer, depends on nothing from LiteBus.
public sealed record OrderShipped(Guid OrderId, string TrackingNumber, DateTime ShippedAt);
```

Publish a POCO through the generic overload, `PublishAsync<TEvent>(TEvent @event, ...)`. Publish an `IEvent` through either overload.

## Event handlers

A handler reacts to an event. Any number of handlers can subscribe to the same event, each with one responsibility.

```csharp
public sealed class SendConfirmationEmail : IEventHandler<OrderShipped>
{
    private readonly IEmailSender _email;

    public SendConfirmationEmail(IEmailSender email) => _email = email;

    public Task HandleAsync(OrderShipped @event, CancellationToken cancellationToken = default)
        => _email.SendShippingConfirmationAsync(@event.OrderId, @event.TrackingNumber, cancellationToken);
}

public sealed class UpdateInventoryProjection : IEventHandler<OrderShipped>
{
    private readonly IProjectionStore _projections;

    public UpdateInventoryProjection(IProjectionStore projections) => _projections = projections;

    public Task HandleAsync(OrderShipped @event, CancellationToken cancellationToken = default)
        => _projections.MarkShippedAsync(@event.OrderId, cancellationToken);
}
```

Both handlers run when `OrderShipped` is published. Order and concurrency are controlled per call; see the mediation settings below.

## Publishing

Inject `IEventMediator` to publish domain events to in-process handlers immediately.

```csharp
public interface IEventMediator
{
    Task PublishAsync(IEvent @event, EventMediationSettings? settings = null, CancellationToken cancellationToken = default);
    Task PublishAsync<TEvent>(TEvent @event, EventMediationSettings? settings = null, CancellationToken cancellationToken = default) where TEvent : notnull;
}
```

A common pattern is a command handler that publishes a domain event after it commits its work:

```csharp
public sealed class ShipOrderCommandHandler : ICommandHandler<ShipOrderCommand>
{
    private readonly IEventMediator _eventMediator;
    private readonly IOrderRepository _orders;

    public ShipOrderCommandHandler(IEventMediator eventMediator, IOrderRepository orders)
    {
        _eventMediator = eventMediator;
        _orders = orders;
    }

    public async Task HandleAsync(ShipOrderCommand command, CancellationToken cancellationToken = default)
    {
        var order = await _orders.GetAsync(command.OrderId, cancellationToken);
        var tracking = order.Ship();
        await _orders.SaveAsync(order, cancellationToken);

        await _eventMediator.PublishAsync(new OrderShipped(order.Id, tracking, DateTime.UtcNow), cancellationToken);
    }
}
```

For an in-memory publish, every handler runs in the same call before `PublishAsync` returns. To publish reliably across a transaction or process boundary instead, store the event and publish it after commit; see [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox) and [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work).

## Controlling execution

`EventMediationSettings` gives per-call control over which handlers run and how they run concurrently. It has two parts: `Routing` selects handlers, `Execution` decides concurrency.

### Execution: priority groups and concurrency

Handlers are grouped by their `[HandlerPriority]` value, lowest first. Two independent switches decide concurrency: how the groups run relative to each other, and how handlers inside one group run.

```csharp
var settings = new EventMediationSettings
{
    Execution = new EventMediationExecutionSettings
    {
        // Across priority groups. Sequential (default): group 1 finishes before group 2 starts.
        // Parallel: all groups run concurrently.
        PriorityGroupsConcurrencyMode = ConcurrencyMode.Sequential,

        // Within one priority group. Sequential (default): handlers run one by one.
        // Parallel: handlers in the group run concurrently.
        HandlersWithinSamePriorityConcurrencyMode = ConcurrencyMode.Parallel
    }
};

await _eventMediator.PublishAsync(myEvent, settings);
```

The two switches compose. Sequential groups with parallel handlers gives ordered phases where each phase fans out: phase one (priority 0) runs all its handlers in parallel and completes, then phase two (priority 10) begins. When priority groups run in parallel, priority becomes grouping metadata only; a later group can finish before an earlier one. Ordering is explained in full on [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority).

### Routing: selecting handlers

`Routing` decides which registered handlers participate in this publish.

```csharp
var settings = new EventMediationSettings
{
    Routing = new EventMediationRoutingSettings
    {
        Tags = new[] { "Notifications" },
        HandlerPredicate = descriptor => descriptor.HandlerType.Namespace!.StartsWith("MyProject.Core")
    }
};
```

`HandlerPredicate` receives the full `IHandlerDescriptor`, so you can filter on handler type, priority, tags, or message type, and it applies to both publish overloads. Tag and predicate filtering are covered on [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering).

## Shared features

These mechanics apply to commands, queries, and events. Each has a dedicated page:

- [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority): group and order event handlers; the basis of the concurrency model above.
- [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering): select handlers per publish.
- [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context): share state across handlers in one publish.
- [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch): a handler for a base event type runs for every derived event.
- [Generic Messages & Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers) and [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers): reusable handlers and cross-cutting steps such as auditing.

## Best practices

- **Immutable events.** An event is a fact; model it as a record or `init`-only type so it cannot be altered after publication.
- **Idempotent handlers.** Events delivered through the outbox can arrive more than once. Design handlers to tolerate reprocessing the same event.
- **One responsibility per handler.** Keep each handler focused; add a handler rather than growing one.
- **Avoid deep event chains.** A handler that publishes another event that publishes another is hard to trace. For multi-step workflows, model the process explicitly rather than chaining handlers.

## Next

Read [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) to see the stages all three message types share, then [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context) for sharing state and short-circuiting.The execution context is the shared state for a single mediation call. It lets pre-handlers, the main handler, and post-handlers pass data to each other, read the cancellation token and tags, abort the pipeline, and override the result, all without changing the message contract. This page is for a developer coordinating handlers within one `SendAsync`, `QueryAsync`, or `PublishAsync` call. Read [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) first; the context is what the stages described there share.

## What the execution context is

The context holds metadata about the current mediation: a cancellation token, an `Items` bag for shared state, the mediation tags, and the result slot. It is created when a message enters a mediator and lives until that mediation completes.

LiteBus stores it in an `AsyncLocal<IExecutionContext>`, so it stays ambient and flows correctly across `async`/`await` boundaries within one logical call. That is why any handler can reach it statically without it being passed as a parameter.

### Accessing the current context

You can access the current execution context statically from anywhere in your code via `AmbientExecutionContext.Current`.

```csharp
using LiteBus.Messaging.Abstractions;

public class MyHandler : ICommandHandler<MyCommand>
{
    public Task HandleAsync(MyCommand command, CancellationToken cancellationToken = default)
    {
        // Access the current context
        IExecutionContext context = AmbientExecutionContext.Current;

        // Use context properties
        if (context.Tags.Contains("Admin"))
        {
            // ...
        }

        return Task.CompletedTask;
    }
}
```

## Key Features

### 1. Items Dictionary

The `Items` dictionary is a key-value collection (`IDictionary<string, object>`) for sharing state between handlers in the same pipeline. This is useful for passing data discovered in a pre-handler to downstream handlers.

**Example**: Passing a User ID from a pre-handler to a post-handler for auditing.

```csharp
// Pre-handler sets the user ID
public class UserContextPreHandler : ICommandPreHandler<CreateProductCommand>
{
    public Task PreHandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        var userId = GetCurrentUserIdFromHttpContext(); // Your logic here
        AmbientExecutionContext.Current.Items["UserId"] = userId;
        return Task.CompletedTask;
    }
}

// Post-handler uses the user ID for auditing
public class AuditPostHandler : ICommandPostHandler<CreateProductCommand>
{
    public Task PostHandleAsync(CreateProductCommand command, object? result, CancellationToken cancellationToken = default)
    {
        if (AmbientExecutionContext.Current.Items.TryGetValue("UserId", out var userIdObj) && userIdObj is string userId)
        {
            _auditLogger.Log(userId, "Created a new product.");
        }
        return Task.CompletedTask;
    }
}
```

### 2. Aborting Execution

You can terminate the message pipeline at any point by calling `Abort()`. This is commonly used in pre-handlers for validation or caching.

#### Aborting Without a Result

When `Abort()` is called, LiteBus throws a `LiteBusExecutionAbortedException` internally, which stops the pipeline. No further handlers (main or post) will be executed.

```csharp
public class PermissionPreHandler : ICommandPreHandler<DeleteProductCommand>
{
    public Task PreHandleAsync(DeleteProductCommand command, CancellationToken cancellationToken = default)
    {
        if (!CurrentUserHasPermission())
        {
            // Stop processing immediately
            AmbientExecutionContext.Current.Abort();
        }
        return Task.CompletedTask;
    }
}
```

#### Aborting With a Result

If the message expects a result (e.g., `IQuery<TResult>`), you must provide a result when aborting from a pre-handler. This pattern implements caching: a pre-handler returns a cached value and skips the main handler.

```csharp
public class CachingPreHandler : IQueryPreHandler<GetProductByIdQuery>
{
    public Task PreHandleAsync(GetProductByIdQuery query, CancellationToken cancellationToken = default)
    {
        if (_cache.TryGetValue(query.ProductId, out ProductDto cachedProduct))
        {
            // Abort the pipeline and provide the cached value as the result
            AmbientExecutionContext.Current.Abort(cachedProduct);
        }
        return Task.CompletedTask;
    }
}
```

### 3. Accessing Tags

The `Tags` collection contains the tags that were specified when the message was mediated. This allows handlers to dynamically change their behavior based on the context.

```csharp
public class ProductQueryHandler : IQueryHandler<GetProductQuery, ProductDto>
{
    public Task<ProductDto> HandleAsync(GetProductQuery query, CancellationToken cancellationToken = default)
    {
        var tags = AmbientExecutionContext.Current.Tags;

        if (tags.Contains("IncludeExtraDetails"))
        {
            // Fetch and return a more detailed DTO
        }
        else
        {
            // Return a standard DTO
        }
    }
}
```

### 4. Cancellation Token

The `CancellationToken` for the operation is also available on the execution context, which is the same token passed to the handler methods.

### 5. `MessageResult`: Aborting and Post-Handler Override

The `MessageResult` property (`object? MessageResult { get; set; }`) on `IExecutionContext` serves two distinct purposes:

#### Purpose 1: Carrying the result out of an aborted pipeline

When you call `executionContext.Abort(result)` from a pre-handler, LiteBus stores the supplied value in `MessageResult` and then terminates the pipeline. This is how the mediator knows what value to return when execution is aborted before the main handler runs.

```csharp
public class CachingPreHandler : IQueryPreHandler<GetProductByIdQuery>
{
    public Task PreHandleAsync(GetProductByIdQuery query, CancellationToken cancellationToken = default)
    {
        if (_cache.TryGetValue(query.ProductId, out ProductDto cachedProduct))
        {
            // Abort writes cachedProduct to MessageResult, then throws internally.
            AmbientExecutionContext.Current.Abort(cachedProduct);
        }
        return Task.CompletedTask;
    }
}
```

#### Purpose 2: Replacing the result from a post-handler

Post-handler methods return `Task`, which provides no path to return a new result value to the caller. To work around this, a post-handler can write a replacement result directly to `MessageResult`. After all post-handlers in the chain have executed, the mediator reads this property and, if it is non-null, returns it to the caller in place of the main handler's original result.

```csharp
public class EnrichResultPostHandler : ICommandPostHandler<MyCommand, Result<MyResponse>>
{
    public async Task PostHandleAsync(
        MyCommand message,
        Result<MyResponse>? messageResult,
        CancellationToken cancellationToken = default)
    {
        if (messageResult is { IsSuccess: true })
        {
            // Replace the result with an enriched version.
            AmbientExecutionContext.Current.MessageResult =
                messageResult.WithMetadata("enriched", true);
        }
    }
}
```

> **Important nuances:**
> - Writing to `MessageResult` from a pre-handler or the main handler has **no effect** on the value returned to the caller; only the post-handler code path reads it on the normal (non-aborted) flow.
> - **Last write wins**: if multiple post-handlers write to `MessageResult`, the value present after the final post-handler executes is the one returned.
> - This feature applies to commands with results (`ICommand<TResult>`) and queries (`IQuery<TResult>`). It does **not** apply to void commands (`ICommand`) or events; writing to `MessageResult` in those pipelines is silently ignored.

For a complete worked example, see [Overriding the Result from a Post-Handler](https://github.com/litenova/LiteBus/wiki/Cookbook-and-Scenarios#recipe-overriding-the-result-from-a-post-handler) in the Cookbook.

## Best Practices

1.  **Use String Constants for Keys**: To avoid typos, define the keys for the `Items` dictionary as `const string` in a shared class.
2.  **Scope**: Remember that the execution context is scoped to a single mediation call. It is not shared across different `SendAsync` or `PublishAsync` calls.
3.  **Avoid Overuse**: The context is for cross-cutting concerns. Core business data should always be part of the message contract itself.

## Next

Read [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority) to order handlers within a stage, then [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering) to select handlers per call using the tags you read from the context.LiteBus has a modular, extensible architecture. The built-in Command, Query, and Event modules cover most use cases, but you can add your own modules, mediation strategies, and message resolution logic to fit specific needs.

## Creating Custom Modules

A custom module allows you to introduce a new type of message with its own contracts and mediation logic. Let's create a simple "Notification" module as an example.

### 1. Define Abstractions

First, define the core interfaces for your module.

```csharp
// A marker for all registrable types in this module
public interface IRegistrableNotificationConstruct { }

// The base notification message contract
public interface INotification : IRegistrableNotificationConstruct { }

// The handler contract
public interface INotificationHandler<in TNotification> : IRegistrableNotificationConstruct, IAsyncMessageHandler<TNotification>
    where TNotification : INotification
{
}

// The mediator contract
public interface INotificationMediator
{
    Task SendAsync(INotification notification, CancellationToken cancellationToken = default);
}
```

### 2. Implement the Module Logic

Create the `IModule` implementation, a builder, and the mediator.

```csharp
// The mediator that will orchestrate the process
internal sealed class NotificationMediator : INotificationMediator
{
    private readonly IMessageMediator _messageMediator;

    public NotificationMediator(IMessageMediator messageMediator)
    {
        _messageMediator = messageMediator;
    }

    public Task SendAsync(INotification notification, CancellationToken cancellationToken = default)
    {
        // For notifications, we might want to broadcast to all handlers, like events.
        var mediationStrategy = new AsyncBroadcastMediationStrategy<INotification>(new EventMediationSettings());
        var resolveStrategy = new ActualTypeOrFirstAssignableTypeMessageResolveStrategy();
        var options = new MediateOptions<INotification, Task>
        {
            MessageMediationStrategy = mediationStrategy,
            MessageResolveStrategy = resolveStrategy,
            CancellationToken = cancellationToken
        };
        return _messageMediator.Mediate(notification, options);
    }
}

// The module builder for registering types
public sealed class NotificationModuleBuilder
{
    private readonly IMessageRegistry _messageRegistry;
    public NotificationModuleBuilder(IMessageRegistry messageRegistry) => _messageRegistry = messageRegistry;
    public NotificationModuleBuilder Register<T>() where T : IRegistrableNotificationConstruct => _messageRegistry.Register(typeof(T));
}

// The module itself, which handles DI registration
internal sealed class NotificationModule : IModule
{
    private readonly Action<NotificationModuleBuilder> _builderAction;

    public NotificationModule(Action<NotificationModuleBuilder> builderAction) => _builderAction = builderAction;

    public void Build(IModuleConfiguration configuration)
    {
        // Run the user's configuration
        var messageRegistry = configuration.GetContext<IMessageRegistry>();
        _builderAction(new NotificationModuleBuilder(messageRegistry));

        // Register the module's services
        configuration.DependencyRegistry.Register(new DependencyDescriptor(typeof(INotificationMediator), typeof(NotificationMediator)));
    }
}
```

### 3. Create the Extension Method

Finally, create an extension method to make registration easy.

```csharp
public static class ModuleRegistryExtensions
{
    public static IModuleRegistry AddNotificationModule(this IModuleRegistry moduleRegistry, Action<NotificationModuleBuilder> builderAction)
    {
        if (!moduleRegistry.IsModuleRegistered<MessageModule>())
        {
            moduleRegistry.Register(new MessageModule(_ => { }));
        }
        moduleRegistry.Register(new NotificationModule(builderAction));
        return moduleRegistry;
    }
}
```

## Custom Mediation Strategies

You can change how messages are processed by implementing `IMessageMediationStrategy<TMessage, TMessageResult>`. For example, you could create a strategy that retries failed handlers.

```csharp
public class RetryMediationStrategy<TMessage> : IMessageMediationStrategy<TMessage, Task> where TMessage : notnull
{
    private readonly int _retryCount;

    public RetryMediationStrategy(int retryCount = 3) => _retryCount = retryCount;

    public async Task Mediate(TMessage message, IMessageDependencies deps, IExecutionContext context)
    {
        await deps.RunAsyncPreHandlers(message);

        var handler = deps.MainHandlers.Single().Handler.Value;

        for (int i = 0; i < _retryCount; i++)
        {
            try
            {
                await (Task)handler.Handle(message);
                break; // Success
            }
            catch (Exception) when (i < _retryCount - 1)
            {
                await Task.Delay(100 * (i + 1)); // Exponential backoff
            }
        }

        await deps.RunAsyncPostHandlers(message, null);
    }
}
```

## Custom Message Resolution

You can change how LiteBus finds handlers for a message by implementing `IMessageResolveStrategy`. This is an advanced scenario, useful if you have custom rules for matching messages to handlers (e.g., based on versioning attributes).

## Best Practices for Extensibility

1.  **Build on `IMessageMediator`**: Your custom mediators should delegate the core mediation logic to the built-in `IMessageMediator` and only provide the custom strategy and options.
2.  **Follow Existing Patterns**: Model your custom modules and extensions on the existing LiteBus architecture for consistency.
3.  **Register module services**: Your `IModule` implementation registers all services your module needs with the `IDependencyRegistry`.

## Next

Review the design choices behind these boundaries in [Architecture Decisions](https://github.com/litenova/LiteBus/wiki/Architecture-Decisions).A generic message is a message that is itself generic, such as `CreateEntityCommand<TEntity, TKey>`, handled by a matching generic handler. This lets you write one command and one handler for an operation that applies to many entity types, which suits CRUD and generic repository patterns. For the related pattern where the handler is generic but the message is not, see [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers). This page assumes you have read the [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module).

## Generic messages with generic handlers

Generic messages and handlers use type parameters to define flexible contracts and logic. Instead of creating separate commands like `CreateProductCommand` and `CreateUserCommand`, you can create a single `CreateEntityCommand<TEntity>`.

## How to Implement Generic Messages

### 1. Define a Generic Message

Create a command, query, or event with one or more generic type parameters.

```csharp
/// <summary>
/// A generic command for creating any entity, returning the entity's ID.
/// </summary>
public sealed class CreateEntityCommand<TEntity, TKey> : ICommand<TKey>
    where TEntity : IEntity<TKey>
{
    public required TEntity EntityData { get; init; }
}
```

### 2. Implement a Generic Handler

The handler must also be generic, with type parameters that match the message it handles.

```csharp
/// <summary>
/// A generic handler for creating any entity.
/// </summary>
public sealed class CreateEntityCommandHandler<TEntity, TKey>
    : ICommandHandler<CreateEntityCommand<TEntity, TKey>, TKey>
    where TEntity : class, IEntity<TKey>
{
    private readonly IRepository<TEntity, TKey> _repository;

    public CreateEntityCommandHandler(IRepository<TEntity, TKey> repository)
    {
        _repository = repository;
    }

    public async Task<TKey> HandleAsync(CreateEntityCommand<TEntity, TKey> command, CancellationToken cancellationToken = default)
    {
        await _repository.SaveAsync(command.EntityData, cancellationToken);
        return command.EntityData.Id;
    }
}
```

### 3. Register the Generic Handler

When registering a generic handler with the dependency injection container, you must register its open generic type definition.

```csharp
// In Program.cs
builder.Services.AddLiteBus(registry =>
{
    registry.AddCommandModule(module =>
    {
        // Register the open generic type.
        module.Register(typeof(CreateEntityCommandHandler<,>));
    });
});
```

### 4. Use the Generic Message

When you send a generic message, you provide the concrete types. LiteBus and the DI container will automatically resolve and instantiate the correct closed generic handler (e.g., `CreateEntityCommandHandler<Product, Guid>`).

```csharp
// In a service or controller

// Create a new Product
var newProduct = new Product { Name = "Laptop", Price = 1200 };
var productId = await _commandMediator.SendAsync(new CreateEntityCommand<Product, Guid>
{
    EntityData = newProduct
});

// Create a new User
var newUser = new User { Username = "testuser" };
var userId = await _commandMediator.SendAsync(new CreateEntityCommand<User, int>
{
    EntityData = newUser
});
```

## Use Cases for Generic Messages

1.  **Generic CRUD Operations**: Create a standard set of generic commands and queries (`CreateEntityCommand<T>`, `GetEntityByIdQuery<T>`, `UpdateEntityCommand<T>`, `DeleteEntityCommand<T>`) for all your entities.
2.  **Logging and Auditing**: A generic `LogActivityCommand<TPayload>` can be used to log different types of user activities with strongly-typed payloads.
3.  **Data Synchronization**: A generic `SyncDataCommand<TSource, TDestination>` can handle data synchronization logic between different systems for various data types.

## Best Practices for Generic Messages

1.  **Register Open Generics**: Open generic types (e.g., `MyHandler<,>`) are discovered automatically by `RegisterFromAssembly`. If the handler is in a different assembly, use `module.Register(typeof(MyHandler<,>))`. LiteBus handles the rest.
2.  **Use Constraints**: Apply generic constraints (`where T : ...`) to your messages and handlers for type safety and better IntelliSense.
3.  **Combine with Generic Repositories**: This pattern works exceptionally well with a generic repository pattern (`IRepository<TEntity>`), as shown in the example.

---

## Open generic handlers

The complementary pattern, where the handler is generic over the message type to apply one cross-cutting behavior to many messages, has its own page: [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers). Open generic handlers and generic messages combine: a `CreateEntityCommand<T>` processed by a `CreateEntityCommandHandler<T>` can still be logged by a `CommandLoggingPreHandler<T>` that applies to all commands.

## Durable Generic Messages

Generic commands and events can be used with the durable inbox and outbox, but the durable contract must be closed and stable. A stored row needs one contract name, one version, and one concrete CLR type for deserialization.

```csharp
public sealed record ArchiveCommand<TPayload>(TPayload Payload) : ICommand;
public sealed record ExportCompletedEvent<TPayload>(Guid ExportId);

builder.Services.AddLiteBus(registry =>
{
    registry.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ArchiveCommand<CustomerSnapshot>>(
            "archive.commands.customer-snapshot",
            version: 1);
    });

    registry.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<ExportCompletedEvent<CustomerExport>>(
            "exports.events.customer-export-completed",
            version: 1);
    });
});
```

Do not register an open durable contract such as `ArchiveCommand<>`. Open generic messages do not map to a concrete deserialization type, so the registry rejects them at startup.

Use a distinct name for each closed durable message. Treat each name and version pair as persisted data, not as a reflection alias.

## Best Practices

1.  **Register Open Generic Definitions**: Register a generic handler by its open generic type, `module.Register(typeof(CreateEntityCommandHandler<,>))`, or let `RegisterFromAssembly` discover it. LiteBus closes it for each concrete message you send.
2.  **Use Constraints**: Apply generic constraints (`where T : ...`) to messages and handlers for type safety and better IntelliSense.
3.  **Close Durable Contracts**: Register a distinct, closed contract name and version for each durable generic message. Never register an open contract such as `ArchiveCommand<>`.
4.  **Combine with Open Generic Handlers**: A `CreateEntityCommand<T>` handled by `CreateEntityCommandHandler<T>` can still be logged by a `CommandLoggingPreHandler<T>` that applies to all commands. See [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers).

## Next

Read [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) to make handler work survive process restarts with the inbox and outbox.This guide takes you from an empty project to a working command, query, and event in about ten minutes. It assumes you know C# and have the .NET 10 SDK installed. By the end you will have registered LiteBus, written one handler of each message type, and sent messages through the mediators.

If you are coming from MediatR, read [LiteBus vs. MediatR](https://github.com/litenova/LiteBus/wiki/LiteBus-and-MediatR-Differences) first; the concepts map closely but the registration and handler interfaces differ.

## Install

LiteBus has no opinion about your DI container. The core runtime is container-agnostic, and a thin adapter package wires it into either Microsoft.Extensions.DependencyInjection or Autofac. Install the adapter package for each module you use; it pulls in the module and the messaging core transitively, so you do not list those separately.

The `LiteBus` meta-package includes inbox and outbox **core** orchestration but not storage, dispatch, or AMQP transport. When you need durability, add storage packages (for example `LiteBus.Inbox.Storage.PostgreSql`), dispatch packages (for example `LiteBus.Inbox.Dispatch.InProcess`), and optionally processor hosting through `EnableInboxProcessor()` / `EnableOutboxProcessor()`. See [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging).

### Microsoft.Extensions.DependencyInjection

```shell
dotnet add package LiteBus.Commands.Extensions.Microsoft.DependencyInjection
dotnet add package LiteBus.Queries.Extensions.Microsoft.DependencyInjection
dotnet add package LiteBus.Events.Extensions.Microsoft.DependencyInjection
```

### Autofac

```shell
dotnet add package LiteBus.Commands.Extensions.Autofac
dotnet add package LiteBus.Queries.Extensions.Autofac
dotnet add package LiteBus.Events.Extensions.Autofac
```

You do not need all three LiteBus. Install only the message types your application uses; a read-only service might take only the query module.

## Register the modules

Call `AddLiteBus` once and add the modules you installed. Each `AddCommandModule`, `AddQueryModule`, and `AddEventModule` call auto-registers the shared messaging core the first time it runs, so you never register the core yourself. When you need custom configuration on the message module (for example contract registration or assembly scanning at the messaging layer), call `AddMessageModule` before any command, query, or event module.

`RegisterFromAssembly` scans an assembly once at startup and records every handler, pre-handler, post-handler, and error-handler it finds. This is the only reflection-heavy step; after it, mediation reads cached metadata. Point it at each assembly that contains handlers.

### Microsoft DI (`Program.cs`)

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(module =>
        module.RegisterFromAssembly(typeof(Program).Assembly));

    builder.Modules.AddQueryModule(module =>
        module.RegisterFromAssembly(typeof(Program).Assembly));

    builder.Modules.AddEventModule(module =>
        module.RegisterFromAssembly(typeof(Program).Assembly));
});
```

### Autofac

```csharp
var builder = new ContainerBuilder();

builder.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(module =>
        module.RegisterFromAssembly(typeof(Program).Assembly));
});

var container = builder.Build();
```

:::info
`RegisterFromAssembly` registers handler types with `InstanceLifetime.Scoped`. Inject scoped dependencies such as a `DbContext` into handlers exactly as you would anywhere else in the request scope.
:::

## Your first command

A command is an intent to change state. It is handled by exactly one handler and may return a result. Define the command as a record implementing `ICommand<TResult>`, then write the handler.

### 1. Define the command and result

```csharp
public sealed record ProductDto(Guid Id, string Name, decimal Price);

public sealed record CreateProductCommand(string Name, decimal Price) : ICommand<ProductDto>;
```

### 2. Write the handler

The handler holds the business logic. Inject whatever it needs from the container.

```csharp
public sealed class CreateProductCommandHandler : ICommandHandler<CreateProductCommand, ProductDto>
{
    private readonly IProductRepository _repository;

    public CreateProductCommandHandler(IProductRepository repository)
    {
        _repository = repository;
    }

    public async Task<ProductDto> HandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        var product = new Product(command.Name, command.Price);
        await _repository.SaveAsync(product, cancellationToken);
        return new ProductDto(product.Id, product.Name, product.Price);
    }
}
```

### 3. Add a validator (optional pre-handler)

A pre-handler runs before the main handler. Implement `ICommandValidator<TCommand>` to reject bad input before any state changes. Throwing here stops the pipeline before the handler runs.

```csharp
public sealed class CreateProductValidator : ICommandValidator<CreateProductCommand>
{
    public Task ValidateAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(command.Name))
            throw new ValidationException("Product name cannot be empty.");

        if (command.Price <= 0)
            throw new ValidationException("Price must be positive.");

        return Task.CompletedTask;
    }
}
```

### 4. React after success (optional post-handler)

A post-handler runs after the main handler returns. It receives both the command and the result, which is useful for publishing a follow-up event.

```csharp
public sealed class ProductCreationNotifier : ICommandPostHandler<CreateProductCommand, ProductDto>
{
    private readonly IEventMediator _eventMediator;

    public ProductCreationNotifier(IEventMediator eventMediator)
    {
        _eventMediator = eventMediator;
    }

    public Task PostHandleAsync(CreateProductCommand command, ProductDto? result, CancellationToken cancellationToken = default)
    {
        if (result is not null)
            return _eventMediator.PublishAsync(new ProductCreatedEvent(result.Id), cancellationToken);

        return Task.CompletedTask;
    }
}
```

### 5. Send the command

Inject `ICommandMediator` and call `SendAsync`. LiteBus runs the validator, then the handler, then the notifier in that order. The stages run sequentially in one call; LiteBus does not open a database transaction for you, so wrap the work in your own unit of work if you need atomicity.

```csharp
[ApiController]
[Route("products")]
public class ProductsController : ControllerBase
{
    private readonly ICommandMediator _commandMediator;

    public ProductsController(ICommandMediator commandMediator)
    {
        _commandMediator = commandMediator;
    }

    [HttpPost]
    public async Task<ActionResult<ProductDto>> Create(CreateProductCommand command)
    {
        var product = await _commandMediator.SendAsync(command);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }
}
```

## Your first query

A query reads data and returns a result without changing state. It implements `IQuery<TResult>` and is handled by exactly one handler. Send it with `IQueryMediator.QueryAsync`.

```csharp
public sealed record GetProductByIdQuery(Guid Id) : IQuery<ProductDto>;

public sealed class GetProductByIdQueryHandler : IQueryHandler<GetProductByIdQuery, ProductDto>
{
    private readonly IProductRepository _repository;

    public GetProductByIdQueryHandler(IProductRepository repository) => _repository = repository;

    public async Task<ProductDto> HandleAsync(GetProductByIdQuery query, CancellationToken cancellationToken = default)
    {
        var product = await _repository.GetAsync(query.Id, cancellationToken);
        return new ProductDto(product.Id, product.Name, product.Price);
    }
}
```

```csharp
var product = await _queryMediator.QueryAsync(new GetProductByIdQuery(id));
```

## Your first event

An event announces that something happened. It can have zero, one, or many handlers, and returns nothing. Events do not need an interface; any class or record works, which lets domain models raise events without referencing LiteBus. Publish with `IEventMediator.PublishAsync`.

```csharp
public sealed record ProductCreatedEvent(Guid ProductId);

public sealed class SendWelcomeEmailOnProductCreated : IEventHandler<ProductCreatedEvent>
{
    public Task HandleAsync(ProductCreatedEvent @event, CancellationToken cancellationToken = default)
    {
        // notify a downstream system
        return Task.CompletedTask;
    }
}
```

```csharp
await _eventMediator.PublishAsync(new ProductCreatedEvent(product.Id));
```

If no handler is registered for an event, `PublishAsync` completes without error. That is intentional: publishers should not depend on who, if anyone, is listening.

## Durable inbox and outbox quickstart

When commands or integration events must survive process failure, register nested storage and dispatch inside `AddInboxModule` / `AddOutboxModule`:

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderPlaced>("orders.events.placed", 1);
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Accept commands with `IInbox.AcceptAsync` and enqueue events with `IOutbox.EnqueueAsync`. See [Inbox](Inbox.md) and [Outbox](Outbox.md).

## Durable outbox with Entity Framework Core

When integration events must commit with domain state, use the EF Core outbox path rather than calling `PublishAsync` inside the same request without durability. Register `UseEfCoreStorage` with `EnableSaveChangesInterceptor()`, implement `IOutboxDbContext` on your application context, call `AddLiteBusOutboxInterceptor()` on the EF options builder, and inject `ITransactionalOutbox<TContext>` where you enqueue messages before `SaveChangesAsync`. See [Outbox](Outbox.md) for a full registration example and processor setup.

## What you have

You registered LiteBus, wrote a command with a validator and a post-handler, a query, and an event with one handler. The same patterns scale: add more handlers, order them, filter them, and attach cross-cutting steps once you understand the pipeline.

## Next

Keep the [Cheat Sheet](https://github.com/litenova/LiteBus/wiki/LiteBus-Cheat-Sheet) open as a one-page reference, then read the [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module) to see every command-side interface in detail.This page defines terms used across the LiteBus documentation. Each entry links to the page that explains it in depth.

## Core concepts

| Term | Definition |
| --- | --- |
| Mediator | The in-process component that routes a message to its handlers. LiteBus exposes typed mediators (`ICommandMediator`, `IQueryMediator`, `IEventMediator`) over a shared `IMessageMediator`. See [Architecture](Architecture.md). |
| Command | A message expressing an intention to change state. Resolves to exactly one main handler. See [Command Module](Command-Module.md). |
| Query | A message that reads state and returns a result. Resolves to exactly one main handler. See [Query Module](Query-Module.md). |
| Event | A message reporting a fact. Broadcasts to every matching handler, or none. See [Event Module](Event-Module.md). |
| Handler | A class that processes a message. The single class that does the work is the main handler. |

## Pipeline

| Term | Definition |
| --- | --- |
| Pipeline | Pre-handlers, main handler, post-handlers, and error-handlers for one message. See [The Handler Pipeline](The-Handler-Pipeline.md). |
| Pre-handler | Runs before the main handler. |
| Post-handler | Runs after the main handler. |
| Error-handler | Runs when a stage throws. |
| Execution context | Ambient per-mediation state (`AsyncLocal`). See [Execution Context](Execution-Context.md). |

## Reliable messaging entry points (GPT-33)

LiteBus keeps domain-specific names instead of one generic "store" verb:

| Term | API | Meaning |
| --- | --- | --- |
| Accept | `IInbox.AcceptAsync` | Store a command-shaped message for later **execution** by the inbox processor. |
| Enqueue | `IOutbox.EnqueueAsync` | Store an event-shaped message for later **publication** by the outbox processor. |
| Schedule | `IInboxScheduler.ScheduleAfterAsync` / `IOutboxScheduler.ScheduleAfterAsync` | Accept or enqueue with a future `VisibleAfter` timestamp. |

| Term | Definition |
| --- | --- |
| Inbox | Storage that accepts messages through `IInbox.AcceptAsync` for later execution. See [Inbox](Inbox.md). |
| Outbox | Storage that records messages through `IOutbox.EnqueueAsync` for later publication. See [Outbox](Outbox.md). |
| Stable contract | Persisted message identity: name + integer version. See [Architecture Decisions](Architecture-Decisions.md). |
| Lease | Temporary row ownership so concurrent workers do not process the same envelope twice. |
| Dispatcher | `IInboxDispatcher` or `IOutboxDispatcher`; executes or publishes a leased envelope. |
| Processor | `PipelinedInboxProcessor` or `PipelinedOutboxProcessor`; leases rows and invokes dispatchers. |
| At-least-once | Messages may be delivered more than once; handlers must be idempotent. See [Reliable Messaging](Reliable-Messaging.md). |
| Dead-letter | Terminal state after retry exhaustion. |

## Registration vocabulary

| Term | Definition |
| --- | --- |
| `ILiteBusBuilder` | Fluent entry for shared `Contracts` and `Modules` during `AddLiteBus`. |
| `Use*` extension | Nested registration on `InboxModuleBuilder` / `OutboxModuleBuilder` (storage, dispatch, ingress). Each maps to one NuGet package. See [Dependency Graph](Dependency-Graph.md). |
| Manifest | `LiteBusHostManifest` listing `IStartupTask`, `IBackgroundService`, and `IDiagnosticCheck` types. See [Hosted services](Hosted-services.md). |

## Next

See [Migration Guides](Migration-Guides.md) when upgrading between major versions.
Filtering lets the same message run a different set of handlers depending on the call. Use it to process a command differently for a public API versus an internal service, or to publish an event to only a subset of subscribers. There are two mechanisms: tags applied at compile time and a predicate evaluated at publish time. This page builds on the handler stages in [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).

## 1. Tag-Based Filtering

Tags are static labels applied to handlers at compile time. You can then specify which tags are active during mediation.

### Applying Tags to Handlers

Use the `[HandlerTag]` or `[HandlerTags]` attributes.

```csharp
using LiteBus.Messaging.Abstractions;

// This handler will only run if the "PublicAPI" tag is active.
[HandlerTag("PublicAPI")]
public class StrictValidationPreHandler : ICommandPreHandler<CreateUserCommand>
{
    // ... logic for strict validation
}

// This handler is untagged and will always be considered for execution.
public class CommonValidationPreHandler : ICommandPreHandler<CreateUserCommand>
{
    // ... logic for common validation
}

// This handler runs if either "Admin" or "Internal" tags are active.
[HandlerTags("Admin", "Internal")]
public class AdminDataEnrichmentHandler : IQueryPostHandler<GetUserQuery>
{
    // ... logic to add sensitive data
}
```

### Mediating with Tags

You can specify tags when sending a message using either the extension methods or the `MediationSettings` object.

```csharp
// Using the extension method (for a single tag)
await _commandMediator.SendAsync(command, "PublicAPI");

// Using the settings object (for one or more tags)
var settings = new CommandMediationSettings
{
    Filters = { Tags = new[] { "Admin", "HighPriority" } }
};
await _commandMediator.SendAsync(command, settings);
```

### Tag Selection Logic

When you mediate with a set of tags:
1.  **Untagged handlers are always executed.** They are considered universal.
2.  **Tagged handlers are executed only if at least one of their tags matches** one of the tags provided during mediation.
3.  Handlers whose tags do not match any of the provided tags are skipped.

## 2. Predicate-Based Filtering

For more dynamic or complex filtering logic, you can provide a predicate function. The predicate is evaluated for each potential handler and receives an `IHandlerDescriptor` object, which contains rich metadata about the handler.

This feature is configured via `EventMediationSettings` but the principle can be adapted for other message types with custom mediators.

### Using a Predicate

The `HandlerPredicate` on `EventMediationSettings.Routing` allows you to define a filter function.

```csharp
var settings = new EventMediationSettings
{
    Routing = new EventMediationRoutingSettings
    {
        // The predicate receives a descriptor for each potential handler.
        // It should return true if the handler should be executed.
        HandlerPredicate = descriptor =>
        {
            // Example: Only execute handlers from the "Core" namespace.
            return descriptor.HandlerType.Namespace?.StartsWith("MyProject.Core") ?? false;
        }
    }
};

await _eventPublisher.PublishAsync(myEvent, settings);
```

### `IHandlerDescriptor` Properties

The descriptor provides access to:
- `HandlerType`: The `System.Type` of the handler class.
- `MessageType`: The `System.Type` of the message it handles.
- `Priority`: The handler's priority value.
- `Tags`: A collection of tags applied to the handler.

### Use Case: Filtering by Marker Interface

A common pattern is to filter handlers based on a marker interface, which is cleaner than checking type names.

```csharp
// 1. Define a marker interface
public interface IHighPriorityEventHandler { }

// 2. Apply it to a handler
public class CriticalNotificationHandler : IEventHandler<SystemAlertEvent>, IHighPriorityEventHandler
{
    // ...
}

// 3. Filter using the predicate
var settings = new EventMediationSettings
{
    Routing =
    {
        HandlerPredicate = descriptor => descriptor.HandlerType.IsAssignableTo(typeof(IHighPriorityEventHandler))
    }
};
await _eventPublisher.PublishAsync(alert, settings);
```

## Combining Tags and Predicates

Tags and predicates can be used together. The filtering logic in LiteBus applies tags first to create an initial set of candidate handlers, and then the predicate is applied to further refine that set.

## Best Practices

1.  **Use Tags for Static Contexts**: Tags are ideal for well-defined, static contexts like "PublicAPI", "InternalService", or "Reporting".
2.  **Use Predicates for Dynamic Logic**: Predicates are better for runtime decisions, feature flags, or complex rules that can't be expressed with simple labels.
3.  **Define Constants for Tags**: Avoid magic strings by defining your tags as constants in a shared class.
4.  **Document Your Filters**: Maintain clear documentation for what your tags and predicates represent so your team uses them consistently.

## Next

Read [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch) to apply one handler across a family of related messages.
`[HandlerPriority]` controls the order handlers run within a single stage of the pipeline. Use it when one pre-handler must run before another, or when event handlers need to run in phases. This page assumes you know the four pipeline stages from [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline); priority orders handlers inside each stage, it does not reorder the stages themselves.

## What handler priority controls

Handler Priority defines the sequence in which handlers of the same type (e.g., pre-handlers, post-handlers, or event handlers) are executed.

- **Lower numbers have higher priority** (i.e., they execute first).
- The default priority for any handler without the attribute is `0`.
- Handlers with the same priority value are not guaranteed to execute in a specific order relative to each other (unless configured for sequential execution in the Event Module).

This feature replaces the `[HandlerOrder]` attribute from versions prior to v4.0.

## How to Use

Apply the `[HandlerPriority]` attribute to any handler class.

```csharp
using LiteBus.Messaging.Abstractions;

[HandlerPriority(1)]
public class MyFirstHandler : ICommandPreHandler<MyCommand>
{
    // This will execute first...
}

[HandlerPriority(10)]
public class MySecondHandler : ICommandPreHandler<MyCommand>
{
    // This will execute after MyFirstHandler...
}

public class MyDefaultPriorityHandler : ICommandPreHandler<MyCommand>
{
    // This has a default priority of 0 and will execute before MyFirstHandler.
}
```

### Use Case: Pre-Handler Ordering

Priority is commonly used to make validation run before enrichment in a pre-handler chain.

```csharp
// Priority 1: Validation runs first.
[HandlerPriority(1)]
public class ValidationPreHandler : ICommandPreHandler<CreateUserCommand>
{
    public Task PreHandleAsync(CreateUserCommand command, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(command.Email))
        {
            throw new ValidationException("Email is required.");
        }
        return Task.CompletedTask;
    }
}

// Priority 2: Enrichment runs after successful validation.
[HandlerPriority(2)]
public class EnrichmentPreHandler : ICommandPreHandler<CreateUserCommand>
{
    public Task PreHandleAsync(CreateUserCommand command, CancellationToken cancellationToken)
    {
        // Add a correlation ID to the context for other handlers to use.
        AmbientExecutionContext.Current.Items["CorrelationId"] = Guid.NewGuid();
        return Task.CompletedTask;
    }
}
```

### Use Case: Event Handler Priority Groups

For events, handlers with the same priority value form a **priority group**. The `EventMediationSettings` control how these groups execute relative to each other.

- By default, priority groups execute sequentially (Group 1 finishes before Group 2 starts).
- This allows you to create phases of event processing.

```csharp
// Priority 1: Initial data persistence.
[HandlerPriority(1)]
public class SaveToReadModelHandler : IEventHandler<OrderPlacedEvent> { /* ... */ }

// Priority 2: Notifications can only happen after data is saved.
[HandlerPriority(2)]
public class SendEmailToCustomerHandler : IEventHandler<OrderPlacedEvent> { /* ... */ }

[HandlerPriority(2)]
public class NotifyShippingDepartmentHandler : IEventHandler<OrderPlacedEvent> { /* ... */ }

// Priority 3: Analytics runs last.
[HandlerPriority(3)]
public class UpdateAnalyticsDashboardHandler : IEventHandler<OrderPlacedEvent> { /* ... */ }
```

In the example above, `SaveToReadModelHandler` completes before the two notification handlers begin when `PriorityGroupsConcurrencyMode` is `Sequential`. If priority groups run in `Parallel`, priority is grouping metadata only; the notification handlers can start before `SaveToReadModelHandler` finishes. The two notification handlers, both priority 2, form a group and run based on the `HandlersWithinSamePriorityConcurrencyMode` setting.

For more details, see the [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module) documentation.

## Best Practices

1.  **Use for Determinism**: Only apply priority when a specific execution order is required for correctness (e.g., validation before action).
2.  **Keep Gaps**: Leave gaps between priority numbers (e.g., 10, 20, 30) to make it easier to insert new handlers in the future without re-numbering.
3.  **Use Constants**: Define priority levels as constants in a shared class to improve readability and avoid magic numbers.

```csharp
public static class HandlerPriorities
{
    public const int Validation = 10;
    public const int Enrichment = 20;
    public const int Auditing = 100;
}
```

## Next

Read [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering) to select which handlers run per call, then [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch) to apply one handler across a family of messages.This page explains how the message registry turns registered CLR types into the handler lists a strategy runs, and why direct, indirect, and open generic handlers resolve the way they do. Read it after [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) when you need to reason about resolution edge cases or extend the registry. The behavior here is grounded in `MessageRegistry` and `MessageDescriptor` under `src/LiteBus.Messaging/Registry`.

## The two views

The registry keeps two complementary views of the same data:

- A message-centric view: one `MessageDescriptor` per message type, each holding the handler descriptors that apply to it.
- A handler-centric view: `Handlers`, an ordered list of every handler descriptor in registration order. Modules read `Count` as an index to register only the descriptors added since their last pass, which keeps DI registration incremental.

Both views are built during registration, not at mediation time. Mediation reads the finished descriptor and resolves handler instances from the container.

## Registration pass

Each call to `Register(Type)` runs under a lock and does this:

1. Skip the type if it was processed before. `_processedTypes` prevents duplicate work when the same assembly is scanned twice.
2. Run the four descriptor builders against the type: `HandlerDescriptorBuilder`, `ErrorHandlerDescriptorBuilder`, `PostHandlerDescriptorBuilder`, `PreHandlerDescriptorBuilder`. Each builder reports whether it can build from the type and, if so, produces handler descriptors.
3. Branch on the result:
   - No descriptors: treat the type as a message type and register it.
   - Descriptors whose message type is a bare generic parameter, on an open generic type definition: store it as an open generic handler for later closing.
   - Otherwise: process the handler descriptors and link them to known messages.
4. Link handlers to pending messages, mark the type processed, then commit pending messages into the committed list.

The pending-then-commit split lets a single registration pass discover a message and its handlers in any order and still link them before the descriptor becomes visible.

## Direct versus indirect handlers

When a handler descriptor is added to a message descriptor, `MessageDescriptor.AddDescriptor` routes it by comparing types:

| Relationship | Bucket | Example |
| --- | --- | --- |
| Handler's message type equals the message type | Direct (`Handlers`, `PreHandlers`, `PostHandlers`, `ErrorHandlers`) | `ICommandHandler<CreateProductCommand>` for `CreateProductCommand` |
| Message type is assignable to the handler's message type | Indirect (`IndirectHandlers`, `IndirectPreHandlers`, and so on) | A pre-handler for `ICommand` applied to every command; a handler for a base event applied to a derived event |

Indirect handlers are how global and polymorphic handlers work. A pre-handler registered against the `ICommand` marker is a direct handler of `ICommand` and an indirect handler of every concrete command, because each command is assignable to `ICommand`. The same mechanism drives [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch): a handler for a base type is picked up as an indirect handler of its subtypes.

At mediation time `MessageDependencies` resolves both direct and indirect descriptors from the container, so a strategy sees the full set. Ordering across direct and indirect is what [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority) describes: global (indirect) pre-handlers run before specific (direct) ones, and specific post-handlers run before global ones.

## Open generic handlers

An open generic handler such as `LoggingPreHandler<T> : ICommandPreHandler<T>` cannot be resolved until LiteBus knows the concrete `T`. The registry stores these separately and closes them on demand:

1. `Register` detects a generic type definition whose handler descriptor has a bare type parameter and calls `StoreOpenGenericHandler`.
2. `ThrowIfOpenGenericHandlerShapeIsUnsupported` rejects any open generic handler that does not declare exactly one type parameter, throwing `UnsupportedOpenGenericHandlerException`. This is why two-parameter shapes like `Handler<TCommand, TResult>` fail at startup. See [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers).
3. The handler is closed against every already-known message type, and against each new message type as it registers. Closing runs `SatisfiesGenericConstraints` first, so a handler with `where T : ICommand` is closed only for command types.
4. `MakeGenericType` builds the closed handler type, the builders produce descriptors for it, and those descriptors join `Handlers` and the relevant message descriptor.

Because closing happens during registration, the per-message handler lists are complete before any message is mediated. There is no per-call reflection to close generics on the hot path.

## Why a stale registry breaks tests

Each LiteBus module build obtains one `IMessageRegistry` from `IModuleConfiguration.GetOrCreateContext` (created by `MessageModule`, consumed by command, query, and event modules). The same instance is registered as `IMessageRegistry`, `IMessageReader`, and `IMessageWriter` in DI for that host. Exact-type dispatch uses O(1) `IMessageReader.Find`; assignability fallback enumerates committed descriptors. For test isolation, create a new registry per test rather than reusing one instance. See [Testing LiteBus](Testing-LiteBus).

## Next

See the vocabulary these mechanisms use in the [Glossary](https://github.com/litenova/LiteBus/wiki/Glossary).
LiteBus is an in-process mediator for .NET that separates what your application does (commands), what it reads (queries), and what it announces (events) into three distinct message types, each with its own handler pipeline. It is free under the MIT license and runs on .NET 10.

This wiki is the reference for LiteBus v6. It is written for three readers: a developer evaluating LiteBus for the first time, an engineer running it in production, and a contributor reading the internals. Each page states who it is for and links to the next page in reading order.

## The three message types

LiteBus models every interaction as a command, a query, or an event. The split is the Command Query Separation (CQS) principle made explicit in your type system: a method either changes state or returns data, never both, and the interface a message implements tells the reader which it is.

| Message type | Intent | Handler count | Returns | Marker |
| --- | --- | --- | --- | --- |
| Command | Change state | Exactly one | `Task` or `Task<TResult>` | `ICommand`, `ICommand<TResult>` |
| Query | Read state, no side effects | Exactly one | `Task<TResult>` or `IAsyncEnumerable<TResult>` | `IQuery<TResult>`, `IStreamQuery<TResult>` |
| Event | Announce a fact that already happened | Zero, one, or many | nothing | `IEvent`, or any POCO |

A command such as `CreateProductCommand` is handled by one handler and may return the new product id. A query such as `GetProductByIdQuery` reads data and returns a DTO. An event such as `ProductCreatedEvent` notifies every interested handler and returns nothing. Events do not require an interface, so a domain model can publish plain C# objects without referencing LiteBus.

## Why teams choose LiteBus

- **Semantic contracts.** `ICommand<TResult>`, `IQuery<TResult>`, and `IEvent` say what a message is for. Code reviewers see intent without reading the handler.
- **A typed pipeline per message.** Each message type has its own pre-handlers, post-handlers, and error-handlers. Cross-cutting steps such as validation, logging, and metrics attach to the stage where they belong rather than to one generic behavior chain. See [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).
- **Handler resolution cached at startup.** Reflection runs once during registration to build descriptors. Mediation reads cached metadata and resolves handler instances from the container on demand. See [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals).
- **Event concurrency you control.** Order event handlers into priority groups and run each group, and the handlers within it, either one after another or in parallel. See [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority).
- **Durable boundaries when you need them.** The inbox stores work for later execution and the outbox stores messages for later publication, both with at-least-once delivery and composable storage and dispatch packages. See [Reliable Messaging Overview](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging).
- **DI-agnostic core.** The runtime depends on no container. Adapters integrate Microsoft.Extensions.DependencyInjection and Autofac. See [Architecture](https://github.com/litenova/LiteBus/wiki/Architecture).

## Reading order

Read top to bottom for a first pass, or jump to the section that matches your task.

| # | Page | What you get |
| --- | --- | --- |
| 1 | [LiteBus vs. MediatR](https://github.com/litenova/LiteBus/wiki/LiteBus-and-MediatR-Differences) | Whether LiteBus fits, and how concepts map if you know MediatR |
| 2 | [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started) | Install, register, and run your first command, query, and event |
| 3 | [Cheat Sheet](https://github.com/litenova/LiteBus/wiki/LiteBus-Cheat-Sheet) | Every interface, attribute, and setting on one page |
| 4 | [Command](https://github.com/litenova/LiteBus/wiki/Command-Module), [Query](https://github.com/litenova/LiteBus/wiki/Query-Module), [Event](https://github.com/litenova/LiteBus/wiki/Event-Module) Modules | The contracts and handlers for each message type |
| 5 | [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) | Pre, main, post, and error stages; ordering, errors, cancellation, abort |
| 6 | [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context) | Share state across handlers and override results |
| 7 | [Handler Composition](https://github.com/litenova/LiteBus/wiki/Handler-Priority) | Priority, filtering, polymorphism, generics, open generics |
| 8 | [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) | Inbox, outbox, domain events, storage, dispatch, processor hosting |
| 9 | [Operating LiteBus](https://github.com/litenova/LiteBus/wiki/Testing-LiteBus) | Testing, performance, troubleshooting, best practices, recipes |
| 10 | [Internals & Extending](https://github.com/litenova/LiteBus/wiki/Architecture) | Architecture, resolution internals, package graph, custom modules |

## How the packages fit together

LiteBus ships as small packages so you install only what you use. The layers build on each other:

- **`LiteBus.Runtime`** registers modules and dependencies without knowing your DI container.
- **`LiteBus.Messaging`** holds the message registry, handler descriptors, mediation pipeline, and execution context.
- **`LiteBus.Commands`, `LiteBus.Queries`, `LiteBus.Events`** add the three semantic mediators on top of messaging.
- **`LiteBus.Inbox`, `LiteBus.Outbox`** add durable orchestration. Storage, dispatch, and ingress are separate packages.

The `LiteBus` meta-package pulls in core modules including inbox and outbox orchestration, but not PostgreSQL storage, InProcess dispatch, or AMQP transport. Compose those explicitly when you need durability.

The full reference, including every abstraction package and DI adapter, is in the [Dependency Graph](https://github.com/litenova/LiteBus/wiki/Dependency-Graph).

## Next

Start with [LiteBus vs. MediatR](https://github.com/litenova/LiteBus/wiki/LiteBus-and-MediatR-Differences) to decide whether LiteBus fits your project, then move to [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started).
# Hosted services

LiteBus separates dependency registration from host execution through a **manifest model**. Modules register startup tasks, background services, and diagnostic probes on `IModuleConfiguration`; the generic host bridge runs them after `AddLiteBus` builds the manifest.

| Layer | Responsibility | Package |
| :--- | :--- | :--- |
| `IStartupTask` | One-shot host startup work (`RunAsync`) | `LiteBus.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterStartupTask` | Manifest entry for startup tasks | `LiteBus.Runtime` |
| `IBackgroundService` | Long-running loop (`ExecuteAsync`) | `LiteBus.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterBackgroundService` | Manifest entry for background services | `LiteBus.Runtime` |
| `IDiagnosticCheck` | Framework-neutral readiness probe | `LiteBus.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterDiagnosticCheck` | Manifest entry for probes | `LiteBus.Runtime` |
| `LiteBusHostManifest` | Resolved manifest after module build | `LiteBus.Runtime.Abstractions` |
| Generic host bridge | Maps manifest entries to `IHostedService` | `LiteBus.Runtime.Extensions.Microsoft.Hosting` |

Call `services.AddLiteBus(builder => ...)` using `ILiteBusBuilder`. Register storage, dispatch, ingress, and processors inside nested `AddInboxModule` / `AddOutboxModule` builders.

## Inbox processor

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<MyCommand>("my.command", 1);
    inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

`EnableInboxProcessor` registers `InboxProcessorBackgroundService` on the manifest.

## Outbox processor

```csharp
builder.Modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);
    outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    outbox.UseEventOutboxDispatcher();
    outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

## Registration order inside the builder

Call `Use*Storage` and `Use*Dispatcher` before `Enable*Processor` in the same builder lambda. Storage modules register schema initializers as `IStartupTask` when schema initialization is enabled. Startup tasks run sequentially before background services.

```csharp
inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
inbox.UseCommandInboxDispatcher();
inbox.EnableInboxProcessor();
```

## PostgreSQL schema bootstrap

`UsePostgreSqlStorage` registers `PostgreSqlInboxSchemaInitializer` / `PostgreSqlOutboxSchemaInitializer` as `IStartupTask` when `EnableSchemaInitialization` is enabled (the default).

```csharp
inbox.UsePostgreSqlStorage(postgres =>
{
    postgres.UseDataSource(dataSource);
    postgres.EnsureSchemaCreationOnStartup();
});
```

v6 ships **schema version 1** only. There is no multi-version upgrade loop. Production deployments should use migration-owned DDL and call `ValidateAsync` in deploy checks. Development may use `EnsureSchemaCreationOnStartup()`. See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

Disable host schema work with `postgres.DisableSchemaInitialization()` when DDL is fully migration-owned.

## AMQP inbox ingress

`UseAmqpIngress` registers `AmqpInboxConsumer` by default. Use `ingress.DisableIngressConsumer()` or `ingress.HostOptions.Enabled = false` to register the handler without a consumer loop. Register a transport module before ingress; ingress does not bootstrap transport.

## Manual execution

Resolve `InboxProcessorBackgroundService` (or any manifest `IBackgroundService`) and call `ExecuteAsync` when you do not use the generic host. Resolve schema initializers (or any `IStartupTask`) and call `RunAsync` for manual startup work.

## Diagnostics and observability

LiteBus emits OpenTelemetry metrics from inbox, outbox, and transport LiteBus. Register meters with `AddLiteBusInboxMetrics()`, `AddLiteBusOutboxMetrics()`, and `AddLiteBusTransportMetrics()` from the matching `LiteBus.*.Extensions.OpenTelemetry` packages. The aggregate OpenTelemetry meta-package is removed in v6.

`AddLiteBus` registers `LiteBusHostManifest`, which lists startup tasks, background services, and diagnostic probe descriptors.

### Consumer-owned diagnostic probes

```csharp
inbox.AddDiagnosticCheck<PostgreSqlInboxSchemaDiagnosticCheck>("litebus.inbox.schema");
```

Implement `IDiagnosticCheck` in application code for schema validation, broker connectivity, or deployment-specific readiness rules.

### Health endpoint behavior

`LiteBus.Extensions.AspNetCore` maps `GET /litebus/health` to manifest probes. `LiteBusManagementOptions.FailHealthWhenNoProbes` defaults to **`true`**: when the manifest has zero probes, the endpoint returns degraded/unhealthy. Local samples set `false` so demos work without registering probes. Production templates should keep the default `true` and register at least one probe.

```csharp
builder.Services.AddLiteBusManagement(options => options.FailHealthWhenNoProbes = false);
builder.Services.AddHealthChecks().AddLiteBus();
app.AddLiteBusManagementEndpoints();
```

Probe `DiagnosticResult.Data` is included in the JSON health response.

### Operator query APIs

`IInboxManager` and `IOutboxManager` expose `GetStatusCountsAsync`, filtered queries, selective requeue, purge (with confirmation guards), and dead-letter replay.

### ASP.NET Core management endpoints

Management routes (`/litebus/inbox/*`, `/litebus/outbox/*`, `/litebus/health`) require authentication by default. Anonymous access is denied unless you set `AllowAnonymousManagement = true` (samples use this in Development only).

```csharp
builder.Services.AddAuthentication().AddJwtBearer(/* ... */);
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("LiteBusOperator", policy => policy.RequireRole("operator"));
});
builder.Services.AddLiteBusManagement(options =>
{
    options.AuthorizationPolicy = "LiteBusOperator";
});

app.UseAuthentication();
app.UseAuthorization();
app.AddLiteBusManagementEndpoints();
```

Apply rate limits and audit logging in application code. LiteBus does not ship authentication.

### Scheduled messages

`IInboxScheduler` and `IOutboxScheduler` accept messages with a future `VisibleAfter` timestamp:

```csharp
await inboxScheduler.ScheduleAfterAsync(new ShipOrder(orderId), TimeSpan.FromMinutes(15));
```

Both schedulers are implemented by the core `Inbox` and `Outbox` types and register alongside `IInbox` / `IOutbox`.

### Shared contracts on `ILiteBusBuilder`

```csharp
services.AddLiteBus(builder =>
{
    builder.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.UsePostgreSqlStorage(pg => pg.UseConnectionString(connectionString));
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.UsePostgreSqlStorage(pg => pg.UseConnectionString(connectionString));
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Autofac hosts use the same `ILiteBusBuilder` overload on `ContainerBuilder.AddLiteBus`.

### OpenTelemetry operations examples

| Signal | Suggested alert |
| --- | --- |
| `litebus.inbox.queue.depth` (tag `litebus.inbox.status=Pending`) | Pending depth above SLO for 5 minutes |
| `litebus.inbox.processor.loop_errors` | Any sustained increase |
| `litebus.transport.circuit_breaker.open` | Value `1` for more than one minute |
| Lease-lost / persist-rejected counters | Spike after deploy or DB failover |

Export through your OTLP sink (Prometheus, Azure Monitor, Datadog). Instrument names on public telemetry types are stable contract; do not rename without a major release.

See [Architecture](Architecture.md) for the full metric catalog.
# Inbox AMQP Ingress

AMQP inbox ingress consumes commands from a broker queue and accepts them into the inbox store through `IInbox.AcceptAsync`. Pair with nested storage, `UseCommandInboxDispatcher`, and `EnableInboxProcessor`.

RabbitMQ and LavinMQ both speak AMQP 0.9.1 through `LiteBus.Transport.Amqp`.

## Flow

1. Upstream publisher sends JSON with LiteBus AMQP headers.
2. `AmqpInboxConsumer` runs the subscription loop.
3. `AmqpInboxIngressHandler` deserializes and calls `IInbox.AcceptAsync`.
4. Consumer acknowledges after store acceptance.
5. `PipelinedInboxProcessor` leases and dispatches through `IInboxDispatcher`.

## Registration

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(commands =>
        commands.RegisterFromAssembly(typeof(Program).Assembly));

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
        inbox.UseAmqpIngress(ingress =>
        {
            ingress.UseOptions(new AmqpInboxIngressOptions
            {
                QueueName = "commands.inbox",
                Connection = { Uri = new Uri(configuration.GetConnectionString("Amqp")!) }
            });
        });
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

Register `AmqpTransportModule` (or another transport) before ingress when the ingress path requires shared transport services.

## Headers

Publishers should send `litebus-contract-name`, `litebus-contract-version`, and optional metadata headers. Map broker `message-id` to `InboxOptions.IdempotencyKey` in application ingress configuration when needed.

See [Inbox](Inbox.md) and [AMQP transport](Amqp-Transport.md).
# Inbox AMQP patterns

Two AMQP patterns cover most command flows:

| Direction | Package | Role |
| --- | --- | --- |
| Ingress (consume into inbox) | `LiteBus.Inbox.Ingress.Amqp` | Broker queue → `IInbox.AcceptAsync` |
| Dispatch (publish leased inbox) | `LiteBus.Inbox.Dispatch.Amqp` | `PipelinedInboxProcessor` → broker (registers `LiteBus.Transport.Amqp` internally) |

## Local development without a broker

```csharp
inbox.UseInMemoryStorage();
inbox.UseCommandInboxDispatcher();
```

## Remote ingress, local execution

```text
External producer → AMQP queue → UseAmqpIngress → IInbox.AcceptAsync → store
  → PipelinedInboxProcessor → UseCommandInboxDispatcher → ICommandMediator
```

## Remote execution (inbox as outbound command bus)

```text
IInbox.AcceptAsync → store → PipelinedInboxProcessor → UseAmqpDispatch → AMQP exchange
  → remote service UseAmqpIngress → IInbox.AcceptAsync
```

See [Inbox AMQP Ingress](Inbox-Amqp-Ingress.md) and [AMQP Transport](Amqp-Transport.md).
# Inbox Entity Framework Core storage



`LiteBus.Inbox.Storage.EntityFrameworkCore` provides `EfCoreInboxStore`, which implements `IInboxStore`, `IInboxLeaseStore`, and `IInboxStateStore` on a single `DbContext`.



## Schema ownership



LiteBus does not create or upgrade inbox tables for EF Core. Your application owns migrations and deployment timing. Use `InboxEntityFrameworkCoreModelExtensions.GetModelBuilderConfiguration()` in `OnModelCreating` (or an `IEntityTypeConfiguration<InboxMessageEntity>`) so column names and indexes match what `EfCoreInboxStore` expects.



For PostgreSQL-backed apps that use raw Npgsql inbox storage instead, see [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).



## Registration



```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<PlaceOrder>("orders.place", 1);
        inbox.UseEfCoreStorage(options => options.UseDbContext<AppDbContext>());
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```



`AppDbContext` must implement `IInboxDbContext` and expose `DbSet<InboxMessageEntity> InboxMessages`.



## Default table and columns



| Setting | Default |

| --- | --- |

| Schema | `public` |

| Table | `litebus_inbox_messages` |



`GetModelBuilderConfiguration()` maps entity properties to the same snake_case columns as the PostgreSQL inbox scripts:



| Column | Role |

| --- | --- |

| `message_id` | Primary key (`Guid`, application-assigned) |

| `contract_name`, `contract_version` | Stable message contract |

| `payload` | JSON serialized message (store type depends on provider; see below) |

| `created_at`, `visible_after`, `attempt_count`, `status` | Scheduling and lifecycle |

| `idempotency_key` | Optional deduplication (unique index with `IS NOT NULL` filter) |

| `lease_owner`, `lease_expires_at` | Processor leasing |

| `last_error` | Last failure message |

| `correlation_id`, `causation_id`, `tenant_id` | Optional metadata |



Indexes: unique filtered index on `idempotency_key`; composite index on `(status, visible_after, lease_expires_at, created_at)` for leasing.



Override names with `EfCoreInboxStoreOptions`:



```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.UseEfCoreStorage(options =>
    {
        options.UseDbContext<AppDbContext>();
        options.UseOptions(new EfCoreInboxStoreOptions
        {
            SchemaName = "messaging",
            TableName = "litebus_inbox_messages"
        });
    });
});
```



## Align store options with your EF model



`EfCoreInboxStore` uses `EfCoreInboxStoreOptions` for schema and table names when it runs raw lease SQL. Pass the **same** `SchemaName` and `TableName` to `GetModelBuilderConfiguration()` in `OnModelCreating` so EF migrations target the table the store reads and writes.



If the two configurations diverge, inserts and state updates can succeed against one table while leasing queries another, or lease SQL can reference column names that do not exist in your migration. When you override table or schema names, set both `UseOptions(...)` on `UseEfCoreStorage` and the options argument to `GetModelBuilderConfiguration()`.



When inference from the active `DbContext` is unreliable (for example SQL Server with a non-default schema), also set `LeaseProvider` on `EfCoreInboxStoreOptions` to match your database.



## Provider-specific model configuration



Pass an `EfCoreStorageProvider` value to `GetModelBuilderConfiguration()` so payload and trace columns use the correct store types:



```csharp

protected override void OnModelCreating(ModelBuilder modelBuilder)

{

    var inboxOptions = new EfCoreInboxStoreOptions();



    if (Database.IsNpgsql())

    {

        modelBuilder.GetModelBuilderConfiguration(inboxOptions, EfCoreStorageProvider.PostgreSql);

        return;

    }



    if (Database.IsSqlServer())

    {

        inboxOptions.SchemaName = "dbo";

        modelBuilder.GetModelBuilderConfiguration(inboxOptions, EfCoreStorageProvider.SqlServer);

        return;

    }



    modelBuilder.GetModelBuilderConfiguration(inboxOptions);

}

```



| Provider | EF package (application reference) | Default schema | Payload column type |

| --- | --- | --- | --- |

| PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` | `public` | `jsonb` |

| SQL Server | `Microsoft.EntityFrameworkCore.SqlServer` | `dbo` (set explicitly) | `nvarchar(max)` |

| MySQL / MariaDB | `Pomelo.EntityFrameworkCore.MySql` | application-defined | `json` |



When the provider argument is omitted, LiteBus leaves payload and trace columns as provider-neutral strings so you can set column types in your own fluent configuration. On PostgreSQL, tables created from LiteBus scripts use `jsonb` for `payload`; you must pass `EfCoreStorageProvider.PostgreSql` or set the column type explicitly in migrations.



Optional lease override when inference from the active `DbContext` is not enough:



```csharp

options.UseOptions(new EfCoreInboxStoreOptions

{

    LeaseProvider = EfCoreStorageProvider.SqlServer

});

```



## Alignment with PostgreSQL `CurrentSchemaVersion`



`PostgreSqlInboxSchema.CurrentSchemaVersion` is **2**. Version 2 adds nullable `trace_context`. Pass `EfCoreStorageProvider.PostgreSql` to `GetModelBuilderConfiguration()` so the fluent model maps `trace_context` as optional `jsonb` on PostgreSQL. `EfCoreInboxStore` does not read or write it yet.



If you created migrations before this column existed, add it in a new migration (same shape as `add_trace_context_column.sql`):



```csharp

migrationBuilder.AddColumn<string>(

    name: "trace_context",

    schema: "public",

    table: "litebus_inbox_messages",

    type: "jsonb",

    nullable: true);

```



Use a `jsonb` column type on PostgreSQL. The column can remain unused until a future LiteBus release consumes it.



## Processing notes



`EfCoreInboxStore` uses EF for writes and state updates. Leasing uses provider-specific skip-locked SQL for PostgreSQL (`FOR UPDATE SKIP LOCKED`), SQL Server (`UPDLOCK`, `READPAST`, `ROWLOCK`), and MySQL (`FOR UPDATE SKIP LOCKED` inside a transaction). The in-memory EF provider uses a process lock for unit tests. SQLite is not supported for concurrent processor leasing.



Register dispatchers before `EnableInboxProcessor()`. Schema initializers from the PostgreSQL package do not apply to EF storage.



## Related docs



- [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox)

- [Hosted services](Hosted-services.md)

- [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md)

- [Outbox Entity Framework Core Storage](Outbox-EntityFrameworkCore-Storage.md)

The inbox stores messages for deferred execution by a background processor, so work accepted at the edge survives a process crash and runs at-least-once with idempotency. This page is the contract and registration reference for the core inbox module; read [Reliable Messaging](Reliable-Messaging.md) first for how the inbox fits the durable path.

## Contract

Use `IInbox.AcceptAsync` when the caller should receive an acceptance receipt instead of waiting for handler execution. The inbox is a durable command queue: acceptance stores work; `PipelinedInboxProcessor` executes it with at-least-once semantics.

```csharp
public sealed record ProcessPaymentCommand(Guid PaymentId, decimal Amount) : ICommand;

var receipt = await inbox.AcceptAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new InboxOptions
    {
        IdempotencyKey = $"payment:{paymentId}",
        CorrelationId = correlationId
    },
    cancellationToken);
```

The receipt confirms acceptance into the inbox. It does not contain the business result from the message handler.

```csharp
public sealed record InboxReceipt<T>
    where T : notnull
{
    public required Guid Id { get; init; }
    public required Type MessageType { get; init; }
    public required string ContractName { get; init; }
    public required int ContractVersion { get; init; }
    public required DateTimeOffset AcceptedAt { get; init; }
    public string? CorrelationId { get; init; }
    public string? CausationId { get; init; }
    public string? TenantId { get; init; }
}
```

Use a query or read model when a caller needs the final state later.

### `IInbox` vs `IInboxScheduler`

Both resolve to the same `Inbox` instance. Inject `IInbox` when you accept messages for immediate or default visibility. Inject `IInboxScheduler` when the call site should emphasize delayed execution (`ScheduleAfterAsync`, `VisibleAfter` on options). The split is semantic clarity for readers, not a different implementation.

## Core module

`LiteBus.Inbox` registers orchestration only:

| Service | Implementation | Role |
| --- | --- | --- |
| `IInbox` / `IInboxScheduler` | `Inbox` | Serialize and store accepted envelopes |
| `IInboxProcessor` | `PipelinedInboxProcessor` | Lease due envelopes, dispatch, record state |
| `InboxProcessorOptions` | configured instance | Batch size, lease duration, retry policy |

Storage, dispatch, and ingress register inside `AddInboxModule` through `Use*` extensions. The core module does not reference Commands, Events, PostgreSQL, EF Core, or RabbitMQ.

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>(
            name: "payments.commands.process-payment",
            version: 1);

        inbox.UseProcessorOptions(new InboxProcessorOptions
        {
            BatchSize = 100,
            LeaseDuration = TimeSpan.FromMinutes(2)
        });

        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

Register every stored message type in `IMessageContractRegistry` with a stable name and version. You may register explicitly on the builder, share registrations through `ILiteBusBuilder.Contracts`, rely on `[MessageContract]` with `RegisterFromAssembly`, or combine explicit registration with analyzer LB1007 warnings when durable types lack explicit registration.

Closed generic types are supported when each closed shape is registered. Open generic contracts are rejected.

## Storage (`Use*` extensions)

| Extension | Package |
| --- | --- |
| `UseInMemoryStorage()` | `LiteBus.Inbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` | `LiteBus.Inbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` | `LiteBus.Inbox.Storage.EntityFrameworkCore` |

The writer persists through `IInboxStore`. The processor leases through `IInboxLeaseStore` and records results through `IInboxStateWriter`. A single store implementation registers all roles on one singleton instance.

### Schema v1 (greenfield)

PostgreSQL and EF Core ship **schema version 1** with the full column set baked into the initial create. There is no upgrade path from LiteBus v5 tables. Drop legacy inbox tables and apply v1 DDL (migration-owned or `EnsureAsync` in development).

### Transactional EF Core

Default `EfCoreInboxStore` commits immediately unless you enable the save-changes interceptor on the EF storage builder. For atomic domain + inbox acceptance, use `ITransactionalInbox<TContext>` with `EnableSaveChangesInterceptor()` and `AddLiteBusInboxInterceptor()` on the DbContext options. See [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md).

When a duplicate `message_id` or `idempotency_key` conflicts inside the same EF transaction, `SaveChanges` fails and rolls back the entire unit of work. There is no silent idempotent accept on the transactional path. Design handlers and callers to treat duplicate acceptance as a failure or retry at the application layer.

## Dispatch (`Use*` extensions)

| Extension | Package | Behavior |
| --- | --- | --- |
| `UseCommandInboxDispatcher()` | `LiteBus.Inbox.Dispatch.InProcess` | Deserialize and `ICommandMediator.SendAsync` |
| `UseAmqpDispatch(..., connectionOptions)` | `LiteBus.Inbox.Dispatch.Amqp` | Publish leased envelope through AMQP |
| `UseAzureServiceBusDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.AzureServiceBus` | Publish through Azure Service Bus |
| `UseAwsSqsDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.Aws` | Publish through Amazon SQS |
| `UseKafkaDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.Kafka` | Publish through Kafka |
| `UseInMemoryDispatch(...)` | `LiteBus.Inbox.Dispatch.InMemory` | Publish through in-memory transport (tests, local pipelines) |

Without a registered dispatcher, module build fails when the processor is enabled.

## Ingress

Broker ingress extensions consume messages into `IInbox.AcceptAsync`: `UseAmqpIngress`, `UseAzureServiceBusIngress`, `UseAwsSqsIngress`, `UseKafkaIngress`, and `UseInMemoryIngress`. Each package registers the matching transport module when `IMessageConsumer` is not already registered.

## Processing flow

1. Application code accepts a message through `IInbox.AcceptAsync` in the same transaction as the state change when possible.
2. The writer resolves contract name and version from `message.GetType()`.
3. The writer serializes the message and stores an `InboxEnvelope`.
4. `PipelinedInboxProcessor` leases due envelopes.
5. The processor calls `IInboxDispatcher.DispatchAsync` for each envelope inside a per-message DI scope.
6. The processor persists completed, retry, or dead-letter state through `IInboxStateWriter.PersistAsync`.

## Delivery semantics

Inbox processing is **at-least-once**, not exactly-once. A handler may run more than once after worker crash, lease expiry, heartbeat loss, or broker redelivery. Use `InboxOptions.IdempotencyKey` for insert-time deduplication; implement idempotent handlers for side effects.

`HonorShutdownTokenOnPersist` on `InboxProcessorOptions` controls terminal persist cancellation:

| Value | Behavior |
| --- | --- |
| `false` (default) | Terminal `PersistAsync` receives `CancellationToken.None`. Shutdown may block until persist completes; lower risk of duplicate dispatch if persist is interrupted. |
| `true` | Terminal persist receives the shutdown token. Faster drain on host stop; higher risk of duplicate dispatch if persist is canceled mid-write. |

On graceful shutdown, in-flight envelopes may remain in `Processing` until the lease expires unless the processor drains or releases leases. Document operator expectations for your deployment.

## Saga orchestration

Saga integrates through `inbox.EnableSaga(...)` from `LiteBus.Saga.InboxIntegration`. Saga hooks implement `IProcessorEnvelopeHook` from `LiteBus.Orchestration.Abstractions`; the inbox core maps `InboxEnvelope` through an adapter. Saga does not reference inbox types on its public surface.

```csharp
inbox.EnableSaga(registry =>
{
    registry.Register<OrderSagaState>("process-order");
    inbox.UsePostgreSqlSagaStorage(pg => pg.UseDataSource(dataSource));
});
```

## Retry and dead letter

```csharp
inbox.UseProcessorOptions(new InboxProcessorOptions
{
    BatchSize = 100,
    LeaseDuration = TimeSpan.FromMinutes(2),
    Retry = new RetryOptions
    {
        MaxAttempts = 12,
        InitialDelay = TimeSpan.FromSeconds(10),
        MaxDelay = TimeSpan.FromMinutes(10),
        Backoff = RetryBackoff.Exponential,
        UseJitter = true
    }
});
```

## Processor lifetime note

`IInboxProcessor` registers as transient, but `InboxProcessorBackgroundService` holds one processor instance for the process lifetime so `LeaseOwner` stays stable. This is intentional.

## Next

Read [Custom Stores and Dispatchers](Custom-Stores-and-Dispatchers.md) for adapter contracts, [Hosted services](Hosted-services.md) for background services and probes, and [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md) for v1 DDL ownership.
This page is the reference for LiteBus integration tests: which projects exist, what infrastructure each one uses, and which behavioral scenarios they prove. It is written for maintainers adding broker or storage coverage and for contributors running the suite locally or in CI.

For handler-level and in-memory processor recipes, see [Testing LiteBus](Testing-LiteBus.md). For durable messaging setup snippets, see [Testing](Testing.md).

> [!NOTE]
> Project counts, trait names, and container images reflect the repository at the time this page was written. When in doubt, inspect `tests/` and `.github/workflows/build-and-test.yml`.

## How integration tests are organized

LiteBus splits integration tests by **concern**, not by a single mega-project. Each project owns one adapter surface (a broker, a database, a host bridge) and proves **outcomes**: store row transitions, wire headers, processor passes, manifest registration, or HTTP responses. Tests that only assert "the module builds" or "the type resolves from DI" are rare; registration smoke tests exist mainly in the durable transport matrix.

```mermaid
flowchart TB
  subgraph fast [No Docker]
    DTFast["DurableTransport / InMemory + registration"]
    HC["HealthChecks integration"]
    OT["OpenTelemetry integration"]
  end

  subgraph docker [Docker / Testcontainers]
    DTBrokers["DurableTransport / Kafka, AWS, Azure"]
    PG["Storage.PostgreSql"]
    EF["Inbox/Outbox EF Core"]
    AMQP["Transport + Ingress + Dispatch AMQP"]
    ASP["Extensions.AspNetCore + PostgreSQL"]
  end

  subgraph shared [Shared libraries]
    ST["LiteBus.Storage.Testing contract suites"]
    DTT["LiteBus.DurableTransport.IntegrationTesting helpers"]
    LT["LiteBus.Testing DI helpers"]
  end

  DTBrokers --> DTT
  PG --> ST
  EF --> ST
  AMQP --> DTT
```

### Project inventory

| Project | Layer tested | Docker | Primary fixture |
|---------|--------------|:------:|-----------------|
| `LiteBus.DurableTransport.IntegrationTests` | Inbox/outbox dispatch and ingress across brokers | Partial | InMemory (none), Kafka, LocalStack, Service Bus emulator |
| `LiteBus.Storage.PostgreSql.IntegrationTests` | PostgreSQL inbox/outbox/saga storage, schema, hosting | Yes | `PostgreSqlFixture` |
| `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests` | EF Core inbox store and processor E2E | Yes | `PostgreSqlFixture`, `SqlServerFixture` |
| `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests` | EF Core outbox store and processor E2E | Yes | `PostgreSqlFixture`, `SqlServerFixture` |
| `LiteBus.Transport.Amqp.IntegrationTests` | AMQP publish/consume/ack/nack wire behavior | Yes | `RabbitMqFixture`, `LavinMqFixture` |
| `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` | AMQP ingress into `IInbox` | Yes | `RabbitMqBrokerFixture`, `LavinMqBrokerFixture` |
| `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests` | Inbox processor → AMQP publish | Yes | RabbitMQ/LavinMQ + optional `PostgreSqlFixture` |
| `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` | Outbox processor → AMQP publish | Yes | RabbitMQ/LavinMQ + optional `PostgreSqlFixture` |
| `LiteBus.Extensions.AspNetCore.IntegrationTests` | Management HTTP endpoints | Yes | `PostgreSqlFixture` |
| `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` | `AddLiteBus` health check aggregation | No | InMemory inbox only |
| `LiteBus.Extensions.OpenTelemetry.IntegrationTests` | OTel meter/activity subscription | No | SDK smoke only |
| `LiteBus.Transport.InMemory.IntegrationTests` | Legacy in-memory transport wire tests | No | **Deprecated**; scenarios ported to `DurableTransport/InMemory/` |

Supporting libraries (not test executors):

| Library | Role |
|---------|------|
| `LiteBus.DurableTransport.IntegrationTesting` | Shared messages, xUnit traits, `DockerTestGate`, `FlakyInbox`, polling helpers |
| `LiteBus.Storage.Testing` (`tests/`) | Abstract `InboxStoreContractTests`, `OutboxStoreContractTests`, retention contract suites (not a vstest executor; `IsTestProject=false`) |
| `LiteBus.Testing` | `AddInboxStoreRoles`, `LiteBusTestBase`, manual `MessageRegistry` isolation |

## Shared infrastructure patterns

### Testcontainers and images

All Docker-backed fixtures use [Testcontainers for .NET](https://dotnet.testcontainers.org/) (central version in `tests/Directory.Packages.props`).

| Container | Image / module | Used by |
|-----------|----------------|---------|
| PostgreSQL | `postgres:16-alpine` via `Testcontainers.PostgreSql` | PostgreSQL storage, EF Core, AspNetCore management, AMQP+PG combos |
| SQL Server | `Testcontainers.MsSql` | EF Core inbox/outbox on SQL Server |
| RabbitMQ | `rabbitmq:4-management` via `Testcontainers.RabbitMq` | AMQP transport, ingress, dispatch, PG reliable messaging |
| LavinMQ | `cloudamqp/lavinmq` via generic `ContainerBuilder` | Second AMQP broker for compatibility |
| Kafka | `Testcontainers.Kafka` | Durable transport Kafka matrix |
| LocalStack | `localstack/localstack:4.2` via `Testcontainers.LocalStack` | AWS SQS durable transport |
| Azure Service Bus emulator | `Testcontainers.ServiceBus` + `servicebus-emulator-config.json` | Azure durable transport |

### Fixture lifetime

| Pattern | When used | Example |
|---------|-----------|---------|
| `ICollectionFixture<T>` | One expensive container per test collection | `KafkaBrokerCollection`, `ServiceBusEmulatorCollection`, `LocalStackSqsCollection` |
| `IClassFixture<T>` | One container shared by all tests in a class | `PostgreSqlFixture` in storage and EF Core projects |
| Per-test fixture | Isolated broker when tests mutate queues or need clean state | `AmqpInboxIngressBatchIntegrationTests` creates its own `RabbitMqBrokerFixture` |
| Inline `new Fixture()` + `try/finally` | Composite scenarios (PG + RabbitMQ in one test) | `PostgreSqlReliableMessagingEndToEndTests` |

### Docker unavailable behavior

Projects differ in how they handle a missing Docker daemon:

| Behavior | Projects | Mechanism |
|----------|----------|-----------|
| **Fail fast** with clear message | PostgreSQL storage, most AMQP, EF Core | Fixture `InitializeAsync` throws `InvalidOperationException` with `DockerRequiredMessage` |
| **Skip tests** | Durable transport (Kafka/AWS/Azure emulator) | `DockerTestGate` + `[SkippableFact]` + `Skip.IfNot(_fixture.IsAvailable)` (Azure emulator) |
| **No Docker needed** | InMemory transport matrix, health checks, OpenTelemetry | Always runs |

CI (`.github/workflows/build-and-test.yml`) runs unit tests without Docker, then runs durable transport in three filtered batches (`TransportFast`, `TransportDocker`, `TransportAzure`), then all other `*IntegrationTests*` projects when Docker is available.

### Environment variable overrides (local troubleshooting)

Fixtures can bypass Testcontainers when a connection string is already available:

| Variable | Bypasses |
|----------|----------|
| `LITEBUS_TEST_POSTGRES_CONNECTION_STRING` | PostgreSQL Testcontainers in storage, EF Core, AspNetCore, AMQP+PG projects |
| `LITEBUS_TEST_AZURE_SERVICEBUS_CONNECTION_STRING` + `LITEBUS_TEST_AZURE_SERVICEBUS_QUEUE` | Optional **live** Azure namespace tests only (`AzureServiceBusOptionalIntegrationTests`) |

Emulator-based Azure tests still require Docker; the env vars do not replace the emulator fixture.

### Typical test shape (durable messaging)

Most inbox/outbox integration tests follow the same pipeline:

1. Build `ServiceCollection` → `AddLiteBus(registry => …)`.
2. Register contracts, storage (`UseInMemoryStorage` or PostgreSQL/EF), and dispatch/ingress adapter.
3. **Ingress path:** publish to broker → wait for consumer → assert store/handler state.
4. **Dispatch path:** `IInbox.AcceptAsync` or `IOutbox.AddAsync` → `ProcessPendingAsync` → assert broker message or handler side effect.
5. Assert on **observable outcomes** (row status, headers on wire, handler invocation), not on internal types.

---

## Durable transport integration tests

**Project:** `tests/LiteBus.DurableTransport.IntegrationTests/`  
**Shared helpers:** `tests/LiteBus.DurableTransport.IntegrationTesting/`

This is the **unified broker matrix** for inbox ingress, inbox dispatch, and outbox dispatch. InMemory scenarios run without Docker; Kafka, AWS SQS (LocalStack), and Azure Service Bus use Testcontainers.

### xUnit categories (CI filters)

| Trait | Constant | Docker | Scope |
|-------|----------|:------:|-------|
| `TransportFast` | `TransportTestTraits.Fast` | No | InMemory wire tests, `BrokerDispatchIngressRegistrationIntegrationTests` |
| `TransportDocker` | `TransportTestTraits.Docker` | Yes | Kafka, LocalStack SQS |
| `TransportAzure` | `TransportTestTraits.Azure` | Yes (emulator) | Azure Service Bus emulator + optional live overlay |

```bash
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportFast"
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportDocker"
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportAzure"
```

### Fixtures per broker

| Broker | Fixture | Collection | Notes |
|--------|---------|------------|-------|
| InMemory | None | N/A | Uses `UseInMemoryStorage` + in-memory transport modules |
| Kafka | `KafkaBrokerFixture` | `KafkaBrokerCollection` | `KafkaBuilder()`; random consumer group per run |
| AWS SQS | `LocalStackSqsFixture` | `LocalStackSqsCollection` | Creates per-scenario queues via `CreateQueueAsync(prefix)` |
| Azure | `ServiceBusEmulatorFixture` | `ServiceBusEmulatorCollection` | Pre-declared queues in `Azure/servicebus-emulator-config.json`; `IsAvailable` gates skips |

Pre-declared Azure emulator queues: `litebus-ingress`, `litebus-dispatch`, `litebus-outbox`, `litebus-fail`. `ResolveQueue(prefix)` maps scenario names to those queues.

### Shared test messages

Defined in `DurableTransportTestMessages.cs`:

| Type | Used for |
|------|----------|
| `RemoteWorkCommand` | Inbox dispatch (processor publishes to broker) |
| `ShipOrderCommand` | Inbox ingress E2E (broker → accept → handler) |
| `OrderSubmittedIntegrationEvent` | Outbox dispatch |

### Scenario classes (by folder)

#### InMemory (`InMemory/`)

| Test class | Scenarios |
|------------|-----------|
| `InMemoryInboxDispatchIntegrationTests` | Inbox processor publishes leased envelope to in-memory destination with headers |
| `InMemoryOutboxDispatchIntegrationTests` | Outbox processor publishes event; full header propagation; contract-name route fallback |
| `InMemoryInboxIngressModuleIntegrationTests` | `UseInMemoryIngress` E2E accept → process → dispatch |
| `InMemoryIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full (no broker write) |
| `InMemoryIngressHeaderEdgeCaseIntegrationTests` | Missing/wrong contract headers, invalid MessageId, wrong CLR shape |
| `InMemoryIngressIdempotencyIntegrationTests` | Duplicate MessageId → single inbox row |
| `InMemoryIngressRequeueBehaviorIntegrationTests` | `RequeueOnFailure` on/off with transient failures |

#### Kafka (`Kafka/`)

| Test class | Scenarios |
|------------|-----------|
| `KafkaInboxIngressEndToEndIntegrationTests` | Publish → ingress → handler |
| `KafkaInboxIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full |
| `KafkaIngressIdempotencyIntegrationTests` | Duplicate MessageId |
| `KafkaIngressHeaderEdgeCaseIntegrationTests` | Missing contract name/version; invalid MessageId handling |
| `KafkaInboxDispatchIntegrationTests` | Inbox dispatch to Kafka topic with headers |
| `KafkaOutboxDispatchIntegrationTests` | Outbox dispatch; contract-name route fallback |
| `KafkaDispatchFailureIntegrationTests` | Unreachable broker → failed row; circuit breaker open → no publish |

#### AWS SQS (`Aws/`)

| Test class | Scenarios |
|------------|-----------|
| `AwsSqsInboxIngressEndToEndIntegrationTests` | SQS → ingress → handler |
| `AwsSqsInboxIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full |
| `AwsSqsIngressIdempotencyIntegrationTests` | Duplicate MessageId |
| `AwsSqsIngressHeaderEdgeCaseIntegrationTests` | Header edge cases (SQS-specific MessageId behavior) |
| `AwsSqsIngressRequeueBehaviorIntegrationTests` | Requeue disabled (drain) vs enabled (transient store failure via `FlakyInbox`) |
| `AwsSqsInboxDispatchIntegrationTests` | Inbox dispatch to SQS |
| `AwsSqsOutboxDispatchIntegrationTests` | Outbox dispatch; contract-name route fallback |
| `AwsSqsDispatchFailureIntegrationTests` | Unreachable broker; circuit breaker |

#### Azure (`Azure/`)

| Test class | Scenarios |
|------------|-----------|
| `AzureServiceBusInboxIngressEndToEndIntegrationTests` | Emulator ingress E2E |
| `AzureServiceBusInboxIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full |
| `AzureServiceBusInboxDispatchIntegrationTests` | Inbox dispatch with full LiteBus headers |
| `AzureServiceBusOutboxDispatchIntegrationTests` | Outbox dispatch; contract-name route fallback |
| `AzureServiceBusOptionalIntegrationTests` | **Live namespace only** when env vars set; skips otherwise |

#### Registration (root)

| Test class | Scenarios |
|------------|-----------|
| `BrokerDispatchIngressRegistrationIntegrationTests` | `[Theory]` over every broker `Use*Dispatch` / `Use*Ingress` extension; asserts `TransportInboxDispatcher`, `IMessageConsumer`, etc. resolve without a live broker |

### Ingress ack policy (cross-broker)

`TransportInboxIngressConsumer` discards (no requeue) when acceptance throws:

- `MessageContractNotRegisteredException`
- `InboxDispatchException` (missing/invalid transport headers)
- `InboxStorageException` (capacity / persistence rejection)
- `InvalidOperationException`, `ArgumentException`, `FormatException`, `JsonException`

Other failures honor `RequeueOnFailure` (default `true`). Unit reference: `LiteBus.Inbox.Ingress.UnitTests/TransportInboxIngressConsumerTests.cs`.

### Coverage matrix (ingress)

| Scenario | InMemory | Kafka | AWS | Azure | AMQP sibling |
|----------|:--------:|:-----:|:---:|:-----:|:------------:|
| Happy-path E2E | yes | yes | yes | yes | yes |
| Unknown contract | yes | yes | yes | yes | yes |
| Invalid JSON | yes | yes | yes | yes | yes |
| Store full | yes | yes | yes | yes | yes |
| Duplicate MessageId | yes | yes | yes | — | yes (PG+AMQP) |
| Header edge cases | yes | partial | partial | — | unit |
| Requeue on/off | yes | — | yes | — | — |

### Coverage matrix (dispatch)

| Scenario | InMemory | Kafka | AWS | Azure | AMQP sibling |
|----------|:--------:|:-----:|:---:|:-----:|:------------:|
| Inbox E2E + headers | yes | yes | yes | yes | yes |
| Outbox E2E + headers | yes | yes | yes | yes | yes |
| Contract-name route fallback | yes | yes | yes | yes | yes |
| Unreachable broker / circuit breaker | — | yes | yes | — | transport IT |

AMQP wire scenarios live in sibling projects (next section), not in `DurableTransport.IntegrationTests`.

---

## PostgreSQL storage integration tests

**Project:** `tests/LiteBus.Storage.PostgreSql.IntegrationTests/`  
**Fixture:** `PostgreSqlFixture` (`postgres:16-alpine`, retry loop, optional `LITEBUS_TEST_POSTGRES_CONNECTION_STRING`)

### What this project proves

PostgreSQL is the **reference durable store** for inbox, outbox, saga, schema management, work signals, and full-stack reliable messaging.

| Area | Representative tests | Scenarios |
|------|---------------------|-----------|
| **Store contracts** | `PostgreSqlInboxStoreTests`, `PostgreSqlOutboxStoreTests`, retention variants | Inherit `LiteBus.Storage.Testing` contract suites (leasing, idempotency, dead-letter, visibility) |
| **Schema** | `PostgreSqlInboxSchemaTests`, `PostgreSqlOutboxSchemaTests`, `PostgreSqlSchemaDriftTests`, `PostgreSqlSchemaScriptTests` | Create, validate, idempotent bootstrap, concurrent bootstrap, drift detection |
| **Schema hosting** | `PostgreSqlSchemaHostingTests` | `IStartupTask` initializers: enable/disable, validate-only, second-run idempotency |
| **Processor E2E (inbox)** | `PostgreSqlInboxEndToEndTests` | Happy path, handler failure + retry, dead-letter, lease reclaim, deferred visibility, unknown contract |
| **Processor E2E (outbox)** | `PostgreSqlOutboxEndToEndTests` | Publish path through PostgreSQL store |
| **Transactional outbox** | `PostgreSqlOutboxTransactionalIntegrationTests` | Domain + outbox commit/rollback on shared connection |
| **Hosting / manifest** | `PostgreSqlInboxHostingIntegrationTests` | `IBackgroundService` processor loop, LISTEN/NOTIFY wake, retention cleanup |
| **Work signals** | `PostgreSqlInboxWorkSignalNotifyTests`, `PostgreSqlOutboxWorkSignalNotifyTests`, `*WorkSignalTests` | Notify wake vs poll; reconnection after listener break (some quarantined) |
| **Lease stress** | `PostgreSqlInboxProcessorLeaseStressTests` | Parallel workers → single terminal state per message |
| **Persist results** | `PostgreSqlInboxStorePersistResultTests`, `PostgreSqlInboxStoreBatchMarkFailedTests` | Batch completion timestamps, lease-lost reporting |
| **Saga** | `PostgreSqlSagaInboxEndToEndTests`, `PostgreSqlSagaOrchestrationDepthTests` | Saga state in PostgreSQL; multi-step workflow; compensation; parallel version safety |
| **Reliable messaging chain** | `PostgreSqlReliableMessagingEndToEndTests` | Outbox → RabbitMQ → inbox → in-process handler; duplicate delivery; ingress failures |
| **Cross-store ingress** | `PostgreSqlInboxIngressEndToEndTests` | AMQP ingress with PostgreSQL backing store |
| **Module registration** | `PostgreSqlModuleRegistrationTests` | Storage roles, schema flags, processor/ingress manifest entries, invalid combinations |
| **Utilities** | `PostgreSqlStorageUtilityTests`, `PostgreSqlIdentifierTests`, `PostgreSqlAdvisoryLockScopeTests` | Connection factory, SQL identifiers, advisory lock keys |

### Composite broker usage

`PostgreSqlReliableMessagingEndToEndTests` and `PostgreSqlInboxIngressEndToEndTests` spin up `RabbitMqBrokerFixture` inside the test alongside the shared PostgreSQL fixture. That pattern tests **storage + broker** together without pulling the full durable transport matrix project.

### Quarantined tests

Some work-signal reconnection tests carry `[Trait("Category", "Quarantine")]` due to timing sensitivity. Exclude them in routine runs if needed:

```bash
dotnet test tests/LiteBus.Storage.PostgreSql.IntegrationTests --filter "Category!=Quarantine"
```

---

## Entity Framework Core storage integration tests

**Projects:**

- `tests/LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests/`
- `tests/LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests/`

Both use the same fixture pattern as PostgreSQL storage (Testcontainers PostgreSQL and SQL Server). Tests use dedicated `IntegrationInboxDbContext` / `IntegrationOutboxDbContext` types and EF interceptors where transactional behavior matters.

### Inbox EF Core scenarios

| Test class | Scenarios |
|------------|-----------|
| `EfCoreInboxStorePostgreSqlContractTests`, `EfCoreInboxStoreSqlServerContractTests` | Full inbox store contract on EF Core |
| `EfCoreInboxProcessorEndToEndTests` | Processor happy path through EF store |
| `EfCoreInboxProcessorHandlerFailureEndToEndTests` | Handler failure → retry visibility |
| `EfCoreInboxProcessorDeadLetterEndToEndTests` | Max attempts → dead-letter |
| `EfCoreInboxProcessorLeaseExpiryEndToEndTests` | Lease expiry → reclaim |
| `EfCoreInboxProcessorDeferredVisibilityEndToEndTests` | `VisibleAfter` scheduling |
| `EfCoreInboxProcessorUnknownContractEndToEndTests` | Unknown contract terminal state |
| `EfCoreInboxSaveChangesInterceptorAbortTests` | Duplicate idempotency key aborts transaction |

### Outbox EF Core scenarios

| Test class | Scenarios |
|------------|-----------|
| `EfCoreOutboxStorePostgreSqlContractTests`, `EfCoreOutboxStoreSqlServerContractTests` | Full outbox store contract |
| `EfCoreOutboxProcessorEndToEndTests` | Processor publishes through EF store |
| `EfCoreOutboxProcessorDispatcherFailureEndToEndTests` | Dispatcher failure → retry |
| `EfCoreOutboxProcessorDeadLetterEndToEndTests` | Max attempts → dead-letter |
| `EfCoreOutboxProcessorLeaseExpiryEndToEndTests` | Lease reclaim |
| `EfCoreOutboxProcessorDeferredVisibilityEndToEndTests` | Deferred publish |
| `EfCoreOutboxTransactionalIntegrationTests` | DbContext transaction rolls back or commits outbox rows with domain changes |
| `EfCoreOutboxSaveChangesInterceptorIntegrationTests` | Interceptor persists all envelope fields; rollback behavior |

Outbox EF Core PostgreSQL tests can share `PostgreSqlCollection` for collection-scoped fixture reuse.

---

## AMQP integration tests

AMQP coverage is split across four projects: low-level transport, ingress, and dispatch (inbox and outbox). RabbitMQ and LavinMQ are both exercised where broker differences matter.

### `LiteBus.Transport.Amqp.IntegrationTests`

**Fixtures:** `RabbitMqFixture`, `LavinMqFixture`  
**Focus:** Wire protocol behavior without inbox/outbox LiteBus.

| Test class | Scenarios |
|------------|-----------|
| `AmqpTransportIntegrationTests` | Publish/consume/ack; nack+requeue redelivery; LiteBus header preservation; stop prevents delivery; cancellation; double-start guard; unreachable broker; connection/channel recovery |
| `RabbitMqAmqpTransportIntegrationTests`, `LavinMqAmqpTransportIntegrationTests` | Broker-specific smoke paths |
| `AmqpHeaderValuesTests` | Header parsing helpers (no container) |

### `LiteBus.Inbox.Ingress.Amqp.IntegrationTests`

**Fixtures:** `RabbitMqBrokerFixture`, `LavinMqBrokerFixture`  
**Storage:** InMemory inbox (fast ingress focus)

| Test class | Scenarios |
|------------|-----------|
| `AmqpInboxIngressEndToEndTests` | RabbitMQ and LavinMQ → accept → process → dispatch |
| `AmqpInboxIngressFailureTests` | Unknown contract, invalid JSON, store full → nack without requeue |
| `AmqpInboxIngressBatchIntegrationTests` | Batch accept at prefetch threshold and `BatchMaxWait` |

### `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests`

| Test class | Scenarios |
|------------|-----------|
| `AmqpInboxDispatcherIntegrationTests` | InMemory storage → AMQP publish with headers |
| `RabbitMqInboxDispatchIntegrationTests`, `LavinMqInboxDispatchIntegrationTests` | Broker-specific dispatch |
| `PostgreSqlAmqpInboxDispatchIntegrationTests` | PostgreSQL store + AMQP dispatch; envelope marked completed in DB |

### `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests`

| Test class | Scenarios |
|------------|-----------|
| `AmqpOutboxDispatchIntegrationTests` | Outbox → AMQP; contract-name routing key fallback |
| `PostgreSqlAmqpOutboxDispatchIntegrationTests` | PostgreSQL outbox + AMQP; row marked published |

---

## Hosting and composition integration tests

These projects validate framework bridges (layer 5) without replacing broker or storage matrices.

### `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests`

**Docker:** No  
**Setup:** InMemory inbox + registered `IDiagnosticCheck` probes + `AddHealthChecks().AddLiteBus()`

| Scenario | Expected health |
|----------|-----------------|
| Unhealthy probe registered | `Unhealthy` |
| Healthy probe registered | `Healthy` |
| No probes registered | `Degraded` |

### `LiteBus.Extensions.OpenTelemetry.IntegrationTests`

**Docker:** No  
**Setup:** OpenTelemetry SDK builder with `AddLiteBusInboxInstrumentation` / metrics extensions

Proves public `ActivitySourceName`, `MeterName`, and instrument constants are subscribed correctly (stable consumer contract).

### `LiteBus.Extensions.AspNetCore.IntegrationTests`

**Docker:** Yes (PostgreSQL)  
**Setup:** `TestServer` host with management endpoints mapped; real PostgreSQL inbox/outbox storage

| Test | Scenario |
|------|----------|
| `QueryInboxMessages_ReturnsPersistedRows` | HTTP query reflects store contents |
| `Purge_WithConfirm_DeletesRowsInStore` | Operator purge API |
| `Health_IncludesRegisteredDiagnosticProbe` | Management health includes LiteBus probes |

---

## Shared store contract tests

**Library:** `tests/LiteBus.Storage.Testing/`

Abstract test classes define **store behavior contracts** inherited by InMemory unit tests, PostgreSQL integration tests, and EF Core integration tests. One implementation, many backends.

| Suite | Covers (high level) |
|-------|---------------------|
| `InboxStoreContractTests` | Idempotency, leasing, attempt counts, dead-letter, retention, diagnostics query, purge |
| `OutboxStoreContractTests` | Enqueue, lease, publish marking, retry visibility, dead-letter |
| `InboxRetentionStoreContractTests` / `OutboxRetentionStoreContractTests` | Retention-specific roles |

When adding a custom inbox or outbox store, inherit these suites in your test project before writing broker-specific tests.

---

## Running integration tests locally

### Full solution (Docker required for most integration projects)

```bash
dotnet test LiteBus.slnx
```

If Docker is not running, PostgreSQL and AMQP integration tests **fail** during fixture setup. Durable transport Docker/Azure categories **skip** individual tests where `[SkippableFact]` is used.

### Unit tests only

```bash
dotnet test LiteBus.slnx --filter "FullyQualifiedName!~IntegrationTests"
```

### Exclude PostgreSQL integration tests

```bash
dotnet test LiteBus.slnx --filter "FullyQualifiedName!~PostgreSql"
```

### By concern

```bash
# Durable transport (three CI batches)
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportFast"
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportDocker"
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportAzure"

# PostgreSQL storage only
dotnet test tests/LiteBus.Storage.PostgreSql.IntegrationTests

# AMQP ingress only
dotnet test tests/LiteBus.Inbox.Ingress.Amqp.IntegrationTests
```

### Optional live Azure overlay

Set both variables, then run the Azure category:

```bash
export LITEBUS_TEST_AZURE_SERVICEBUS_CONNECTION_STRING="Endpoint=sb://..."
export LITEBUS_TEST_AZURE_SERVICEBUS_QUEUE="your-queue"
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportAzure"
```

---

## What this does not cover

- **Unit tests** (`*UnitTests*` projects): handler logic, mappers, module build order, circuit breaker math. Run via the CI unit-test filter.
- **Benchmarks** (`benchmarks/`): performance, not correctness contracts.
- **Samples** (`samples/`): manual smoke, not automated integration proof.
- **Production Azure Service Bus** as the default CI path: CI uses the emulator; live namespace is opt-in.
- **Every broker on every scenario:** see the ingress/dispatch matrices above for intentional gaps (for example Azure duplicate MessageId ingress, Kafka requeue behavior).

---

## Next

- [Testing](Testing.md) — InMemory processor recipes, ack policy summary, quick CI filters  
- [Testing LiteBus](Testing-LiteBus.md) — handler unit tests, mediation pipeline, `WebApplicationFactory`  
- [Hosted services](Hosted-services.md) — `IStartupTask`, `IBackgroundService`, and manifest registration tested by PostgreSQL hosting integration tests  
- [Reliable Messaging](Reliable-Messaging.md) — outbox → broker → inbox patterns exercised in `PostgreSqlReliableMessagingEndToEndTests`
LiteBus and MediatR are both in-process mediators for .NET, but they make different trade-offs. This page is for a developer deciding between them, or one who knows MediatR and wants to map concepts onto LiteBus quickly. It states where the two agree, where they differ, and how to translate the common patterns.

Both libraries route a message to its handler so callers depend on an interface rather than a concrete service. The difference is in how much structure the library imposes and how much control it gives over the handler pipeline.

## The core split

MediatR has two message shapes: a request (`IRequest<T>`), handled by one handler, and a notification (`INotification`), handled by many. Whether a request reads or writes is a convention you keep in your head.

LiteBus splits the write-side request into a command and the read-side request into a query, and gives each its own mediator and handler interfaces. The type a message implements states its intent: `ICommand<T>` changes state, `IQuery<T>` reads it, `IEvent` announces a fact. A reviewer sees the category from the declaration without opening the handler.

| MediatR | LiteBus | Notes |
| --- | --- | --- |
| `IRequest` (no result) | `ICommand` | One handler, returns `Task` |
| `IRequest<T>` (write) | `ICommand<T>` | One handler, returns `Task<T>` |
| `IRequest<T>` (read) | `IQuery<T>` | One handler, side-effect free by convention |
| `IStreamRequest<T>` | `IStreamQuery<T>` | One handler, returns `IAsyncEnumerable<T>` |
| `INotification` | `IEvent` or any POCO | Zero to many handlers; LiteBus does not require an interface |
| `IRequestHandler<TReq, TRes>` | `ICommandHandler<TCmd, TRes>` / `IQueryHandler<TQry, TRes>` | Method is `HandleAsync` |
| `INotificationHandler<T>` | `IEventHandler<T>` | Method is `HandleAsync` |

## Pipeline model

MediatR wraps a request in `IPipelineBehavior<TRequest, TResponse>` delegates. A behavior calls `next()` to continue, and code before and after that call runs before and after the handler. Cross-cutting steps are written as behaviors and apply to every request unless you constrain the generic.

LiteBus does not use a wrapping delegate. Each message type has named stages: pre-handlers, the main handler, post-handlers, and error-handlers. You attach a step to the stage where it belongs rather than reconstructing the stage from where you call `next()`. A pre-handler always runs before the main handler; a post-handler always runs after a successful one; an error-handler runs only on exception.

| Concern | MediatR | LiteBus |
| --- | --- | --- |
| Run before handler | Code before `next()` in a behavior | `ICommandPreHandler<T>` / `IQueryPreHandler<T>` |
| Run after handler | Code after `next()` in a behavior | `ICommandPostHandler<T, TResult>` / `IQueryPostHandler<T, TResult>` |
| Handle failure | `try/catch` around `next()` in a behavior | `ICommandErrorHandler<T>` |
| Short-circuit | Skip calling `next()` | `AmbientExecutionContext.Current.Abort(result)` from any stage |
| Cross-cutting for all messages | Open generic behavior | Open generic pre/post/error handler, or a handler on a base interface (polymorphic dispatch) |

The pipeline is documented in full at [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).

## Translating a behavior to LiteBus

A MediatR logging behavior:

```csharp
public sealed class LoggingBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        Console.WriteLine($"Handling {typeof(TRequest).Name}");
        var response = await next();
        Console.WriteLine($"Handled {typeof(TRequest).Name}");
        return response;
    }
}
```

The equivalent in LiteBus is two open generic handlers, each owning one side of the call:

```csharp
public sealed class CommandLoggingPre<TCommand> : ICommandPreHandler<TCommand> where TCommand : ICommand
{
    public Task PreHandleAsync(TCommand command, CancellationToken ct = default)
    {
        Console.WriteLine($"Handling {typeof(TCommand).Name}");
        return Task.CompletedTask;
    }
}

public sealed class CommandLoggingPost<TCommand> : ICommandPostHandler<TCommand> where TCommand : ICommand
{
    public Task PostHandleAsync(TCommand command, object? result, CancellationToken ct = default)
    {
        Console.WriteLine($"Handled {typeof(TCommand).Name}");
        return Task.CompletedTask;
    }
}
```

The cost is two types instead of one. The benefit is that "before" and "after" are not coupled through a shared local variable, and the post-handler does not run when the main handler throws, which is usually what you want for logging success.

## Capability differences

| Capability | LiteBus | MediatR |
| --- | --- | --- |
| DI container | Container-agnostic core; adapters for Microsoft DI and Autofac | Registers into Microsoft DI; broad container support via that |
| Handler resolution | Reflection runs once at registration into a cached `MessageRegistry`; mediation reads metadata | Resolves through `IServiceProvider` at request time |
| Event concurrency | Per-call: priority groups and handlers within a group run `Sequential` or `Parallel` independently | A single notification publisher strategy |
| Handler selection | Built-in `[HandlerTag]` and runtime `HandlerPredicate` filtering | Write a behavior to filter |
| Polymorphic dispatch | A handler for a base type or interface runs for derived messages (pre/post/error and events) | A handler for `Base` does not run for `Derived` |
| Durable messaging | Built-in command inbox and event outbox with PostgreSQL stores | Not built in; use an external library |
| License | MIT, free | Check the current MediatR license terms for your use |

## Choosing

Choose LiteBus when the message category (command, query, event) should be visible in the type system, when you want named pipeline stages instead of wrapping behaviors, when event concurrency or handler filtering matters, or when you want a durable inbox or outbox without adding another dependency.

Choose MediatR when you prefer one request abstraction over the command/query split, when your pipeline needs are met by behaviors, or when you depend on its ecosystem of community packages.

The two are not mutually exclusive at the concept level: the CQS discipline LiteBus enforces is a discipline you can also keep by hand in MediatR. LiteBus moves it from convention into the compiler.

## Next

If LiteBus fits, move to [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started). To see each message type in full, read the [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module).One-page reference for LiteBus v6. Install only the packages you use; register storage, dispatch, and processors inside nested inbox/outbox builders.

## Mediators

Inject `ICommandMediator`, `IQueryMediator`, or `IEventMediator`. Handlers and pipeline stages (pre, post, error) are discovered by `RegisterFromAssembly` and resolved per mediation call.

```csharp
await commandMediator.SendAsync(new CreateOrderCommand(orderId));
var order = await queryMediator.QueryAsync(new GetOrderQuery(orderId));
await eventMediator.PublishAsync(new OrderPlaced(orderId));
```

## Module registration

Prefer the `ILiteBusBuilder` overload when contracts are shared across modules:

```csharp
services.AddLiteBus(builder =>
{
    var assembly = typeof(Program).Assembly;

    builder.Contracts.Register<OrderPlaced>("orders.events.placed", 1);

    builder.Modules.AddCommandModule(c => c.RegisterFromAssembly(assembly));
    builder.Modules.AddQueryModule(q => q.RegisterFromAssembly(assembly));
    builder.Modules.AddEventModule(e => e.RegisterFromAssembly(assembly));

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(2));
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderPlaced>("orders.events.placed", 1);
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(2));
    });
});
```

## Durable messaging entry points

| Intent | API | Package role |
| --- | --- | --- |
| Accept command for later execution | `IInbox.AcceptAsync` | `LiteBus.Inbox` |
| Enqueue event for later publication | `IOutbox.EnqueueAsync` | `LiteBus.Outbox` |
| Schedule with future visibility | `IInboxScheduler.ScheduleAfterAsync` / `IOutboxScheduler.ScheduleAfterAsync` | Same core instances as `IInbox` / `IOutbox` |
| Execute command now | `ICommandMediator.SendAsync` | `LiteBus.Commands` |
| Publish event now | `IEventMediator.PublishAsync` | `LiteBus.Events` |

Only `ICommand` (no result) may be stored in the inbox. Analyzer LB1004 flags `ICommand<TResult>` at compile time.

## Inbox composition (`Use*` extensions)

| Extension | NuGet package |
| --- | --- |
| `UseInMemoryStorage()` | `LiteBus.Inbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` | `LiteBus.Inbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` | `LiteBus.Inbox.Storage.EntityFrameworkCore` |
| `UseCommandInboxDispatcher()` | `LiteBus.Inbox.Dispatch.InProcess` |
| `UseAmqpDispatch(..., connectionOptions)` | `LiteBus.Inbox.Dispatch.Amqp` |
| `UseAzureServiceBusDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.AzureServiceBus` |
| `UseAwsSqsDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.Aws` |
| `UseKafkaDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.Kafka` |
| `UseInMemoryDispatch(...)` | `LiteBus.Inbox.Dispatch.InMemory` |
| `UseAmqpIngress(...)` | `LiteBus.Inbox.Ingress.Amqp` |
| `UseAzureServiceBusIngress(...)` | `LiteBus.Inbox.Ingress.AzureServiceBus` |
| `UseAwsSqsIngress(...)` | `LiteBus.Inbox.Ingress.Aws` |
| `UseKafkaIngress(...)` | `LiteBus.Inbox.Ingress.Kafka` |
| `UseInMemoryIngress(...)` | `LiteBus.Inbox.Ingress.InMemory` |
| `EnableInboxProcessor(...)` | `LiteBus.Inbox` (registers `InboxProcessorBackgroundService` via manifest) |
| `EnableSaga(...)` | `LiteBus.Saga.InboxIntegration` |

## Outbox composition (`Use*` extensions)

| Extension | NuGet package |
| --- | --- |
| `UseInMemoryStorage()` | `LiteBus.Outbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` | `LiteBus.Outbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` | `LiteBus.Outbox.Storage.EntityFrameworkCore` |
| `UseEventOutboxDispatcher()` | `LiteBus.Outbox.Dispatch.InProcess` |
| `UseAmqpDispatch(..., connectionOptions)` | `LiteBus.Outbox.Dispatch.Amqp` |
| `UseAzureServiceBusDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.AzureServiceBus` |
| `UseAwsSqsDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.Aws` |
| `UseKafkaDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.Kafka` |
| `UseInMemoryDispatch(...)` | `LiteBus.Outbox.Dispatch.InMemory` |
| `EnableOutboxProcessor(...)` | `LiteBus.Outbox` |

## Accept and enqueue examples

```csharp
var receipt = await inbox.AcceptAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new InboxOptions { IdempotencyKey = $"payment:{paymentId}" },
    cancellationToken);

var outboxReceipt = await outbox.EnqueueAsync(
    new OrderPlaced(orderId),
    new OutboxOptions { Topic = "orders.events" },
    cancellationToken);
```

## PostgreSQL storage (nested)

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
    inbox.UsePostgreSqlStorage(pg =>
    {
        pg.UseDataSource(dataSource);
        pg.EnsureSchemaCreationOnStartup(); // dev only; production uses migration-owned DDL
    });
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor();
});
```

Schema is version **1** only. There is no upgrade path from older LiteBus schemas; drop and recreate tables when adopting v6.

## Health and operations

```csharp
builder.Services.AddLiteBusManagement(options =>
{
    options.FailHealthWhenNoProbes = false; // samples; production should use true (default)
    options.AuthorizationPolicy = "LiteBusOperator"; // production
    // options.AllowAnonymousManagement = true; // Development only
});
builder.Services.AddHealthChecks().AddLiteBus();
app.UseAuthentication();
app.UseAuthorization();
app.AddLiteBusManagementEndpoints();
```

Register `IDiagnosticCheck` probes on the inbox or outbox builder with `AddDiagnosticCheck<T>(name)`.

## OpenTelemetry

The aggregate `LiteBus.Extensions.OpenTelemetry` package is removed. Register each axis you export:

```csharp
builder.Services.AddOpenTelemetry()
    .WithMetrics(m => m
        .AddLiteBusInboxMetrics()
        .AddLiteBusOutboxMetrics()
        .AddLiteBusTransportMetrics());
```

Instrument names on `LiteBusInboxTelemetry`, `LiteBusOutboxTelemetry`, and `LiteBusTransportTelemetry` are a public contract; renames are breaking changes.

## Processor options worth knowing

| Option | Default | Notes |
| --- | --- | --- |
| `HonorShutdownTokenOnPersist` | `false` | When `false`, terminal `PersistAsync` uses `CancellationToken.None` (safer against duplicate dispatch; shutdown may block). When `true`, passes the shutdown token (faster drain; duplicate-dispatch risk). |
| `DispatcherConcurrency` | `1` | Raise only when handlers are safe in parallel. |
| `LeaseHeartbeatInterval` | 15s | Must be `<= LeaseDuration / 2`. |

## Naming schemes (CR-39)

| You see | Meaning |
| --- | --- |
| Folder / project `LiteBus.Inbox.Storage.PostgreSql` | Source layout |
| Namespace `LiteBus.Inbox.Storage.PostgreSql` | C# API |
| NuGet `LiteBus.Inbox.Storage.PostgreSql` | Package ID |

## Next

- [Getting Started](Getting-Started.md) for a full walkthrough
- [Inbox](Inbox.md) and [Outbox](Outbox.md) for durable messaging depth
- [Hosted services](Hosted-services.md) for manifest, probes, and management endpoints
- [Dependency Graph](Dependency-Graph.md) for package boundaries
# Migrating from MediatR

LiteBus and MediatR both implement in-process message dispatch, but LiteBus separates commands, queries, and events into explicit pipelines and adds durable inbox and outbox patterns for at-least-once delivery.

## Concept mapping

| MediatR | LiteBus |
| --- | --- |
| `IRequest` / `IRequest<TResponse>` | `ICommand` / `ICommand<TResult>` for writes; `IQuery<TResult>` for reads |
| `INotification` | `IEvent` |
| `IRequestHandler<TRequest, TResponse>` | `ICommandHandler<TCommand, TResult>` or `IQueryHandler<TQuery, TResult>` |
| `INotificationHandler<TNotification>` | `IEventHandler<TEvent>` |
| `IPipelineBehavior<TRequest, TResponse>` | `ICommandPreHandler<T>`, `ICommandPostHandler<T>`, `IQueryPreHandler<T, TResult>`, and matching post/error handlers |
| `IMediator.Send` | `ICommandMediator.SendAsync` or `IQueryMediator.QueryAsync` |
| `IMediator.Publish` | `IEventMediator.PublishAsync` |
| Handler assembly scanning | `builder.RegisterFromAssembly(assembly)` on `ILiteBusBuilder` |
| No built-in durability | `IInbox.AcceptAsync` and `IOutbox.EnqueueAsync` with PostgreSQL or EF Core storage |

## Handler registration

MediatR:

```csharp
services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(PlaceOrderHandler).Assembly));
```

LiteBus:

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(PlaceOrderHandler).Assembly));
    builder.Modules.AddEventModule(e => e.RegisterFromAssembly(typeof(PlaceOrderHandler).Assembly));
    builder.Contracts.Register<OrderPlaced>("orders.events.placed", 1);
});
```

`RegisterFromAssembly` registers message types and handlers across message, command, query, and event LiteBus. Register durable contracts for any type stored in inbox or outbox.

## Pipeline behaviors

MediatR `IPipelineBehavior` wraps the main handler in one ordered chain. LiteBus runs pre-handlers, the main handler, then post-handlers per pipeline (command, query, or event). Register pre/post handlers as ordinary DI types discovered by assembly scanning.

| MediatR behavior concern | LiteBus approach |
| --- | --- |
| Validation before handler | `ICommandPreHandler<TCommand>` |
| Logging or metrics after handler | `ICommandPostHandler<TCommand>` |
| Exception handling | `ICommandErrorHandler<TCommand>` |
| Query read-only guard | Analyzer LB1003 warns when query handlers inject command, event, inbox, or outbox APIs |

## Commands with results

MediatR uses one `IRequest<TResponse>` abstraction. LiteBus keeps writes and reads separate:

- `ICommand` for fire-and-forget mutations
- `ICommand<TResult>` when the handler returns a value
- `IQuery<TResult>` for reads

Do not store `ICommand<TResult>` in the inbox. Analyzer LB1004 reports that mistake.

## Notifications and events

Replace `INotification` with `IEvent` and `INotificationHandler<T>` with `IEventHandler<T>`. Publish through `IEventMediator.PublishAsync`. For integration events that must survive process restarts, enqueue through `IOutbox.EnqueueAsync` and let the outbox processor publish after commit.

## Durable messaging patterns

MediatR has no inbox or outbox. Common LiteBus replacements:

| MediatR pattern | LiteBus replacement |
| --- | --- |
| Retry failed handler in memory | Inbox processor with lease, retry, and dead-letter storage |
| Publish after `SaveChanges` | EF Core transactional outbox plus `ITransactionalOutbox` |
| Defer work to background thread | `IInboxScheduler.ScheduleAfterAsync` or `VisibleAfter` on accept options |
| Idempotent webhook handling | `IInbox.AcceptAsync` with `IdempotencyKey` |

## Hosting and operations

- Register background processors with `EnableInboxProcessor` / `EnableOutboxProcessor` on the module builder.
- Map operator APIs with `AddLiteBusManagementEndpoints` from `LiteBus.Extensions.AspNetCore`.
- Export metrics with `AddLiteBusInboxMetrics()`, `AddLiteBusOutboxMetrics()`, and `AddLiteBusTransportMetrics()` from the matching `*.Extensions.OpenTelemetry` packages you reference.

See [Hosted services](Hosted-services.md) for startup tasks, processor options, and management endpoint recipes.
Version 4.0 is a major release with large architectural improvements. This guide details the breaking changes and provides a clear path for upgrading your projects from v3.x.

The key changes are:
1.  **DI Abstraction**: The library is now DI-agnostic, requiring new, container-specific extension packages.
2.  **Advanced Event Mediation**: Event handling has been redesigned with a new `[HandlerPriority]` attribute and concurrency controls.
3.  **API and Naming Refinements**: Several interfaces and properties have been renamed for clarity.

## Step 1: Update NuGet Package References

The package structure has been completely refactored. You must update your `.csproj` files to reference the new extension packages.

**Before (v3.x):**
```xml
<PackageReference Include="LiteBus" Version="3.x.x" />
<PackageReference Include="LiteBus.Commands" Version="3.x.x" />
<PackageReference Include="LiteBus.Queries" Version="3.x.x" />
<PackageReference Include="LiteBus.Events" Version="3.x.x" />
```

**After (v4.0) - For Microsoft DI:**
```xml
<PackageReference Include="LiteBus.Commands.Extensions.Microsoft.DependencyInjection" Version="4.0.0" />
<PackageReference Include="LiteBus.Queries.Extensions.Microsoft.DependencyInjection" Version="4.0.0" />
<PackageReference Include="LiteBus.Events.Extensions.Microsoft.DependencyInjection" Version="4.0.0" />
```

**After (v4.0) - For Autofac:**
```xml
<PackageReference Include="LiteBus.Commands.Extensions.Autofac" Version="4.0.0" />
<PackageReference Include="LiteBus.Queries.Extensions.Autofac" Version="4.0.0" />
<PackageReference Include="LiteBus.Events.Extensions.Autofac" Version="4.0.0" />
```

## Step 2: Update DI Registration

The `AddLiteBus` registration process is now simpler, as module extensions automatically include the core `MessageModule`.

**Before (v3.x):**
```csharp
services.AddLiteBus(registry =>
{
    // MessageModule had to be registered explicitly first
    registry.AddMessageModule(module => ...);
    registry.AddCommandModule(module => ...);
});
```

**After (v4.0):**
```csharp
services.AddLiteBus(registry =>
{
    // The MessageModule is now added automatically by other LiteBus.
    registry.AddCommandModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

## Step 3: Replace `[HandlerOrder]` with `[HandlerPriority]`

The `[HandlerOrder]` attribute has been removed. You must replace all occurrences with `[HandlerPriority]`. The behavior is identical: lower numbers execute first.

**Before (v3.x):**
```csharp
[HandlerOrder(1)]
public class MyPreHandler : ICommandPreHandler<MyCommand> { ... }
```

**After (v4.0):**
```csharp
using LiteBus.Messaging.Abstractions;

[HandlerPriority(1)]
public class MyPreHandler : ICommandPreHandler<MyCommand> { ... }
```

The `Order` property on `IHandlerDescriptor` has also been renamed to `Priority`.

## Step 4: Update `EventMediationSettings`

The structure of `EventMediationSettings` has been completely redesigned to support the new concurrency features.

**Before (v3.x):**
```csharp
var settings = new EventMediationSettings
{
    Filters = { Tags = new[] { "Tag1" } }
};
```

**After (v4.0):**
The `Filters` property is now `Routing`, and a new `Execution` property has been added.

```csharp
var settings = new EventMediationSettings
{
    // Filters are now under the 'Routing' property
    Routing = new EventMediationRoutingSettings
    {
        Tags = new[] { "Tag1" },
        HandlerPredicate = descriptor => ... // Predicate now covers both publish overloads
    },
    // New property to control concurrency
    Execution = new EventMediationExecutionSettings
    {
        PriorityGroupsConcurrencyMode = ConcurrencyMode.Sequential,
        HandlersWithinSamePriorityConcurrencyMode = ConcurrencyMode.Parallel
    }
};
```

## Step 5: Update `ExecutionContext.Items` Key Type

The key for the `Items` dictionary on `CommandMediationSettings`, `QueryMediationSettings`, and `IExecutionContext` has been changed from `object` to `string` for better performance and type safety.

**Before (v3.x):**
```csharp
AmbientExecutionContext.Current.Items[typeof(MyKey)] = "my-value";
```

**After (v4.0):**
```csharp
AmbientExecutionContext.Current.Items["MyKey"] = "my-value";
```

## Step 6: Update Custom Mediation Strategies (Advanced)

If you have implemented a custom `IMessageMediationStrategy`, the `IMessageDependencies` interface has been renamed for clarity.

- `Handlers` is now `MainHandlers`.
- `IndirectHandlers` is now `IndirectMainHandlers`.

**Before (v3.x):**
```csharp
var handler = messageDependencies.Handlers.Single().Handler.Value;
```

**After (v4.0):**
```csharp
var handler = messageDependencies.MainHandlers.Single().Handler.Value;
```

## Next

With v4 in place, follow the [Migration Guide v5](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v5) to reach the current release.This guide covers the upgrade from v4.4.0 to v5.0. **New projects should start on [Migration Guide v6](Migration-Guide-v6.md)** (greenfield schema v1, nested module builders, `AcceptAsync` / `EnqueueAsync`). This page remains for teams stepping through historical v4 → v5 upgrades only.

## Breaking Changes

| Area | v4.4 behavior | v5 behavior |
| --- | --- | --- |
| Deferred commands | Commands marked with `[StoreInInbox]` were diverted by `ICommandMediator.SendAsync`. | `SendAsync` always executes in process. Use `ICommandScheduler.ScheduleAsync` for deferred execution. |
| Command inbox API | `StoreInInboxAttribute`, `ICommandInbox`, `ICommandInboxBatch`, `ICommandInboxProcessor`, and `CommandBatchHandler` lived under command abstractions. | Those APIs are removed. Use `LiteBus.Inbox.Abstractions` and `LiteBus.Inbox`. |
| Command inbox hosting | `LiteBus.Commands.Extensions.Microsoft.Hosting` hosted the old inbox processor. | The package is removed. Run `ICommandInboxProcessor.ProcessPendingAsync` from your worker or host adapter. |
| Result commands | A result command could be marked for inbox storage, then return `default(TResult)`. | Deferred commands must be `ICommand`. Use queries or tracking endpoints for results. |
| Store roles | v4 used application-owned inbox contracts. | Stores are split by role: writer, lease store, and state store. |
| Contracts | v4 inbox storage did not use the shared contract registry. | Every scheduled command and outbox event must have a stable contract name and version. |
| Event publication | In-process event publish only. | In-process publish unchanged. Use durable outbox writer APIs to store events for later publication. |
| Message descriptor failures | Some descriptor lookup failures used `InvalidOperationException`. | Descriptor lookup failures throw `MessageDescriptorNotFoundException`. |
| Open generic handlers | Unsupported multi-parameter open generic handlers could be ignored. | Unsupported open generic handler shapes throw `UnsupportedOpenGenericHandlerException`. |
| Event predicates | Handler predicates did not apply consistently to all event publishing overloads. | Predicates apply to both `PublishAsync(IEvent, ...)` and `PublishAsync<TEvent>(...)`. |
| Solution file | The repository used `LiteBus.sln`. | The repository uses `LiteBus.slnx`. |

## Step 1: Replace `[StoreInInbox]`

The command mediator no longer stores commands. A call to `SendAsync` means execute now.

Before:

```csharp
[StoreInInbox]
public sealed record ProcessPaymentCommand(Guid OrderId, decimal Amount) : ICommand;

await commandMediator.SendAsync(new ProcessPaymentCommand(orderId, amount), cancellationToken: cancellationToken);
```

After:

```csharp
public sealed record ProcessPaymentCommand(Guid OrderId, decimal Amount) : ICommand;

var receipt = await commandScheduler.ScheduleAsync(
    new ProcessPaymentCommand(orderId, amount),
    new CommandScheduleOptions
    {
        IdempotencyKey = $"payment:{orderId}",
        CorrelationId = correlationId
    },
    cancellationToken);
```

`CommandReceipt<TCommand>` means the store accepted the command. It does not mean the handler has run.

## Step 2: Move Result Work Out Of Deferred Commands

Deferred execution cannot return a result to the caller. Convert deferred result commands to `ICommand`, then expose status through queries or application endpoints.

Before:

```csharp
[StoreInInbox]
public sealed record GenerateInvoiceCommand(Guid OrderId) : ICommand<Guid>;

var invoiceId = await commandMediator.SendAsync(new GenerateInvoiceCommand(orderId), cancellationToken: cancellationToken);
```

After:

```csharp
public sealed record GenerateInvoiceCommand(Guid OrderId) : ICommand;

var receipt = await commandScheduler.ScheduleAsync(new GenerateInvoiceCommand(orderId), cancellationToken: cancellationToken);
return Results.Accepted($"/invoice-requests/{receipt.CommandId}");
```

If the caller needs the value in the same request, keep `ICommand<TResult>` and call `ICommandMediator.SendAsync` without scheduling.

## Step 3: Register Contracts

Every scheduled command and stored event needs a stable name and version. The stored row uses this contract, not an assembly-qualified CLR name.

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>(
            "payments.commands.process-payment",
            version: 1);
    });

    registry.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            "orders.events.order-submitted",
            version: 1);
    });
});
```

Closed generic messages are supported when each closed type is registered. Open generic contracts are rejected.

```csharp
inbox.Contracts.Register<ArchiveCommand<CustomerSnapshot>>("archive.commands.customer-snapshot", 1);
outbox.Contracts.Register<ExportCompletedEvent<CustomerExport>>("exports.events.customer-export-completed", 1);
```

## Step 4: Register Inbox Store Roles

The inbox scheduler and processor depend on narrow store roles.

| Role | Used by | Purpose |
| --- | --- | --- |
| `ICommandInboxWriter` | `ICommandScheduler` | Append accepted command envelopes. |
| `ICommandInboxLeaseStore` | `ICommandInboxProcessor` | Lease due commands for one worker. |
| `ICommandInboxStateStore` | `ICommandInboxProcessor` | Record completed, failed, and dead-lettered state. |

A single database class can implement all three roles. Application services should depend only on the role they need.

With PostgreSQL:

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

// v5: register PostgreSQL inbox storage through the flat module registry API (removed in v6).
// v6: inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource)) inside AddInboxModule.

await PostgreSqlInboxSchema.EnsureAsync(dataSource, cancellationToken: cancellationToken);
```

For production, prefer copying `PostgreSqlInboxSchema.GetCreateScript` into your migration pipeline instead of calling `EnsureAsync` from every pod. See [PostgreSQL Schema Management](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management).

## Step 5: Run The Inbox Processor From A Worker

The old `LiteBus.Commands.Extensions.Microsoft.Hosting` package was removed. Run the new processor from your application host boundary.

Option A: LiteBus inbox hosting module (recommended when you use the generic host). Reference `LiteBus.Inbox.Extensions.Microsoft.Hosting`:

```csharp
registry.AddInboxModule(inbox => { /* contracts and processor options */ });

LiteBus.AddInboxProcessorHosting(host => host.PollInterval = TimeSpan.FromSeconds(1));
```

Option B: your own worker calling one pass at a time:

```csharp
public sealed class CommandInboxWorker : IHostedService
{
    private readonly ICommandInboxProcessor _processor;
    private Task? _loop;

    public CommandInboxWorker(ICommandInboxProcessor processor) => _processor = processor;

    public Task StartAsync(CancellationToken cancellationToken)
    {
        _loop = RunAsync(cancellationToken);
        return Task.CompletedTask;
    }

    private async Task RunAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var pass = await _processor.ProcessPendingAsync(stoppingToken);
            if (pass.LeasedCount == 0)
            {
                await Task.Delay(TimeSpan.FromSeconds(1), stoppingToken);
            }
        }
    }

    public Task StopAsync(CancellationToken cancellationToken) => _loop ?? Task.CompletedTask;
}
```

There is no combined inbox+outbox host package in v5. Register two hosts or one worker that calls both processors explicitly. See [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services).

Keep retry settings, lease owner, batch size, and polling cadence explicit in your worker setup.

## Step 6: Add Outbox Writes For Integration Events

In-process `IEventMediator.PublishAsync` still publishes to handlers immediately in v6. Use the outbox when an event must be stored with the same business transaction and published later (`IOutbox.EnqueueAsync` in v6).

```csharp
public sealed record OrderSubmittedIntegrationEvent(Guid OrderId);

await outbox.EnqueueAsync(
    new OrderSubmittedIntegrationEvent(orderId),
    new OutboxOptions
    {
        Id = eventId,
        Topic = "orders",
        CorrelationId = correlationId
    },
    cancellationToken);
```

Use `OutboxOptions.MessageId` when the application already has a stable event id. The event contract should carry business data, not storage identity.

## Step 7: Register Outbox Store Roles And Dispatcher

The outbox processor depends on narrow store roles and an `IOutboxDispatcher`.

| Role | Used by | Purpose |
| --- | --- | --- |
| `IOutboxMessageWriter` | `IOutboxWriter` | Append accepted event envelopes. |
| `IOutboxMessageLeaseStore` | `IOutboxProcessor` | Lease due messages for one publisher. |
| `IOutboxMessageStateStore` | `IOutboxProcessor` | Record published, failed, and dead-lettered state. |
| `IOutboxDispatcher` | `IOutboxProcessor` | Publish a leased envelope to LiteBus or an external transport. |

With PostgreSQL and the LiteBus in-process dispatcher:

```csharp
// v5 flat PostgreSQL outbox registration (removed in v6).
// v6: outbox.UsePostgreSqlStorage(...) and outbox.UseEventOutboxDispatcher() inside AddOutboxModule.

await PostgreSqlOutboxSchema.EnsureAsync(dataSource, cancellationToken: cancellationToken);
```

See [PostgreSQL Schema Management](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management) for migration-owned DDL and opt-in host bootstrap.

For a broker, register your own `IOutboxDispatcher` and map `OutboxMessageEnvelope.Topic` to the broker destination.

## Step 8: Update Event Handler Predicates

`EventMediationRoutingSettings.HandlerPredicate` now applies to both event publishing overloads:

```csharp
Task PublishAsync(IEvent @event, EventMediationSettings? settings = null, CancellationToken cancellationToken = default);
Task PublishAsync<TEvent>(TEvent @event, EventMediationSettings? settings = null, CancellationToken cancellationToken = default)
    where TEvent : notnull;
```

Review code that passed an `IEvent` variable and expected all handlers to run regardless of the predicate.

## Step 9: Update Open Generic Handlers

Open generic handlers that LiteBus closes automatically must have one generic type parameter. v5 throws `UnsupportedOpenGenericHandlerException` for unsupported shapes.

Before:

```csharp
public sealed class AuditPreHandler<TCommand, TContext> : ICommandPreHandler<TCommand>
    where TCommand : ICommand;

module.Register(typeof(AuditPreHandler<,>));
```

After:

```csharp
public sealed class AuditPreHandler<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    private readonly AuditContext _context;

    public AuditPreHandler(AuditContext context)
    {
        _context = context;
    }

    public Task PreHandleAsync(TCommand message, CancellationToken cancellationToken = default)
    {
        return _context.RecordAsync(message, cancellationToken);
    }
}

module.Register(typeof(AuditPreHandler<>));
```

Closed generic messages with concrete handlers resolve the registered concrete handler type. This matters for handlers such as `ICommandHandler<ArchiveCommand<CustomerSnapshot>>`.

## Step 10: Update Descriptor Exception Handling

Code or tests that catch `InvalidOperationException` for unresolved message descriptors should catch `MessageDescriptorNotFoundException` instead.

```csharp
catch (MessageDescriptorNotFoundException exception)
{
    logger.LogError(
        exception,
        "Descriptor lookup failed for {MessageType} with {ResolveStrategy}",
        exception.MessageType,
        exception.ResolveStrategyType);
}
```

The exception exposes the message type, resolve strategy type, whether on-the-spot registration was enabled, and the registered message count.

## Step 11: Check `System` Namespace Filtering

The registry now skips only the real `System` namespace and `System.*` namespaces. Application namespaces such as `Systematic.Domain.Events` are registered normally.

If you had messages in a namespace that merely starts with `System`, they may now become visible to the registry.

## Step 12: Move Scripts To `.slnx`

The repository now uses `LiteBus.slnx`. Update local scripts and CI commands.

```bash
dotnet restore LiteBus.slnx
dotnet build LiteBus.slnx --configuration Release --no-restore
dotnet test LiteBus.slnx --no-restore
```

Sample projects are included in the root `LiteBus.slnx` under `/samples/`.

## Contributor Notes

PostgreSQL integration tests use Testcontainers and require Docker. CI now reports Docker availability before running tests.

## Checklist

- Remove `[StoreInInbox]` and old command inbox abstractions from application code.
- Use `ICommandMediator.SendAsync` for immediate command execution.
- Use `ICommandScheduler.ScheduleAsync` for deferred commands.
- Convert deferred result commands to `ICommand` and expose tracking or query endpoints.
- Register command and event contracts with stable names and versions.
- Register inbox and outbox store roles, or use the PostgreSQL packages.
- Start inbox and outbox processors from your worker or host adapter.
- Use `OutboxOptions.MessageId` for stable event ids.
- Review event handler predicates on `PublishAsync(IEvent, ...)` calls.
- Update unsupported open generic handlers.
- Catch `MessageDescriptorNotFoundException` for descriptor lookup failures.
- Update scripts from `LiteBus.sln` to `LiteBus.slnx`.
- Run PostgreSQL integration tests with Docker available.

## Next

Return to the [Migration Guides](https://github.com/litenova/LiteBus/wiki/Migration-Guides) index, or jump to the [Cheat Sheet](https://github.com/litenova/LiteBus/wiki/LiteBus-Cheat-Sheet) for the current API.
# Migration Guide v6

LiteBus v6 is a **greenfield** release for durable messaging. Treat adoption as a fresh integration: new package IDs, nested module builders, schema version **1** DDL, and no backward-compatible shims for removed entry points.

If you are starting a new service on v6, read [Getting Started](Getting-Started.md), [Inbox](Inbox.md), and [Outbox](Outbox.md) instead of mapping every v5 symbol.

Parallel implementation batches and locked product decisions live in [v6 breaking-change batches](v6-breaking-change-batches.md).

## What changed at a glance

| Area | v6 behavior |
| --- | --- |
| Target frameworks | .NET 10 |
| Inbox writer | `IInbox.AcceptAsync` |
| Outbox writer | `IOutbox.EnqueueAsync` |
| Event publish | `IEventMediator.PublishAsync` |
| Processors | `PipelinedInboxProcessor` / `PipelinedOutboxProcessor` only |
| Storage registration | Nested `inbox.UsePostgreSqlStorage(...)` inside `AddInboxModule` |
| In-process dispatch | `UseCommandInboxDispatcher()` / `UseEventOutboxDispatcher()` |
| Processor hosting | `EnableInboxProcessor()` / `EnableOutboxProcessor()` on module builders |
| Health | `AddHealthChecks().AddLiteBus()` plus `IDiagnosticCheck` probes on manifest |
| OpenTelemetry | Per-axis packages (`AddLiteBusInboxMetrics`, etc.); aggregate OTel package removed |
| PostgreSQL schema | Version **1** create + validate only; **drop and recreate** legacy tables |

## Greenfield database policy

v6 does not upgrade LiteBus v5 inbox/outbox/saga tables in place. Schema helpers expose `EnsureAsync` and `ValidateAsync` for version **1** shape only.

1. Export data you must keep using application tools.
2. Drop legacy `litebus_*` inbox/outbox tables (and old metadata rows).
3. Apply v1 `create.sql` through migrations or `EnsureAsync` in non-production environments.
4. Register `IDiagnosticCheck` schema probes before production cutover.

See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

## Step 1: Update package references

Install only the packages you compose. Replace monolithic v5 storage packages with v6 storage, dispatch, and ingress packages.

| Concern | v6 package examples |
| --- | --- |
| DI entry | `LiteBus.Extensions.Microsoft.DependencyInjection` |
| Inbox storage | `LiteBus.Inbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` |
| Outbox storage | `LiteBus.Outbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` |
| In-process dispatch | `LiteBus.Inbox.Dispatch.InProcess`, `LiteBus.Outbox.Dispatch.InProcess` |
| Broker dispatch/ingress | `LiteBus.Inbox.Dispatch.*`, `LiteBus.Outbox.Dispatch.*`, `LiteBus.Inbox.Ingress.*` (Amqp, AzureServiceBus, Aws, Kafka, InMemory) |
| Hosting bridge | `LiteBus.Runtime.Extensions.Microsoft.Hosting` (pulled by DI extension) |
| Management / health | `LiteBus.Extensions.AspNetCore`, `LiteBus.Extensions.Diagnostics.HealthChecks` |
| OpenTelemetry | `LiteBus.Inbox.Extensions.OpenTelemetry`, `LiteBus.Outbox.Extensions.OpenTelemetry`, `LiteBus.Transport.Extensions.OpenTelemetry` |

## Step 2: Nested module registration

Register storage, dispatch, ingress, and processors inside the parent builder:

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ShipOrderCommand>("orders.commands.ship", 1);
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.events.order-submitted", 1);
        outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Top-level `IModuleRegistry` storage and dispatcher shortcuts are removed.

## Step 3: Writer and mediator APIs

| Call site | v6 API |
| --- | --- |
| Store command for later execution | `IInbox.AcceptAsync` |
| Store event for later publication | `IOutbox.EnqueueAsync` |
| EF atomic enqueue | `ITransactionalOutbox<TContext>.EnqueueAsync` with interceptor enabled |
| In-process command | `ICommandMediator.SendAsync` |
| In-process event | `IEventMediator.PublishAsync` |

## Step 4: Store role interfaces

Processors and cleanup depend on narrow store roles. Replace monolithic state store dependencies with the role your component uses (`IInboxLeaseStore`, `IInboxStateWriter`, `IOutboxRetentionStore`, and so on). See [Architecture](Architecture.md).

Retention uses `COALESCE(completed_at, created_at)` for inbox and `COALESCE(published_at, created_at)` for outbox against v1 columns.

## Step 5: Shared contracts

```csharp
services.AddLiteBus(builder =>
{
    builder.Contracts.Register<OrderSubmitted>("orders.events.order-submitted", 1);
    builder.Contracts.Register<ShipOrderCommand>("orders.commands.ship", 1);

    builder.Modules.AddMessageModule(messaging => messaging.RegisterFromAssembly(assembly));
    builder.Modules.AddCommandModule(commands => commands.RegisterFromAssembly(assembly));

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Explicit `Contracts.Register` is recommended for durable types. Runtime `[MessageContract]` resolution still works in `GetContract`; analyzers warn when durable types lack explicit registration.

## Step 6: Health and diagnostics

```csharp
inbox.AddDiagnosticCheck<PostgreSqlInboxSchemaDiagnosticCheck>("litebus.inbox.schema");

builder.Services.AddLiteBusManagement(); // FailHealthWhenNoProbes defaults to true
builder.Services.AddHealthChecks().AddLiteBus();
app.UseAuthentication();
app.UseAuthorization();
app.AddLiteBusManagementEndpoints();
```

Samples set `FailHealthWhenNoProbes = false` for local demos without probes. **Breaking change:** management endpoints now require authentication by default. Register ASP.NET Core authentication and set `AuthorizationPolicy`, or set `AllowAnonymousManagement = true` only for local development.

## Step 7: Processor and transactional semantics

Document these behaviors in your runbooks (full detail in [Inbox](Inbox.md) and [Architecture](Architecture.md)):

- **At-least-once** delivery; idempotent handlers required.
- **`HonorShutdownTokenOnPersist`** default `false` on processor options.
- **EF transactional duplicates** abort the entire unit of work on conflict.
- **Encryption key rotation** for `IPayloadEncryptor` is application-owned.
- **Saga** hooks use `IProcessorEnvelopeHook` via `inbox.EnableSaga()`.

## Step 8: Tests

Each `AddLiteBus` configuration owns one `IMessageRegistry`. Do not use process-wide static accessors or `Clear()`. Use a fresh service provider per test. Reference `LiteBus.Storage.Testing` contract bases where applicable.

## MediatR vocabulary mapping

| MediatR | LiteBus v6 |
| --- | --- |
| `IRequest` / `IRequest<TResponse>` | `ICommand` / `ICommand<TResult>` or `IQuery<TResult>` |
| `INotification` | `IEvent` |
| `IMediator.Send` | `ICommandMediator.SendAsync` or `IQueryMediator.QueryAsync` |
| `IMediator.Publish` | `IEventMediator.PublishAsync` |
| Deferred command | `IInbox.AcceptAsync` |
| Transactional integration event | `IOutbox.EnqueueAsync` / `ITransactionalOutbox<TContext>` |

## Capabilities not shipped in v6

See [Roadmap](Roadmap.md) for deferred items: built-in idempotency middleware, per-contract retry classifiers, SQS FIFO integration, multi-bus instances, schema drift CLI, and others. Batch 15 documents them as explicit non-goals.

## Next steps

- [Architecture](Architecture.md) for delivery semantics, telemetry stability, and composition model
- [Hosted services](Hosted-services.md) for manifest and management endpoints
- [Dependency Graph](Dependency-Graph.md) for `Use*` extension to package mapping
- [Migration Guide v5](Migration-Guide-v5.md) only if you still maintain a v4-era codebase stepping through historical releases
This page indexes the version-to-version upgrade guides for LiteBus. Each guide lists breaking changes and the steps to move your code forward. Start with the guide for the version you are leaving.

## Guides

| From → To | What changed | Guide |
| --- | --- | --- |
| v4.x → v5.0 | The attribute-based command inbox is replaced by explicit inbox and outbox modules with stable contracts and role-split stores. Descriptor and open generic failures now throw typed exceptions. The solution moved to `LiteBus.slnx`. | [Migration Guide v5](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v5) |
| v3.x → v4.0 | The library became DI-agnostic with container-specific extension packages. Event mediation gained `[HandlerPriority]` and concurrency controls. Several interfaces and properties were renamed. | [Migration Guide v4](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v4) |

## Upgrading across more than one major version

Apply the guides in order, oldest first. A v3 application moving to v5 follows the v4 guide, builds and tests, then follows the v5 guide. Do not skip the intermediate guide: v5 assumes the package and naming changes from v4 are already in place.

## Next

If you are already on v5, the [Cheat Sheet](https://github.com/litenova/LiteBus/wiki/LiteBus-Cheat-Sheet) is the fastest reference for the current API.
An open generic handler is a handler class with a type parameter, such as `CommandLoggingPreHandler<T> : ICommandPreHandler<T>`. LiteBus closes it at startup for every concrete message that satisfies its constraints, so one class becomes a pre-handler, post-handler, or error-handler for all matching messages. This is the way to add logging, validation, metrics, or transaction wrapping across a whole module without registering one handler per message. This page builds on [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) and pairs with [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch).

## When to use this over polymorphic dispatch

Both patterns let you write a handler once and apply it to many messages, but they differ in what the handler receives and which messages it covers:

| | Polymorphic Dispatch | Open Generic Handlers |
| :--- | :--- | :--- |
| Mechanism | A handler for a base type or interface accepts derived messages via contravariance (`in TMessage`). | A handler with a type parameter is closed for each concrete message at startup. |
| Message requirements | Messages must implement the shared interface. | No changes to messages; constraints are checked automatically. |
| Handler receives | The base type, with direct access to shared properties. | The concrete type, with no shared properties unless it casts. |
| Scope | Opt-in: only messages implementing the interface. | Opt-out: every message satisfying the constraint. |
| Best for | Behavior that reads shared data (`UserId`, `TenantId`, `CorrelationId`). | Universal behavior that does not need shared data (logging, metrics, transactions). |

Rule of thumb: if the handler needs properties from a shared interface, use polymorphic dispatch; if it should apply to all messages regardless of shape, use an open generic handler. The two combine, covered at the end of this page.

## How LiteBus closes an open generic handler

When you register an open generic handler such as `CommandLoggingPreHandler<>`, LiteBus:

1. Detects that the type parameter `T` in `ICommandPreHandler<T>` is an unbound generic parameter.
2. Stores the open generic handler definition.
3. For every concrete message type already registered (or registered later), checks whether the message satisfies the handler's generic constraints.
4. If it does, closes the generic (for example `CommandLoggingPreHandler<CreateProductCommand>`) and links the result into that message's pipeline.

This runs at startup, so closed handlers cost the same as hand-written ones. Registration order does not matter; the registry links open generics to messages discovered both before and after registration. The mechanics are described on [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals).

## Defining open generic handlers

A pre-handler that logs every command:

```csharp
public sealed class CommandLoggingPreHandler<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    private readonly ILogger<CommandLoggingPreHandler<TCommand>> _logger;

    public CommandLoggingPreHandler(ILogger<CommandLoggingPreHandler<TCommand>> logger)
    {
        _logger = logger;
    }

    public Task PreHandleAsync(TCommand message, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Executing command: {CommandType}", typeof(TCommand).Name);
        return Task.CompletedTask;
    }
}
```

A post-handler that records metrics for every command:

```csharp
public sealed class CommandMetricsPostHandler<TCommand> : ICommandPostHandler<TCommand>
    where TCommand : ICommand
{
    private readonly IMetricsService _metrics;

    public CommandMetricsPostHandler(IMetricsService metrics)
    {
        _metrics = metrics;
    }

    public Task PostHandleAsync(TCommand message, object? messageResult, CancellationToken cancellationToken = default)
    {
        _metrics.RecordCommandExecuted(typeof(TCommand).Name);
        return Task.CompletedTask;
    }
}
```

## Registration

`RegisterFromAssembly` discovers open generic handlers in the scanned assembly automatically, alongside concrete handlers:

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddCommandModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

If the open generic handler lives in a different assembly, such as a shared library, register it explicitly alongside assembly scanning:

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddCommandModule(module =>
    {
        module.Register(typeof(CommandLoggingPreHandler<>));
        module.Register(typeof(CommandMetricsPostHandler<>));
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

## How it executes

When you send any command, the open generic handlers are part of the pipeline:

```
CreateProductCommand
  1. CommandLoggingPreHandler<CreateProductCommand>   (open generic, auto-closed)
  2. CreateProductCommandHandler                       (concrete main handler)
  3. CommandMetricsPostHandler<CreateProductCommand>   (open generic, auto-closed)
```

No changes are needed to existing commands or handlers. Use `[HandlerPriority]` to order an open generic handler relative to message-specific handlers in the same stage; see [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority).

## Constraints are respected

Open generic handlers honor all standard C# generic constraints. A handler constrained to `where T : ICommand` does not apply to events or queries:

```csharp
// Applies to commands only.
public sealed class CommandValidator<T> : ICommandPreHandler<T>
    where T : ICommand { /* ... */ }

// Applies only to types implementing your marker interface.
public sealed class AuditHandler<T> : ICommandPostHandler<T>
    where T : class, IAuditable, new() { /* ... */ }
```

Supported constraints include interface constraints (`where T : IMyInterface`), base class constraints (`where T : MyBaseClass`), `class` and `struct` constraints, and the `new()` constraint. Use the narrowest constraint that fits, so a handler applies only where it makes sense.

## Single type parameter only

Open generic handlers are supported for handlers with a single generic type parameter. Multi-parameter open generics such as `MyHandler<TCommand, TResult>` are not closed automatically; registering one throws `UnsupportedOpenGenericHandlerException` at startup. See [Troubleshooting](https://github.com/litenova/LiteBus/wiki/Troubleshooting) for that exception.

## Common uses

- Logging and tracing every command or query.
- Validation, including FluentValidation integration by resolving `IValidator<T>` from DI.
- Performance metrics and timing.
- Transaction wrapping with commit and rollback.
- Idempotency checks that record and verify a message ID.

## Combining with polymorphic dispatch

Use an open generic handler for universal concerns and polymorphic dispatch for targeted behavior on the same message:

```csharp
// Universal: applies to all commands (open generic).
public sealed class CommandLogger<T> : ICommandPreHandler<T> where T : ICommand
{
    public Task PreHandleAsync(T message, CancellationToken ct)
    {
        Console.WriteLine($"[LOG] Executing: {typeof(T).Name}");
        return Task.CompletedTask;
    }
}

// Targeted: applies only to auditable commands (polymorphic dispatch).
public sealed class AuditTrailWriter : ICommandPostHandler<IAuditableCommand>
{
    public Task PostHandleAsync(IAuditableCommand command, object? result, CancellationToken ct)
    {
        _auditStore.Write(command.UserId, command.CorrelationId, command.GetType().Name);
        return Task.CompletedTask;
    }
}

public sealed class CreateProductCommand : IAuditableCommand, ICommand<Guid>
{
    public Guid CorrelationId { get; init; }
    public string UserId { get; init; }
    public required string Name { get; init; }
}
```

Sending `CreateProductCommand` runs:

```
1. CommandLogger<CreateProductCommand>   (open generic, universal)
2. CreateProductCommandHandler           (main handler)
3. AuditTrailWriter                      (polymorphic dispatch; reads UserId/CorrelationId)
```

## Next

Read [Generic Messages and Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers) for messages that are themselves generic, then [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) to make handler work survive restarts.
# Outbox AMQP dispatch

Publish leased outbox envelopes to an AMQP 0.9.1 broker through `outbox.UseAmqpDispatch(..., connectionOptions)` from `LiteBus.Outbox.Dispatch.Amqp`. The extension registers `LiteBus.Transport.Amqp` with the shared `LiteBus.Outbox.Dispatch` dispatcher.

## When to use it

Use transport dispatch when integration events should leave the process and reach downstream consumers through RabbitMQ or LavinMQ. The outbox processor still owns leasing, retries, and dead-letter state.

For in-process replay into LiteBus event handlers, use `UseEventOutboxDispatcher()` from `LiteBus.Outbox.Dispatch.InProcess`.

## Registration

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.UseInMemoryStorage(); // or UsePostgreSqlStorage / UseEfCoreStorage
        outbox.UseAmqpDispatch(
            o => o.Topic = "orders.order-submitted", new AmqpConnectionOptions
            {
                Uri = new Uri(configuration.GetConnectionString("Amqp"!)
            }));
        outbox.EnableOutboxProcessor();
    });
});
```

`UseAmqpDispatch` registers the AMQP transport module with the outbox dispatcher. No separate `AmqpTransportModule` registration is required.

## Routing

| Outbox field | AMQP target |
|---|---|
| `Topic` | Routing key or destination when set |
| `ContractName` | Fallback routing metadata in transport headers |

Set `OutboxOptions.Topic` when enqueueing if each event type routes differently.

## Wire format

The message body is the persisted JSON payload. Transport headers carry `litebus-message-id`, `litebus-contract-name`, `litebus-contract-version`, and optional correlation metadata.

## Failure behavior

Publish failures throw to `PipelinedOutboxProcessor`. The processor records retry visibility or dead-letter state. Consumers must be idempotent.

See [AMQP transport](Amqp-Transport.md).
# Outbox Entity Framework Core storage

`LiteBus.Outbox.Storage.EntityFrameworkCore` provides `EfCoreOutboxStore`, which implements `IOutboxStore`, `IOutboxLeaseStore`, and `IOutboxStateStore` on a single `DbContext`.

## Schema ownership

LiteBus does not create or upgrade outbox tables for EF Core. Your application owns migrations. Apply `OutboxEntityFrameworkCoreModelExtensions.GetModelBuilderConfiguration()` in `OnModelCreating` so columns and indexes match `EfCoreOutboxStore`.

For Npgsql outbox storage and shared PostgreSQL schema helpers, see [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

## Registration

```csharp
builder.Services.AddLiteBus(registry =>
{
    registry.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);
        outbox.UseEfCoreStorage(options => options.UseDbContext<AppDbContext>());
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

`AppDbContext` must implement `IOutboxDbContext` and expose `DbSet<OutboxMessageEntity> OutboxMessages`.

## Transactional writes

The default `IOutboxStore` registration calls `SaveChanges` inside `EfCoreOutboxStore` on a scoped context during `EnqueueAsync`. That commits outbox rows in a separate unit of work from your application `DbContext` unless you opt in to one of the patterns below.

### Participate in the caller `DbContext`

```csharp
var store = serviceProvider.GetRequiredService<EfCoreOutboxStore>();
var transactionalStore = store.UseExistingDbContext(appDbContext);

await transactionalStore.EnqueueAsync(envelope, cancellationToken);
await appDbContext.SaveChangesAsync(cancellationToken);
```

`UseExistingDbContext` stages the outbox entity on the supplied context. The caller owns `SaveChanges` and any explicit transaction.

### `SaveChanges` interceptor

Register the interceptor in LiteBus and on your `DbContext` options:

```csharp
builder.Modules.AddOutboxModule(outbox =>
{
    outbox.UseEfCoreStorage(storage =>
    {
        storage.UseDbContext<AppDbContext>();
        storage.EnableSaveChangesInterceptor();
    });
});

// In AddDbContext / OnConfiguring:
options.AddLiteBusOutboxInterceptor(
    serviceProvider.GetRequiredService<LiteBusOutboxSaveChangesInterceptor>());
```

Queue envelopes before `SaveChanges`:

```csharp
interceptor.Enqueue(envelope);
await appDbContext.SaveChangesAsync(cancellationToken);
```

`LiteBusOutboxSaveChangesInterceptor` copies queued envelopes into `IOutboxDbContext.OutboxMessages` during `SavingChanges`, so domain entities and outbox rows share one EF transaction.

## Default table and columns

| Setting | Default |
| --- | --- |
| Schema | `public` |
| Table | `litebus_outbox_messages` |

`GetModelBuilderConfiguration()` maps:

| Column | Role |
| --- | --- |
| `message_id` | Primary key (`Guid`, application-assigned) |
| `contract_name`, `contract_version` | Stable message contract |
| `payload` | JSON serialized event (store type depends on provider; see below) |
| `topic` | Optional routing hint for external dispatchers |
| `created_at`, `visible_after`, `attempt_count`, `status` | Scheduling and lifecycle |
| `lease_owner`, `lease_expires_at` | Processor leasing |
| `last_error` | Last failure message |
| `correlation_id`, `causation_id`, `tenant_id` | Optional metadata |

Indexes: composite index on `(status, visible_after, lease_expires_at, created_at)`; filtered index on `topic` where `topic IS NOT NULL`.

Override names with `EfCoreOutboxStoreOptions` when needed.

## Provider-specific model configuration

Pass `EfCoreStorageProvider` to `GetModelBuilderConfiguration()` so payload and trace columns use the correct store types. On PostgreSQL, pass `EfCoreStorageProvider.PostgreSql` so EF maps `payload` as `jsonb`; omitting the provider leaves payload as plain text and inserts fail against LiteBus PostgreSQL tables (`42804: column "payload" is of type jsonb but expression is of type text`).

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    var outboxOptions = new EfCoreOutboxStoreOptions();

    if (Database.IsNpgsql())
    {
        modelBuilder.GetModelBuilderConfiguration(outboxOptions, EfCoreStorageProvider.PostgreSql);
        return;
    }

    modelBuilder.GetModelBuilderConfiguration(outboxOptions);
}
```

See [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md) for the full provider column-type table. SQL Server apps should set `SchemaName = "dbo"` in store options so raw lease SQL matches your migrations.

Supported leasing providers match inbox EF storage: PostgreSQL, SQL Server, MySQL (Pomelo), and the in-memory provider for tests. SQLite is not supported for concurrent processor leasing.

## Align store options with your EF model

Pass the same `EfCoreOutboxStoreOptions` schema and table names to `GetModelBuilderConfiguration()` in `OnModelCreating` as you register through `UseEfCoreStorage`. See [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md) for the same pitfall on inbox storage.

## Processing notes

`EfCoreOutboxStore` reloads rows after insert when the store normalizes JSON payloads. Leasing uses the same multi-provider skip-locked SQL as `EfCoreInboxStore`.

Register dispatchers before `EnableOutboxProcessor()`.

## Alignment with PostgreSQL `CurrentSchemaVersion`

`PostgreSqlOutboxSchema.CurrentSchemaVersion` is **2**. Version 2 adds nullable `trace_context`. Pass `EfCoreStorageProvider.PostgreSql` to `GetModelBuilderConfiguration()` so the fluent model maps `trace_context` as optional `jsonb`. `EfCoreOutboxStore` does not read or write it yet.

Add the column in your migration when you need the same physical schema as LiteBus PostgreSQL scripts:

```csharp
migrationBuilder.AddColumn<string>(
    name: "trace_context",
    schema: "public",
    table: "litebus_outbox_messages",
    type: "jsonb",
    nullable: true);
```

## Related docs

- [Outbox](Outbox.md)
- [Hosted services](Hosted-services.md)
- [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md)
- [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md)
The outbox stores messages for publication after a state change commits, so a message is never published for a change that rolled back and never lost for a change that committed. This page is the contract and registration reference for the neutral outbox core; read [Reliable Messaging](Reliable-Messaging.md) first.

## Core module

`LiteBus.Outbox` is transport-neutral orchestration only. It registers:

| Service | Implementation | Role |
| --- | --- | --- |
| `IOutbox` / `IOutboxScheduler` | `Outbox` | Enqueue and serialize messages into storage |
| `IOutboxProcessor` | `PipelinedOutboxProcessor` | Lease due messages, dispatch, record retry or dead-letter state |
| `OutboxProcessorOptions` | options instance | Batch size, lease duration, retry policy |

Storage and dispatch register inside `AddOutboxModule` through `Use*` extensions.

## Contract

Use `IOutbox.EnqueueAsync` when a message must survive process failure and be published after the surrounding state change commits.

```csharp
public sealed record OrderSubmittedIntegrationEvent
{
    public required Guid OrderId { get; init; }
}

var receipt = await outbox.EnqueueAsync(
    new OrderSubmittedIntegrationEvent { OrderId = orderId },
    new OutboxOptions
    {
        Id = messageId,
        Topic = "orders",
        CorrelationId = correlationId
    },
    cancellationToken);
```

Register each stored message type in `IMessageContractRegistry` with a stable name and version, or apply `[MessageContract]` and call `RegisterFromAssembly` during module configuration.

## Registration (nested builder only)

Register contracts, storage, dispatch, and the processor inside one `AddOutboxModule` call:

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            name: "orders.events.order-submitted",
            version: 1);

        outbox.UseProcessorOptions(new OutboxProcessorOptions { BatchSize = 100 });

        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

## Processing versus publishing

Inbox and outbox use asymmetric naming on purpose. Inbox **acceptance** (`AcceptAsync`) only stores a command; **processing** happens later in `PipelinedInboxProcessor`. Outbox **enqueue** (`EnqueueAsync`) only stores an event; **publication** happens later in `PipelinedOutboxProcessor` when a dispatcher calls `IEventMediator` or an external broker. Do not call `PublishAsync` directly for cross-process notifications that must commit with application state.

## Dispatch (`Use*` extensions)

| Extension | Package | Behavior |
| --- | --- | --- |
| `UseEventOutboxDispatcher()` | `LiteBus.Outbox.Dispatch.InProcess` | Deserialize and `IEventMediator.PublishAsync` |
| `UseAmqpDispatch(..., connectionOptions)` | `LiteBus.Outbox.Dispatch.Amqp` | Publish through AMQP with contract headers |
| `UseAzureServiceBusDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.AzureServiceBus` | Publish through Azure Service Bus |
| `UseAwsSqsDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.Aws` | Publish through Amazon SQS |
| `UseKafkaDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.Kafka` | Publish through Kafka |
| `UseInMemoryDispatch(...)` | `LiteBus.Outbox.Dispatch.InMemory` | Publish through in-memory transport (tests, local pipelines) |

Register exactly one dispatcher per outbox module.

## Storage (`Use*` extensions)

| Extension | Package |
| --- | --- |
| `UseInMemoryStorage()` | `LiteBus.Outbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` | `LiteBus.Outbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` | `LiteBus.Outbox.Storage.EntityFrameworkCore` |

### In-Memory Store

Process-local store for unit tests and local development. Thread-safe within one process. Register a dispatcher before `EnableOutboxProcessor()`.

### PostgreSQL Store

```csharp
builder.Modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
        "orders.events.order-submitted",
        version: 1);

    outbox.UsePostgreSqlStorage(pg =>
    {
        pg.UseDataSource(dataSource);
        pg.EnsureSchemaCreationOnStartup(); // development only
    });

    outbox.UseAmqpDispatch(
        o => o.Topic = "orders.events", new AmqpConnectionOptions
        {
            Uri = new Uri(configuration.GetConnectionString("Amqp"!)
        }));

    outbox.EnableOutboxProcessor();
});
```

Schema is version **1** only. Drop legacy outbox tables and recreate with v1 DDL when adopting v6. See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

### Transactional writes (PostgreSQL ADO.NET)

Bind the store to the caller connection when domain SQL and outbox rows share one transaction:

```csharp
await using var connection = await dataSource.OpenConnectionAsync(cancellationToken);
await using var transaction = await connection.BeginTransactionAsync(cancellationToken);

var transactionalStore = outboxStore.UseExistingConnection(connection, transaction);

await ExecuteDomainSqlAsync(connection, transaction, cancellationToken);
await transactionalStore.EnqueueAsync(envelope, cancellationToken);

await transaction.CommitAsync(cancellationToken);
```

### Entity Framework Core (recommended for application DbContext)

```csharp
builder.Services.AddDbContext<OrdersDbContext>(options =>
    options.UseNpgsql(connectionString)
        .AddLiteBusOutboxInterceptor());

builder.Modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
        "orders.events.order-submitted",
        version: 1);

    outbox.UseEfCoreStorage(ef =>
    {
        ef.UseDbContext<OrdersDbContext>();
        ef.EnableSaveChangesInterceptor();
    });

    outbox.UseEventOutboxDispatcher();
    outbox.EnableOutboxProcessor();
});
```

Inject `ITransactionalOutbox<OrdersDbContext>` inside the same unit of work:

```csharp
await using var transaction = await dbContext.Database.BeginTransactionAsync(cancellationToken);

await domainRepository.SaveOrderAsync(order, cancellationToken);
await transactionalOutbox.EnqueueAsync(
    new OrderSubmittedIntegrationEvent { OrderId = order.Id },
    cancellationToken: cancellationToken);

await dbContext.SaveChangesAsync(cancellationToken);
await transaction.CommitAsync(cancellationToken);
```

Duplicate idempotency conflicts on the transactional EF path abort the entire unit of work. See [Outbox Entity Framework Core Storage](Outbox-EntityFrameworkCore-Storage.md).

## Delivery semantics

Outbox publication is **at-least-once**. A crash between successful broker publish and terminal `PersistAsync` can cause duplicate publication. Consumers must deduplicate or handle retries idempotently.

`HonorShutdownTokenOnPersist` on `OutboxProcessorOptions` mirrors the inbox option (default `false` uses `CancellationToken.None` on terminal persist).

## Processing flow

1. Application code enqueues through `IOutbox.EnqueueAsync` in the same transaction as the state change.
2. The writer resolves contract name and version.
3. The writer serializes and stores an outbox envelope.
4. `PipelinedOutboxProcessor` leases due messages.
5. The processor calls `IOutboxDispatcher.DispatchAsync` for each message.
6. The processor marks the message published, failed for retry, or dead-lettered.

## Store roles

| Interface | Used by | Responsibility |
| --- | --- | --- |
| `IOutboxStore` | `IOutbox` | Append a pending outbox envelope |
| `IOutboxLeaseStore` | `IOutboxProcessor` | Atomically claim due messages |
| `IOutboxStateWriter` | `IOutboxProcessor` | Persist published, failed, or dead-lettered envelopes |
| `IOutboxDeadLetterStore` | Operator tooling | Requeue dead-lettered messages |
| `IOutboxRetentionStore` | Cleanup services | Delete published messages past retention |
| `IOutboxDiagnosticsStore` | Operators | Status counts |

## Retry and dead letter

```csharp
outbox.UseProcessorOptions(new OutboxProcessorOptions
{
    BatchSize = 100,
    LeaseDuration = TimeSpan.FromMinutes(2),
    Retry = new RetryOptions
    {
        MaxAttempts = 12,
        InitialDelay = TimeSpan.FromSeconds(10),
        MaxDelay = TimeSpan.FromMinutes(10),
        Backoff = RetryBackoff.Exponential,
        UseJitter = true
    }
});
```

## Next

Read [Domain Events and Unit of Work](Domain-Events-and-Unit-of-Work.md), then [Custom Stores and Dispatchers](Custom-Stores-and-Dispatchers.md) for broker adapters.
LiteBus does its handler analysis once at startup and caches the result, so runtime mediation is mostly your handler code plus a dictionary lookup and lazy DI resolution. This page explains where the cost sits, what stays cheap, and how to keep your own handlers fast. It assumes you understand the pipeline from [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).

## Handler Resolution and Caching

LiteBus heavily tunes the process of finding handlers for a given message.

- **Startup Analysis**: Handler and message types are analyzed once at startup when you call `AddLiteBus`. The relationships between messages and their handlers are stored in a `MessageRegistry`.
- **Descriptor Caching**: The `MessageRegistry` creates and caches descriptors for each message type, containing pre-filtered lists of potential handlers. This avoids repeated reflection lookups at runtime.
- **Open Generic Handler Resolution**: When open generic handlers are registered, LiteBus closes them for every matching concrete message type at startup. This JIT resolution uses `MakeGenericType` and constraint checking, which occurs once during registration, not at runtime. The resulting closed handlers are cached exactly like explicitly registered handlers, so there is **no runtime performance difference** between an open generic handler and a hand-written concrete handler.
- **Lazy Instantiation**: Handlers are resolved from the DI container only when they are about to be executed. This lazy resolution minimizes upfront object creation, especially in applications with many handlers.

**Recommendation**: Register all your handlers during application startup. While LiteBus supports runtime registration, it is most performant when the registry is built once.

## Reducing Allocations

The core mediation pipeline is tuned to reduce allocations. The primary sources of allocations in a LiteBus application are typically within the user-defined handlers themselves.

- **Message Objects**: For very high-throughput scenarios, consider using `record struct` for your messages to avoid heap allocations, or use an object pool to reuse message objects.
- **Async/Await**: Be mindful of the state machine generated by `async/await`. In extremely performance-sensitive code, you may need to manage tasks manually, though this is rarely necessary.
- **Closures**: Avoid closures (lambda expressions that capture variables) in hot paths, as they can cause hidden allocations.

## Cancellation Support

Properly handling cancellation is required for building responsive and resilient applications.

- **Propagate `CancellationToken`**: Always pass the `CancellationToken` down through your business logic and to any async library calls (e.g., database queries, HTTP requests).
- **Check for Cancellation**: In long-running, CPU-bound handlers, periodically check the token and abort if cancellation is requested.

```csharp
public async Task HandleAsync(ProcessLargeFileCommand command, CancellationToken cancellationToken = default)
{
    foreach (var line in command.Lines)
    {
        // Check for cancellation before processing each item.
        cancellationToken.ThrowIfCancellationRequested();

        // Simulate work
        await Task.Delay(10, cancellationToken);
    }
}
```

## Concurrency in the Event Module

The Event Module allows for parallel execution of handlers, which can improve performance for events with many independent subscribers.

- **`PriorityGroupsConcurrencyMode.Parallel`**: Executes different priority groups concurrently.
- **`HandlersWithinSamePriorityConcurrencyMode.Parallel`**: Executes handlers within the same priority group concurrently.

**Recommendation**: Use parallel execution for I/O-bound event handlers (e.g., sending emails, calling external APIs, updating separate database projections). Avoid it for CPU-bound handlers unless you have a multi-core environment and have measured the benefit. Be aware that parallel execution makes the order of operations non-deterministic.

See the [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module) documentation for configuration details.

## Benchmarking

As with any performance-related work, measurement is key.

- **BenchmarkDotNet**: Use BenchmarkDotNet to measure the performance of your handlers in isolation. This can help you identify and tune hot paths.
- **Profiling**: Use a profiler (like Visual Studio's built-in profiler or JetBrains dotTrace) to analyze the performance of your application under load and identify any bottlenecks within the LiteBus pipeline or your own code.

The repository includes a `LiteBus.Benchmarks.Comparison` project. Run it with `dotnet run -c Release` from that project to measure mediation overhead on your hardware rather than relying on quoted numbers.

## Next

Read [Best Practices](https://github.com/litenova/LiteBus/wiki/Best-Practices) for design conventions, then [Cookbook and Scenarios](https://github.com/litenova/LiteBus/wiki/Cookbook-and-Scenarios) for worked solutions.Polymorphic dispatch lets one handler process a whole family of related messages by targeting a base type or interface they share. Write an auditing pre-handler once against `IAuditableCommand` and it runs for every command that implements it. This page builds on the handler stages in [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) and pairs with [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers), which solves the related but distinct problem of applying behavior to all messages regardless of shape.

## What polymorphic dispatch does

Polymorphic dispatch uses C# contravariance (`in` keyword) in handler interfaces. It lets you write common, cross-cutting logic once and apply it to an entire family of commands, queries, or events.

**Important**: This feature applies to **pre-handlers, post-handlers, and error handlers**. It does not apply to main handlers, as they are resolved to the most specific message type so each message has a single, definitive handler.

## How It Works

Consider a set of commands that all relate to auditable actions.

### 1. Define a Base Message Type

First, define a base class or interface that all related messages will implement.

```csharp
// Base interface for all auditable commands
public interface IAuditableCommand : ICommand
{
    Guid CorrelationId { get; }
    string UserId { get; }
}

// Concrete commands that implement the base interface
public sealed class CreateProductCommand : IAuditableCommand, ICommand<Guid>
{
    // ... properties
}

public sealed class DeleteUserCommand : IAuditableCommand, ICommand
{
    // ... properties
}
```

### 2. Create a Handler for the Base Type

Now, create a single pre-handler that targets the base `IAuditableCommand` interface.

```csharp
// This single pre-handler will run for ANY command implementing IAuditableCommand.
public sealed class AuditingPreHandler : ICommandPreHandler<IAuditableCommand>
{
    private readonly IAuditLogger _auditLogger;

    public AuditingPreHandler(IAuditLogger auditLogger)
    {
        _auditLogger = auditLogger;
    }

    public Task PreHandleAsync(IAuditableCommand command, CancellationToken cancellationToken = default)
    {
        // Log that an auditable action is about to occur.
        _auditLogger.Log(
            $"Audit: Action of type '{command.GetType().Name}' initiated by user '{command.UserId}'."
        );
        return Task.CompletedTask;
    }
}
```

### 3. Mediation

When you send a derived command, LiteBus automatically discovers and executes the handler for the base type.

```csharp
// Sending a CreateProductCommand...
await _commandMediator.SendAsync(new CreateProductCommand { ... });
// ...will trigger AuditingPreHandler.

// Sending a DeleteUserCommand...
await _commandMediator.SendAsync(new DeleteUserCommand { ... });
// ...will also trigger AuditingPreHandler.
```

## Technical Explanation

This behavior is enabled by the contravariant type parameter (`in TMessage`) on the handler interfaces:

```csharp
// The 'in' keyword allows a handler for a base type to accept a derived type.
public interface IAsyncMessagePreHandler<in TMessage> { ... }
public interface IAsyncMessagePostHandler<in TMessage> { ... }
```

When LiteBus resolves handlers, its `ActualTypeOrFirstAssignableTypeMessageResolveStrategy` finds handlers for both the concrete message type and any of its base types or implemented interfaces.

## Use Cases

1.  **Auditing**: Create a single post-handler for an `IAuditable` interface to log all state-changing operations.
2.  **Authorization**: Implement a single pre-handler for a `ISecuredOperation` interface to check user permissions for a family of related commands or queries.
3.  **Validation**: A pre-handler for a base `IPaginatedQuery` could validate that pagination parameters (`PageNumber`, `PageSize`) are within valid ranges for all queries that support pagination.
4.  **Tenant Isolation**: A pre-handler for an `ITenantSpecific` interface can scope the request to the correct tenant.

## Best Practices

1.  **Define Clear Base Contracts**: The base message interface or class should define the common data needed by the polymorphic handler.
2.  **Use for Cross-Cutting Concerns**: Polymorphic dispatch is ideal for logic that applies uniformly across a set of related messages, such as security, logging, or validation.
3.  **Remember the Scope**: This feature is for pre-handlers, post-handlers, and error handlers. Each concrete command, query, or event must still have its own specific main handler.

## Polymorphic Dispatch vs. Open Generic Handlers

Both features let you write "write once, apply many" handlers, but they solve fundamentally different problems. Understanding when to use each, or both together, is key to a clean architecture.

### Comparison Table

| Aspect | Polymorphic Dispatch | Open Generic Handlers |
| :--- | :--- | :--- |
| **Mechanism** | C# contravariance (`in TMessage`). A handler for a base type accepts derived types. | Generic type closing. LiteBus calls `MakeGenericType` at startup to create concrete handlers. |
| **Targeting** | A specific base type or interface (e.g., `IAuditableCommand`). | All messages satisfying generic constraints (e.g., `where T : ICommand`). |
| **Message requirements** | Each message must _explicitly_ implement the base interface. | No changes to messages required. Constraints are checked automatically. |
| **Handler receives** | The _base type_ (e.g., `IAuditableCommand`). Can access shared properties directly. | The _concrete type_ (e.g., `CreateProductCommand`). No access to shared properties unless the handler casts or uses reflection. |
| **Scope** | Opt-in: only the subset of messages implementing the interface. | Opt-out: applies to _all_ matching messages by default. |
| **Granularity** | Fine-grained: you control exactly which messages are affected by choosing which implement the interface. | Broad: everything matching the constraint is included unless you add narrower constraints. |
| **DI registration** | Standard: `module.Register<AuditingPreHandler>()`. | Must use open generic syntax: `module.Register(typeof(MyHandler<>))`. |
| **Runtime cost** | Zero extra cost: standard assignability check during handler resolution. | Zero extra cost: closed handlers are cached at startup, identical to hand-written ones. |
| **Best for** | Behavior that _depends on shared data_ from the base interface. | Behavior that applies _universally_ and doesn't need shared properties. |

### When to Use Polymorphic Dispatch

Use polymorphic dispatch when your handler **needs to read or write properties defined on a shared interface**. The handler receives the message typed as the base interface, giving direct access to those shared members.

```csharp
// The handler needs CorrelationId and UserId; polymorphic dispatch is ideal.
public interface IAuditableCommand : ICommand
{
    Guid CorrelationId { get; }
    string UserId { get; }
}

public sealed class AuditingPreHandler : ICommandPreHandler<IAuditableCommand>
{
    public Task PreHandleAsync(IAuditableCommand command, CancellationToken ct)
    {
        // Direct access to shared properties; no casting needed.
        _logger.Log($"User {command.UserId} initiated {command.GetType().Name} (Correlation: {command.CorrelationId})");
        return Task.CompletedTask;
    }
}
```

**Good fit for:**
- Auditing with `CorrelationId` / `UserId`
- Authorization by reading `ISecuredOperation.RequiredPermission`
- Tenant isolation using `ITenantSpecific.TenantId`
- Pagination validation on `IPaginatedQuery.PageSize`

### When to Use Open Generic Handlers

Use open generic handlers when the behavior **does not depend on the message's shape** and should apply to all (or most) messages of a given type.

```csharp
// The handler only needs the type name; no shared interface needed.
public sealed class CommandLoggingPreHandler<T> : ICommandPreHandler<T>
    where T : ICommand
{
    public Task PreHandleAsync(T message, CancellationToken ct)
    {
        // Works for every command, regardless of its properties.
        _logger.LogInformation("Executing: {Type}", typeof(T).Name);
        return Task.CompletedTask;
    }
}
```

**Good fit for:**
- Logging / tracing every command or query
- Performance metrics and timing
- Transaction wrapping (`UnitOfWork` commit/rollback)
- FluentValidation integration (resolve `IValidator<T>` from DI)
- Idempotency checks (record/check a command ID)

### Decision Flowchart

Ask yourself these questions in order:

1. **Does the handler need shared properties from the message?**
   - **Yes**: Use **Polymorphic Dispatch**. Define a base interface with those properties.
   - **No**: Continue to 2.

2. **Should the handler apply to _all_ messages of this module, or only a specific subset?**
   - **All** (or most): Use an **Open Generic Handler** with a broad constraint (e.g., `where T : ICommand`).
   - **A specific subset**: Use an **Open Generic Handler** with a narrow constraint (e.g., `where T : ICommand, IAuditable`) _or_ use **Polymorphic Dispatch** on the subset interface.

3. **Do I want explicit opt-in or automatic opt-in?**
   - **Explicit** (each message must declare participation): Use **Polymorphic Dispatch**.
   - **Automatic** (applies unless constraints exclude it): Use **Open Generic Handler**.

### Using Both Together

The two features complement each other. You can use open generic handlers for universal concerns and polymorphic dispatch for targeted behavior, all on the same message.

```csharp
// --- Universal: applies to ALL commands (open generic) ---
public sealed class CommandLogger<T> : ICommandPreHandler<T> where T : ICommand
{
    public Task PreHandleAsync(T message, CancellationToken ct)
    {
        Console.WriteLine($"[LOG] Executing: {typeof(T).Name}");
        return Task.CompletedTask;
    }
}

// --- Targeted: applies only to auditable commands (polymorphic dispatch) ---
public sealed class AuditTrailWriter : ICommandPostHandler<IAuditableCommand>
{
    public Task PostHandleAsync(IAuditableCommand command, object? result, CancellationToken ct)
    {
        // Uses shared properties from the interface
        _auditStore.Write(command.UserId, command.CorrelationId, command.GetType().Name);
        return Task.CompletedTask;
    }
}

// --- A message that participates in both ---
public sealed class CreateProductCommand : IAuditableCommand, ICommand<Guid>
{
    public Guid CorrelationId { get; init; }
    public string UserId { get; init; }
    public required string Name { get; init; }
}
```

When `CreateProductCommand` is sent, the pipeline executes:
```
1. CommandLogger<CreateProductCommand>   (open generic, universal)
2. CreateProductCommandHandler           (main handler)
3. AuditTrailWriter                      (polymorphic dispatch; reads UserId/CorrelationId)
```

See [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers) for the full open generics documentation.

## Next

Read [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers) for the complementary "apply to all messages" pattern, then [Generic Messages and Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers) for messages that are themselves generic.The PostgreSQL inbox and outbox stores need a small, stable set of tables and indexes. This page explains how those objects are created and validated, and how to choose between explicit bootstrap, opt-in host bootstrap, and migration-owned SQL files without tying LiteBus to a migration framework. It assumes you have set up a store from [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging).

## Two Different Version Concepts

LiteBus uses two independent version numbers. Mixing them up is a common source of confusion.

| Version | Stored where | What it versions | Who changes it |
| --- | --- | --- | --- |
| **Contract version** | Each inbox/outbox row (`contract_version`) | JSON payload shape for one message type | Your application when you register `Contracts.Register<T>(name, version: 2)` |
| **Table schema version** | `litebus_schema_versions` metadata table | Physical columns and indexes for the store table | LiteBus when you call `EnsureAsync` or run published create scripts |

Contract version is per message type. Table schema version is per physical store table.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Storage.PostgreSql` | Shared SQL templates, identifier quoting, schema version metadata, advisory locks, logging hook, drift exceptions |
| `LiteBus.Inbox.Storage.PostgreSql` | Inbox store, `PostgreSqlInboxSchema` helper, inbox SQL files, optional `PostgreSqlInboxSchemaInitializer` |
| `LiteBus.Outbox.Storage.PostgreSql` | Outbox store, `PostgreSqlOutboxSchema` helper, outbox SQL files, optional `PostgreSqlOutboxSchemaInitializer` |

`LiteBus.Storage.PostgreSql` depends only on `Npgsql`.

## Canonical SQL Files (recommended for production)

LiteBus ships the DDL as plain `.sql` files. The runtime loads them as **embedded resources** inside the DLL (so `EnsureAsync` and `GetCreateScript` work from NuGet). The same files are also included as **loose files in the NuGet package** under `sql/` for copy-paste into migration tools.

### Copy from the installed NuGet package

After `dotnet add package LiteBus.Inbox.Storage.PostgreSql`, open the package folder in your NuGet cache:

```text
~/.nuget/packages/LiteBus.inbox.storage.postgresql/{version}/sql/inbox/v1/create.sql
~/.nuget/packages/LiteBus.inbox.storage.postgresql/{version}/sql/inbox/v1/ensure_indexes.sql
```

Shared metadata scripts ship in `LiteBus.Storage.PostgreSql`:

```text
~/.nuget/packages/LiteBus.storage.postgresql/{version}/sql/metadata/create.sql
```

On Windows the root is typically `%USERPROFILE%\.nuget\packages\`.

### Copy from the GitHub repository

You can also copy from the LiteBus source tree (same file contents as the NuGet package):

| File | Purpose |
| --- | --- |
| `src/LiteBus.Storage.PostgreSql/Sql/metadata/create.sql` | Creates `litebus_schema_versions` |
| `src/LiteBus.Inbox.Storage.PostgreSql/Sql/inbox/v1/create.sql` | Creates the version 1 inbox table and indexes |
| `src/LiteBus.Inbox.Storage.PostgreSql/Sql/inbox/v1/ensure_indexes.sql` | Re-applies inbox indexes idempotently |
| `src/LiteBus.Outbox.Storage.PostgreSql/Sql/outbox/v1/create.sql` | Creates the version 1 outbox table and indexes |
| `src/LiteBus.Outbox.Storage.PostgreSql/Sql/outbox/v1/ensure_indexes.sql` | Re-applies outbox indexes idempotently |

Discover files from code as well:

```csharp
PostgreSqlSchemaSqlPaths.Files              // shared metadata SQL
PostgreSqlInboxSchema.SqlFiles              // inbox SQL catalog
PostgreSqlOutboxSchema.SqlFiles             // outbox SQL catalog

// Repository path constants:
PostgreSqlInboxSchemaSqlPaths.V1Create      // src/LiteBus.Inbox.Storage.PostgreSql/Sql/inbox/v1/create.sql
PostgreSqlOutboxSchemaSqlPaths.V1Create     // src/LiteBus.Outbox.Storage.PostgreSql/Sql/outbox/v1/create.sql
```

### Render scripts in code

When object names differ from LiteBus defaults, call `GetCreateScript` to render the embedded SQL templates with your options:

```csharp
var options = new PostgreSqlInboxStoreOptions
{
    SchemaName = "app",
    TableName = "litebus_inbox_messages"
};

var ddl = PostgreSqlInboxSchema.GetCreateScript(options);
File.WriteAllText("V001__litebus_inbox.sql", ddl);
```

Both approaches are valid. Copying the `.sql` files gives DBAs full control. Rendering with `GetCreateScript` avoids manual token replacement.

## Best Practices for External SQL Resources

LiteBus ships SQL as plain files that are compiled into the assembly and also copied into the NuGet package. Follow these practices when you own migrations or call schema helpers in production.

### Single source of truth

Edit the `.sql` files under each package's `Sql/` folder in the LiteBus repository. Do not maintain a forked copy with different DDL unless your DBAs require it. When you need custom object names, keep the canonical scripts and render them with `GetCreateScript` rather than hand-editing placeholders.

### Embedded vs loose files

| Location | When it is used | Best practice |
| --- | --- | --- |
| Embedded resource in the DLL | `EnsureAsync`, `GetCreateScript`, integration tests | Trust this at runtime; it always matches the package version you referenced |
| Loose `sql/` folder in the NuGet package | DBA review, Flyway/Liquibase copy-paste | Copy verbatim into your migration repo; pin the LiteBus package version in release notes |
| GitHub `src/.../Sql/` tree | Documentation and PR review | Same content as the NuGet loose files for a given release tag |

Runtime code never reads loose files from disk. Deployments that omit the `sql/` folder from the published app still work because the embedded copy is always present.

### Token replacement

Placeholders use the form `{{TokenName}}`. Prefer `GetCreateScript(options)` over manual search-and-replace so schema names, table names, and index names stay correctly quoted for PostgreSQL.

### Connection configuration

| Approach | When to use |
| --- | --- |
| `UseDataSource(NpgsqlDataSource)` | Production apps that already build one shared data source for pooling, health checks, and tracing |
| `UseConnectionString(string)` | Samples, tests, and small services where the module should create and register the data source |

When inbox and outbox share one database, build a single `NpgsqlDataSource` and pass it to both stores with `UseDataSource`. Calling `UseConnectionString` on both stores creates two pools against the same server.

```csharp
var dataSource = NpgsqlDataSource.Create(configuration.GetConnectionString("OrdersDb")!);

builder.Modules.AddInboxModule(inbox =>
    inbox.UsePostgreSqlStorage(p => p.UseDataSource(dataSource)));

builder.Modules.AddOutboxModule(outbox =>
    outbox.UsePostgreSqlStorage(p => p.UseDataSource(dataSource)));
```

### Version alignment

v6 ships **schema version 1** only. There is no multi-version upgrade loop. Record the LiteBus package version and `CurrentSchemaVersion = 1` in your deployment runbook. When adopting v6 on an existing database, drop legacy LiteBus tables and apply v1 create scripts; do not expect in-place migration from v5 shapes.

### Do not edit embedded resource names casually

If you contribute to LiteBus, keep SQL paths stable. The loader resolves `{AssemblyName}.Sql.{path.with.dots}.sql`. Renaming folders without updating `EmbeddedResource` items breaks runtime schema creation.

### Placeholder tokens

| Token | Example rendered value | Used in |
| --- | --- | --- |
| `{{QuotedSchemaName}}` | `"app"` | Store table create scripts |
| `{{QualifiedTableName}}` | `"app"."litebus_inbox_messages"` | Store DDL and inbox/outbox upgrade scripts |
| `{{QuotedMetadataSchemaName}}` | `"app"` | Metadata table create |
| `{{QualifiedMetadataTableName}}` | `"app"."litebus_schema_versions"` | Metadata DDL |
| `{{IdempotencyIndexName}}` | quoted index name | Inbox only |
| `{{LeaseIndexName}}` | quoted index name | Inbox and outbox |
| `{{TopicIndexName}}` | quoted index name | Outbox only |

## Three Ownership Models

Pick one model per environment. You can use different models in development and production.

### 1. Migration-owned (recommended for production)

Your team owns schema timing. Copy the canonical `.sql` files or rendered output from `GetCreateScript`.

Leave `EnsureSchemaCreationOnStartup = false` (the default). Run validation in deploy checks if you want a fail-fast guard:

```csharp
await PostgreSqlInboxSchema.ValidateAsync(dataSource, options, cancellationToken);
```

### 2. Explicit bootstrap

Call `EnsureAsync` from application startup, a one-shot deploy job, or integration test setup. The call is idempotent.

```csharp
await PostgreSqlInboxSchema.EnsureAsync(dataSource, options, cancellationToken);
await PostgreSqlOutboxSchema.EnsureAsync(dataSource, options, cancellationToken);
```

Use this for internal services, prototypes, and test environments where a migration pipeline is overhead.

### 3. Opt-in host schema creation

Enable automatic schema creation when the generic host starts. Call `EnsureSchemaCreationOnStartup()` on the nested PostgreSQL storage builder. `UsePostgreSqlStorage` registers `PostgreSqlInboxSchemaInitializer` as `IStartupTask` when `EnableSchemaInitialization` is enabled (the default).

```csharp
builder.Services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<MyCommand>("my.command", 1);
        inbox.UsePostgreSqlStorage(postgres =>
        {
            postgres.UseDataSource(dataSource);
            postgres.EnsureSchemaCreationOnStartup();
        });
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

When `EnsureSchemaCreationOnStartup` is `false`, the initializer skips `EnsureAsync` but still runs `ValidateAsync` when `ValidateSchemaCreationOnStartup` is `true`. Use `postgres.DisableSchemaInitialization()` when you do not want the hosted initializer at all.

## Configuration Options

Both inbox and outbox share the same option shape through `PostgreSqlSchemaStoreOptions`.

| Option | Default | Purpose |
| --- | --- | --- |
| `SchemaName` | `public` | PostgreSQL schema for the store table |
| `TableName` | `litebus_inbox_messages` / `litebus_outbox_messages` | Store table name |
| `MetadataSchemaName` | `public` | Schema for the version metadata table |
| `MetadataTableName` | `litebus_schema_versions` | Version metadata table name |
| `EnsureSchemaCreationOnStartup` | `false` | Run `EnsureAsync` inside `PostgreSql*SchemaInitializer` when the host starts |
| `ValidateSchemaCreationOnStartup` | `true` | Run `ValidateAsync` in the initializer when enabled, including validate-only when ensure is `false` |
| `ValidateIndexesOnStartup` | `true` | When validation runs, also verify required store indexes exist |
| `Logger` | `null` | Optional `IPostgreSqlSchemaLogger` for schema operations |

When `ValidateSchemaCreationOnStartup` is `true`, the initializer runs `ValidateAsync` even if `EnsureSchemaCreationOnStartup` is `false` (validate-only startup). When both are enabled, ensure runs first, then validation.

Example with custom object names and logging:

```csharp
postgres.UseOptions(new PostgreSqlInboxStoreOptions
{
    SchemaName = "messaging",
    TableName = "app_inbox",
    MetadataSchemaName = "messaging",
    MetadataTableName = "litebus_schema_versions",
    Logger = new ConsolePostgreSqlSchemaLogger()
});
```

Use the same option instance for the store registration and schema helpers so table names stay aligned.

## Logging

`LiteBus.Storage.PostgreSql` exposes `IPostgreSqlSchemaLogger` without taking a dependency on Microsoft logging packages. Assign an implementation through `PostgreSqlSchemaStoreOptions.Logger`.

Schema operations log at these points:

- Starting and completing `EnsureAsync`
- Advisory lock acquired or waiting on another session
- Creating version 1 objects
- Applying version upgrades
- Recording metadata version rows
- Validation success or `PostgreSqlSchemaDriftException` details

Example adapter for local development:

```csharp
public sealed class ConsolePostgreSqlSchemaLogger : IPostgreSqlSchemaLogger
{
    public void Log(PostgreSqlSchemaLogLevel level, string message, Exception? exception = null)
    {
        Console.WriteLine($"[{level}] {message}");
        if (exception is not null)
        {
            Console.WriteLine(exception);
        }
    }
}
```

Hosting applications can bridge `IPostgreSqlSchemaLogger` to `ILogger<T>` in the hosting package without changing `LiteBus.Storage.PostgreSql` dependencies.

## Schema Version Metadata

LiteBus records applied table schema versions in `litebus_schema_versions`:

| Column | Purpose |
| --- | --- |
| `component` | `inbox` or `outbox` |
| `schema_name` | Store table schema |
| `table_name` | Store table name |
| `version` | Applied table schema version |
| `applied_at` | UTC timestamp of the last recorded upgrade |

Primary key: `(component, schema_name, table_name)`.

One metadata table serves all LiteBus store tables in the database. Each inbox or outbox table you configure gets its own row.

## Current Schema Versions

| Component | Version | Notes |
| --- | --- | --- |
| Inbox | **1** | Full column set including `trace_context`, terminal timestamps, operational history columns, required indexes, and optional insert notify trigger |
| Outbox | **1** | Full column set including `idempotency_key`, `trace_context`, terminal timestamps, operational history columns, required indexes, and optional insert notify trigger |

Constants: `PostgreSqlInboxSchema.CurrentSchemaVersion` and `PostgreSqlOutboxSchema.CurrentSchemaVersion`.

The Npgsql store implementations do not read `trace_context` yet. The column exists so future LiteBus releases can add tracing metadata without another immediate breaking DDL change.

### Indexes: ensure vs validate

`EnsureAsync` runs the idempotent `ensure_indexes` script after create so required indexes exist. `ValidateAsync` checks that the table exists, required columns for `CurrentSchemaVersion` are present, required indexes exist, and metadata (or inferred column shape) matches version **1**.

## API Reference

### Create and validate

| Method | Purpose |
| --- | --- |
| `GetCreateScript(options)` | Full rendered DDL for schema version 1, metadata table, indexes, and notify trigger |
| `EnsureAsync(dataSource, options, ct)` | Create schema version 1 and record metadata idempotently |
| `CreateIfNotExistsAsync(...)` | Alias for `EnsureAsync` kept for readability in tests |
| `ValidateAsync(dataSource, options, ct)` | Fail fast when the physical table, indexes, or metadata does not match the library |
| `SqlFiles` | Catalog of repository SQL file paths and descriptions |

### Exceptions

`PostgreSqlSchemaDriftException` is thrown by `ValidateAsync` and by startup validation. It includes:

- `Component` (`inbox` / `outbox`)
- `SchemaName`, `TableName`
- `ExpectedVersion`, `ActualVersion`
- `Details` (missing columns, missing table, version mismatch)

Treat this as a deployment blocker. Do not catch and ignore it in production startup.

## Multi-Instance and Microservice Safety

`EnsureAsync` is safe when many pods or services start at the same time.

1. **Initial create** uses `CREATE ... IF NOT EXISTS` for schemas, tables, and indexes.
2. **Advisory locks** ensure one connection creates the schema at a time per store table. Other instances wait until the table reaches the expected version or the wait timeout elapses.

Lock key format: `litebus:{component}:{schema}:{table}`.

Waiting instances poll the metadata table and physical column shape. They do not fail merely because another instance holds the lock.

### What to run from every pod vs one deploy job

| Operation | Safe from all pods | Recommended pattern |
| --- | --- | --- |
| First-time `EnsureAsync` | Yes | Opt-in host schema creation or startup call |
| `ValidateAsync` | Yes | Deploy check or startup when `ValidateSchemaCreationOnStartup = true` |

## Existing databases

LiteBus v6 does not upgrade pre-v6 store tables. Drop and recreate the inbox/outbox tables, or apply `GetCreateScript()` through your migration pipeline before deploying application code that expects schema version **1**.

## Registration Order With Background Services

Register storage and dispatchers before processor modules so dependencies resolve during module build:

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.UsePostgreSqlStorage(pg => pg.EnsureSchemaCreationOnStartup());
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor();
});

builder.Modules.AddOutboxModule(outbox =>
{
    outbox.UsePostgreSqlStorage(pg => pg.EnsureSchemaCreationOnStartup());
    outbox.UseEventOutboxDispatcher();
    outbox.EnableOutboxProcessor();
});
```

Schema initializers implement `IStartupTask` and run sequentially before processor loops. Register storage modules before inbox or outbox modules so schema ensure/validate completes first. See [Hosted services](Hosted-services.md).

## Entity Framework Core storage

LiteBus ships EF Core inbox and outbox stores for applications that already use `DbContext` and migrations. EF apps own all DDL; LiteBus does not register `PostgreSql*SchemaInitializer` for EF storage.

| Topic | PostgreSQL Npgsql store | EF Core store |
| --- | --- | --- |
| Schema ownership | Migration-owned SQL, `EnsureAsync`, or opt-in host bootstrap | Application EF migrations |
| Default table | `public.litebus_inbox_messages` / `public.litebus_outbox_messages` | Same defaults via `EfCoreInboxStoreOptions` / `EfCoreOutboxStoreOptions` |
| Column mapping | Canonical `.sql` files | `GetModelBuilderConfiguration()` on `InboxMessageEntity` / `OutboxMessageEntity` |
| Table schema version | Inbox **1** / outbox **1** | Align EF migrations with PostgreSQL v1 columns when sharing a database with Npgsql stores |

The built-in EF fluent configuration maps the same snake_case column names as the PostgreSQL scripts. Pass `EfCoreStorageProvider.PostgreSql` to `GetModelBuilderConfiguration()` when you want `payload` and optional `trace_context` mapped as `jsonb` on PostgreSQL; other providers use their own JSON column types (see [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md)).

When using EF Core storage, pass the same `SchemaName` and `TableName` to `EfCoreInboxStoreOptions` / `EfCoreOutboxStoreOptions` and to `GetModelBuilderConfiguration()` so lease SQL and migrations target the same table.

See [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md) and [Outbox Entity Framework Core Storage](Outbox-EntityFrameworkCore-Storage.md).

## Manual Deploy Job Example

For teams that want automatic DDL without running it from every pod:

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

await PostgreSqlInboxSchema.EnsureAsync(dataSource, inboxOptions);
await PostgreSqlOutboxSchema.EnsureAsync(dataSource, outboxOptions);

await PostgreSqlInboxSchema.ValidateAsync(dataSource, inboxOptions);
await PostgreSqlOutboxSchema.ValidateAsync(dataSource, outboxOptions);

Console.WriteLine("LiteBus PostgreSQL schema is ready.");
```

Run this once per deployment before rolling out application pods with `EnsureSchemaCreationOnStartup = false`.

## Flyway / Liquibase Workflow

1. Copy the `.sql` files from `PostgreSqlInboxSchema.SqlFiles` / `PostgreSqlOutboxSchema.SqlFiles` into your migration repository, or generate rendered scripts with `GetCreateScript`.
2. Record the LiteBus release and schema version **1** in your internal runbook.
3. Call `ValidateAsync` from a smoke test after migration.

Prefer copying the shipped `.sql` files verbatim. Edit only when DBAs require renames, tablespaces, or ownership clauses.

## Custom Stores

If you implement `IInboxStore` / `IOutboxStore` and your own storage, you own the schema entirely. LiteBus does not require the metadata table or `trace_context` column for custom stores. Match the envelope fields your implementation reads and writes.

## Future LiteBus Releases

When LiteBus changes the store table shape, expect a new major release with a fresh schema version and new create scripts. Apply the published `GetCreateScript()` output through your migration pipeline; LiteBus does not ship incremental upgrade scripts.

LiteBus will not auto-run destructive changes (drops, renames, narrowing type changes) from application pods.

## Related Docs

- [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox)
- [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox)
- [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services)
- [Dependency Graph](https://github.com/litenova/LiteBus/wiki/Dependency-Graph)
- [Migration Guide v5](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v5)

## Next

Read [Hosted services](Hosted-services.md) to run the background workers that drain these tables.
A query is a request to read state without changing it: fetch a product, list orders, stream a report. This page covers the query side of LiteBus: the two query contracts, the matching handlers, how to send a query, and the pipeline stages a query shares with commands. It is for a developer writing query handlers and assumes you have read the [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module).

A query follows two rules. It is handled by exactly one handler, and it has no side effects. The single-handler rule is enforced; mediation throws if zero or more than one handler is registered. The no-side-effects rule is a discipline you keep, and `IQuery<T>` documents that intent in the type. Name queries for the data they return: `GetProductByIdQuery`, `ListOpenOrdersQuery`, `SearchProductsQuery`.

## Query contracts

Every query returns a result. The contract you choose depends on whether the result is a single value or a stream.

### `IQuery<TResult>`

The standard query returns one awaitable result.

```csharp
public sealed record GetProductByIdQuery(Guid ProductId) : IQuery<ProductDto>;
```

### `IStreamQuery<TResult>`

A stream query returns `IAsyncEnumerable<TResult>`, yielding items as they are produced. Use it when the result set is large enough that materializing it all in memory is wasteful, for real-time feeds, or for server-driven paging.

```csharp
public sealed record SearchProductsQuery(string SearchTerm) : IStreamQuery<ProductDto>;
```

## Query handlers

There is one handler interface per query shape.

| Query | Handler interface | Method |
| --- | --- | --- |
| `IQuery<TResult>` | `IQueryHandler<TQuery, TResult>` | `Task<TResult> HandleAsync(TQuery, CancellationToken)` |
| `IStreamQuery<TResult>` | `IStreamQueryHandler<TQuery, TResult>` | `IAsyncEnumerable<TResult> StreamAsync(TQuery, CancellationToken)` |

```csharp
public sealed class GetProductByIdQueryHandler : IQueryHandler<GetProductByIdQuery, ProductDto>
{
    private readonly IProductRepository _repository;

    public GetProductByIdQueryHandler(IProductRepository repository) => _repository = repository;

    public async Task<ProductDto> HandleAsync(GetProductByIdQuery query, CancellationToken cancellationToken = default)
    {
        var product = await _repository.GetAsync(query.ProductId, cancellationToken);
        return new ProductDto(product.Id, product.Name, product.Price);
    }
}
```

A stream handler is an iterator. Mark the cancellation token with `[EnumeratorCancellation]` so the token the caller passes flows into the `await foreach`.

```csharp
public sealed class SearchProductsQueryHandler : IStreamQueryHandler<SearchProductsQuery, ProductDto>
{
    private readonly IProductRepository _repository;

    public SearchProductsQueryHandler(IProductRepository repository) => _repository = repository;

    public async IAsyncEnumerable<ProductDto> StreamAsync(
        SearchProductsQuery query,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        await foreach (var product in _repository.SearchAsync(query.SearchTerm, cancellationToken))
        {
            yield return new ProductDto(product.Id, product.Name, product.Price);
        }
    }
}
```

## Sending a query

Inject `IQueryMediator`. Call `QueryAsync` for a single result and `StreamAsync` to consume a stream.

```csharp
public interface IQueryMediator
{
    Task<TQueryResult> QueryAsync<TQueryResult>(IQuery<TQueryResult> query, QueryMediationSettings? settings = null, CancellationToken cancellationToken = default);
    IAsyncEnumerable<TQueryResult> StreamAsync<TQueryResult>(IStreamQuery<TQueryResult> query, QueryMediationSettings? settings = null, CancellationToken cancellationToken = default);
}
```

```csharp
[ApiController]
[Route("products")]
public class ProductsController : ControllerBase
{
    private readonly IQueryMediator _queryMediator;

    public ProductsController(IQueryMediator queryMediator) => _queryMediator = queryMediator;

    [HttpGet("{id}")]
    public async Task<ActionResult<ProductDto>> GetById(Guid id)
    {
        var product = await _queryMediator.QueryAsync(new GetProductByIdQuery(id));
        return Ok(product);
    }

    [HttpGet("search")]
    public IAsyncEnumerable<ProductDto> Search([FromQuery] string term)
    {
        return _queryMediator.StreamAsync(new SearchProductsQuery(term));
    }
}
```

Returning the `IAsyncEnumerable<T>` straight from the action lets ASP.NET Core serialize each item as it arrives, so the controller never holds the whole result set.

## The query pipeline

A query runs through the same stages as a command: pre-handlers, the single main handler, post-handlers, and error-handlers on failure. The interfaces are `IQueryPreHandler<TQuery>`, `IQueryPostHandler<TQuery, TResult>`, and `IQueryErrorHandler<TQuery>`, with the same method shapes as their command equivalents.

The most useful query-side pattern is read-through caching. A pre-handler checks the cache and, on a hit, aborts the pipeline with the cached value so the main handler never runs:

```csharp
public sealed class ProductCacheLookup : IQueryPreHandler<GetProductByIdQuery>
{
    private readonly IProductCache _cache;

    public ProductCacheLookup(IProductCache cache) => _cache = cache;

    public async Task PreHandleAsync(GetProductByIdQuery query, CancellationToken cancellationToken = default)
    {
        var cached = await _cache.TryGetAsync(query.ProductId, cancellationToken);
        if (cached is not null)
            AmbientExecutionContext.Current.Abort(cached); // short-circuit with the cached result
    }
}
```

`Abort(result)` ends mediation and returns the supplied value to the caller. How abort and the rest of the pipeline behave is on [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) and [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context).

## Shared features

These mechanics apply to commands, queries, and events. Each has a dedicated page:

- [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority): order pre- and post-handlers.
- [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering): select handlers per call.
- [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context): share state and abort with a result.
- [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch): handle a base query type for derived queries.
- [Generic Messages & Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers) and [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers): reusable query handlers and cross-cutting steps such as caching or timing.

## Best practices

- **No side effects.** A query handler reads. If it writes, it should be a command.
- **Return DTOs, not entities.** Shape the result for the consumer and keep domain types out of the read model.
- **Cache in pre/post-handlers.** Read the cache in a pre-handler and abort on a hit; populate it in a post-handler. The handler stays focused on the data source.
- **Stream large results.** Use `IStreamQuery<T>` so memory stays flat regardless of result size.

## Next

Read the [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module) for publish-subscribe, then [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) to understand the stages all three message types share.In-process mediation runs handlers in the current call. If the process crashes mid-handler, that work is lost. The inbox and outbox add durability: they persist a message to a store first, then a background processor executes or publishes it with at-least-once delivery, leases, retries, and idempotency.

:::info
The inbox and outbox are opt-in LiteBus. Plain `SendAsync`, `QueryAsync`, and `PublishAsync` stay fully in-process and do not touch a store.
:::

## In-process versus durable

| Path | API | Execution | Survives a crash |
| --- | --- | --- | --- |
| In-process command | `ICommandMediator.SendAsync` | Now, in the caller | No |
| Durable message (inbox) | `IInbox.AcceptAsync` | Later, by `PipelinedInboxProcessor` | Yes |
| In-process event | `IEventMediator.PublishAsync` | Now, in the caller | No |
| Durable message (outbox) | `IOutbox.EnqueueAsync` | Later, by `PipelinedOutboxProcessor` | Yes |

Durable APIs return a receipt that confirms storage, not a business result.

Commands with results (`ICommand<TResult>`) cannot be stored in the inbox; analyzer LB1004 reports that at compile time.

## The inbox: deferred execution

The inbox stores registered message types and replays them through `PipelinedInboxProcessor` and `IInboxDispatcher`. See [Inbox](Inbox.md).

| Layer | Package examples | Role |
| --- | --- | --- |
| Core | `LiteBus.Inbox` | `IInbox`, `IInboxProcessor`, contracts |
| Storage | `LiteBus.Inbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` | Store roles |
| Dispatch | `LiteBus.Inbox.Dispatch.InProcess`, `LiteBus.Inbox.Dispatch.Amqp`, `LiteBus.Inbox.Dispatch.InMemory` | `UseCommandInboxDispatcher`, `UseAmqpDispatch`, `UseInMemoryDispatch` |
| Ingress | `LiteBus.Inbox.Ingress.Amqp` | Broker to `IInbox.AcceptAsync` |

## The outbox: reliable publication

The outbox stores a message after a state change commits, then `PipelinedOutboxProcessor` publishes through `IOutboxDispatcher`. See [Outbox](Outbox.md).

| Layer | Package examples | Role |
| --- | --- | --- |
| Core | `LiteBus.Outbox` | `IOutbox`, `IOutboxProcessor` |
| Storage | `LiteBus.Outbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` | Store roles |
| Dispatch | `LiteBus.Outbox.Dispatch.InProcess`, `LiteBus.Outbox.Dispatch.Amqp`, `LiteBus.Outbox.Dispatch.InMemory` | `UseEventOutboxDispatcher`, `UseAmqpDispatch`, `UseInMemoryDispatch` |

## Delivery semantics

LiteBus durable messaging provides **at-least-once** execution and publication, not exactly-once side effects.

| Scenario | Risk | Mitigation |
| --- | --- | --- |
| Worker crash after handler runs, before terminal persist | Duplicate execution on lease reclaim | Idempotent handlers; `IdempotencyKey` on accept |
| Worker crash after broker publish, before outbox persist | Duplicate publication | Consumer deduplication; outbox idempotency key |
| Lease expiry during slow handler | Second worker dispatches same row | Heartbeat renewal; handler idempotency |
| Shutdown with `HonorShutdownTokenOnPersist = true` | Canceled terminal persist | Default `false`; document operator drain policy |
| In-memory / SQLite stores | Process-wide only | Not cross-process; tests and single-node dev |
| In-memory transport consumer | Requeue on handler throw | Documented in [Architecture](Architecture.md); not broker DLQ |

Processor pipelines are not atomic with external side effects by design. Combine inbox/outbox with application idempotency and broker deduplication headers where needed. Built-in idempotency middleware is deferred to [Roadmap](Roadmap.md).

## Durable contracts

Every durable message needs a stable contract name and version. Register explicitly on module builders, share through `ILiteBusBuilder.Contracts`, or use `[MessageContract]` with analyzer enforcement for production code.

## Composition checklist

A working durable path needs:

1. `AddInboxModule` / `AddOutboxModule` with contracts
2. `Use*Storage` inside the same builder
3. `UseCommandInboxDispatcher` / `UseEventOutboxDispatcher`, `UseAmqpDispatch`, or `UseInMemoryDispatch`
4. `EnableInboxProcessor` / `EnableOutboxProcessor` when the generic host should run loops

```mermaid
flowchart LR
    A[Application] -->|AcceptAsync or EnqueueAsync| B[(Store)]
    B --> C[Pipelined processor leases rows]
    C -->|inbox| D[IInboxDispatcher]
    C -->|outbox| E[IOutboxDispatcher]
    D -->|records result| B
    E -->|marks published| B
```

See [Dependency Graph](Dependency-Graph.md) for package boundaries.

## Next

Read [Inbox](Inbox.md) and [Outbox](Outbox.md).
LiteBus stays an in-process mediator for application-layer work. The command, query, and event APIs remain separate because they model different CQS concepts.

## v6 Reliability Platform (implemented)

v6 restructures durable messaging into orthogonal packages and completes neutral inbox/outbox naming.

### Core orchestration

- `IInbox.AcceptAsync` stores messages for later execution and returns `InboxReceipt<T>`.
- `IOutbox.EnqueueAsync` stores events for later publication and returns `OutboxReceipt<T>`.
- `ICommandMediator.SendAsync` always executes immediately in process.
- `IEventMediator.PublishAsync` always publishes to in-process handlers immediately.
- Core inbox and outbox modules register writers and processors only. Dispatchers are explicit.
- Processor background services validate that exactly one `IInboxDispatcher` or `IOutboxDispatcher` is registered.

### Storage adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Storage.PostgreSql` | Shared PostgreSQL schema helpers |
| `LiteBus.Storage.EntityFrameworkCore` | Shared EF Core relational leasing SQL and model helpers |
| `LiteBus.Inbox.Storage.PostgreSql` | Npgsql inbox store |
| `LiteBus.Outbox.Storage.PostgreSql` | Npgsql outbox store |
| `LiteBus.Inbox.Storage.EntityFrameworkCore` | EF Core inbox store ([docs](Inbox-EntityFrameworkCore-Storage.md)) |
| `LiteBus.Outbox.Storage.EntityFrameworkCore` | EF Core outbox store ([docs](Outbox-EntityFrameworkCore-Storage.md)) |
| `LiteBus.Inbox.Storage.InMemory` | In-memory inbox store for tests |
| `LiteBus.Outbox.Storage.InMemory` | In-memory outbox store for tests |

PostgreSQL schema helpers support migration-owned DDL (`GetCreateScript`), explicit bootstrap (`EnsureAsync`), opt-in host bootstrap (`EnableSchemaInitialization` plus `EnsureSchemaCreationOnStartup`), version metadata, advisory-locked creation, and `ValidateAsync` (after ensure on the host, or standalone in deploy jobs). EF Core stores use application migrations; see the EF storage docs linked above.

### Dispatch adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.InProcess` | Default inbox dispatcher through `ICommandMediator` |
| `LiteBus.Outbox.Dispatch.InProcess` | In-process outbox dispatcher through `IEventMediator` |
| `LiteBus.Inbox.Dispatch` | Shared transport inbox dispatcher and envelope mapping |
| `LiteBus.Inbox.Dispatch.Amqp` | `UseAmqpDispatch` |
| `LiteBus.Inbox.Dispatch.AzureServiceBus` | `UseAzureServiceBusDispatch` |
| `LiteBus.Inbox.Dispatch.Aws` | `UseAwsSqsDispatch` |
| `LiteBus.Inbox.Dispatch.Kafka` | `UseKafkaDispatch` |
| `LiteBus.Inbox.Dispatch.InMemory` | `UseInMemoryDispatch` |
| `LiteBus.Outbox.Dispatch` | Shared transport outbox dispatcher and envelope mapping |
| `LiteBus.Outbox.Dispatch.Amqp` | `UseAmqpDispatch` |
| `LiteBus.Outbox.Dispatch.AzureServiceBus` | `UseAzureServiceBusDispatch` |
| `LiteBus.Outbox.Dispatch.Aws` | `UseAwsSqsDispatch` |
| `LiteBus.Outbox.Dispatch.Kafka` | `UseKafkaDispatch` |
| `LiteBus.Outbox.Dispatch.InMemory` | `UseInMemoryDispatch` |

RabbitMQ and LavinMQ use the same AMQP 0.9.1 implementations through alias registration extensions.

### Transport platform (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Transport.Abstractions` | `IMessageTransport`, `IMessageConsumer`, `ITenantRoutingStrategy`, transport headers |
| `LiteBus.Transport` | Shared circuit breaker metrics and header value parsing |
| `LiteBus.Transport.Amqp` | RabbitMQ adapter |
| `LiteBus.Transport.AzureServiceBus` | Azure Service Bus adapter |
| `LiteBus.Transport.Aws` | Amazon SQS adapter |
| `LiteBus.Transport.Kafka` | Apache Kafka (Confluent) adapter |
| `LiteBus.Transport.InMemory` | Channel-based transport for tests and CI |
| `LiteBus.Inbox.Ingress` | Generic transport ingress into `IInbox` |

Broker dispatch packages (`*.Dispatch.Amqp`, `*.Dispatch.InMemory`) register the matching transport module with the shared dispatcher. Register one transport module per process.

### Ingress adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Ingress.Amqp` | `UseAmqpIngress` |
| `LiteBus.Inbox.Ingress.AzureServiceBus` | `UseAzureServiceBusIngress` |
| `LiteBus.Inbox.Ingress.Aws` | `UseAwsSqsIngress` |
| `LiteBus.Inbox.Ingress.Kafka` | `UseKafkaIngress` |
| `LiteBus.Inbox.Ingress.InMemory` | `UseInMemoryIngress` |
| `LiteBus.Inbox.Ingress` | Shared `TransportInboxIngressHandler` and `TransportInboxIngressConsumer` |
| `LiteBus.Transport.Amqp` | Shared connection, publish, and consume primitives |

### Developer tooling (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Analyzers` | Roslyn rules for duplicate handlers, query impurity, missing contracts, inbox misuse |

Analyzer rules include LB1001, LB1003, LB1004, LB1005, LB1007, LB1008, LB1009, LB1010, LB1011, LB1012, and LB1013 (duplicate command and query handlers, missing command and query handlers, query impurity, result commands in inbox, unsupported open generics, missing contract registration, orphan handler tags, duplicate handler names across assemblies, transactional outbox without a database context).

### Saga orchestration (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Saga.Abstractions` | `ISaga`, `ISagaStore`, `ISagaContext`, correlation identifiers |
| `LiteBus.Saga` | `EnableSagaSupport()`, `SagaProcessorHook`, in-memory store default |
| `LiteBus.Saga.Storage.PostgreSql` | PostgreSQL saga instance persistence |

Call `EnableSagaSupport()` on `InboxModuleBuilder` to register the inbox processor hook that loads and persists saga state around dispatch. Map saga state types to contract names in the optional configure callback. Use `UsePostgreSqlSagaStorage()` when PostgreSQL persistence is required.

### Payload encryption and tenant isolation (implemented)

- `IPayloadEncryptor` and `UsePayloadEncryption()` on inbox and outbox module builders encrypt payloads at rest while contract name and version stay plaintext.
- `ITenantRoutingStrategy` on transport dispatch adapters resolves destinations and processor lease filters from tenant metadata.
- `InboxOptions.TenantId`, `OutboxOptions.TenantId`, and processor `TenantId` scope lease queries in storage implementations.

## Domain Events and Unit of Work

LiteBus can publish POCO events, so domain models do not need a LiteBus dependency. The recommended pattern is documented in [Domain Events and Unit of Work](Domain-Events-and-Unit-of-Work): aggregates collect domain events, the application layer drains them near the transaction boundary, and `IOutbox.EnqueueAsync` stores cross-process notifications in the same database transaction as the state change.

Command handlers own state changes. Query handlers should not send commands, publish events, or write through repositories. Event handlers should be idempotent when retries or durability are part of the application.

## Idempotency

At-least-once processing requires duplicate-safe handlers. Applications supply `InboxOptions.IdempotencyKey` for acceptance-level deduplication. Event handlers that update projections or call external systems should use a similar local key.

The v5 `IIdempotentCommand` marker was removed. Idempotency keys belong in inbox options or application logic, not command type hierarchies.

## Future Work

These items extend the v6 reliability platform. Scope is CQRS infrastructure only; LiteBus does not ship consumer domain types, aggregates, or application-specific business LiteBus.

### v6 naming consistency

Shared packages follow `LiteBus.{Area}.{Technology}` (for example `LiteBus.Storage.PostgreSql`, `LiteBus.Transport.Amqp`). In-process mediator dispatch targets use `*.Dispatch.InProcess` (for example `LiteBus.Inbox.Dispatch.InProcess`, `LiteBus.Outbox.Dispatch.InProcess`). Inbox PostgreSQL and EF Core stores default to `litebus_inbox_messages` with primary key column `message_id`, aligned with outbox storage naming.

### Storage and persistence

- `LiteBus.Inbox.Storage.SqlServer` and `LiteBus.Outbox.Storage.SqlServer` with the same schema helper and migration-owned DDL model as PostgreSQL.
- Contract migration and payload upgrader hooks for evolving envelope contracts without breaking in-flight messages.
- Optional idempotency record store abstraction for handler-level deduplication beyond `InboxOptions.IdempotencyKey`.

### Dispatch and ingress

- `LiteBus.Inbox.Dispatch.InProcess` for event replay through `IEventMediator` when inbox envelopes target in-process event handlers.
- Webhook and gRPC outbox dispatch adapters for HTTP callbacks and RPC publication targets.
- HTTP webhook ingress adapter that writes accepted payloads to `IInbox`.

### Mediator pipeline (application layer hooks)

- `LiteBus.Validation` FluentValidation bridge for command and query pre-execution validation.
- `LiteBus.Authorization` pipeline behaviors for permission checks before handler execution.
- `LiteBus.Caching` for query result caching with explicit invalidation hooks.
- Ambient transaction and unit-of-work hook interfaces only (no ORM coupling; applications wire EF Core or other providers).

### Observability

- Additional OpenTelemetry activities on dispatch and ingress paths beyond the stable meters documented in [Architecture](Architecture).
- ASP.NET Core `IHealthCheck` adapter package (applications can map `IDiagnosticCheck` and `LiteBusHostManifest` today). Storage and broker probes remain application-owned via `AddDiagnosticCheck<T>()`.

### Developer experience

- Nested or guarded module registration on `IModuleRegistry` (for example `EnableOutboxProcessor` only when `AddOutboxModule` ran first, or inbox dispatch extensions that require inbox storage).
- Flat `ILiteBusBuilder` helpers (`RegisterFromAssembly`, `UsePostgreSqlInbox`, `UsePostgreSqlOutbox`) that bypass nested module builders. Deferred; apps install only the packages they need and call the matching `AddInboxModule` / `AddOutboxModule` extensions in order.
- Published `LiteBus.Testing` package with fake mediators, inbox/outbox test doubles, and assertion helpers.
- Source generators and AOT-friendly registration as an opt-in alternative to reflection-based discovery.
- Contract catalog CLI and JSON Schema export for envelope contract documentation and CI validation.
- Additional analyzers for processor enabled without a registered dispatcher and other registration guardrails.

## Compatibility

Reflection-based registration remains the default developer path. AOT and trimming work should stay opt-in and linker-friendly.

## Next

Read [Migration Guide v6](Migration-Guide-v6) to upgrade from v5, or [Contributing](Contributing) to help with future packages.
Handlers are plain classes with injected dependencies, so you unit test them by calling the handler method directly with mocked dependencies, and integration test the wired pipeline through a real service provider. This page covers both levels. It assumes you have read [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started).

## Unit Testing Handlers

Handlers are simple classes with dependencies, making them easy to unit test in isolation. You do not need the LiteBus infrastructure to test a handler's logic.

### Example: Unit Testing a Command Handler

Given a command handler that creates a product:

```csharp
public sealed class CreateProductCommandHandler : ICommandHandler<CreateProductCommand, Guid>
{
    private readonly IProductRepository _repository;

    public CreateProductCommandHandler(IProductRepository repository)
    {
        _repository = repository;
    }

    public async Task<Guid> HandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(command.Name))
        {
            throw new ValidationException("Product name is required.");
        }

        var product = new Product(command.Name);
        await _repository.SaveAsync(product, cancellationToken);
        return product.Id;
    }
}
```

You can test its logic using a mocking framework like Moq:

```csharp
[Fact]
public async Task CreateProductCommandHandler_WithValidName_ShouldAddProductToRepository()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    var handler = new CreateProductCommandHandler(mockRepository.Object);
    var command = new CreateProductCommand { Name = "Laptop" };

    // Act
    var productId = await handler.HandleAsync(command, CancellationToken.None);

    // Assert
    Assert.NotEqual(Guid.Empty, productId);
    mockRepository.Verify(r => r.SaveAsync(It.Is<Product>(p => p.Name == "Laptop"), It.IsAny<CancellationToken>()), Times.Once);
}

[Fact]
public async Task CreateProductCommandHandler_WithEmptyName_ShouldThrowValidationException()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    var handler = new CreateProductCommandHandler(mockRepository.Object);
    var command = new CreateProductCommand { Name = "" };

    // Act & Assert
    await Assert.ThrowsAsync<ValidationException>(() => handler.HandleAsync(command, CancellationToken.None));
}
```

This same approach applies to pre-handlers, post-handlers, and error handlers.

## Integration Testing the Full Pipeline

To test the entire mediation pipeline, including pre-handlers, the main handler, and post-handlers, you can use an in-memory test setup.

### Example: Integration Testing a Command Pipeline

Consider a pipeline with a validator (pre-handler) and a notifier (post-handler).

```csharp
public class CommandIntegrationTests
{
    private readonly IServiceProvider _serviceProvider;

    public CommandIntegrationTests()
    {
        var services = new ServiceCollection();

        // Register mock dependencies
        services.AddSingleton<IProductRepository, InMemoryProductRepository>();
        services.AddSingleton(new Mock<IEventMediator>().Object); // Mock for the post-handler

        // Configure LiteBus with all relevant handlers
        services.AddLiteBus(registry =>
        {
            registry.AddCommandModule(module =>
            {
                module.Register<CreateProductCommandValidator>(); // Pre-handler
                module.Register<CreateProductCommandHandler>();   // Main handler
                module.Register<ProductCreationNotifier>();     // Post-handler
            });
        });

        _serviceProvider = services.BuildServiceProvider();
    }

    [Fact]
    public async Task SendAsync_WithValidCommand_ShouldExecuteFullPipeline()
    {
        // Arrange
        var commandMediator = _serviceProvider.GetRequiredService<ICommandMediator>();
        var mockEventMediator = _serviceProvider.GetRequiredService<Mock<IEventMediator>>();
        var command = new CreateProductCommand { Name = "Test Product" };

        // Act
        var productId = await commandMediator.SendAsync(command);

        // Assert
        // 1. Check the result from the main handler
        Assert.NotEqual(Guid.Empty, productId);

        // 2. Verify the repository was called (by the main handler)
        var repository = _serviceProvider.GetRequiredService<IProductRepository>();
        var product = await repository.GetByIdAsync(productId);
        Assert.NotNull(product);

        // 3. Verify the notifier was called (by the post-handler)
        mockEventMediator.Verify(p => p.PublishAsync(It.IsAny<ProductCreatedEvent>(), null, It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

## Testing Code that Uses Mediators

When testing a class that depends on a mediator (e.g., a controller), you can mock the mediator interface to isolate the class from the LiteBus pipeline.

```csharp
[Fact]
public async Task ProductsController_Create_ShouldReturnCreatedResult()
{
    // Arrange
    var mockMediator = new Mock<ICommandMediator>();
    var command = new CreateProductCommand { Name = "New Gadget" };
    var expectedProductId = Guid.NewGuid();

    mockMediator
        .Setup(m => m.SendAsync(command, null, It.IsAny<CancellationToken>()))
        .ReturnsAsync(expectedProductId);

    var controller = new ProductsController(mockMediator.Object);

    // Act
    var result = await controller.Create(command);

    // Assert
    var createdResult = Assert.IsType<CreatedAtActionResult>(result.Result);
    Assert.Equal(expectedProductId, createdResult.RouteValues["id"]);
}
```

## Integration Testing with Open Generic Handlers

Open generic handlers can be verified in integration tests the same way as any other pipeline handler. The key is to register the open generic alongside concrete handlers and assert that it participates in the pipeline.

```csharp
public class OpenGenericHandlerIntegrationTests
{
    [Fact]
    public async Task OpenGenericPreHandler_ShouldExecuteForAllCommands()
    {
        // Arrange
        var executionLog = new List<string>();

        var services = new ServiceCollection();
        services.AddSingleton(executionLog);

        services.AddLiteBus(registry =>
        {
            registry.AddCommandModule(module =>
            {
                // Register the open generic
                module.Register(typeof(LoggingPreHandler<>));
                module.Register<CreateProductCommandHandler>();
                module.Register<UpdateStockLevelCommandHandler>();
            });
        });

        var provider = services.BuildServiceProvider();
        var mediator = provider.GetRequiredService<ICommandMediator>();

        // Act
        await mediator.SendAsync(new CreateProductCommand { Name = "Test" });
        await mediator.SendAsync(new UpdateStockLevelCommand { ProductId = Guid.NewGuid(), NewQuantity = 5 });

        // Assert: open generic ran for both commands
        executionLog.Should().Contain("PreHandle:CreateProductCommand");
        executionLog.Should().Contain("PreHandle:UpdateStockLevelCommand");
    }
}

// The open generic handler under test
public sealed class LoggingPreHandler<T> : ICommandPreHandler<T> where T : ICommand
{
    private readonly List<string> _log;
    public LoggingPreHandler(List<string> log) => _log = log;

    public Task PreHandleAsync(T message, CancellationToken cancellationToken = default)
    {
        _log.Add($"PreHandle:{typeof(T).Name}");
        return Task.CompletedTask;
    }
}
```

## Integration Testing with `WebApplicationFactory`

Each `AddLiteBus` call builds a fresh `IMessageRegistry` scoped to that module configuration, so `WebApplicationFactory` tests do not share handler registrations across factories in the same process. Register handlers inside `ConfigureTestServices` (or in the application under test) for each factory instance.

```csharp
public class AppWebApplicationFactory : WebApplicationFactory<Program>, IDisposable
{
    private SqliteConnection _connection = null!;

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        _connection = new SqliteConnection("Filename=:memory:");
        _connection.Open();

        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<DbContextOptions<AppDbContext>>();
            services.AddDbContextPool<AppDbContext>(options => options.UseSqlite(_connection));

            services.AddLiteBus(registry =>
            {
                registry.AddCommandModule(module => module.Register<SignUpUserCommandHandler>());
            });

            EnsureDatabaseCreated(services);
        });
    }

    public new void Dispose()
    {
        base.Dispose();
        _connection.Dispose();
    }
}
```

If you build a `MessageRegistry` manually in a test (not through `AddLiteBus`), create a new instance for each test case so handler and open-generic state do not leak across tests.

## Testing Durable Messaging

Inbox and outbox tests follow the same pattern: register the core module, InMemory or PostgreSQL storage, a dispatcher, then drive acceptance or enqueue followed by `ProcessPendingAsync` on the processor.

### Inbox processor test

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.Register<ProcessPaymentCommandHandler>());
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
    });
});

var inbox = provider.GetRequiredService<IInbox>();
await inbox.AcceptAsync(new ProcessPaymentCommand(orderId));

var processor = provider.GetRequiredService<IInboxProcessor>();
await processor.ProcessPendingAsync(CancellationToken.None);
```

### Outbox processor test

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddEventModule(e => e.Register<OrderSubmittedEventHandler>());
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
    });
});
```

When using `UseEventOutboxDispatcher`, the real event pipeline runs. Mock `IEventMediator` only when testing code outside the dispatch package.

### Registering all store roles manually

`LiteBus.Testing` exposes helpers that bind every inbox or outbox store role to one shared instance:

```csharp
var store = new InMemoryInboxStore();
services.AddInboxStoreRoles(store);
```

Use the same pattern with `AddOutboxStoreRoles` for outbox tests. Shared contract suites in `LiteBus.Storage.Testing` inherit `InboxStoreContractTests` and `OutboxStoreContractTests` to validate leasing, retry visibility, dead-letter, and lease reclaim across store implementations.

### Lease and retry simulation

InMemory stores honor processor lease duration through `TimeProvider`. Register a manual time provider to advance clocks without `Task.Delay`:

```csharp
services.AddSingleton<TimeProvider>(new ManualTimeProvider(DateTimeOffset.UtcNow));
```

See [Testing](Testing.md) for InMemory processor recipes and quick CI filters. For the complete integration test map (projects, Docker setup, scenario matrices), see [Integration Tests](Integration-Tests.md).

## PostgreSQL Integration Tests (Docker Required)

`LiteBus.Storage.PostgreSql.IntegrationTests` uses Testcontainers to start `postgres:16-alpine`. Docker must be running before you execute the full solution test suite.

```bash
dotnet test LiteBus.slnx
```

If Docker is not available, those four tests are reported as **skipped** with this message:

> PostgreSQL integration tests require Docker. Start Docker Desktop (or the Docker daemon) and run the tests again.

Start Docker Desktop on Windows or macOS, or confirm the Docker daemon is running on Linux, then rerun the tests. CI runs `docker info` before testing so agents fail fast when Docker is misconfigured.

To run unit tests only:

```bash
dotnet test LiteBus.slnx --filter "FullyQualifiedName!~PostgreSql"
```

## Best Practices

1.  **Unit Test Handlers in Isolation**: The majority of your business logic lives in handlers. Focus your testing efforts here with simple unit tests.
2.  **Use Mocks for Dependencies**: When unit testing a handler, mock its dependencies (repositories, services, etc.) so you test only the handler's logic.
3.  **Integration Test Key Pipelines**: Write a few integration tests for your most critical command/query pipelines to confirm that pre-handlers, main handlers, and post-handlers work together correctly.
4.  **Use an In-Memory Database**: For integration tests involving repositories, use an in-memory database provider (like EF Core's InMemory provider or a real database in a test container) so tests stay fast and isolated.
5.  **Durable messaging tests**: Use InMemory storage and `ProcessPendingAsync` for fast inbox/outbox processor tests; inherit shared store contract tests when validating custom stores.
6.  **`WebApplicationFactory` Tests**: Register LiteBus modules inside each factory's `ConfigureTestServices` so handler discovery uses that factory's own `IMessageRegistry` instance.

## Next

Read [Performance Considerations](https://github.com/litenova/LiteBus/wiki/Performance-Considerations) to tune hot paths, then [Best Practices](https://github.com/litenova/LiteBus/wiki/Best-Practices) for conventions that keep a LiteBus codebase maintainable.This page covers testing durable messaging in LiteBus v6: InMemory storage for fast unit tests, shared store contract harnesses, Testcontainers for PostgreSQL and AMQP integration tests, and the durable transport integration matrix.

For a full inventory of integration test projects, fixtures, scenarios, and CI filters, see [Integration Tests](Integration-Tests.md).
## InMemory Storage

The InMemory storage packages implement all store roles in one thread-safe class. They use `TimeProvider` for lease expiry simulation.

### Inbox unit test setup

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.Register<ProcessPaymentCommandHandler>());
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
    });
});
```

Resolve `IInbox`, call `AcceptAsync`, then resolve `IInboxProcessor` and call `ProcessPendingAsync` to execute the handler in the same test.

### Outbox unit test setup

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddEventModule(e => e.Register<OrderSubmittedEventHandler>());
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
    });
});
```

When using `UseEventOutboxDispatcher`, the real event pipeline runs. Mock `IEventMediator` only when testing code outside the dispatch package.

### Lease and retry behavior

InMemory stores honor `InboxProcessorOptions.LeaseDuration` and `OutboxProcessorOptions.LeaseDuration`. Advance time with a custom `TimeProvider` registered in DI to test lease reclaim and retry visibility without `Task.Delay`.

## Shared Store Contract Tests

`LiteBus.Storage.Testing` (`tests/LiteBus.Storage.Testing/`, `IsTestProject=false`) defines abstract `InboxStoreContractTests` and `OutboxStoreContractTests` suites.

## PostgreSQL Integration Tests

PostgreSQL storage integration tests use Testcontainers with `postgres:16-alpine`. v6 schema is version **1** only (create + validate; no upgrade scripts).

### Example registration

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<MyCommand>("my.command", 1);
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
    });
});
```

## AMQP Integration Tests

AMQP dispatch and ingress tests use Testcontainers with RabbitMQ and LavinMQ images. Wire-level ingress scenarios (including batch accept and the richest failure suite) live in `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` and `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests`.

## Durable Transport Integration Tests

`LiteBus.DurableTransport.IntegrationTests` is the unified broker matrix for InMemory, Kafka, AWS SQS, and Azure Service Bus (emulator plus optional live namespace). Registration-only cases and fast InMemory wire tests are tagged `TransportFast`. Kafka and LocalStack scenarios use `TransportDocker`. Azure emulator and optional live tests use `TransportAzure`.

### Ack policy (ingress)

`TransportInboxIngressConsumer` and `AmqpInboxConsumer` discard (do not requeue) when acceptance throws:

- `MessageContractNotRegisteredException`
- `InboxDispatchException` (missing or invalid transport headers)
- `InboxStorageException` (store capacity and persistence rejections)
- `InvalidOperationException`, `ArgumentException`, `FormatException`, `JsonException`

All other failures honor `RequeueOnFailure` (default `true`). Unit coverage: `LiteBus.Inbox.Ingress.UnitTests/TransportInboxIngressConsumerTests.cs`.

### CI filters

```bash
# Fast subset (no Docker)
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportFast"

# Kafka + LocalStack SQS (Docker required)
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportDocker"

# Azure Service Bus emulator + optional live overlay (Docker required for emulator)
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportAzure"
```

Optional live Azure tests additionally require `LITEBUS_TEST_AZURE_SERVICEBUS_CONNECTION_STRING` and `LITEBUS_TEST_AZURE_SERVICEBUS_QUEUE`.

### Ingress coverage matrix

| Scenario | InMemory | Kafka | AWS | Azure | AMQP |
|----------|:--------:|:-----:|:---:|:-----:|:----:|
| Happy-path E2E | yes | yes | yes | yes | yes (sibling project) |
| Unknown contract | yes | yes | yes | yes | yes |
| Invalid JSON | yes | yes | yes | yes | yes |
| Store full | yes | yes | yes | yes | yes |
| Duplicate MessageId | yes | yes | yes | — | yes (PG+AMQP) |
| Header edge cases | yes | — | — | — | unit |
| Requeue on/off | yes | — | yes | — | — |

### Dispatch coverage matrix

| Scenario | InMemory | Kafka | AWS | Azure | AMQP |
|----------|:--------:|:-----:|:---:|:-----:|:----:|
| Inbox E2E | yes | yes | yes | yes | yes (sibling) |
| Outbox E2E | yes | yes | yes | yes | yes (sibling) |
| Full header propagation (outbox) | yes | yes | yes | yes | yes |
| Contract-name route fallback | yes | yes | yes | yes | yes |
| Unreachable broker failure | — | yes | yes | — | transport IT |
| Circuit breaker open | — | yes | yes | — | unit |

### Project map

| Project | Role |
|---------|------|
| `LiteBus.DurableTransport.IntegrationTests` | Unified broker matrix |
| `LiteBus.DurableTransport.IntegrationTesting` | Shared messages, traits, `FlakyInbox`, polling helpers |
| `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` | AMQP ingress E2E, failures, batch accept |
| `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests` | AMQP inbox/outbox dispatch |
| `LiteBus.Transport.InMemory.IntegrationTests` | **Deprecated**; ported to `DurableTransport/InMemory/` |

## Next

See [Integration Tests](Integration-Tests.md) for the full project and scenario reference, [Cookbook and Scenarios](Cookbook-and-Scenarios.md), or [Migration Guide v6](Migration-Guide-v6.md).
Every message LiteBus mediates passes through the same four-stage pipeline: pre-handlers, one or more main handlers, post-handlers, and error-handlers on failure. This page explains the exact order each stage runs in, how global and specific handlers interleave, how errors propagate, how cancellation flows, and how a handler can short-circuit the pipeline. It is the reference behind the per-module pages and assumes you have read at least the [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module).

The pipeline is the same shape for commands, queries, and events. The difference is the main stage: a command or query has exactly one main handler, while an event has zero to many. Everything around the main stage behaves identically.

## The four stages

For a single message, mediation runs:

1. **Pre-handlers** validate, authorize, or prepare. Throwing here stops the pipeline before the main handler runs.
2. **Main handler** does the work. One handler for commands and queries; all matching handlers for events.
3. **Post-handlers** react to success. They receive the message and the result.
4. **Error-handlers** run only if any earlier stage threw. They receive the message, any partial result, and the exception.

```mermaid
flowchart LR
    A[Message sent] --> B[Pre-handlers]
    B --> C[Main handler]
    C --> D[Post-handlers]
    D --> E[Result returned]
    B -. throws .-> F[Error-handlers]
    C -. throws .-> F
    D -. throws .-> F
    F -. no error-handler .-> G[Exception rethrown]
```

## Global, specific, and the execution order

A handler can be registered against the concrete message type or against a base type or interface the message implements. LiteBus calls the first kind **direct** (specific) and the second **indirect** (global or polymorphic). Polymorphic dispatch is what makes a handler for `IEvent` or a base command run for every concrete message; see [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch).

The two kinds run in a deliberate order that forms an onion around the main handler:

| Stage | Order |
| --- | --- |
| Pre-handlers | Global (indirect) first, then specific (direct) |
| Main handler | The handler(s) for the message |
| Post-handlers | Specific (direct) first, then global (indirect) |
| Error-handlers | Global (indirect) first, then specific (direct) |

Within each group, handlers run in ascending `[HandlerPriority]` order (default priority is `0`). The pre/post asymmetry is intentional: a global pre-handler such as authentication runs before any message-specific check, and a global post-handler such as audit logging runs after the message-specific reactions have completed. Cross-cutting concerns wrap message-specific ones on both sides.

This ordering is implemented in `MessageContextExtensions`: pre-handlers iterate indirect then direct, post-handlers iterate direct then indirect, and error-handlers iterate indirect then direct.

## Commands and queries: the single-handler pipeline

A command or query must resolve to exactly one main handler. If more than one is registered, mediation throws `MultipleHandlerFoundException` before running anything. The flow for a result-returning message is:

```
RunAsyncPreHandlers(message)        // indirect pre, then direct pre
result = handler.HandleAsync(...)   // the one main handler
RunAsyncPostHandlers(message, result) // direct post, then indirect post
return result
```

A post-handler can replace the value the caller receives by setting `MessageResult` on the execution context. When a post-handler writes a non-null `MessageResult`, that value is returned instead of the handler's own result. This is how a post-handler can wrap or transform a result without the main handler knowing.

```csharp
public sealed class WrapInEnvelope : IQueryPostHandler<GetProductByIdQuery, ProductDto>
{
    public Task PostHandleAsync(GetProductByIdQuery query, ProductDto? result, CancellationToken ct = default)
    {
        AmbientExecutionContext.Current.MessageResult = new Envelope<ProductDto>(result);
        return Task.CompletedTask;
    }
}
```

## Events: the broadcast pipeline

An event runs pre-handlers, then all matching main handlers, then post-handlers, then error-handlers on failure. Main handlers are grouped by priority and executed according to the two concurrency switches on `EventMediationSettings.Execution`, covered on [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority) and the [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module).

If no main handler matches, the publish returns without running pre- or post-handlers. Set `EventMediationSettings.ThrowIfNoHandlerFound = true` to make a missing handler throw `NoHandlerFoundException` instead, which is useful in tests that assert a handler exists.

## Error propagation

When any stage throws an exception other than an abort, the main flow stops and error-handlers run. The rule for what happens next is simple:

- If at least one error-handler is registered for the message (direct or indirect), the error-handlers run. If none of them rethrows, the exception is considered handled and mediation completes. For result-returning commands and queries, the caller then receives whatever result was produced before the failure, which may be `null`.
- If no error-handler is registered, LiteBus rethrows the original exception with its stack trace preserved through `ExceptionDispatchInfo`.

This means an error-handler that observes a failure must rethrow, or it silently swallows the exception:

```csharp
public sealed class AuditFailure : ICommandErrorHandler<ProcessPaymentCommand>
{
    public Task HandleErrorAsync(ProcessPaymentCommand command, object? result, Exception exception, CancellationToken ct = default)
    {
        // record the failure...
        throw exception; // rethrow, or the caller sees success
    }
}
```

## Short-circuiting with Abort

Any handler in a command or query pipeline can stop mediation by calling `Abort` on the execution context. `Abort` throws an internal `LiteBusExecutionAbortedException` that the single-handler strategy catches and treats as a clean stop, not an error, so error-handlers do not run.

```csharp
// In a query pre-handler: return a cached value and skip the main handler.
AmbientExecutionContext.Current.Abort(cachedProduct);
```

The result rules for abort are:

- For a void command (`ICommand`), `Abort()` ends the pipeline with no result.
- For a result command or query, you must pass a value: `Abort(result)`. Aborting a result-returning message without a value throws `InvalidOperationException`, because the caller is owed a result.

Abort is a single-handler concept. In an event broadcast, the abort exception is treated like any other exception and routed to error-handlers, so do not use `Abort` to skip event handlers; filter them instead with [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering).

## Cancellation

Each handler method receives a `CancellationToken`. The token the caller passes to `SendAsync`, `QueryAsync`, or `PublishAsync` is the same token exposed on the execution context as `AmbientExecutionContext.Current.CancellationToken`, so a handler that does not take the token as a parameter can still observe it. Honor the token in any I/O or loop; LiteBus does not forcibly interrupt a running handler.

## Sharing state across stages

Handlers in one mediation share an execution context. Use `AmbientExecutionContext.Current.Items` to pass data from a pre-handler to the main handler or a post-handler, for example a timer started in a pre-handler and stopped in a post-handler. The context is covered in full on [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context).

## Next

Read [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context) to share state and override results, then [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority) to order handlers within a stage.
This page maps the exceptions and surprising behaviors LiteBus produces to their cause and fix. Each entry names the exception type, where it is thrown, why, and what to change. Use it as a lookup when a message fails to mediate or a registration throws at startup. The behaviors here are grounded in [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).

## NoHandlerFoundException

Message: `No handler found for message type '<Type>'`.

Thrown by the mediator when it cannot resolve a descriptor for the message: the message type, or a handler for it, was never registered. For events it is thrown only when `EventMediationSettings.ThrowIfNoHandlerFound` is `true`; otherwise a published event with no handler returns silently.

Fix:

- Register the handler's assembly: `module.RegisterFromAssembly(typeof(SomeHandler).Assembly)`, or register the handler explicitly.
- Confirm the message implements the right marker (`ICommand`, `IQuery<T>`, `IEvent`) for the module you registered.
- In `WebApplicationFactory` tests, register LiteBus modules inside each factory's `ConfigureTestServices` so handler discovery uses that factory's own `IMessageRegistry`. See [Testing LiteBus](https://github.com/litenova/LiteBus/wiki/Testing-LiteBus).

## MultipleHandlerFoundException

Message: `<Type> has <n> handlers registered.`

Thrown by the single-handler strategies for commands and queries when more than one main handler matches. Commands and queries must resolve to exactly one main handler. This is checked before any handler runs.

Fix:

- Remove the duplicate handler, or merge the two into one.
- Check you did not register the same assembly twice, or register a handler both explicitly and by assembly scan.
- If you intended fan-out to multiple handlers, the message should be an event, not a command or query. Events broadcast to all matching handlers. See [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module).

## UnsupportedOpenGenericHandlerException

Message: `Open generic handler type '<Type>' declares <n> generic parameters. LiteBus supports open generic handlers with exactly one generic parameter.`

Thrown at registration when an open generic handler declares more than one type parameter, such as `MyHandler<TCommand, TResult>`. LiteBus closes open generic handlers only when they have exactly one type parameter.

Fix:

- Reduce the handler to a single type parameter, for example `ICommandPreHandler<T>`.
- If you need the result type, read it inside the handler rather than as a second type parameter, or use a concrete handler. See [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers).

## LiteBusExecutionAbortedException

Thrown internally when a handler calls `AmbientExecutionContext.Current.Abort(...)`. In a command or query pipeline the single-handler strategy catches it and ends mediation cleanly, so you should not see it escape. You will see it escape if you call `Abort` inside an event pipeline, where the broadcast strategy treats it as an ordinary exception and routes it to error-handlers (which rethrow if none are registered).

Fix:

- Use `Abort` only in command and query pipelines, typically a pre-handler returning a cached result.
- To skip event handlers, filter them with tags or a predicate instead. See [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering).

## InvalidOperationException when aborting a result message

Thrown when you call `Abort()` without a value on a result-returning command or query. The caller is owed a result, so an abort must supply one.

Fix: pass the value, `Abort(result)`. For a void command (`ICommand`), `Abort()` with no argument is correct. See [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context).

## LB1004: Command with result scheduled to inbox

Diagnostic: `LB1004` (analyzer error) or runtime failure when `IInbox.AcceptAsync` is invoked with a command that implements `ICommand<TResult>`. The inbox discards handler results when it replays a message later, so only result-less `ICommand` types can be stored.

Fix: store a result-less command, and query for the outcome separately when a caller needs it. Reference `LiteBus.Analyzers` so LB1004 catches invalid inbox writes at compile time. See [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox) and [Analyzers](Analyzers.md).

## Swallowed exception: an error-handler that does not rethrow

Behavior, not an exception. When a stage throws and at least one error-handler is registered, the error-handlers run and the exception is considered handled unless one rethrows. An error-handler that only logs silently swallows the failure, and a result-returning caller then receives whatever partial result existed, possibly `null`.

Fix: rethrow from the error-handler (`throw exception;`) unless you intend to swallow. See [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline#error-propagation).

## Event handler did not run

Behavior. A published event ran no handler. Causes:

- No handler is registered for the event type, and `ThrowIfNoHandlerFound` is `false`, so the publish returned silently. Set it to `true` in tests to make this fail loudly.
- A tag or predicate filtered the handler out. Check the tags passed to `PublishAsync` against the handler's `[HandlerTag]`. See [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering).
- A pre-handler threw before the main handlers ran, so the broadcast stopped. Check error-handler behavior above.

## Handlers ran in an unexpected order

Behavior. Within a stage, handlers run in ascending `[HandlerPriority]` (default `0`). Across the onion, global pre-handlers run before specific ones and specific post-handlers run before global ones. For events, priority groups and within-group execution follow the concurrency switches on `EventMediationSettings.Execution`; parallel execution makes order non-deterministic.

Fix: set explicit priorities, or switch event execution to `Sequential`. See [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority).

## InvalidOperationException from inbox or outbox hosting

Thrown when the generic host builds `InboxProcessorBackgroundService` or `OutboxProcessorBackgroundService` and DI cannot resolve required dependencies. Common causes:

- `EnableInboxProcessor()` or `EnableOutboxProcessor()` is set but no `IInboxDispatcher` or `IOutboxDispatcher` is registered (`UseCommandInboxDispatcher`, `UseEventOutboxDispatcher`, or `UseAmqpDispatch`).
- Storage is missing (`UsePostgreSqlStorage`, `UseInMemoryStorage`, etc. inside the module builder).
- The core module was not registered.

Fix: register core module, storage, and dispatch before enabling processor background services. For PostgreSQL with `EnsureSchemaCreationOnStartup`, schema initialization runs before processor background services start. See [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services) and [Reliable Messaging](Reliable-Messaging.md).

## PostgreSQL integration tests reported as skipped

Behavior. `LiteBus.Storage.PostgreSql.IntegrationTests` uses Testcontainers and needs Docker. Without Docker the tests are skipped with a message saying so.

Fix: start Docker Desktop or the Docker daemon, then rerun `dotnet test LiteBus.slnx`. To run unit tests only: `dotnet test LiteBus.slnx --filter "FullyQualifiedName!~PostgreSql"`.

## Next

Read [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals) to understand how the registry links handlers and why these exceptions fire when they do.
# v6 breaking-change work batches

Parallel agent plan for the next LiteBus release. **No backward compatibility, no migration shims, no obsolete APIs.** Existing databases are not upgraded; all storage schemas reset to **version 1** with the final desired shape baked into that single version.

Use this document to spawn one agent per batch. Each batch lists **owned paths**, **forbidden paths**, **acceptance criteria**, and **dependencies**.

## Execution rules

1. **Do not add `[Obsolete]` shims.** Delete old APIs or replace them in place.
2. **Do not preserve upgrade scripts.** PostgreSQL inbox/outbox/saga ship **create + validate only** at schema version `1`.
3. **Do not dual-path behavior** (for example Legacy vs Pipelined, silent ignore vs throw). Pick one behavior.
4. **Tests and docs** for a batch are updated inside that batch unless the batch explicitly defers to Batch 14.
5. If two batches appear to need the same file, the **owner batch wins**; the other batch opens a blocker note and stops.

## Maintainer decisions (locked)

Resolved **2026-06-06**. Agents must implement these choices; do not re-open without updating this section.

| ID | Decision | Implementation |
|----|----------|----------------|
| **CR-03** | Configurable terminal persist cancellation; **default = A** | Add `InboxProcessorOptions.HonorShutdownTokenOnPersist` / outbox equivalent. Default `false`: pass `CancellationToken.None` to terminal `PersistAsync` (safer against duplicate dispatch; shutdown may block). When `true`: pass the shutdown/dispatch token (faster drain; document duplicate-dispatch risk). Batch 15 documents both modes. |
| **GPT-23** | **A — Abort transaction** | Transactional EF interceptors do not swallow duplicate `message_id` / `idempotency_key` conflicts. `SaveChanges` failure rolls back the business UoW. Batch 15 documents this explicitly. Provider upsert remains **Defer** (GPT-23b). |
| **GPT-31** | **A — Rename and own the model** | Replace `UseInProcessDispatcher()` with `UseCommandInboxDispatcher()` and `UseEventOutboxDispatcher()`. Delete generic in-process naming. Modules/types renamed to match command-inbox and event-outbox semantics. |
| **CR-14** | **B — Orchestration abstraction** | New `LiteBus.Orchestration.Abstractions` with axis-neutral `IProcessorEnvelopeHook`. `LiteBus.Saga` depends on orchestration, not inbox. Inbox provides an adapter that maps `InboxEnvelope` to the hook contract. Registration stays on `inbox.EnableSaga()` but wires orchestration hooks. |
| **CR-32** | **B — On-demand + analyzer-enforce** | Keep runtime `[MessageContract]` resolution in `GetContract`. Analyzers (Batch 09) push explicit `Contracts.Register` / `RegisterFromAssembly` in application code. Batch 15 documents both paths and when to prefer explicit registration. |
| **GPT-33** | **A — Keep domain names** | Keep `AcceptAsync` (inbox), `EnqueueAsync` (outbox), `ScheduleAsync` (both). Batch 15 adds glossary; no unified rename. |
| **CR-56** | **D — Config flag** | `LiteBusManagementOptions.FailHealthWhenNoProbes` default **`true`**. When `true` and manifest has zero probes, `GET /litebus/health` returns degraded/unhealthy. V6 sample sets `false` so local demos work without probes. Production templates document `true`. |

## Dependency overview

```mermaid
flowchart TB
  B00[Batch 00 Compat purge]
  B01[Batch 01 Schema v1 reset]
  B02[Batch 02 Processor core]
  B03[Batch 03 EF storage parity]
  B04[Batch 04 PostgreSQL store logic]
  B05[Batch 05 Public writer API]
  B06[Batch 06 Module and DI]
  B07[Batch 07 Mediation pipeline]
  B08[Batch 08 Transport ingress]
  B09[Batch 09 Analyzers]
  B10[Batch 10 Operations and hosting]
  B11[Batch 11 Saga axis]
  B12[Batch 12 Abstractions cleanup]
  B13[Batch 13 Package graph]
  B14[Batch 14 Tests conformance]
  B15[Batch 15 Docs samples]

  B00 --> B02
  B01 --> B03
  B01 --> B04
  B01 --> B14
  B02 --> B14
  B05 --> B14
  B06 --> B14
  B12 --> B06
  B11 --> B02
  B11 --> B12
```

Batches with **no incoming edges** can start immediately: **00, 01, 05, 06, 07, 08, 09, 10, 12, 13, 15**.

**Batch 11** should start after **Batch 12** defines hook/processor interfaces, or coordinate with **Batch 02** on `IProcessorEnvelopeHook` shape before processor hook ordering lands.

---

## Batch 00 — Compatibility and legacy purge

**Goal:** Remove every backward-compatibility surface, legacy code path, and silent mitigation. Breaking changes only.

### Owns

| Area | Paths |
|------|-------|
| Legacy processors | `src/LiteBus.Inbox/LegacySequentialInboxProcessor.cs`, `src/LiteBus.Outbox/LegacySequentialOutboxProcessor.cs` |
| Obsolete processor types | `src/LiteBus.Inbox/InboxProcessor.cs`, `src/LiteBus.Outbox/OutboxProcessor.cs` |
| Processor architecture enum | `src/LiteBus.Messaging.Abstractions/Processing/ProcessorArchitecture.cs` |
| Split store adapter | `SplitInboxProcessingStore` (grep and delete) |
| Obsolete `ModuleRegistryExtensions` | All `src/**/ModuleRegistryExtensions.cs` marked `[Obsolete]` — **delete files or delete obsolete methods entirely** |
| Factory legacy branch | `InboxProcessorFactory.cs`, `OutboxProcessorFactory.cs` — Pipelined only |
| Options | `InboxProcessorOptions.cs`, `OutboxProcessorOptions.cs` — remove `Architecture` property |
| Auto empty `MessageModule` | `src/LiteBus.Inbox/ModuleRegistryExtensions.cs`, `src/LiteBus.Commands/ModuleRegistryExtensions.cs`, similar — **throw** `LiteBusConfigurationException` when `MessageModule` missing |
| Dual persist | Removed with Legacy deletion |
| Benchmarks | `benchmarks/**` — remove Legacy benchmarks |
| Tests | Delete Legacy-specific tests; update any `ProcessorArchitecture.Legacy` references |

### Changes (required)

- Delete `ProcessorArchitecture` enum and all references. **Pipelined is the only processor.**
- Delete `InboxProcessor`, `OutboxProcessor`, `LegacySequential*` classes.
- Delete every top-level `AddInMemoryInboxStorage`, `AddPostgreSqlInboxStorage`, `AddInboxInProcessDispatcher`, `AddInboxAmqpIngress`, RabbitMQ/LavinMQ alias registrars, and outbox equivalents.
- Delete `SplitInboxProcessingStore`.
- Remove `InboxModuleBuilder.RegisterStorage(object)` / `RegisterDispatcher(object)` **public** surface if only used by deleted obsolete paths — replace with internal registration or keep as `internal`.
- Change duplicate storage/dispatcher registration on builders from `InvalidOperationException` to `LiteBusConfigurationException` for consistency.
- Remove silent `MessageModule` bootstrap — require explicit `AddMessageModule` or semantic module that registers handlers.

### Must not touch

- Schema SQL, store leasing logic (Batches 01, 03, 04)
- `ModuleRegistry` duplicate-type policy (Batch 06)
- Processor heartbeat / hook ordering fixes (Batch 02)

### Acceptance criteria

- Grep for `Obsolete`, `LegacySequential`, `ProcessorArchitecture`, `SplitInbox` under `src/` returns zero (except changelog/history if any).
- `dotnet build LiteBus.slnx` succeeds.
- Inbox/outbox unit tests pass without Legacy variants.

---

## Batch 01 — Storage schema v1 reset (all backends)

**Goal:** One canonical **schema version 1** per storage backend. No upgrade paths. Fresh DDL includes the full final column set.

### Canonical v1 column set (PostgreSQL inbox/outbox)

Design v1 `create.sql` to include **all** of the following in the initial create (no incremental migrations):

**Core (existing v5 shape):** `message_id`, `contract_name`, `contract_version`, `payload`, `created_at`, `visible_after`, `attempt_count`, `status`, `idempotency_key`, `lease_owner`, `lease_expires_at`, `last_error`, `correlation_id`, `causation_id`, `tenant_id`, `trace_context`, `completed_at` (inbox) / `published_at` (outbox).

**Operational (new in v1 — add now because we start fresh):** `last_attempted_at`, `first_failed_at`, `dead_lettered_at`, `last_lease_owner`, `error_type` (nullable text or smallint enum).

**Indexes (required on validate):** lease index, idempotency partial unique index, topic/contract index if applicable.

**Optional NOTIFY:** insert trigger for LISTEN/NOTIFY wake-up (if retained, document in schema remarks). Batch 04 fixes listener loop; trigger DDL lives here.

### Owns

| Backend | Paths |
|---------|-------|
| PostgreSQL shared | `src/LiteBus.Storage.PostgreSql/**` — simplify `PostgreSqlSchemaManager` to **create + validate only** (no upgrade loop) |
| PostgreSQL inbox | `src/LiteBus.Inbox.Storage.PostgreSql/Sql/**`, `PostgreSqlInboxSchema*.cs`, `PostgreSqlInboxSchemaScripts.cs` |
| PostgreSQL outbox | `src/LiteBus.Outbox.Storage.PostgreSql/Sql/**`, `PostgreSqlOutboxSchema*.cs`, `PostgreSqlOutboxSchemaScripts.cs` |
| PostgreSQL saga | `src/LiteBus.Saga.Storage.PostgreSql/Sql/**`, `PostgreSqlSagaSchema.cs` (already v1 — align metadata pattern) |
| EF Core shared | `src/LiteBus.Storage.EntityFrameworkCore/**` entity configurations |
| EF inbox | `src/LiteBus.Inbox.Storage.EntityFrameworkCore/**` model types |
| EF outbox | `src/LiteBus.Outbox.Storage.EntityFrameworkCore/**` model types |
| In-memory | `InMemoryInboxStoreOptions`, `InMemoryOutboxStore` — add options parity (capacity, clock) |

### Changes (required)

- Set `CurrentSchemaVersion = 1` on inbox, outbox, saga PostgreSQL schemas.
- **Delete** all `Sql/**/v2` … `v5` folders and `GetUpgradeScript` / `BuildUpgradeScript` public APIs.
- Collapse `PostgreSqlInboxSchemaScripts` / `PostgreSqlOutboxSchemaScripts` version column groups into a single v1 definition.
- Fix outbox `GetRequiredIndexNames` to require idempotency index (GPT finding 18).
- Remove legacy table name `command_inbox` / `command_id` compatibility — v1 uses `message_id` only.
- EF: replace incremental migrations with **one baseline** model matching PostgreSQL v1 columns.
- Update `docs/Architecture.md` retention section to reference v1 column names only.
- Remove all documentation references to schema versions 2–5.

### Must not touch

- Store **behavior** (leasing, persist, batch add logic) — Batches 03, 04
- `PostgreSqlInboxStore.cs` / `PostgreSqlOutboxStore.cs` C# query logic except schema constants imports
- Processor code

### Acceptance criteria

- Only `Sql/**/v1/` SQL remains for inbox/outbox/saga PostgreSQL.
- `PostgreSqlSchemaManager` has no multi-version upgrade loop.
- Schema validation fails when any required v1 column or index is missing.
- EF model snapshot matches PostgreSQL v1 column list.

---

## Batch 02 — Processor core correctness

**Goal:** Fix inbox/outbox processor pipeline bugs. Pipelined-only (after Batch 00).

### Owns

| Component | Paths |
|-----------|-------|
| Heartbeat | `src/LiteBus.Inbox/ProcessorLeaseHeartbeat.cs`, `src/LiteBus.Outbox/ProcessorLeaseHeartbeat.cs` |
| Envelope handlers | `InboxProcessorEnvelopeHandler.cs`, `OutboxProcessorEnvelopeHandler.cs` |
| Pipelined processors | `PipelinedInboxProcessor.cs`, `PipelinedOutboxProcessor.cs` |
| Factories | `InboxProcessorFactory.cs`, `OutboxProcessorFactory.cs` (Pipelined-only) |
| Background services | `InboxProcessorBackgroundService.cs`, `OutboxProcessorBackgroundService.cs` |
| Cleanup loops | `InboxCleanupBackgroundService.cs`, `OutboxCleanupBackgroundService.cs` |
| Abstractions (processing) | `IInboxStateWriter`, `IOutboxStateWriter`, `PersistAsync` **return type** — introduce `PersistResult` / per-message outcome |
| Options validation | `InboxProcessorFactory.ValidateOptions`, outbox equivalent |
| Hooks | `InboxProcessorHookRunner.cs`, orchestration `IProcessorEnvelopeHook` via inbox adapter (coordinate Batch 11) |
| Tests | `tests/LiteBus.Inbox.UnitTests/**`, `tests/LiteBus.Outbox.UnitTests/**` processor tests |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| P1 | AfterDispatch after dispatch | Run `AfterDispatch` **after successful `PersistAsync`**, or dead-letter on hook failure — **never retry handler** |
| P2 | Heartbeat ignores `RenewLeaseAsync == false` | Cancel dispatch via linked CTS; record lease-lost metric/log |
| P3 | Heartbeat first renewal delayed | Renew immediately on start; validate `LeaseHeartbeatInterval <= LeaseDuration / 2` |
| P4 | Terminal persist silent no-op | `PersistAsync` returns explicit outcome; processors log/metric on lease-lost persist |
| P5 | Scoped handlers from root provider | Create `IServiceScope` per message (or per pass) in background services / introduce `IMessageDispatchScopeFactory` |
| P6 | Cleanup swallows errors | Log + metric + optional backoff on retention failures |
| P7 | Outbox processor hooks missing | Outbox adapter for orchestration `IProcessorEnvelopeHook` (coordinate Batch 11) |
| P8 | `GetService(...)!` in factory | Throw `LiteBusConfigurationException` naming missing service |
| P9 | Cancellation leaves rows `Processing` (CR-04) | Document drain behavior; optional lease release on shutdown cancel |
| P10 | Unqueued leased rows on pipelined cancel (CR-05) | Drain channel or release leases in `finally` |
| P11 | `PersistAsync` cancellation (CR-03) | Add `HonorShutdownTokenOnPersist` (default `false` = `CancellationToken.None`). When `true`, pass shutdown token to terminal persist |

**Registry IDs:** CR-01–CR-09, CR-68, CR-74, GPT-08, GPT-10, GPT-11, GPT-12 (via Batch 00).

**Locked decision:** CR-03 — see [Maintainer decisions](#maintainer-decisions-locked).

### Must not touch

- Store implementations of `PersistAsync` (Batches 03, 04 implement new return type)
- Schema files (Batch 01)
- Transport / ingress (Batch 08)

### Acceptance criteria

- New unit tests: heartbeat lease-lost cancels work; AfterDispatch failure does not re-run dispatch; persist no-op increments metric.
- Scoped `DbContext` handler works in integration test host.
- `ValidateOptions` rejects bad heartbeat/lease ratio.
- `HonorShutdownTokenOnPersist` default `false` uses `CancellationToken.None`; when `true`, terminal persist receives shutdown token.

### Blocked by

- **Batch 00** (Legacy removal) before merging processor-only paths.
- **Batches 03, 04** can implement `PersistAsync` return type in parallel if interface is defined first in this batch's abstractions edits — **define interface here, implement in 03/04**.

---

## Batch 03 — EF Core storage behavior parity

**Goal:** EF Core inbox/outbox stores match PostgreSQL and in-memory semantics.

### Owns

| Path | Scope |
|------|-------|
| `src/LiteBus.Inbox.Storage.EntityFrameworkCore/EfCoreInboxStore.cs` | All methods |
| `src/LiteBus.Outbox.Storage.EntityFrameworkCore/EfCoreOutboxStore.cs` | All methods |
| `src/LiteBus.Storage.EntityFrameworkCore/Leasing/**` | All providers |
| `src/LiteBus.Storage.EntityFrameworkCore/EfCoreRelationalLeaseExecutor.cs` | |
| `LiteBusInboxSaveChangesInterceptor.cs`, `LiteBusOutboxSaveChangesInterceptor.cs` | |
| EF storage tests | `tests/LiteBus.Inbox.Storage.EntityFrameworkCore.*`, `tests/LiteBus.Outbox.Storage.EntityFrameworkCore.*`, `tests/LiteBus.Storage.EntityFrameworkCore/**` |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| E1 | EF leasing ignores `TenantId` | Pass tenant into lease SQL/executor; filter `tenant_id` |
| E2 | EF omits stale null-lease recovery | Add `staleCutoff` to lease executors; match PostgreSQL condition |
| E3 | EF batch add duplicate handling | Deduplicate by `Id` and `IdempotencyKey` within batch; check `DbSet.Local` |
| E4 | EF inbox reload after add vs outbox | Align both to same post-add reload policy |
| E5 | Interceptor idempotency conflicts (GPT-23) | **Abort transaction:** duplicates throw on `SaveChanges`; no silent idempotent accept on transactional path. Document in Batch 15 |
| E6 | `PersistAsync` return type | Implement Batch 02 contract |

**Locked decision:** GPT-23 — abort transaction; see [Maintainer decisions](#maintainer-decisions-locked).

### Must not touch

- SQL schema files (Batch 01 owns EF model shape)
- PostgreSQL native stores (Batch 04)
- `TransactionalInbox` / `TransactionalOutbox` public API shape (Batch 05)

### Acceptance criteria

- Provider parity tests: tenant scoping, stale null-lease recovery, batch idempotency — EF vs in-memory vs PostgreSQL.

### Blocked by

- **Batch 01** EF model columns must exist before store logic references new operational columns.

---

## Batch 04 — PostgreSQL and in-memory store logic

**Goal:** Fix native PostgreSQL and in-memory store correctness (not schema DDL).

### Owns

| Path | Scope |
|------|-------|
| `PostgreSqlInboxStore.cs`, `PostgreSqlOutboxStore.cs` | Leasing, persist, batch, timestamps |
| `PostgreSqlInboxWorkSignal.cs`, `PostgreSqlOutboxWorkSignal.cs` | LISTEN/NOTIFY |
| `PostgreSqlSagaStore.cs` | Connection ownership |
| `InMemoryInboxStore.cs`, `InMemoryOutboxStore.cs` | Parity fixes |
| `tests/LiteBus.Inbox.Storage.PostgreSql.*`, `tests/LiteBus.Outbox.Storage.PostgreSql.*` | Store tests |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| N1 | LISTEN/NOTIFY no `WaitAsync` loop | Dedicated background `connection.WaitAsync` loop per signal with reconnect |
| N2 | `PostgreSqlSagaStore` connection leak | `await using` connection per operation; never return bare `NpgsqlCommand` |
| N3 | Batch terminal timestamps use `NOW()` | Pass per-row timestamp arrays in batch `unnest` updates |
| N4 | `PersistAsync` silent zero-row | Return explicit outcome (Batch 02 contract) |
| N5 | In-memory tenant filtering | Match PostgreSQL tenant lease filter |
| N6 | In-memory stale null-lease | Match PostgreSQL recovery |
| N7 | LISTEN/NOTIFY integration test | Insert row → processor wakes without poll |

### Must not touch

- `Sql/**` DDL files (Batch 01)
- EF stores (Batch 03)

### Acceptance criteria

- Integration test proves NOTIFY wake-up.
- Saga store test under load does not exhaust connection pool.
- Batch persist uses envelope timestamps consistently.

### Blocked by

- **Batch 01** for final v1 trigger DDL if NOTIFY retained.

---

## Batch 05 — Public writer and transactional API

**Goal:** Consistent inbox/outbox public surface. Breaking API renames allowed.

### Owns

| Path | Scope |
|------|-------|
| `src/LiteBus.Inbox/Inbox.cs`, `IInbox.cs`, `IInboxScheduler.cs` | |
| `src/LiteBus.Outbox/Outbox.cs`, `IOutbox.cs`, `IOutboxScheduler.cs` | |
| `src/LiteBus.Inbox.Storage.EntityFrameworkCore/TransactionalInbox.cs` | |
| `src/LiteBus.Outbox.Storage.EntityFrameworkCore/TransactionalOutbox.cs` | |
| `ITransactionalInbox`, `ITransactionalOutbox` abstractions | |
| Payload encryption | `IPayloadEncryptor` usage on all paths |
| Samples | `samples/LiteBus.Samples.V6/**` |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| W1 | No `EnqueueBatchAsync` on outbox | Add `EnqueueBatchAsync` mirroring inbox |
| W2 | Transactional encryption skipped | Inject `IPayloadEncryptor?`; call `PayloadProtection.ProtectAsync` |
| W3 | Transactional API asymmetry | **One model:** scoped `ITransactionalInbox<TContext>` / `ITransactionalOutbox<TContext>` where `TContext : DbContext` — remove `object dbContext` |
| W4 | Generic vs runtime type inconsistency | **Policy: always `message.GetType()`** for contract lookup; document; fix `AcceptBatchAsync<T>` to match |
| W5 | Separate encryptor per axis | `IInboxPayloadProtector` / `IOutboxPayloadProtector` (or options types) — no shared singleton conflict |
| W6 | Transactional inbox batch/schedule | Add `AcceptBatchAsync` + `ScheduleAsync` to transactional surface |

### Must not touch

- EF store internals (Batch 03)
- Module registration (Batch 06)
- Processor hooks (Batch 02)

### Acceptance criteria

- Tests: normal and transactional paths produce identical encrypted payloads.
- Outbox batch API parity with inbox.
- No `object` parameters on transactional public APIs.

---

## Batch 06 — Module system and dependency injection

**Goal:** Composable modules with explicit failures and collection registrations.

### Owns

| Path | Scope |
|------|-------|
| `src/LiteBus.Runtime/Modules/ModuleRegistry.cs` | |
| `src/LiteBus.Runtime.Abstractions/**/DependencyDescriptor.cs` | |
| `src/LiteBus.Runtime.Extensions.Microsoft.DependencyInjection/**` | |
| `src/LiteBus.Runtime.Extensions.Autofac/**` | |
| Storage/dispatch/ingress modules | `IRequires<InboxModule>`, `IRequires<OutboxModule>` |
| `InboxModule.cs`, `OutboxModule.cs` | |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| M1 | Silent duplicate module registration | Throw `LiteBusConfigurationException` with module type and remediation |
| M2 | No multi-registration | Add `RegisterCollection` / metadata on `DependencyDescriptor` for `IEnumerable<T>` hooks, diagnostics |
| M3 | `DependencyDescriptor.Equals` ignores lifetime | Include lifetime in equality |
| M4 | Child modules lack `IRequires<>` | Storage, dispatch, ingress, saga children declare explicit requirements |
| M5 | Autofac `IServiceProvider` ordering | Pass `IComponentContext` adapter or register resolver before module build |
| M6 | Kitchen-sink `AddLiteBus` DI package | Split: minimal runtime DI vs `LiteBus.Extensions.All` meta-package |
| M7 | Parameterless `AddInboxModule()` succeeds without storage (CR-47) | Validate at module build when writer/processor features enabled |
| M8 | `MessageModule` order sensitivity (CR-36) | Document in exception when duplicate explicit registration attempted |

**Registry IDs:** GPT-06–07, GPT-28–30, CR-16, CR-36, CR-47, CR-94, CR-P11.

### Must not touch

- Store implementations
- Processor code
- Abstractions class moves (Batch 12)

### Acceptance criteria

- Registering two `MessageModule` throws with actionable message.
- Two `IProcessorEnvelopeHook` implementations resolve via `IEnumerable<>` (Batch 11).
- Autofac and Microsoft DI adapters both support collection registration.

### Blocked by

- **Batch 12** if moving types changes module references — prefer Batch 12 first or coordinate.

---

## Batch 07 — Mediation pipeline correctness

**Goal:** Fix messaging layer bugs and move implementations out of abstractions.

### Owns

| Path | Scope |
|------|-------|
| `src/LiteBus.Messaging.Abstractions/Extensions/MessageContextExtensions.cs` | `RunAsyncErrorHandlers` |
| `src/LiteBus.Messaging.Abstractions/MediationStrategies/SingleStreamHandlerMediationStrategy*.cs` | |
| `src/LiteBus.Messaging/**` | Destination for moved implementations |
| `src/LiteBus.Queries/**` | Stream query tests |
| `tests/LiteBus.MessageModule.*`, `tests/LiteBus.QueryModule.*` | |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| D1 | `RunAsyncErrorHandlers` wrong third arg to direct handlers | Pass `messageResult`, not `exceptionDispatchInfo` |
| D2 | Stream strategy ignores indirect handlers | Combine direct + indirect; enforce exactly one |
| D3 | Stream strategy no-handler throws LINQ exception | Throw `NoHandlerFoundException` |
| D4 | `AmbientExecutionContext.Current =` without restore | Use `AmbientExecutionContext.CreateScope` everywhere |
| D5 | Implementations in abstractions | Move `Single*MediationStrategy`, `ProcessorPassAccumulator`, `PayloadProtection` to `LiteBus.Messaging` |
| D6 | `MessageContractNotRegisteredException` weak message (CR-41) | Add `Contracts.Register` / `[MessageContract]` remediation text |
| D7 | `NoHandlerFoundException` weak message (CR-42) | Add `RegisterFromAssembly` / `Register<T>()` hint |
| D8 | `MultipleHandlerFoundException` (CR-43) | List handler implementation types in message |
| D9 | `MessageSerializationException` (CR-44) | Include contract name/version and operation |

**Registry IDs:** GPT-13–15, GPT-36 (stream no-handler), CR-17, CR-19, CR-20, CR-41–CR-44.

### Must not touch

- Inbox/outbox processors
- Module registration
- Analyzers (Batch 09)

### Acceptance criteria

- Stream query tests cover base-type handler, no-handler, indirect handler.
- `dotnet build` — abstractions package has no concrete strategy classes.
- Error handler tests assert consistent `messageResult` argument.

---

## Batch 08 — Transport and ingress

**Goal:** Reliable transport semantics and explicit composition.

### Owns

| Path | Scope |
|------|-------|
| `src/LiteBus.Inbox.Ingress.Amqp/AmqpInboxConsumer.cs` | Batch flush |
| `src/LiteBus.Inbox.Ingress.Amqp/AmqpInboxIngressModule.cs` | Remove transport bootstrap |
| `src/LiteBus.Inbox.Ingress/**` | |
| `src/LiteBus.Inbox.Dispatch/**` | |
| `src/LiteBus.Outbox.Dispatch/**` | |
| `src/LiteBus.Transport.InMemory/InMemoryConsumer.cs` | |
| `src/LiteBus.Transport.Amqp/**`, `Kafka`, `Aws`, `AzureServiceBus` | Resilience matrix |
| Ingress/dispatch tests | |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| T1 | AMQP batch holds until prefetch count | Add `BatchMaxWait`; flush on size **or** delay |
| T2 | In-memory consumer drops on handler throw | Catch and requeue by default; document semantics |
| T3 | Ingress bootstraps transport | Delete `RegisterTransportServicesIfMissing`; throw if `IMessageTransport` missing |
| T4 | Transport resilience inconsistent | Document capability matrix; implement minimum ack/nack/backoff per provider |
| T5 | No dispatch/ingress tracing | Add `ActivitySource` spans on publish/consume (stable names) |
| T6 | In-process dispatcher coupling (GPT-31) | Rename to `UseCommandInboxDispatcher()` / `UseEventOutboxDispatcher()`; `CommandInboxDispatchModule` / `EventOutboxDispatchModule`; delete `UseInProcessDispatcher` |
| T7 | `TransportHeaderMappingException` clarity (CR-45) | Include header name and publisher responsibility in message |
| T8 | `InProcessOutboxDispatcher` internal errors (CR-53) | Surface as `LiteBusDispatchException` with remediation |
| T9 | Kafka `NackAsync` no-op (GPT-40b) | Document in transport remarks; no fake rewind |
| T10 | Azure consumer stopped without recovery (GPT-40d) | Structured backoff/reconnect |
| T11 | SQS FIFO / visibility / DLQ gaps (GPT-40c) | **Defer** to Roadmap; document SQS limitations |

**Registry IDs:** GPT-16–17, GPT-31, GPT-40, CR-21, CR-45, CR-53, CR-61, CR-69–CR-71.

### Must not touch

- Schema (Batch 01)
- Processor core (Batch 02)
- OpenTelemetry registration package (Batch 10)

### Acceptance criteria

- AMQP batch test: low traffic still flushes within `BatchMaxWait`.
- In-memory test: handler throw does not lose message.
- Ingress without transport module fails at build with clear exception.

---

## Batch 09 — Roslyn analyzers

**Goal:** Fix analyzer bugs; add registration guardrails.

### Owns

`src/LiteBus.Analyzers/**` and `tests/LiteBus.Analyzers.Tests/**` only.

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| A1 | `MissingMessageContractRegistrationAnalyzer` `typeof(Foo)` | Handle `TypeOfExpressionSyntax` |
| A2 | `CommandWithResultScheduledToInboxAnalyzer` | Match `IInbox` interface, not name equality |
| A3 | `OrphanHandlerTagAnalyzer` too syntactic | Semantic analysis of `MediationSettings.Filters.Tags` |
| A4 | `LiteBusSymbols` duplicate `IEventMediator` | Clean list; add transactional/store impure types |
| A5 | New analyzer | Processor enabled without dispatcher; transactional outbox without interceptor |
| A6 | Transactional inbox without interceptor (CR-10, CR-75) | Mirror `TransactionalOutboxWithoutDbContextAnalyzer` for inbox |
| A7 | Closed generic contract registration (GPT-49) | Suggest exact `Contracts.Register<ClosedType>` in diagnostic |
| A10 | Explicit contract registration (CR-32) | Warn when durable message type lacks `Contracts.Register` / `RegisterFromAssembly` despite `[MessageContract]` attribute |
| A8 | `DuplicateHandlerAcrossAssembliesAnalyzer` (CR-72) | Add regression tests; verify cross-assembly coverage |
| A9 | Extend impure symbols (GPT-47b) | Add `ITransactionalInbox`, `IMessageTransport`, store interfaces |

**Registry IDs:** GPT-44–47, GPT-49, CR-10, CR-72, CR-73, CR-75.

### Must not touch

Runtime code except analyzer test fixtures.

### Acceptance criteria

- All analyzer tests pass with new golden cases.
- No false positive on `Contracts.Register(typeof(Foo), ...)`.

---

## Batch 10 — Operations, observability, and hosting

**Goal:** Production operator surface. No half-measures.

### Owns

| Path | Scope |
|------|-------|
| `src/LiteBus.Extensions.AspNetCore/**` | |
| `src/LiteBus.Inbox/InboxManager.cs`, `IInboxManager.cs` | |
| `src/LiteBus.Outbox/OutboxManager.cs`, `IOutboxManager.cs` | |
| `src/LiteBus.*.Extensions.OpenTelemetry/**` | |
| `src/LiteBus.Inbox/*Telemetry*.cs`, `Outbox/*Telemetry*.cs` | |
| New package | `LiteBus.Extensions.Diagnostics.HealthChecks` (or similar) |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| O1 | Bulk-only DLQ replay | `RequeueAsync(IReadOnlyList<Guid>)` on manager + HTTP |
| O2 | Purge deletes all on empty filter | Require `confirm=true` or minimum filter |
| O3 | No `IHealthCheck` adapter | Ship `AddHealthChecks().AddLiteBus(manifest)` |
| O4 | No shipped diagnostic probes | Reference probes: PostgreSQL schema, AMQP connectivity |
| O5 | AMQP meter not in transport OTel | `AddLiteBusAmqpMetrics()` or include in transport extension |
| O6 | Missing metrics | lease lost, persist rejected, dispatch duration histogram |
| O7 | Processor pause/drain via HTTP | Expose control endpoints (auth required) |
| O8 | Structured logging | `LoggerMessage` event IDs on processor, cleanup, ingress |
| O9 | Query by message ID + single message inspect (GPT-42) | `GET /messages/{id}` endpoints |
| O10 | Retention status + manual purge trigger (GPT-42, CR-65) | Operator retention endpoints |
| O11 | Schema version endpoint (GPT-42) | Expose store schema version on management API |
| O12 | Health JSON drops `DiagnosticResult.Data` (CR-55) | Include `data` dictionary in probe response |
| O13 | Empty probe list (CR-56) | `LiteBusManagementOptions.FailHealthWhenNoProbes` default `true`; sample host sets `false` |
| O14 | Reserved Azure/AWS/Kafka meters (CR-59) | Document placeholder meters; no fake instruments |
| O15 | Idempotency consumer helpers (GPT-38) | **Defer** to Roadmap; document recommended pattern in Batch 15 |

**Registry IDs:** GPT-34–35, GPT-37, GPT-41–43, GPT-42, CR-54–CR-67, CR-64–CR-65.

### Must not touch

- Store schema (Batch 01)
- Processor heartbeat logic (Batch 02) — only consume new metrics hooks

### Acceptance criteria

- Test project for `LiteBus.Extensions.AspNetCore` with `WebApplicationFactory`.
- Health check returns unhealthy when schema validation fails.
- Selective requeue HTTP test passes.
- `FailHealthWhenNoProbes = true` (default) returns degraded when manifest has zero probes; sample uses `false`.

---

## Batch 11 — Saga and orchestration abstraction

**Goal:** Decouple saga from inbox package via `LiteBus.Orchestration.Abstractions`. Breaking change allowed.

**Locked decision:** CR-14 Option B — see [Maintainer decisions](#maintainer-decisions-locked).

### Owns

| Path | Scope |
|------|-------|
| **New** | `src/LiteBus.Orchestration.Abstractions/**` — `IProcessorEnvelopeHook`, hook runner contracts |
| `src/LiteBus.Saga/**`, `src/LiteBus.Saga.Abstractions/**` | Saga depends on orchestration only |
| `src/LiteBus.Saga.Storage.PostgreSql/**` | Saga store + schema |
| `src/LiteBus.Inbox/**` | Inbox adapter: `InboxProcessorEnvelopeHookAdapter : IProcessorEnvelopeHook` (maps `InboxEnvelope`) |
| `InboxModuleBuilder` saga extensions | `EnableSaga()` registers saga hook via orchestration + inbox adapter |
| `docs/Dependency-Graph.md` | New package row (layer 1) |

### Changes (required)

- Add `LiteBus.Orchestration.Abstractions` (layer 1). `IProcessorEnvelopeHook` with `BeforeDispatchAsync` / `AfterDispatchAsync` using an orchestration-neutral envelope abstraction (or generic context), not `InboxEnvelope` on the public hook surface.
- Remove `LiteBus.Saga` → `Inbox.Abstractions` project reference. Saga implements `IProcessorEnvelopeHook` against orchestration types.
- Inbox core resolves `IEnumerable<IProcessorEnvelopeHook>` and invokes through inbox adapter that wraps `InboxEnvelope`.
- Delete `IInboxProcessorEnvelopeHook` from public inbox surface (or obsolete-not — **delete** per Batch 00 rules). Replace with orchestration hook + inbox adapter.
- Fix saga store after Batch 04 (`PostgreSqlSagaStore` connection ownership).
- Align saga PostgreSQL schema with Batch 01 metadata patterns.
- `outbox` symmetry: optional `OutboxProcessorEnvelopeHookAdapter` stub in Batch 02 if outbox hooks use same orchestration contract.

### Must not touch

- Hook ordering semantics (Batch 02 owns before/after persist order)
- Processor heartbeat / persist (Batch 02)

### Acceptance criteria

- `LiteBus.Saga.csproj` does not reference `Inbox.Abstractions` or `Inbox`.
- Saga E2E test with PostgreSQL store via `inbox.EnableSaga()`.
- Dependency graph lists orchestration layer and saga → orchestration edge.

### Blocked by

- **Batch 04** for saga store connection fix.
- Coordinate with **Batch 02** on adapter registration and `AfterDispatch` ordering.

---

## Batch 12 — Abstractions and interface segregation

**Goal:** Narrow interfaces; processors depend on lease + state writer only.

### Owns

| Path | Scope |
|------|-------|
| `src/LiteBus.Inbox.Abstractions/Store/**` | |
| `src/LiteBus.Outbox.Abstractions/Store/**` | |
| `src/LiteBus.Messaging.Abstractions/**` | Interface-only surfaces |
| Processor constructor dependencies | Coordinate with Batch 02 |

### Changes (required)

| ID | Finding | Fix |
|----|---------|-----|
| I1 | `IInboxProcessingStore` includes `AddAsync` | Processors depend on `IInboxLeaseStore` + `IInboxStateWriter` only; writers use `IInboxStore` |
| I2 | `IInboxOperationsStore` god-interface | Split query/purge/diagnostics if needed for manager DI |
| I3 | `IMessageRegistry` read/write combined | Optional `IMessageReader` / `IMessageWriter` split for tests |
| I4 | `InboxModuleBuilder` `object` slots | Typed `IInboxStorageModule` / `IInboxDispatcherModule` internal interfaces |
| I5 | Contract resolver (CR-32) | Keep on-demand `[MessageContract]` in `GetContract`; add optional `IMessageContractResolver` for declared-type override. Analyzers enforce explicit registration in app code |

**Locked decisions:** CR-32 — on-demand + analyzer-enforce; see [Maintainer decisions](#maintainer-decisions-locked).

### Must not touch

- Store implementations (Batches 03, 04 update registrations)
- Module registry (Batch 06)

### Acceptance criteria

- `PipelinedInboxProcessor` constructor does not reference `IInboxStore.AddAsync`.
- Abstractions packages contain no concrete classes (verify after Batch 07 moves).

---

## Batch 13 — Package graph and dependency cleanup

**Goal:** Align `.csproj` references with layer rules; update `docs/Dependency-Graph.md`.

### Owns

All `src/**/*.csproj`, `docs/Dependency-Graph.md`, `AGENTS.md` package table if needed.

### Changes (required)

- Remove unused `LiteBus.Runtime.Abstractions` from `Transport.Abstractions` if still unused.
- Remove unused `LiteBus.Inbox` from `Inbox.Ingress.Amqp`.
- Replace `LiteBus.Messaging` with `LiteBus.Messaging.Abstractions` in dispatch/ingress adapters where sufficient.
- Document all legitimate `Runtime.Abstractions` edges on abstractions packages.
- Remove redundant `Messaging.Abstractions` reference from `LiteBus.Events` if transitive.
- Add new packages from Batches 06, 10, and 11 (`LiteBus.Orchestration.Abstractions`) to dependency graph.
- Saga → `Orchestration.Abstractions` only; inbox → orchestration + adapter.

### Must not touch

Implementation logic except usings/namespace fixes from reference removal.

### Acceptance criteria

- Layer audit script or manual review: no unjustified upward references.
- `docs/Dependency-Graph.md` matches every project reference.

---

## Batch 14 — Test infrastructure and provider conformance

**Goal:** Published-quality test utilities and cross-provider conformance suite.

### Owns

| Path | Scope |
|------|-------|
| New | `src/LiteBus.Testing/` **shipping package** (move from `tests/LiteBus.Testing`) |
| `tests/LiteBus.Storage.Testing/**` | Export as public conformance bases |
| New tests | Manager, scheduler, pipelined outbox, NOTIFY, management endpoints |
| Fix | `PostgreSqlModuleRegistrationTests`, `PostgreSqlInboxIngressEndToEndTests` hosted service counts |

### Deliverables

- `FakeMessageTransport` with controllable ack/nack
- `RunInboxPassAsync` / `RunOutboxPassAsync` helpers
- `InboxStoreContractTests` / `OutboxStoreContractTests` as public NuGet API
- Provider matrix test class run against InMemory, PostgreSQL, EF (Npgsql, SqlServer, MySQL)
- Chaos fixtures: lease expiry mid-dispatch, broker disconnect
- `PipelinedOutboxProcessorTests` (CR-76), outbox bulk terminal persist tests (CR-77)
- `IInboxManager` / `IOutboxManager` tests (CR-83)
- `IInboxScheduler` / `IOutboxScheduler` tests (CR-84)
- Cleanup background service tests (CR-85)
- Transport dispatch E2E (`TransportInboxDispatcher`, `TransportOutboxDispatcher`) (CR-86)
- Ingress transport handler tests beyond mapper (CR-87)
- `LiteBus.Saga.Storage.PostgreSql` test project (CR-88)
- Observable gauge tests: queue depth, processor state, circuit breaker (CR-63, CR-90)
- `WebApplicationFactory` management endpoint tests (CR-67, CR-92)
- Azure/AWS/Kafka broker integration (CR-89) — **Defer** unless test containers added

**Registry IDs:** GPT-51–52, CR-09, CR-63, CR-76–CR-93, CR-95.

### Must not touch

Production code except `InternalsVisibleTo` for test package if needed.

### Acceptance criteria

- `LiteBus.Testing` package builds and is referenced by sample tests.
- Conformance tests fail when Batch 03/04 parity regresses.

### Blocked by

- **Batches 01–05, 10** for behaviors under test.

---

## Batch 15 — Documentation and samples purge

**Goal:** Single v6 story. No v5 API references.

### Owns

`docs/**`, `README.md`, `samples/**`, `AGENTS.md` (registration examples only).

### Changes (required)

- **Delete or rewrite** `docs/LiteBus-Cheat-Sheet.md` (v5 content).
- Rewrite `docs/Outbox.md`, `docs/Hosted-services.md` to nested builder pattern only.
- Add `docs/Inbox.md` counterpart to outbox guide.
- Remove all `AddInMemoryInboxStorage` flat registration examples.
- Document at-least-once semantics, idempotency requirements, lease-loss behavior.
- Document schema v1 reset (**no upgrade path** — drop and recreate).
- Update `Migration-Guide-v6.md` to state this release is **greenfield**; remove incremental schema migration promises.
- Fix `docs/Command-Inbox.md` redirect — local inbox guide.
- Align `Getting-Started.md` with `ILiteBusBuilder` and durable messaging.
- Update V6 sample to use `ILiteBusBuilder`, selective packages, health checks.
- Audit `docs/Migrating-from-MediatR.md`, `docs/Architecture-Decisions.md` (CR-97, CR-98).
- Document three entry-point naming schemes (CR-39).
- Document `IInbox` vs `IInboxScheduler` injection choice (CR-29).
- Glossary for `AcceptAsync` vs `EnqueueAsync` vs `ScheduleAsync` (GPT-33 — keep domain names).
- Document `HonorShutdownTokenOnPersist` default and trade-offs (CR-03).
- Document transactional EF duplicate behavior: aborts UoW (GPT-23).
- Document `FailHealthWhenNoProbes` default `true`; samples use `false` (CR-56).
- Document `UseCommandInboxDispatcher` / `UseEventOutboxDispatcher` (GPT-31).
- Document orchestration hooks and saga composition via `inbox.EnableSaga()` (CR-14).
- Document aggregate OTel package removal (CR-57).
- Document encryption key rotation as application responsibility (CR-C04).
- Document delivery semantics: at-least-once, crash windows, idempotency (GPT-21, GPT-C01, CR-13).
- Document in-memory transport vs broker semantics (CR-34, GPT-17).
- Document deferred capabilities with explicit "not shipped" list (GPT-38, GPT-39, GPT-C02–C14).
- OpenTelemetry ops examples: dashboards/alerts (GPT-C15).
- Instrument stability contract for public telemetry constants (CR-96).

**Registry IDs:** All rows with Status **Document** or **Decided** in the complete findings registry.

### Must not touch

`src/` implementation (doc-only batch).

### Acceptance criteria

- Grep docs for `AddAsync`, `IEventPublisher`, `AddPostgreSqlInboxStorage`, `AddOutboxAmqpDispatcher` returns zero.
- Every `Use*` extension documents its NuGet package.

---

## Complete findings registry

Every item from the **Cursor architectural review** (CR-nnn) and **GPT 5.5 review** (GPT-nnn). Nothing is dropped. Status values:

| Status | Meaning |
|--------|---------|
| **Assigned** | Owned by a batch with a concrete action |
| **Document** | No code change; document behavior or decision in Batch 15 |
| **Decided** | Locked in [Maintainer decisions](#maintainer-decisions-locked); implement as specified |
| **Defer** | Explicitly out of scope for this release (Roadmap) |

### Correctness

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-01 | GPT | PostgreSQL `LISTEN/NOTIFY` work signals never call `WaitAsync`; notifications not delivered on idle connection | 04 | Assigned | Dedicated listener loop + reconnect |
| GPT-02 | GPT | EF Core leasing ignores `TenantId` / `OutboxProcessorOptions.TenantId` | 03 | Assigned | Tenant filter in lease SQL/executor |
| GPT-03 | GPT | EF Core leasing omits stale in-flight recovery when `lease_expires_at IS NULL` | 03 | Assigned | Add `staleCutoff` to EF lease paths |
| GPT-04 | GPT | `PostgreSqlSagaStore` leaks connections via `CreateCommandAsync` | 04 | Assigned | `await using` connection per operation |
| GPT-05 | GPT | `TransactionalInbox` / `TransactionalOutbox` skip payload encryption | 05 | Assigned | `PayloadProtection.ProtectAsync` on transactional paths |
| GPT-06 | GPT | `ModuleRegistry.Register` silently drops duplicate module type registrations | 06 | Assigned | Throw `LiteBusConfigurationException` |
| GPT-07 | GPT | DI adapters forbid multi-registration; `IEnumerable<IProcessorEnvelopeHook>` expected | 06, 11 | Assigned | `RegisterCollection` / descriptor metadata |
| GPT-08 | GPT | Background processors resolve scoped handlers from root `IServiceProvider` | 02 | Assigned | Per-message or per-pass `IServiceScope` |
| GPT-09 | GPT | EF `AddBatchAsync` fails on duplicates within same batch / `DbSet.Local` gaps | 03 | Assigned | Batch dedupe by `Id` + `IdempotencyKey` |
| GPT-10 | GPT | Terminal `PersistAsync` ignores zero-row updates (lease lost) | 02, 03, 04 | Assigned | `PersistResult` + log/metric |
| GPT-11 | GPT | Processor heartbeat ignores `RenewLeaseAsync == false` | 02 | Assigned | Cancel work; lease-lost event |
| GPT-12 | GPT | Legacy processors persist every update twice (loop + `finally`) | 00 | Assigned | Delete Legacy processors |
| GPT-13 | GPT | `RunAsyncErrorHandlers` passes `exceptionDispatchInfo` as third arg to direct handlers | 07 | Assigned | Pass `messageResult` consistently |
| GPT-14 | GPT | `SingleStreamHandlerMediationStrategy` ignores indirect handlers; broken no-handler | 07 | Assigned | Combine handlers; `NoHandlerFoundException` |
| GPT-15 | GPT | Stream strategy mutates `AmbientExecutionContext.Current` without restore | 07 | Assigned | `AmbientExecutionContext.CreateScope` |
| GPT-16 | GPT | AMQP batch ingress holds until `PrefetchCount`; low traffic never flushes | 08 | Assigned | `BatchMaxWait` timer flush |
| GPT-17 | GPT | `InMemoryConsumer` drops messages when handler throws | 08 | Assigned | Catch and requeue; document semantics |
| GPT-18 | GPT | PostgreSQL outbox schema validation omits idempotency index | 01 | Assigned | Add to `GetRequiredIndexNames` |
| GPT-19 | GPT | PostgreSQL batch terminal timestamps use `NOW()` not envelope timestamps | 04 | Assigned | Per-row timestamps in batch `unnest` |
| GPT-20 | GPT | Public outbox batch API missing (`IOutboxStore.AddBatchAsync` exists) | 05 | Assigned | `EnqueueBatchAsync` on `IOutbox` |
| CR-01 | Cursor | `AfterDispatch` hook failure after successful dispatch schedules retry (duplicate handler) | 02 | Assigned | Hooks after persist or dead-letter on hook failure |
| CR-02 | Cursor | Heartbeat first renewal delayed; no `LeaseHeartbeatInterval < LeaseDuration` validation | 02 | Assigned | Immediate renewal; options validation |
| CR-03 | Cursor | `PersistAsync` uses `CancellationToken.None`; shutdown cannot abort terminal write | 02 | Decided | `HonorShutdownTokenOnPersist` option; default `false` (`None`) |
| CR-04 | Cursor | `OperationCanceledException` leaves envelope in `Processing` until lease expiry | 02, 15 | Document | Document graceful shutdown / drain semantics |
| CR-05 | Cursor | Pipelined pass cancellation: unqueued leased rows stay in-flight | 02 | Assigned | Drain channel on cancel or persist lease release |
| CR-06 | Cursor | Partial concurrent persist race: two workers can dispatch same message after reclaim | 02, 04 | Assigned | Heartbeat lease-lost cancel + persist outcome metric |
| CR-07 | Cursor | `InboxProcessorFactory` / `OutboxProcessorFactory` null-forgiving `GetService` | 02 | Assigned | `LiteBusConfigurationException` with remediation |
| CR-08 | Cursor | Retention cleanup loops swallow all non-cancellation errors | 02 | Assigned | Log + metric + backoff |
| CR-09 | Cursor | Integration tests out of sync (hosted service count, exception type on duplicate dispatcher) | 14 | Assigned | Fix `PostgreSqlModuleRegistrationTests`, ingress E2E |
| CR-10 | Cursor | `TransactionalOutboxWithoutDbContextAnalyzer` exists; no inbox equivalent | 09 | Assigned | Add transactional inbox analyzer (Batch 09 A5 extension) |

### Transactional guarantees and storage semantics

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-21 | GPT | Transactional outbox is at-least-once after lease; not exactly-once | 15 | Document | Document crash window between publish and mark-published |
| GPT-21b | GPT | Recommend duplicate detection headers and consumer idempotency helpers | 10, 15 | Defer | Idempotency middleware is Roadmap; document headers in Batch 15 |
| GPT-22 | GPT | Transactional inbox/outbox API shape inconsistent (`DbContext` ctor vs per-call `object`) | 05 | Assigned | Unified `ITransactionalInbox<TContext>` / `ITransactionalOutbox<TContext>` |
| GPT-23 | GPT | EF interceptors do not handle idempotency conflicts idempotently; whole transaction rolls back | 03, 15 | Decided | Abort transaction; document in Batch 15 |
| GPT-23b | GPT | Provider-specific upsert for true idempotent transactional insert | — | Defer | Roadmap; note in Batch 15 as known limitation |
| CR-11 | Cursor | Default `EfCoreInboxStore` / `EfCoreOutboxStore` commit immediately unless transactional setup | 15 | Document | Document explicit `EnableSaveChangesInterceptor` requirement |
| CR-12 | Cursor | `IInboxStore` remarks imply caller-owned transaction boundary; not enforced | 15 | Document | Clarify in abstractions XML + Architecture.md |
| CR-13 | Cursor | Processor pipeline never atomic with external side effects (by design) | 15 | Document | At-least-once semantics, idempotent handlers |

### Architecture and design

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-24 | GPT | `IInboxProcessingStore` / `IOutboxProcessingStore` too broad (includes `AddAsync`) | 12 | Assigned | Processors use lease + state writer only |
| GPT-25 | GPT | Store implementations are god-objects implementing all roles | 12 | Assigned | Expose narrow role interfaces; inject minimal deps |
| GPT-26 | GPT | Single global `IPayloadEncryptor` shared by inbox and outbox modules | 05 | Assigned | Axis-specific protector types or options |
| GPT-27 | GPT | Concrete infrastructure leaks into transactional APIs (`object dbContext`, raw Npgsql types) | 05, 12 | Assigned | Strongly typed `TContext : DbContext`; PG-specific adapters in storage packages |
| GPT-27b | GPT | `PostgreSqlOutboxStore.UseExistingConnection` / `EfCoreOutboxStore.UseExistingDbContext` surface raw SDK types | 12 | Document | Acceptable in layer-4 adapters; document in Dependency-Graph |
| GPT-28 | GPT | Child modules use marker contexts not `IRequires<InboxModule>` | 06 | Assigned | Declare explicit module requirements |
| GPT-29 | GPT | `DependencyDescriptor.Equals` ignores lifetime | 06 | Assigned | Include lifetime in equality |
| GPT-30 | GPT | Autofac adapter assumes `IServiceProvider` registered before factory invocation | 06 | Assigned | `IComponentContext` adapter or early resolver registration |
| GPT-31 | GPT | In-process dispatchers hardcode `ICommandMediator` / `IEventMediator` | 08 | Decided | `UseCommandInboxDispatcher` / `UseEventOutboxDispatcher` |
| CR-14 | Cursor | Saga axis hard-coupled to Inbox (`IInboxProcessorEnvelopeHook`, package refs) | 11 | Decided | `LiteBus.Orchestration.Abstractions` + inbox adapter |
| CR-15 | Cursor | `Saga.Abstractions` references `Commands.Abstractions` (cross-axis) | 11, 15 | Document | Document command-centric saga model or decouple |
| CR-16 | Cursor | Layer-5 `Runtime.Extensions.Microsoft.DI` references all semantic cores | 06 | Assigned | Split minimal vs aggregate meta-package |
| CR-17 | Cursor | `Messaging.Abstractions` contains concrete strategies, `PayloadProtection`, accumulators | 07, 12 | Assigned | Move to `LiteBus.Messaging` |
| CR-18 | Cursor | `InboxModuleBuilder` / `OutboxModuleBuilder` embed concrete `MessageContractBuilder` | 12 | Document | Documented pattern; optional factory abstraction |
| CR-19 | Cursor | `HandleContextData` concrete class in `Messaging.Abstractions` | 07, 12 | Assigned | Move to Messaging core or split interface-only |
| CR-20 | Cursor | `ActualTypeOrFirstAssignableTypeMessageResolveStrategy` in abstractions | 07 | Assigned | Move to Messaging core |
| CR-21 | Cursor | Ingress bootstraps `AmqpTransportModule` when transport missing | 08 | Assigned | Delete `RegisterTransportServicesIfMissing`; fail loud |
| CR-22 | Cursor | Unused csproj refs (`Transport.Abstractions`→Runtime, `Inbox.Ingress.Amqp`→Inbox) | 13 | Assigned | Remove or justify in Dependency-Graph |
| CR-23 | Cursor | Dispatch/ingress reference `LiteBus.Messaging` but only use Abstractions | 13 | Assigned | Trim to `Messaging.Abstractions` where compile allows |
| CR-24 | Cursor | `LiteBus.Events` redundant `Messaging.Abstractions` reference | 13 | Assigned | Remove duplicate reference |
| CR-25 | Cursor | `Dependency-Graph.md` understates `Runtime.Abstractions` edges | 13, 15 | Assigned | Update graph to match all csproj refs |
| CR-26 | Cursor | Only inbox/outbox are `ICompositeModule`; transport is standalone | 15 | Document | Document composition model |
| CR-27 | Cursor | Saga integrates via inbox builder, not composite root | 11 | Assigned | Same as CR-14 |
| CR-28 | Cursor | `IMessageRegistry` combines `IMessageWriter` + `IMessageReader` | 12 | Assigned | Optional split for tests |
| CR-29 | Cursor | `IInbox` + `IInboxScheduler` dual registration from same instance | 15 | Document | Explain which to inject when |
| CR-30 | Cursor | Contract registry shared across `MessageModule`, inbox, outbox, `LiteBusBuilder` | 12, 15 | Document | Document `GetOrCreateContext` ownership |
| CR-31 | Cursor | Three contract registration paths (builder, module, attribute) | 09, 12, 15 | Assigned | Analyzer warnings + Architecture.md decision tree |
| CR-32 | Cursor | `GetContract` on-demand attribute resolution bypasses explicit registration | 12, 09 | Decided | Keep on-demand; analyzers enforce explicit registration in apps |
| CR-33 | Cursor | Open generic handlers supported; open generic contracts forbidden | 15 | Document | Document closed-type registration requirement |
| CR-34 | Cursor | In-memory/SQLite locking is process-wide; not cross-process | 15 | Document | Document test-only limitation |
| CR-35 | Cursor | `SplitOutboxProcessingStore` missing (inbox-only obsolete adapter) | 00 | Assigned | Delete with Legacy; no outbox equivalent needed |
| CR-36 | Cursor | `MessageModule` registration order matters; duplicate throws only if second is explicit | 06, 15 | Document | Document registration order in Getting Started |

### Consumer experience

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-32 | GPT | Generic vs runtime type resolution inconsistent (`AcceptAsync<T>` vs `AcceptBatchAsync<T>`) | 05 | Assigned | Standardize on `message.GetType()` |
| GPT-33 | GPT | Two names for same concept: `AcceptAsync` vs `EnqueueAsync` vs `ScheduleAsync` | 15 | Decided | Keep domain names; glossary in Batch 15 |
| GPT-34 | GPT | Management `DELETE /messages` with empty filter purges everything | 10 | Assigned | Require `confirm=true` or minimum filter |
| GPT-35 | GPT | No ASP.NET Core `IHealthCheck` integration | 10 | Assigned | `AddHealthChecks().AddLiteBus(...)` package |
| GPT-36 | GPT | Silent failure modes (module dedup, persist, NOTIFY, EF tenant, stream no-handler) | 02, 03, 04, 06, 07, 10 | Assigned | Distributed across assigned batches |
| CR-37 | Cursor | Docs contradict v6 (`Outbox.md`, `Hosted-services.md`, cheat sheet, flat registrars) | 15 | Assigned | Rewrite or delete stale docs |
| CR-38 | Cursor | Extension methods scattered across adapter packages (discoverability) | 15 | Assigned | Composition table: package → `Use*` methods |
| CR-39 | Cursor | Three naming schemes (folder, namespace `LiteBus.Extensions.*`, NuGet `LiteBus.*`) | 15 | Document | Document mapping table |
| CR-40 | Cursor | Two `AddLiteBus` overloads; `ILiteBusBuilder` under-promoted | 15 | Assigned | Promote in README, Getting Started, V6 sample |
| CR-41 | Cursor | `MessageContractNotRegisteredException` lacks remediation text | 07, 15 | Assigned | Exception message names `Contracts.Register` / `[MessageContract]` |
| CR-42 | Cursor | `NoHandlerFoundException` lacks `RegisterFromAssembly` hint | 07, 15 | Assigned | Improve exception message |
| CR-43 | Cursor | `MultipleHandlerFoundException` does not list handler types | 07 | Assigned | Include handler type names in message |
| CR-44 | Cursor | `MessageSerializationException` lacks contract/version context | 07 | Assigned | Include contract name/version in message |
| CR-45 | Cursor | `TransportHeaderMappingException` does not name required publisher | 08, 15 | Assigned | Include header name and publishing component in message |
| CR-46 | Cursor | Duplicate storage on builder throws `InvalidOperationException` not `LiteBusConfigurationException` | 00 | Assigned | Unify on `LiteBusConfigurationException` |
| CR-47 | Cursor | Parameterless `AddInboxModule()` / `AddOutboxModule()` builds without storage | 06, 15 | Assigned | Fail at build if writer/processor enabled without storage |
| CR-48 | Cursor | ~15 packages define `ModuleRegistryExtensions` (IntelliSense noise) | 00, 13 | Assigned | Delete obsolete; rename saga holders for consistency |
| CR-49 | Cursor | Extension holder naming inconsistent (`InboxModuleBuilderInMemoryExtensions` vs saga plain name) | 13, 15 | Assigned | Standardize `InboxModuleBuilder{Saga\|Amqp\|...}Extensions` |
| CR-50 | Cursor | No local `docs/Inbox.md` (Command-Inbox redirects to wiki) | 15 | Assigned | Add `docs/Inbox.md` |
| CR-51 | Cursor | `Getting-Started.md` defers durable messaging to wiki | 15 | Assigned | Add inbox/outbox quickstart |
| CR-52 | Cursor | V6 sample uses `Action<IModuleRegistry>` not `ILiteBusBuilder` | 15 | Assigned | Update sample |
| CR-53 | Cursor | `InProcessOutboxDispatcher` internal error not consumer-facing | 08 | Assigned | Wrap in `LiteBusConfigurationException` at dispatch boundary |

### Production readiness and observability

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-37 | GPT | Operational history too thin (attempt history, duration, lease owner history, audit) | 01, 10 | Assigned | v1 columns in Batch 01; attempt history table Defer |
| GPT-37b | GPT | Optional attempt history table | — | Defer | Roadmap |
| GPT-38 | GPT | No built-in idempotent consumer / processed-message table abstraction | — | Defer | Roadmap |
| GPT-39 | GPT | Poison-message policy only `Retry.MaxAttempts`; no `IRetryClassifier` | — | Defer | Roadmap per-contract failure policy |
| GPT-40 | GPT | Transport resilience inconsistent across providers | 08 | Assigned | Capability matrix + minimum semantics per provider |
| GPT-40b | GPT | Kafka `NackAsync` no-op; offset not rewound | 08, 15 | Document | Document Kafka at-least-once (already in Architecture.md) |
| GPT-40c | GPT | SQS no FIFO, visibility extension, DLQ integration | — | Defer | Roadmap |
| GPT-40d | GPT | Azure error handler signals stopped without structured recovery | 08 | Assigned | Backoff/reconnect in Azure consumer |
| GPT-41 | GPT | Observability incomplete (histograms, lease metrics, structured logs, OTel conventions doc) | 10, 15 | Assigned | Metrics + `LoggerMessage` + instrument catalog in Architecture.md |
| GPT-41b | GPT | Per-message processing duration histogram | 10 | Assigned | Add histogram instrument |
| GPT-41c | GPT | Lease acquisition count/failure metrics | 10 | Assigned | Add counters |
| GPT-41d | GPT | Retry/dead-letter reason metrics | 10 | Assigned | Tag counters with reason |
| GPT-41e | GPT | Dispatch/ingress latency metrics | 08, 10 | Assigned | Transport + processor spans and histograms |
| GPT-41f | GPT | Schema validation/initialization metrics | 10 | Assigned | Counter on schema ensure/validate |
| GPT-42 | GPT | Management API missing: query by ID, single message inspect, filter requeue, pause/drain HTTP, retention status, schema version endpoint | 10 | Assigned | Expand management API (auth required) |
| GPT-43 | GPT | No EF Core schema migration integration (sample migrations, version check) | 01, 15 | Assigned | Baseline migration sample + startup validation recipe |
| CR-54 | Cursor | No shipped `IDiagnosticCheck` implementations | 10 | Assigned | Reference probes (schema, broker) |
| CR-55 | Cursor | Health endpoint drops `DiagnosticResult.Data` | 10 | Assigned | Include data in JSON response or document omission |
| CR-56 | Cursor | Empty probe list returns HTTP 200 healthy | 10 | Decided | `FailHealthWhenNoProbes` default `true`; samples `false` |
| CR-57 | Cursor | `LiteBus.Extensions.OpenTelemetry` aggregate removed; three packages required | 15 | Document | Migration note for OTel setup |
| CR-58 | Cursor | AMQP meter on separate meter not registered by transport OTel extension | 10 | Assigned | `AddLiteBusAmqpMetrics` or combined registration |
| CR-59 | Cursor | Azure/AWS/Kafka adapter meters are placeholders (no instruments) | 10, 15 | Document | Document reserved meters; implement when adapters mature |
| CR-60 | Cursor | No mediator/saga OpenTelemetry packages | — | Defer | Roadmap |
| CR-61 | Cursor | Tracing stops at processor boundary (no dispatch/ingress spans) | 08, 10 | Assigned | ActivitySource on transport paths |
| CR-62 | Cursor | No `LoggerMessage` / EventId in `src/` | 10 | Assigned | Structured logging on hot paths |
| CR-63 | Cursor | Observable gauge tests missing (queue depth, processor state, circuit breaker) | 14 | Assigned | MeterListener tests |
| CR-64 | Cursor | Bulk-only DLQ replay at manager/HTTP layer | 10 | Assigned | Selective requeue by ID/filter |
| CR-65 | Cursor | No retention management API (manual purge, last-run status) | 10 | Assigned | Retention status endpoint + manual trigger |
| CR-66 | Cursor | Management endpoints lack rate limit, audit, OpenAPI | 10, 15 | Document | Document app-owned hardening recipe |
| CR-67 | Cursor | Zero tests for `LiteBus.Extensions.AspNetCore` | 14 | Assigned | `WebApplicationFactory` test project |
| CR-68 | Cursor | Cleanup failures silent (no log/metric) | 02 | Assigned | Same as CR-08 |

### Transport and ingress (additional)

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| CR-69 | Cursor | `UseListenNotify = true` degrades when `pollInterval <= 0` | 04, 15 | Document | Document poll/notify interaction after GPT-01 fix |
| CR-70 | Cursor | Kafka manual offset commit; pair with inbox idempotency | 15 | Document | Already in Architecture.md; cross-link |
| CR-71 | GPT | Circuit breaker exists for AMQP; narrow test coverage | 14 | Assigned | Broker fault integration tests |

### Analyzers

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-44 | GPT | `MissingMessageContractRegistrationAnalyzer` mishandles `Register(typeof(Foo), ...)` | 09 | Assigned | `TypeOfExpressionSyntax` handling |
| GPT-45 | GPT | `CommandWithResultScheduledToInboxAnalyzer` checks type name not interface | 09 | Assigned | Semantic `IInbox` check |
| GPT-46 | GPT | `OrphanHandlerTagAnalyzer` too syntactic | 09 | Assigned | Semantic tag analysis |
| GPT-47 | GPT | `LiteBusSymbols.ImpureDependencyMetadataNames` duplicate `IEventMediator`, incomplete list | 09 | Assigned | Clean and extend impure list |
| GPT-47b | GPT | Add `ITransactionalInbox`, `IMessageTransport`, etc. to impure list | 09 | Assigned | Extend symbols |
| CR-72 | Cursor | `DuplicateHandlerAcrossAssembliesAnalyzer` exists (verify coverage) | 09 | Assigned | Regression tests in analyzer suite |
| CR-73 | Cursor | Processor enabled without dispatcher analyzer missing | 09 | Assigned | Batch 09 A5 |

### Contract registration

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-48 | GPT | Runtime type vs declared type surprises for durable contracts | 05, 12 | Assigned | `IMessageContractResolver` + `OutboxOptions.ContractType` optional override |
| GPT-49 | GPT | Open generic contracts forbidden; tooling for closed generic registration missing | 09, 15 | Assigned | Analyzer suggests exact `Contracts.Register<ClosedType>` |
| GPT-49b | GPT | LB1004 covers attribute + explicit register (verify) | 09 | Assigned | Extend for closed generic suggestions |

### Inbox/outbox asymmetry (explicit checklist)

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-50-1 | GPT | Outbox public batch API missing | 05 | Assigned | `EnqueueBatchAsync` |
| GPT-50-2 | GPT | `InMemoryInboxStoreOptions` exists; outbox has no options | 01 | Assigned | Options parity |
| GPT-50-3 | GPT | EF inbox reloads after add; EF outbox does not | 03 | Assigned | Align reload policy |
| GPT-50-4 | GPT | PostgreSQL inbox validates idempotency index; outbox did not | 01 | Assigned | Fix outbox validation |
| GPT-50-5 | GPT | Tenant lease filtering: PG/in-memory yes; EF no | 03, 04 | Assigned | EF + in-memory parity |
| GPT-50-6 | GPT | Stale null-lease recovery: PG/in-memory yes; EF no | 03, 04 | Assigned | EF + in-memory parity |
| GPT-50-7 | GPT | Transactional inbox/outbox APIs differ | 05 | Assigned | Unified transactional model |
| GPT-50-8 | GPT | Inbox ingress batch accept; outbox no batch enqueue | 05 | Assigned | Public outbox batch |
| CR-74 | Cursor | Outbox processor hooks missing | 02, 11 | Assigned | Outbox adapter for `IProcessorEnvelopeHook` (same orchestration contract as inbox) |
| CR-75 | Cursor | `TransactionalOutboxWithoutDbContextAnalyzer` only; no inbox analyzer | 09 | Assigned | Inbox transactional analyzer |
| CR-76 | Cursor | Pipelined outbox tests missing vs inbox | 14 | Assigned | `PipelinedOutboxProcessorTests` |
| CR-77 | Cursor | Bulk terminal persist test inbox-only | 14 | Assigned | Outbox equivalent |
| CR-78 | Cursor | `AcceptBatchAsync` on inbox only at public API | 05 | Assigned | Outbox batch |

### Testing story

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| GPT-51 | GPT | No official test harness (processor pass, fake mediators, contract assertions) | 14 | Assigned | Ship `LiteBus.Testing` package |
| GPT-52 | GPT | Broad store interfaces make mocking painful | 12, 14 | Assigned | Interface segregation + per-role fakes |
| CR-79 | Cursor | `LiteBus.Storage.Testing` contract bases not published | 14 | Assigned | Public conformance package |
| CR-80 | Cursor | No `FakeCommandMediator` / `FakeEventMediator` / `FakeQueryMediator` | 14 | Assigned | Add to Testing package |
| CR-81 | Cursor | No lightweight processor+fake store unit harness | 14 | Assigned | `RunInboxPassAsync` helpers |
| CR-82 | Cursor | Background services require full host plumbing in tests | 14 | Assigned | Test host builders in Testing package |
| CR-83 | Cursor | `IInboxManager` / `IOutboxManager` untested | 14 | Assigned | Manager unit tests |
| CR-84 | Cursor | `IInboxScheduler` / `IOutboxScheduler` untested | 14 | Assigned | Scheduler tests |
| CR-85 | Cursor | Cleanup background service loops untested | 14 | Assigned | Cleanup service tests |
| CR-86 | Cursor | Transport dispatch E2E (`TransportInboxDispatcher`) missing | 14 | Assigned | E2E dispatch tests |
| CR-87 | Cursor | `LiteBus.Inbox.Ingress` only mapper tests | 14 | Assigned | Handler integration tests |
| CR-88 | Cursor | `LiteBus.Saga.Storage.PostgreSql` no test project | 14 | Assigned | Add saga PostgreSQL tests |
| CR-89 | Cursor | Azure/AWS/Kafka transport integration tests missing | 14 | Defer | Roadmap unless containers added |
| CR-90 | Cursor | Processor loop error telemetry tested; gauges not | 14 | Assigned | Observable metric tests |
| CR-91 | Cursor | Chaos fixtures (lease mid-dispatch, broker disconnect) missing | 14 | Assigned | Chaos test fixtures |
| CR-92 | Cursor | `WebApplicationFactory` recipe for management endpoints missing | 14 | Assigned | AspNetCore test project |
| CR-93 | Cursor | Benchmarks include Legacy processor paths | 00 | Assigned | Remove Legacy benchmarks |

### Patterns and intent (documentation-only items)

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| CR-94 | Cursor | Module composability: silent duplicate module registration | 06 | Assigned | Fail loud |
| CR-95 | Cursor | Manifest model: integration tests expect old hosted service count | 14 | Assigned | Update tests to manifest model |
| CR-96 | Cursor | Stable telemetry names are public contract (renames are breaking) | 15 | Document | Document in Architecture.md instrument stability |
| CR-97 | Cursor | `docs/Migrating-from-MediatR.md` may reference stale APIs | 15 | Assigned | Audit and rewrite |
| CR-98 | Cursor | `docs/Architecture-Decisions.md` references v5 APIs | 15 | Assigned | Rewrite or archive |

### Additional production-grade capabilities (GPT list — deferred unless noted)

| ID | Source | Capability | Batch | Status | Action |
|----|--------|------------|-------|--------|--------|
| GPT-C01 | GPT | Explicit delivery semantics documentation (at-most/once/least-once boundaries) | 15 | Document | Architecture.md section |
| GPT-C02 | GPT | Backpressure and rate limiting | — | Defer | Roadmap |
| GPT-C03 | GPT | Per-contract processing policy (retry, concurrency, timeout) | — | Defer | Roadmap |
| GPT-C04 | GPT | Dispatch timeout separate from cancellation token | — | Defer | Roadmap |
| GPT-C05 | GPT | Message expiration / TTL column | — | Defer | Roadmap |
| GPT-C06 | GPT | Message priority column and lease ordering | — | Defer | Roadmap |
| GPT-C07 | GPT | Delayed transport delivery (SQS delay, Azure scheduled, Rabbit delayed exchange) | — | Defer | Roadmap; store-side `visible_after` documented |
| GPT-C08 | GPT | Schema drift remediation CLI / MSBuild task | — | Defer | Roadmap |
| GPT-C09 | GPT | Operator-safe management UI (audit, dry-run purge) | 10, 15 | Partial | Batch 10 API; full UI Defer |
| GPT-C10 | GPT | Multi-bus / multi-tenant named instances | — | Defer | Roadmap |
| GPT-C11 | GPT | Pluggable serialization per contract | — | Defer | Roadmap |
| GPT-C12 | GPT | Payload compression | — | Defer | Roadmap |
| GPT-C13 | GPT | Large payload / blob storage strategy | — | Defer | Roadmap |
| GPT-C14 | GPT | Poison transport integration (DLQ publish from dispatchers) | — | Defer | Roadmap |
| GPT-C15 | GPT | OpenTelemetry dashboard/alert examples | 15 | Document | Add ops examples to Architecture.md |
| CR-C01 | Cursor | Exactly-once / idempotent processing framework beyond idempotency key on insert | — | Defer | Roadmap |
| CR-C02 | Cursor | Partitioned/sharded store support | — | Defer | Roadmap |
| CR-C03 | Cursor | Message priority and SLA scheduling | — | Defer | Roadmap |
| CR-C04 | Cursor | Encryption key rotation contract | 05, 15 | Document | Document `IPayloadEncryptor` rotation as app responsibility |
| CR-C05 | Cursor | Webhook/gRPC dispatch and ingress | — | Defer | Roadmap (listed in Out of scope) |
| CR-C06 | Cursor | Mediator pipeline behaviors (validation, auth, caching) | — | Defer | Roadmap |
| CR-C07 | Cursor | Source generators / AOT registration | — | Defer | Roadmap |
| CR-C08 | Cursor | Contract catalog CLI | — | Defer | Roadmap |

### Compatibility purge (Batch 00 extended checklist)

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| CR-P01 | Cursor | `[Obsolete]` top-level `ModuleRegistryExtensions` (~15 packages) | 00 | Assigned | Delete entirely |
| CR-P02 | Cursor | `ProcessorArchitecture.Legacy` and enum | 00 | Assigned | Delete |
| CR-P03 | Cursor | `LegacySequentialInboxProcessor` / `Outbox` | 00 | Assigned | Delete |
| CR-P04 | Cursor | Obsolete `InboxProcessor` / `OutboxProcessor` types | 00 | Assigned | Delete |
| CR-P05 | Cursor | `SplitInboxProcessingStore` | 00 | Assigned | Delete |
| CR-P06 | Cursor | Silent empty `MessageModule` registration | 00 | Assigned | Throw |
| CR-P07 | Cursor | RabbitMQ/LavinMQ alias obsolete ingress registrars | 00 | Assigned | Delete |
| CR-P08 | Cursor | Flat `AddInMemory*Storage` / `AddPostgreSql*` registrars | 00 | Assigned | Delete |
| CR-P09 | Cursor | Dual persist path in Legacy processors | 00 | Assigned | Deleted with Legacy |
| CR-P10 | Cursor | `InboxProcessorOptions.Architecture` property | 00 | Assigned | Delete |
| CR-P11 | GPT | Module merge vs fail-loud for duplicate modules (no silent ignore) | 00, 06 | Assigned | Fail loud (Batch 06 implements policy) |
| CR-P12 | Cursor | Keep `ProcessorArchitecture.Pipelined` as only path — no migration shim | 00 | Assigned | Pipelined-only |
| CR-P13 | Cursor | `Inbox.cs` XML remarks still reference obsolete `InboxProcessor` type | 00, 15 | Assigned | Update remarks to `PipelinedInboxProcessor` / `IInboxProcessor` |

### Module/DI and hosting (additional)

| ID | Source | Finding | Batch | Status | Action |
|----|--------|---------|-------|--------|--------|
| CR-99 | Cursor | `MicrosoftDependencyRegistryAdapter` throws on duplicate service registration (good) but message could name conflicting modules | 06 | Assigned | Improve duplicate-registration exception text |
| CR-100 | Cursor | 12 service type registrations for one in-memory store instance (over-registration) | 12 | Assigned | Register composites + narrow public DI keys only |
| CR-101 | Cursor | `IInboxProcessor` registered Transient; background service holds single instance for process lifetime | 15 | Document | Document intentional stable `LeaseOwner` lifetime |
| CR-102 | Cursor | `AttemptCount` semantics (increment at lease time) — provider inconsistency risk | 14 | Assigned | Conformance test across providers |
| CR-103 | Cursor | `trace_context` end-to-end wiring required by Architecture.md invariant | 03, 04, 14 | Assigned | Contract test: accept → store → lease row → processor span |
| CR-104 | Cursor | `IsAvailable` must guard `LeaseExpiresAt is not null` when processing (Architecture invariant) | 14 | Assigned | Store contract test |
| CR-105 | Cursor | `LiteBusHostManifest` diagnostic descriptors collected but no sample host wiring in repo | 15 | Assigned | Add sample host snippet with probes |

### Registry coverage summary

| Source | Items in registry | Assigned | Document | Decided | Defer |
|--------|-------------------|----------|----------|---------|-------|
| GPT 5.5 (#1–52 + capabilities C01–C15 + sub-items) | 67 | 48 | 9 | 7 | 6 |
| Cursor review (CR + C + P + extras) | 105 | 78 | 16 | 7 | 6 |
| **Total unique tracked items** | **~125** | — | — | **7** | — |

**Coverage claim:** Every numbered GPT finding (1–52), every GPT capability (C01–C15), every Cursor correctness/architecture/DX/production/testing finding from the Cursor architectural review, and every compatibility-purge item maps to exactly one registry row.

All former **Decide** items are locked in [Maintainer decisions](#maintainer-decisions-locked). Items marked **Defer** stay in `docs/Roadmap.md` and must not be silently ignored in Architecture.md (call out as not shipped).

---

## Cross-batch finding index (quick lookup)

| ID | Topic | Batch |
|----|-------|-------|
| GPT-01 / CR-69 | LISTEN/NOTIFY | 04 |
| GPT-02 | EF tenant filter | 03 |
| GPT-03 | EF stale null lease | 03 |
| GPT-04 | Saga connection leak | 04 |
| GPT-05 | Transactional encryption | 05 |
| GPT-06 / CR-94 | Module silent dedup | 06 |
| GPT-07 | Multi-registration | 06 |
| GPT-08 | Scoped DI processors | 02 |
| GPT-09 | EF batch duplicates | 03 |
| GPT-10 / CR-06 | Terminal persist silent | 02, 03, 04 |
| GPT-11 / CR-01 | Heartbeat renew | 02 |
| GPT-12 / CR-P09 | Legacy dual persist | 00 |
| GPT-13 | Error handler arg | 07 |
| GPT-14–15 | Stream mediation | 07 |
| GPT-16 | AMQP batch flush | 08 |
| GPT-17 | In-memory consumer | 08 |
| GPT-18 / GPT-50-4 | Outbox idempotency index validate | 01 |
| GPT-19 | PG batch timestamps | 04 |
| GPT-20 / GPT-50-1 | Outbox batch API | 05 |
| GPT-21–23 | Transactional guarantees | 05, 03, 15 |
| GPT-24–27 | Interface segregation / leaks | 12, 05 |
| GPT-28–30 | Module/DI | 06 |
| GPT-31 | In-process dispatcher naming | 08 |
| GPT-32–33 | API naming / types | 05, 15 |
| GPT-34–35 / GPT-42 | Management/health | 10 |
| GPT-36 | Silent failures | 02, 06, 07, 10 |
| GPT-37 | Operational history columns | 01, 10 |
| GPT-38–39 | Idempotency middleware / retry classifier | Defer |
| GPT-40 | Transport resilience | 08 |
| GPT-41 / CR-61–62 | Observability | 08, 10, 15 |
| GPT-42–43 | Ops API / EF migrations | 10, 01, 15 |
| GPT-44–47 | Analyzers | 09 |
| GPT-48–49 | Contract registration | 12, 09, 05 |
| GPT-50 / CR-74–78 | Inbox/outbox asymmetry | 01–05, 02, 09, 14 |
| GPT-51–52 / CR-79–93 | Testing | 14, 12 |
| GPT-C01–C15 / CR-C01–C08 | Future capabilities | Defer / Document |
| CR-P01–P12 | Compatibility purge | 00 |
| CR-01–CR-98 | See full registry above | (per row) |

---

## Suggested parallel groups

Start these together (no file overlap):

| Group | Batches | Notes |
|-------|---------|-------|
| **A** | 00, 01, 07, 09, 13, 15 | Purge, schema, mediation, analyzers, packages, docs |
| **B** | 02, 03, 04, 05 | Core pipeline — agree `PersistAsync` contract in first hour of Batch 02 |
| **C** | 06, 08, 10, 11, 12 | Platform composition |
| **D** | 14 | After A+B+C subsets land |

**Batch 15** can start early but must finish last to reflect final API.

---

## Explicitly out of scope (defer to future roadmap)

Do not implement in these batches. Each item is tracked in the **Complete findings registry** with Status **Defer**. Full list:

- Webhook/gRPC dispatch and ingress adapters (CR-C05, GPT-C14)
- `LiteBus.Validation`, `LiteBus.Authorization`, `LiteBus.Caching` (CR-C06)
- Per-contract retry/concurrency/timeout policy (`IRetryClassifier`, GPT-39, GPT-C03–C04)
- Message expiration TTL column (GPT-C05)
- Message priority / SLA scheduling (GPT-C06, CR-C03)
- Large-payload blob offload (GPT-C13)
- Payload compression (GPT-C12)
- Pluggable serialization per contract (GPT-C11)
- Source generators / AOT registration (CR-C07)
- Contract catalog CLI (CR-C08)
- Multi-bus / named inbox-outbox instances (GPT-C10)
- Backpressure and rate limiting (GPT-C02)
- Delayed broker-native delivery beyond store `visible_after` (GPT-C07)
- Schema drift CLI / MSBuild task (GPT-C08)
- Built-in idempotency middleware / processed-message table (GPT-38)
- Attempt history table (GPT-37b)
- SQS FIFO, visibility extension, broker DLQ integration (GPT-40c)
- Mediator/saga OpenTelemetry packages (CR-60)
- Azure/AWS/Kafka transport integration tests without containers (CR-89)
- Provider-specific transactional upsert for idempotent interceptors (GPT-23b)
- Exactly-once framework beyond store idempotency key (CR-C01)
- Partitioned/sharded stores (CR-C02)

Batch 15 must document these as **not shipped** with pointers to `docs/Roadmap.md`.

---

## Agent handoff template

When starting a batch in a new chat, paste:

```
Implement LiteBus v6 Batch NN from docs/v6-breaking-change-batches.md.
Read "Maintainer decisions (locked)" first; do not contradict locked choices.
Rules: no backward compatibility, no obsolete shims, breaking changes only.
Do not touch paths listed under "Must not touch".
Run dotnet build LiteBus.slnx and relevant tests before finishing.
Update XML docs on all changed src/ members.
```

Replace `NN` with batch number.
