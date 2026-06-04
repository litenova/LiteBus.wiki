# AMQP transport

`modules.Transport.Amqp` is the shared AMQP 0.9.1 transport layer used by LiteBus inbox and outbox adapters. It wraps `RabbitMQ.Client` and stays free of inbox/outbox abstractions so dispatch and ingress packages can compose it independently.

## Supported brokers

Both brokers speak AMQP 0.9.1 and work with the same client and wire format:

| Broker | Docker image | Notes |
| --- | --- | --- |
| RabbitMQ | `rabbitmq:4-management` | Management UI on port `15672` |
| LavinMQ | `cloudamqp/lavinmq` | Management UI on port `15672`; default user `guest` / `guest` |

LiteBus integration tests run the same transport suite against both images through Testcontainers.

## Package surface

| Type | Role |
| --- | --- |
| `AmqpConnectionOptions` | Host, port, credentials, URI, client name, automatic recovery |
| `IAmqpConnectionManager` | Reuses one connection; creates channels for publishers and consumers |
| `IAmqpPublisher` | Publishes `AmqpPublishRequest` messages |
| `IAmqpConsumer` | Starts a manual-ack consume loop on a queue |
| `AmqpPublishRequest` | Exchange, routing key, body, headers, persistence |
| `AmqpReceivedMessage` | Delivery body, headers, and ack/nack delegates |
| `AmqpHeaders` | Stable LiteBus header names |
| `AmqpHeaderValues` | Reads string and integer values from received headers |

## Wire headers

Transport adapters map envelope metadata to these application headers:

| Constant | Header name |
| --- | --- |
| `AmqpHeaders.MessageId` | `litebus-message-id` |
| `AmqpHeaders.ContractName` | `litebus-contract-name` |
| `AmqpHeaders.ContractVersion` | `litebus-contract-version` |
| `AmqpHeaders.CorrelationId` | `correlation-id` |
| `AmqpHeaders.CausationId` | `causation-id` |
| `AmqpHeaders.TenantId` | `tenant-id` |

Publishers also write `MessageId` and `CorrelationId` to standard AMQP message properties when those values are supplied on `AmqpPublishRequest`.

## Connection strings

Configure `AmqpConnectionOptions` with either a URI or discrete fields:

```csharp
var options = new AmqpConnectionOptions
{
    Uri = new Uri("amqp://guest:guest@localhost:5672/")
};
```

```csharp
var options = new AmqpConnectionOptions
{
    HostName = "localhost",
    Port = 5672,
    UserName = "guest",
    Password = "guest",
    VirtualHost = "/",
    ClientProvidedName = "orders-api",
    AutomaticRecoveryEnabled = true
};
```

LavinMQ local Docker:

```text
amqp://guest:guest@localhost:5672/
```

RabbitMQ local Docker with the management image:

```text
amqp://guest:guest@localhost:5672/
```

## Publish and consume

```csharp
await using var connectionManager = new AmqpConnectionManager(options);
var publisher = new AmqpPublisher(connectionManager);
await using var consumer = new AmqpConsumer(connectionManager);

await consumer.StartAsync(
    new AmqpConsumerOptions { QueueName = "orders.events" },
    async (message, cancellationToken) =>
    {
        // Copy or deserialize message.Body before returning.
        await message.AckAsync(multiple: false, cancellationToken).ConfigureAwait(false);
    });

await publisher.PublishAsync(
    new AmqpPublishRequest
    {
        Exchange = "orders.events",
        RoutingKey = "order-submitted",
        Body = Encoding.UTF8.GetBytes("{\"orderId\":\"42\"}"),
        Headers = new Dictionary<string, object?>
        {
            [AmqpHeaders.ContractName] = "orders.order-submitted",
            [AmqpHeaders.ContractVersion] = 1
        }
    });
```

Consumers use manual acknowledgement. Handlers must call `AckAsync` or `NackAsync` before returning. Copy or deserialize `AmqpReceivedMessage.Body` inside the handler; the client may reuse the delivery buffer after the handler completes.

## Related packages

| Package | Role |
| --- | --- |
| `modules.Outbox.Dispatch.Amqp` | Publishes processed outbox envelopes to AMQP |
| `modules.Inbox.Ingress.Amqp` | Consumes AMQP messages into `IInbox` |
| `modules.Inbox.Dispatch.Amqp` | Optional remote command dispatch over AMQP |

## Testing

Integration tests live in `tests/modules.Amqp.IntegrationTests/` and require Docker:

```powershell
dotnet test tests/modules.Amqp.IntegrationTests/modules.Amqp.IntegrationTests.csproj
```

The suite starts `rabbitmq:4-management` and `cloudamqp/lavinmq` containers and verifies publish, consume, ack, nack/requeue, header round-trip, consumer stop, publish cancellation, duplicate consumer start, unreachable broker connection failures, and connection or channel recreation after the broker closes the connection.
