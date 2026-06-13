# ingress.amqp

- **ID**: `ingress.amqp`
- **Name**: AMQP inbox ingress
- **Maturity**: GA
- **Summary**: Consumes RabbitMQ or LavinMQ queues and accepts commands into the inbox through shared transport ingress.

## What it does

`UseAmqpIngress` registers `AmqpInboxIngressModule` as an inbox child. The module maps `AmqpInboxIngressOptions` to `TransportInboxIngressOptions`, bootstraps `AmqpTransportModule` when no consumer exists, registers `TransportInboxIngressHandler` and optional `TransportInboxIngressConsumer`, and registers `AmqpInboxIngressHandler` for AMQP-shaped manual accept.

RabbitMQ message ids map to broker-scoped identity and idempotency by default. Queue declaration, prefetch, durable queue, requeue, trusted headers, and batch accept are configurable on the AMQP options type.

## Public surface

```csharp
inbox.UseAmqpIngress(ingress =>
{
    ingress.UseOptions(new AmqpInboxIngressOptions
    {
        QueueName = "commands.inbox",
        PrefetchCount = 10,
        Connection = connection,
        RequeueOnFailure = true
    });
});
```

| Builder API | Role |
| --- | --- |
| `InboxModuleBuilder.UseAmqpIngress(Action<AmqpInboxIngressModuleBuilder>)` | Registration extension |
| `AmqpInboxIngressModuleBuilder.UseOptions(AmqpInboxIngressOptions)` | Queue and connection settings |
| `AmqpInboxIngressModuleBuilder.DisableIngressConsumer()` | Handler without subscription loop |
| `AmqpInboxIngressModuleBuilder.HostOptions` | `TransportInboxIngressHostOptions` |
| `AmqpInboxIngressHandler` | Manual or test accept wrapper |
| `AmqpInboxIngressModule` | Child module registered via `RegisterIngress` |

## Packages

- `LiteBus.Inbox.Ingress.Amqp`
- `LiteBus.Transport.Amqp` (transitive when bootstrapped)

## Requires

- `ingress.registration`
- `ingress.transport-handler`
- `ingress.transport-consumer`
- `transport.amqp`
- Inbox storage and contracts

## Invariants

- `QueueName` is required; compose fails when empty.
- Publishers must send `litebus-contract-name` and `litebus-contract-version` headers.
- At-least-once intake when ack follows successful accept; not exactly-once handler effects.

## Non-goals

- Azure Service Bus or Kafka intake (separate packages).
- Automatic queue binding to exchanges (declare settings only; routing is ops or publisher concern).
- Outbox publish from ingress.

## Observability

### Ingress metrics

| Instrument | When incremented |
| --- | --- |
| `ingress.ack_failed_after_accept` | RabbitMQ/LavinMQ ack fails after inbox accept |

Meter `LiteBus.Inbox`. Register with `AddLiteBusInboxMetrics()`.

### Transport tracing

`transport.consume` activity per delivery (`TransportTracing.StartConsumeActivity`). Register with `AddLiteBusAmqpMetrics()` or `AddLiteBusTransportInstrumentation()`.

### Circuit breaker (AMQP transport)

| Instrument | Broker tag | When observed |
| --- | --- | --- |
| `litebus.transport.circuit_breaker.open` | `amqp` | Connection or publish path breaker open |
| `litebus.transport.circuit_breaker.failure_count` | `amqp` | Consecutive connectivity failures |

Legacy `litebus.amqp.circuit_breaker.*` meters removed in v6; use shared transport instruments with broker tag.

### Structured logs

EventId 3002 (loop restart), 3003 (batch flush failed), 3004 (ack failed after accept) from `TransportInboxIngressLogMessages`.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `UseAmqpIngress_WithTransportModule_ShouldRegisterIngressHandler` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `UseAmqpIngress_WithConnectionOptions_ShouldBootstrapAmqpTransport` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `AcceptAsync_ShouldDeserializeAndWriteToInboxWithMappedHeaders` | `LiteBus.Inbox.Ingress.Amqp.UnitTests` |
| `PublishThroughRabbitMq_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `PublishThroughLavinMq_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `EnableBatchAccept_AtPrefetchThreshold_ShouldFlushAllMessages` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `EnableBatchAccept_BeforePrefetchThreshold_ShouldFlushAfterBatchMaxWait` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `UnknownContract_ShouldNackWithoutRequeueAndSkipStore` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `InvalidJson_ShouldNackWithoutRequeueAndSkipStore` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `StoreFull_ShouldNackWithoutRequeueWhenCapacityExceeded` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.DurableTransport.IntegrationTests` |
| `PublishThroughRabbitMq_ShouldStoreInPostgreSqlAndDispatchCommand` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `OutboxToInbox_ShouldPublishProcessAndDispatchCommand` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `DuplicateBrokerDelivery_ShouldExecuteHandlerOnce` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `UnknownContract_ShouldNackWithoutRequeueAndSkipPostgreSqlStore` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InvalidJson_ShouldNackWithoutRequeueAndSkipPostgreSqlStore` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InboxIngressExtensions_ShouldRegisterIngressServices` | `LiteBus.DurableTransport.IntegrationTests` (AMQP case) |

### Untested

- LavinMQ-specific failure modes beyond the single end-to-end happy path.
- Queue declaration with `DeclareDestination` and `DurableDestination` against a live broker.
- AMQP circuit breaker open during ingress consume (`litebus.amqp.circuit_breaker.open`).

### Out-of-scope

- Azure Service Bus, Kafka, or SQS intake (separate capability pages).
- Automatic queue binding to exchanges.
- Outbox publish from ingress.

## Deep docs

- [Inbox AMQP ingress](../../Inbox-Amqp-Ingress.md)
- [AMQP transport](../../Amqp-Transport.md)
- [Cookbook: AMQP inbox ingress](../../Cookbook-and-Scenarios.md)
