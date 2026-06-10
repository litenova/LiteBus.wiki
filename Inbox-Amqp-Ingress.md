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
