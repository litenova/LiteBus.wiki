# Inbox AMQP Ingress

AMQP inbox ingress consumes commands from a broker queue and accepts them into the inbox store through `IInbox.AddAsync`. Pair this package with an inbox store, a command dispatcher, and inbox processor background service so accepted messages execute in process after they are persisted.

RabbitMQ and LavinMQ both speak AMQP 0.9.1. This package uses `LiteBus.Amqp` and `RabbitMQ.Client` for both brokers.

## Flow

1. An upstream publisher sends a JSON payload to the ingress queue with LiteBus AMQP headers.
2. `AmqpInboxConsumer` receives the delivery and maps headers to `InboxOptions`.
3. The handler deserializes the payload using the registered message contract and calls `IInbox.AddAsync`.
4. The consumer acknowledges the delivery after the store accepts the message.
5. The inbox processor leases the stored envelope and dispatches it through your registered `IInboxDispatcher` (for example `AddInboxCommandDispatcher()`).

## Registration

Register command handlers, the inbox module, storage, dispatch, ingress, and inbox processor:

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddCommandModule(commands =>
    {
        commands.RegisterFromAssembly(typeof(Program).Assembly);
    });

    liteBus.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });

    liteBus.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
    liteBus.AddInboxCommandDispatcher();

    liteBus.AddInboxAmqpIngress(ingress =>
    {
        ingress.UseOptions(new AmqpInboxIngressOptions
        {
            QueueName = "commands.inbox",
            Connection =
            {
                HostName = configuration["Amqp:Host"]!,
                Port = int.Parse(configuration["Amqp:Port"]!, CultureInfo.InvariantCulture),
                UserName = configuration["Amqp:User"]!,
                Password = configuration["Amqp:Password"]!
            }
        });
    });
});
```

RabbitMQ and LavinMQ use the same registration APIs. Aliases are available for discoverability:

```csharp
liteBus.AddInboxRabbitMqIngress(...);
liteBus.AddInboxLavinMqIngress(...);
```

## Wire format

Ingress expects the same LiteBus AMQP headers used by `LiteBus.Inbox.Dispatch.Amqp` and `LiteBus.Outbox.Dispatch.Amqp`:

| Header | Required | Maps to |
| :--- | :--- | :--- |
| `litebus-message-id` | No | `InboxOptions.Id` |
| `litebus-contract-name` | Yes | Contract lookup |
| `litebus-contract-version` | Yes | Contract lookup |
| `litebus-idempotency-key` | No | `InboxOptions.IdempotencyKey` |
| `correlation-id` | No | `InboxOptions.CorrelationId` |
| `causation-id` | No | `InboxOptions.CausationId` |
| `tenant-id` | No | `InboxOptions.TenantId` |
| `litebus-visible-after` | No | `InboxOptions.VisibleAfter` (ISO 8601) |

The message body must be JSON serialized with the same serializer configured for LiteBus messaging (System.Text.Json by default).

## Acknowledgement behavior

- Successful store writes are acknowledged.
- Contract, deserialization, and validation failures are rejected without requeue.
- Other store failures are negative-acknowledged with requeue when `AmqpInboxIngressOptions.RequeueOnFailure` is `true` (the default).

## Consumer options

`AddInboxAmqpIngress` registers `AmqpInboxConsumer` by default. Disable the loop with:

```csharp
liteBus.AddInboxAmqpIngress(ingress =>
{
    ingress.HostOptions.Enabled = false;
});
```

Or call `ingress.DisableIngressConsumer()` when registering the handler only.

## Related packages

- [`LiteBus.Amqp`](Amqp-Transport.md): shared connection, publish, and consume helpers.
- [`LiteBus.Inbox.Dispatch.Amqp`](Inbox-Amqp.md): publish leased inbox envelopes to AMQP for remote execution.
- [Command Inbox](Command-Inbox.md): inbox contracts, storage roles, and processor behavior.
- [Hosted services](Hosted-services.md): inbox processor loops and PostgreSQL schema bootstrap.
