# transport.azure-service-bus

- **ID**: `transport.azure-service-bus`
- **Name**: Azure Service Bus transport
- **Maturity**: Beta
- **Summary**: Azure Service Bus publish and peek-lock consume through `LiteBus.Transport.AzureServiceBus`.

## What it does

`AzureServiceBusTransportModule` registers `AzureServiceBusPublisher` and `AzureServiceBusConsumer` against a namespace connection string. `Destination` maps to queue or topic name (adapter resolves send target). Consume uses peek-lock; handler ack completes or abandons the message per `TransportConsumerAckHandlers`.

Validated in CI with the official Service Bus emulator; production namespaces require application soak testing.

## Public surface

| API | Role |
| --- | --- |
| `AzureServiceBusTransportModule` | DI registration |
| `AzureServiceBusTransportOptions` | Connection string, consumer retry intervals |
| `AzureServiceBusPublisher.PublishAsync` | Send messages |
| `AzureServiceBusConsumer.StartAsync` | Processor receive loop |
| `AzureServiceBusMessageMapper` | Application properties and body mapping |
| `LiteBusTransportAzureServiceBusTelemetry.MeterName` | Reserved meter identity (`LiteBus.Transport.AzureServiceBus`) |

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Transport.AzureServiceBus` | Core adapter |

## Requires

- `transport.publish-consume-contracts`
- `transport.single-broker-registration`
- Service Bus namespace or emulator connection string

## Invariants

- One transport module per process.
- Manual settlement: complete on `AcceptAsync`, abandon on `ReturnToQueueAsync`, dead-letter path on `DiscardAsync` when configured.
- Canonical LiteBus headers map to application properties.

## Non-goals

- Azure Event Hubs (different SDK surface)
- Automatic entity creation in production subscriptions (application or IaC owned)
- Cross-region disaster recovery routing

## Observability

### Tracing

- `transport.publish` and `transport.consume` activities on `LiteBus.Transport` source.

### Circuit breaker metrics

| Item | Value |
| --- | --- |
| Meter | `LiteBus.Transport` |
| Broker tag | `litebus.transport.broker="azure_service_bus"` |
| Gauges | `litebus.transport.circuit_breaker.open`, `litebus.transport.circuit_breaker.failure_count` |
| Registration | `TransportMetricsRegistration.RegisterIfNeeded(configuration, "azure_service_bus")` |

### Reserved meter

`LiteBusTransportAzureServiceBusTelemetry.MeterName` is a placeholder for future Service Bus-specific instruments beyond the shared circuit breaker gauges.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `Build_ShouldRejectDuplicateTransportRegistration` | `LiteBus.Transport.AzureServiceBus.UnitTests` |
| `Constructor_ShouldRejectEmptyConnectionString` | `LiteBus.Transport.AzureServiceBus.UnitTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToServiceBusQueue` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToServiceBusQueue` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `PublishThroughServiceBus_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `UnknownContract_ShouldNotWriteToStore` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `InvalidJson_ShouldNotWriteToStore` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `StoreFull_ShouldDrainQueueAndKeepPrefilledRow` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `ProcessPendingAsync_WithLiveConnection_ShouldPublishToAzureServiceBusQueue` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |

### Untested

- Raw `AzureServiceBusPublisher` / `AzureServiceBusConsumer` without durable dispatch or ingress wrapper.
- Circuit breaker open blocking publish on Service Bus dispatch path.
- Circuit breaker gauge export with `litebus.transport.broker="azure_service_bus"`.

### Out-of-scope

- Azure Event Hubs.
- Automatic entity creation in production subscriptions.
- Cross-region disaster recovery routing.

## Deep docs

- [Azure-Service-Bus-Transport.md](../../Azure-Service-Bus-Transport.md)
- [Architecture.md](../../Architecture.md) (Transport Platform)
