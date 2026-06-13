# transport.publish-consume-contracts

- **ID**: `transport.publish-consume-contracts`
- **Name**: Publish and consume contracts
- **Maturity**: GA
- **Summary**: Broker-neutral interfaces and message shapes for outbound publish and inbound consume loops.

## What it does

Transport adapters implement two contracts. `IMessageTransport` publishes one message per `TransportPublishRequest`, describing destination, optional route, body, headers, and message properties. `IMessageConsumer` starts a long-running consume loop against a `TransportConsumerOptions` destination, invoking a handler for each `TransportMessage` delivery. Consumers support explicit lifecycle: `StartAsync`, `StopAsync`, and `WaitUntilStoppedAsync`, and implement `IAsyncDisposable`.

Each broker maps its native addressing model onto `Destination` and `Route` (for example AMQP exchange plus routing key, Kafka topic plus record key, SQS queue URL with no route).

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `IMessageTransport` | `PublishAsync(TransportPublishRequest, CancellationToken)` | Outbound publish |
| `IMessageConsumer` | `StartAsync(TransportConsumerOptions, handler, CancellationToken)` | Begin consume loop |
| `IMessageConsumer` | `StopAsync(CancellationToken)` | Stop consume loop |
| `IMessageConsumer` | `WaitUntilStoppedAsync(CancellationToken)` | Wait for loop completion |
| `IMessageConsumer` | `IAsyncDisposable` | Async disposal |
| `TransportPublishRequest` | `Destination`, `Route`, `Body`, `Headers`, `MessageId`, `CorrelationId`, `Persistent`, `Mandatory` | Publish payload and routing |
| `TransportConsumerOptions` | `Destination`, `PrefetchCount`, `DeclareDestination`, `DurableDestination` | Consume subscription settings |
| `TransportMessage` | Body, headers, addressing, ack delegates | Inbound delivery |
| `TransportConsumerAckHandlers` | `AckAsync`, `NackAsync` | Low-level ack delegates for mappers |

## Packages

- `LiteBus.Transport.Abstractions`

## Requires

- None within LiteBus (no project references on abstractions).

## Invariants

- Handlers must call `TransportMessage.AcceptAsync`, `DiscardAsync`, or `ReturnToQueueAsync` before returning from the `IMessageConsumer` handler.
- One `IMessageTransport` and one `IMessageConsumer` implementation are registered per process (see `transport.single-broker-registration`).
- `Transport.Abstractions` does not reference runtime, inbox, outbox, or broker SDKs.

## Non-goals

- Message acceptance into inbox storage, outbox enqueue, or mediator dispatch.
- Automatic handler registration or contract deserialization (dispatch and ingress own those steps).
- Transactional publish across multiple brokers.

## Observability

- Publish and consume paths emit OpenTelemetry activities when tracing is enabled (`transport.tracing`).
- Circuit breaker gauges apply on publish and connection paths when a broker module registers metrics (`transport.metrics`).

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `CanonicalHeaders_ShouldUseStableWireNames` | `LiteBus.Transport.UnitTests` |
| `PublishAsync_ThenConsume_AcknowledgesMessage` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `StopAsync_AfterStart_PreventsFurtherDeliveries` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `StartAsync_WhenAlreadyStarted_ThrowsLiteBusConfigurationException` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `PublishAndConsume_ShouldDeliverMessageToConsumer` | `LiteBus.Transport.InMemory.UnitTests` |
| `PublishThroughInMemoryTransport_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToInMemoryDestination` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `PublishThroughSqs_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `PublishThroughServiceBus_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |

### Untested

- `IMessageConsumer.WaitUntilStoppedAsync` behavior on each broker adapter.
- `TransportPublishRequest.Mandatory` and `Persistent` semantics per broker in isolation.
- `IAsyncDisposable` on consumer implementations after partial startup failure.

### Out-of-scope

- Message acceptance into inbox storage, outbox enqueue, or mediator dispatch.
- Automatic handler registration or contract deserialization.
- Transactional publish across multiple brokers.

## Deep docs

- [Architecture.md](../../Architecture.md) (Transport Platform)
- [Dependency-Graph.md](../../Dependency-Graph.md)
