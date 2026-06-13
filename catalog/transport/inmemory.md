# transport.inmemory

- **ID**: `transport.inmemory`
- **Name**: In-memory transport
- **Maturity**: GA
- **Summary**: Channel-based in-process broker for tests and local demos through `LiteBus.Transport.InMemory`.

## What it does

`InMemoryTransportModule` registers a singleton `InMemoryTransportBroker` shared by `InMemoryPublisher` and `InMemoryConsumer`. Published messages enqueue to named destinations in memory; consumers receive deliveries on the same process with the same manual ack model as external brokers. No network or SDK dependencies.

## Public surface

| API | Role |
| --- | --- |
| `InMemoryTransportModule` | DI registration |
| `InMemoryPublisher.PublishAsync` | Enqueue to destination |
| `InMemoryConsumer.StartAsync` | Drain loop for a destination |
| `InMemoryTransportBroker` | Shared queue registry |
| `InMemoryDestinationEndpoint` | Per-destination channel |
| `InMemoryPendingDelivery` | In-flight delivery state |
| `LiteBusInMemoryTelemetry.MeterName` | Reserved meter identity (`LiteBus.Transport.InMemory`) |

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Transport.InMemory` | Core adapter |

## Requires

- `transport.publish-consume-contracts`
- `transport.single-broker-registration`

## Invariants

- One transport module per process.
- Same header mapping and ack contracts as broker adapters so dispatch and ingress tests mirror production semantics.
- Broker state is process-local; not durable across restarts.

## Non-goals

- Cross-process or cross-machine messaging
- Persistence or replay after host shutdown
- Production broker replacement

## Observability

### Tracing

- `transport.publish` and `transport.consume` activities when OpenTelemetry transport instrumentation is enabled.

### Circuit breaker metrics

| Item | Value |
| --- | --- |
| Meter | `LiteBus.Transport` |
| Broker tag | `litebus.transport.broker="inmemory"` |
| Gauges | `litebus.transport.circuit_breaker.open`, `litebus.transport.circuit_breaker.failure_count` |
| Breaker | Standalone `TransportCircuitBreaker` registered by module |

### Reserved meter

`LiteBusInMemoryTelemetry.MeterName` is a placeholder for future in-memory-specific instruments.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `PublishAndConsume_ShouldDeliverMessageToConsumer` | `LiteBus.Transport.InMemory.UnitTests` |
| `ReturnToQueue_ShouldRedeliverMessage` | `LiteBus.Transport.InMemory.UnitTests` |
| `HandlerThrow_ShouldRequeueMessageByDefault` | `LiteBus.Transport.InMemory.UnitTests` |
| `PublishThroughInMemoryTransport_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToInMemoryDestination` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `UseInMemoryIngress_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToInMemoryDestination` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToInMemoryDestination` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_WhenPersistSkippedAfterPublish_ShouldRepublishOnRetry` | `LiteBus.DurableTransport.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.DurableTransport.IntegrationTests` |
| `MissingContractName_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |

### Untested

- InMemory circuit breaker opening after repeated publish failures.
- Circuit breaker gauge export with `litebus.transport.broker="inmemory"`.

### Out-of-scope

- Cross-process or cross-machine messaging.
- Persistence or replay after host shutdown.
- Production broker replacement.

## Deep docs

- [Architecture.md](../../Architecture.md) (Transport Platform)
- [Integration-Tests.md](../../Integration-Tests.md)
