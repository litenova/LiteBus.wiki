# ingress.azure-service-bus

- **ID**: `ingress.azure-service-bus`
- **Name**: Azure Service Bus inbox ingress
- **Maturity**: Beta
- **Summary**: Consumes Azure Service Bus queues or subscriptions and accepts messages into the inbox.

## What it does

`UseAzureServiceBusIngress` registers `AzureServiceBusInboxIngressModule`. The module maps `AzureServiceBusInboxIngressOptions` into shared transport ingress options, bootstraps `AzureServiceBusTransportModule` when no consumer exists, and registers the shared handler and consumer loop.

Failed store writes can abandon messages for retry when `RequeueOnFailure` is true (Service Bus retry semantics via transport adapter).

## Public surface

```csharp
inbox.UseAzureServiceBusIngress(ingress =>
{
    ingress.UseOptions(new AzureServiceBusInboxIngressOptions
    {
        Destination = "commands-inbox",
        PrefetchCount = 10,
        Connection = serviceBusOptions,
        RequeueOnFailure = true
    });
});
```

| Builder API | Role |
| --- | --- |
| `InboxModuleBuilder.UseAzureServiceBusIngress(Action<AzureServiceBusInboxIngressModuleBuilder>)` | Registration extension |
| `AzureServiceBusInboxIngressModuleBuilder.UseOptions(AzureServiceBusInboxIngressOptions)` | Queue or topic path and connection |
| `AzureServiceBusInboxIngressModuleBuilder.DisableIngressConsumer()` | Handler without processor loop |
| `AzureServiceBusInboxIngressModule` | Child module |

## Packages

- `LiteBus.Inbox.Ingress.AzureServiceBus`
- `LiteBus.Transport.AzureServiceBus` (transitive when bootstrapped)

## Requires

- `ingress.registration`
- Shared ingress capabilities
- `transport.azure-service-bus`
- Inbox storage and contracts

## Invariants

- `Destination` and `Connection` are required at compose time.
- LiteBus contract headers are required on the wire payload.
- Beta tier per v6 feature index; treat broker edge cases as application-tested.

## Non-goals

- GA tier declaration.
- AMQP or Kafka ingress in the same package.
- Built-in Service Bus dead-letter administration.

## Observability

### Ingress metrics

| Instrument | When incremented |
| --- | --- |
| `ingress.ack_failed_after_accept` | Complete/abandon fails after inbox accept |

Meter `LiteBus.Inbox` via `AddLiteBusInboxMetrics()`.

### Transport tracing and metrics

| Signal | Broker tag | Registration |
| --- | --- | --- |
| `transport.consume` activity | — | Service Bus OpenTelemetry or `AddLiteBusTransportInstrumentation()` |
| `litebus.transport.circuit_breaker.open` | `azure_service_bus` | Transport metrics when ingress bootstraps adapter |
| `litebus.transport.circuit_breaker.failure_count` | `azure_service_bus` | same |

### Structured logs

EventId 3002, 3003, 3004 from `TransportInboxIngressLogMessages` on shared consumer.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `PublishThroughServiceBus_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `UnknownContract_ShouldNotWriteToStore` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `InvalidJson_ShouldNotWriteToStore` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `StoreFull_ShouldDrainQueueAndKeepPrefilledRow` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` |
| `InboxIngressExtensions_ShouldRegisterIngressServices` | `LiteBus.Composition.UnitTests` |

### Untested

- Header edge cases (missing contract name, wrong version, invalid message id) on Service Bus emulator.
- `RequeueOnFailure = false` poison message drain.
- Prefetch and lock duration tuning under load.

### Out-of-scope

- GA tier declaration.
- AMQP or Kafka ingress in the same package.
- Built-in Service Bus dead-letter administration.

## Deep docs

- [Azure Service Bus transport](../../Azure-Service-Bus-Transport.md)
- [v6 feature index — Ingress](../../v6-Feature-Index.md)
