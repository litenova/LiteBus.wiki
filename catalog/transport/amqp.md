# transport.amqp

- **ID**: `transport.amqp`
- **Name**: AMQP transport
- **Maturity**: GA
- **Summary**: RabbitMQ and LavinMQ publish and consume through `LiteBus.Transport.Amqp`.

## What it does

`AmqpTransportModule` registers `IMessageTransport` (`AmqpPublisher`) and `IMessageConsumer` (`AmqpConsumer`) backed by RabbitMQ.Client. `AmqpConnectionManager` owns connection lifecycle with optional circuit breaker protection. Publish maps `TransportPublishRequest.Destination` to an exchange and `Route` to a routing key. Consume declares or binds queues per `TransportConsumerOptions`.

Dispatch and ingress axes register this module indirectly through `UseAmqpDispatch` and `UseAmqpIngress`. Applications can also register it explicitly when building custom transport hosts.

## Public surface

| API | Role |
| --- | --- |
| `AmqpTransportModule` | DI registration |
| `AmqpConnectionOptions` | Host, vhost, credentials, SSL, circuit breaker settings |
| `AmqpCircuitBreakerOptions` | Failure threshold and break duration on connection options |
| `IAmqpConnectionManager` / `AmqpConnectionManager` | Connection and channel lifecycle |
| `AmqpPublisher.PublishAsync` | Outbound publish |
| `AmqpConsumer.StartAsync` | Long-running consume loop |
| `AmqpConsumerAckPolicy` | Ack, nack, and requeue behavior |
| `AmqpConnectivityDiagnosticCheck` | Broker connectivity probe |
| `AmqpReceivedMessage` | Native delivery projection |
| `AmqpTransportConfigurationException` | Configuration errors |

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Transport.Amqp` | Core adapter |
| `LiteBus.Transport.Amqp.Extensions.OpenTelemetry` | `AddLiteBusAmqpMetrics()` |

## Requires

- `transport.publish-consume-contracts`
- `transport.single-broker-registration`
- RabbitMQ-compatible broker reachable at runtime

## Invariants

- Only one transport module per process; second registration throws at compose time.
- Handlers must complete manual ack (`AcceptAsync`, `DiscardAsync`, `ReturnToQueueAsync`) before returning.
- Persistent delivery mode is used for durable dispatch paths when configured on publish requests.

## Non-goals

- Federation across multiple brokers in one module
- Automatic queue topology provisioning for production (declare flags exist for dev and test)
- Message acceptance into inbox storage (ingress axis)

## Observability

### Tracing

- `transport.publish` and `transport.consume` activities on `LiteBus.Transport` source (`transport.tracing`).

### Circuit breaker metrics

| Item | Value |
| --- | --- |
| Meter | `LiteBus.Transport` |
| Broker tag | `litebus.transport.broker="amqp"` |
| Gauges | `litebus.transport.circuit_breaker.open`, `litebus.transport.circuit_breaker.failure_count` |
| Registration | `TransportMetricsRegistration.RegisterIfNeeded(configuration, "amqp")` |
| OTel hook | `AddLiteBusAmqpMetrics()` or `AddLiteBusTransportMetrics()` |

Breaker protects `AmqpConnectionManager` publish and connection-open paths. Internal counters `failure_recorded` and `opened` increment on the same meter (see `transport.metrics`).

### Diagnostics

- `AmqpConnectivityDiagnosticCheck` registered on host manifest for broker reachability.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `PublishAsync_ThenConsume_AcknowledgesMessage` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `ConsumeAsync_NackWithRequeue_RedeliversMessage` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `PublishAsync_WithLiteBusHeaders_PreservesHeaderValues` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `StopAsync_AfterStart_PreventsFurtherDeliveries` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `PublishAsync_WhenCancelled_ThrowsOperationCanceledException` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `StartAsync_WhenAlreadyStarted_ThrowsLiteBusConfigurationException` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `GetConnectionAsync_WithUnreachableBroker_Throws` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `PublishAsync_AfterConnectionClosed_RecreatesPublishChannel` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `GetConnectionAsync_AfterConnectionClosed_RecreatesWorkingConnection` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `ShouldNack_when_shutdownCanceled_ShouldReturnFalse` | `LiteBus.Transport.Amqp.UnitTests` |
| `ShouldNack_when_handlerFails_ShouldReturnTrue` | `LiteBus.Transport.Amqp.UnitTests` |
| `RecordFailure_until_threshold_ShouldOpenCircuitAndExposeFailureCount` | `LiteBus.Transport.Amqp.UnitTests` |
| `RecordSuccess_after_failures_ShouldCloseCircuit` | `LiteBus.Transport.Amqp.UnitTests` |
| `AmqpTransportConfigurationException_exposes_message` | `LiteBus.Transport.Amqp.UnitTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |

RabbitMQ and LavinMQ fixture classes inherit the shared `AmqpTransportIntegrationTests` methods above.

### Untested

- `AmqpConnectivityDiagnosticCheck` probe success and failure on host manifest.
- Circuit breaker gauge export with `litebus.transport.broker="amqp"` in OpenTelemetry.
- LavinMQ-specific failure modes beyond the shared integration base class.

### Out-of-scope

- Federation across multiple brokers in one module.
- Automatic queue topology provisioning for production.
- Message acceptance into inbox storage (ingress axis).

## Deep docs

- [Amqp-Transport.md](../../Amqp-Transport.md)
- [Architecture.md](../../Architecture.md) (Transport Platform)
