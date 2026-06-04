# Inbox AMQP Dispatch

Use `modules.Inbox.Dispatch.Amqp` when inbox processing should forward leased envelopes to a remote worker through RabbitMQ, LavinMQ, or any other AMQP 0.9.1 broker.

## Package

```text
modules.Inbox.Dispatch.Amqp
```

Depends on `modules.Inbox.Abstractions`, `modules.Messaging`, and `modules.Transport.Amqp`.

## Registration

Register the AMQP dispatcher after `AddInboxModule` and your inbox storage module. Do not register another `IInboxDispatcher` in the same application.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPayment>("payments.process-payment", 1);
        inbox.EnableInboxProcessor();
    });

    modules.AddInMemoryInboxStorage(); // or PostgreSQL / EF Core storage

    modules.AddInboxAmqpDispatcher(amqp =>
    {
        amqp.Connection.Uri = new Uri(configuration.GetConnectionString("Amqp")!);
        amqp.DefaultExchange = "commands";
        amqp.ResolveRoutingKey = envelope => envelope.ContractName;
    });
});
```

`AddInboxRabbitMqDispatcher` and `AddInboxLavinMqDispatcher` are aliases for `AddInboxAmqpDispatcher`. Both brokers speak AMQP 0.9.1 and use the same implementation.

## Behavior

When the inbox processor leases an envelope, `AmqpInboxDispatcher`:

1. Validates that the stored contract is registered in `IMessageContractRegistry`.
2. Publishes the raw JSON payload from `InboxEnvelope.Payload` to the configured exchange.
3. Sets routing key from `ResolveRoutingKey`, or falls back to the contract name when the resolver is omitted.
4. Attaches LiteBus headers:

| Header | Source |
|--------|--------|
| `litebus-message-id` | `InboxEnvelope.Id` |
| `litebus-contract-name` | `InboxEnvelope.ContractName` |
| `litebus-contract-version` | `InboxEnvelope.ContractVersion` |
| `correlation-id` | `InboxEnvelope.CorrelationId` when present |
| `causation-id` | `InboxEnvelope.CausationId` when present |
| `tenant-id` | `InboxEnvelope.TenantId` when present |

Publication failures throw to the inbox processor, which records retry or dead-letter state according to `InboxProcessorOptions`.

## Remote execution path

AMQP dispatch is one half of a remote command path:

```text
IInbox.AddAsync → store → InboxProcessor → AmqpInboxDispatcher → broker queue
                                                                              ↓
                                                         AmqpInboxIngressConsumer → IInbox.AddAsync (remote service)
                                                                              ↓
                                                         InboxProcessor → CommandInboxDispatcher → handler
```

See [Inbox AMQP Ingress](Inbox-Amqp-Ingress.md) for the consumer side.

## Broker setup

Declare an exchange and bind a queue with the routing keys your resolver produces. Example for a direct exchange:

```text
exchange: commands
queue: payments.inbox
routing key: payments.process-payment
```

Connection strings follow standard AMQP URI format:

```text
amqp://guest:guest@localhost:5672/
```

RabbitMQ and LavinMQ both work with `modules.Transport.Amqp`. See [AMQP Transport](Amqp-Transport.md) for broker-specific notes.

## Testing

Integration tests in `modules.Inbox.Dispatch.Amqp.IntegrationTests` run the same scenario against RabbitMQ and LavinMQ Testcontainers images. They require Docker.

```bash
dotnet test tests/modules.Inbox.Dispatch.Amqp.IntegrationTests/modules.Inbox.Dispatch.Amqp.IntegrationTests.csproj
```

## Related

- [Inbox](Inbox.md): core writer and processor
- [Inbox AMQP Ingress](Inbox-Amqp-Ingress.md): consume AMQP messages into inbox storage
- [AMQP Transport](Amqp-Transport.md): shared connection and publish abstractions
