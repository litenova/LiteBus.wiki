# Outbox AMQP dispatch

`modules.Outbox.Dispatch.Amqp` publishes leased outbox envelopes to an AMQP 0.9.1 broker. RabbitMQ and LavinMQ are supported through the shared `modules.Transport.Amqp` client (`RabbitMQ.Client`).

## When to use it

Use this dispatcher when integration events should leave the application process and reach downstream consumers through a message broker. The outbox processor still owns leasing, retries, and dead-letter state; this package only implements `IOutboxDispatcher`.

For in-process replay into LiteBus event handlers, register `modules.Outbox.Dispatch.InProcess` instead.

## Package dependencies

| Package | Role |
|---|---|
| `modules.Outbox.Abstractions` | `IOutboxDispatcher`, `OutboxEnvelope` |
| `modules.Messaging` | Contract registry and JSON serializer |
| `modules.Transport.Amqp` | Connection manager and publisher |

## Registration

Register storage, the outbox module, and the AMQP dispatcher separately:

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.EnableOutboxProcessor();
    });

    modules.AddInMemoryOutboxStorage(); // or PostgreSQL / EF Core storage

    modules.AddOutboxAmqpDispatcher(amqp =>
    {
        amqp.Connection.Uri = new Uri(configuration.GetConnectionString("Amqp")!);
        amqp.DefaultExchange = "orders.events";
    });
});
```

### RabbitMQ and LavinMQ aliases

RabbitMQ and LavinMQ share the same implementation. These extensions are aliases for discoverability:

```csharp
modules.AddOutboxRabbitMqDispatcher(...);  // same as AddOutboxAmqpDispatcher
modules.AddOutboxLavinMqDispatcher(...);   // same as AddOutboxAmqpDispatcher
```

Only connection settings change between brokers.

## Routing

The dispatcher maps `OutboxEnvelope` fields to AMQP targets as follows:

| Outbox field | AMQP target |
|---|---|
| `Topic` | Routing key when set |
| `ContractName` | Routing key when `Topic` is empty and no custom resolver is configured |
| `AmqpOutboxDispatcherOptions.ResolveRoutingKey` | Optional override when `Topic` is empty |
| `AmqpOutboxDispatcherOptions.DefaultExchange` | Exchange name (empty string uses the default direct exchange) |

Set `OutboxOptions.Topic` when writing to the outbox if each event type should route to a different queue or routing key.

## Wire format

The message body is the persisted JSON payload from the outbox store. The dispatcher validates that the contract resolves and deserializes before publishing; it does not re-serialize the CLR instance.

Application headers use the constants in `modules.Transport.Amqp.AmqpHeaders`:

| Header | Source |
|---|---|
| `litebus-message-id` | `OutboxEnvelope.Id` |
| `litebus-contract-name` | `OutboxEnvelope.ContractName` |
| `litebus-contract-version` | `OutboxEnvelope.ContractVersion` |
| `correlation-id` | `OutboxEnvelope.CorrelationId` when present |
| `causation-id` | `OutboxEnvelope.CausationId` when present |
| `tenant-id` | `OutboxEnvelope.TenantId` when present |

AMQP message properties also carry `MessageId` and `CorrelationId` when those values are present on the envelope.

## Failure behavior

Publish failures throw to the outbox processor. The processor records retry visibility or dead-letter state according to `OutboxProcessorOptions`. Handlers on the consumer side must still be idempotent because delivery is at-least-once end to end.

## Options reference

`AmqpOutboxDispatcherOptions` exposes:

- `Connection` — `AmqpConnectionOptions` (URI or host/port/credentials)
- `DefaultExchange` — target exchange name
- `ContentType` — defaults to `application/json`
- `Persistent` — defaults to `true`
- `Mandatory` — when `true`, unroutable messages fail the dispatch
- `ResolveRoutingKey` — optional delegate for routing key resolution

See [AMQP transport](Amqp-Transport.md) for broker setup and connection string examples.
