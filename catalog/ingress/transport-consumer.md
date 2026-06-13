# ingress.transport-consumer

- **ID**: `ingress.transport-consumer`
- **Name**: Ingress background consumer loop
- **Maturity**: GA
- **Summary**: Subscribes to a transport destination, accepts deliveries into the inbox, and acknowledges or requeues broker messages.

## What it does

`TransportInboxIngressConsumer` implements `IBackgroundService`. It starts `IMessageConsumer` with destination, prefetch, and declare settings from `TransportInboxIngressOptions`, invokes the handler for each delivery, then acknowledges successful accepts through `TransportMessage.AcceptAsync`.

On accept failure it applies `IngressAckPolicy`: requeue through `ReturnToQueueAsync` when policy allows, otherwise discard through `DiscardAsync`. When store accept succeeds but broker ack fails, it records telemetry, logs, and requeues so idempotent redelivery absorbs into the existing inbox row.

The consumer restarts after transport faults using `TransportInboxIngressHostOptions.RetryPollInterval` and respects `ITransportCircuitBreaker` when registered.

## Public surface

| API | Role |
| --- | --- |
| `TransportInboxIngressConsumer` | `IBackgroundService` manifest loop |
| `TransportInboxIngressConsumer.ExecuteAsync(CancellationToken)` | Subscribe, accept, ack or requeue until shutdown |
| `IMessageConsumer.StartAsync(TransportConsumerOptions, handler, CancellationToken)` | Injected transport subscription |
| `TransportInboxIngressHostOptions` | `Enabled`, `RetryPollInterval` |
| `IngressAckPolicy.ShouldRequeue(Exception, bool)` | Requeue vs discard classification |

## Packages

- `LiteBus.Inbox.Ingress`

## Requires

- `ingress.transport-handler`
- `ingress.ack-policy`
- `ingress.host-loop`
- `transport.message-consumer` (broker adapter)

## Invariants

- Ack follows successful inbox accept (accept-then-ack ordering).
- Ack failure after accept requeues; duplicate rows are prevented by broker-scoped idempotency when stable delivery ids exist.
- Consumer loop exits immediately when `TransportInboxIngressHostOptions.Enabled` is false.
- Partial batch buffers flush on stop, timer, or prefetch threshold when batch accept is enabled.

## Non-goals

- Competing consumer load balancing policy (broker-defined).
- Exactly-once broker semantics (at-least-once with idempotent accept).
- Inbox processor leasing or dispatch.

## Observability

### Metrics (inbox meter)

| Instrument | Type | Constant | When incremented |
| --- | --- | --- | --- |
| `ingress.ack_failed_after_accept` | Counter | `LiteBusInboxIngressTelemetry.AckFailedAfterAcceptInstrumentName` | `TransportMessage.AcceptAsync` throws after `IInbox` accept succeeded |

Meter: `LiteBus.Inbox` (`LiteBusInboxIngressTelemetry.MeterName`). Recording: `TransportInboxIngressTelemetry.RecordAckFailedAfterAccept()`. Register with `AddLiteBusInboxMetrics()`.

On ack failure after accept, the consumer also calls `ReturnToQueueAsync` so idempotent redelivery absorbs into the existing inbox row.

### Tracing

One `transport.consume` activity per delivery starts in `TransportInboxIngressHandler` before the consumer ack path runs.

### Structured logs

| EventId | Level | Delegate | When logged |
| --- | --- | --- | --- |
| 3002 | Warning | `TransportInboxIngressLogMessages.IngressRestarting` | Transport fault; loop restarts after `RetryPollInterval` |
| 3003 | Error | `TransportInboxIngressLogMessages.BatchFlushFailed` | Timed batch flush throws (`ingress.batch-accept`) |
| 3004 | Error | `TransportInboxIngressLogMessages.AckFailedAfterAccept` | Broker ack fails after store accept |

### Transport circuit breaker

When `ITransportCircuitBreaker` is registered, the consumer records success and failure on connection and consume paths. Observable gauges: `litebus.transport.circuit_breaker.open`, `litebus.transport.circuit_breaker.failure_count` tagged by `litebus.transport.broker`.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `HandleDeliveryAsync_WhenAcceptSucceeds_ShouldAcknowledge` | `LiteBus.Inbox.Ingress.UnitTests` |
| `HandleDeliveryAsync_WhenStorageFull_ShouldDiscardWithoutRequeue` | `LiteBus.Inbox.Ingress.UnitTests` |
| `HandleDeliveryAsync_WhenTransientFailureAndRequeueEnabled_ShouldReturnToQueue` | `LiteBus.Inbox.Ingress.UnitTests` |
| `HandleDeliveryAsync_WhenAckFailsAfterAccept_ShouldNotDiscard` | `LiteBus.Inbox.Ingress.UnitTests` |
| `BatchAccept_WhenBufferFull_ShouldBlockUntilFlushCompletes` | `LiteBus.Inbox.Ingress.UnitTests` |
| `BatchAccept_WhenOneDeliveryFails_ShouldAcknowledgeSuccessfulDeliveriesOnly` | `LiteBus.Inbox.Ingress.UnitTests` |
| `BatchAccept_ShouldFlushPartialBatchAfterBatchMaxWait` | `LiteBus.Inbox.Ingress.UnitTests` |
| `EnableBatchAccept_AtPrefetchThreshold_ShouldFlushAllMessages` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `EnableBatchAccept_BeforePrefetchThreshold_ShouldFlushAfterBatchMaxWait` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `UnknownContract_ShouldNackWithoutRequeueAndSkipStore` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `InvalidJson_ShouldNackWithoutRequeueAndSkipStore` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `StoreFull_ShouldNackWithoutRequeueWhenCapacityExceeded` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.DurableTransport.IntegrationTests` (AMQP, Azure, AWS, InMemory) |
| `RequeueDisabled_WithPoisonMessage_ShouldDrainQueue` | `LiteBus.DurableTransport.IntegrationTests` (AWS, InMemory) |
| `TransientAcceptFailure_ShouldRedeliverSameOffsetWithoutRestart` | `LiteBus.DurableTransport.IntegrationTests` (Kafka) |
| `UseInMemoryIngress_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |

Manifest registration of `TransportInboxIngressConsumer` is asserted inside end-to-end tests (`PublishThroughRabbitMq_ShouldAcceptProcessAndDispatchCommand`, `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand`, `PublishThroughServiceBus_ShouldAcceptProcessAndDispatchCommand`, `PublishThroughSqs_ShouldAcceptProcessAndDispatchCommand`, `PublishThroughRabbitMq_ShouldStoreInPostgreSqlAndDispatchCommand`).

### Untested

- `ITransportCircuitBreaker` open and half-open behavior during the consumer loop.
- Consumer restart after transport fault using `RetryPollInterval`.
- `TransportInboxIngressHostOptions.Enabled = false` skipping the loop at runtime.

### Out-of-scope

- Competing consumer load balancing policy (broker-defined).
- Exactly-once broker semantics.
- Inbox processor leasing or dispatch.

## Deep docs

- [Inbox — Ingress](../../Inbox.md)
- [Reliable messaging semantics](../../Reliable-Messaging-Semantics.md)
- [Hosted services](../../Hosted-services.md)
