# Testing

This page covers testing durable messaging in LiteBus v6: InMemory storage for fast unit tests, shared store contract harnesses, Testcontainers for PostgreSQL and AMQP integration tests, and the durable transport integration matrix.

For a full inventory of integration test projects, fixtures, scenarios, and CI filters, see [Integration Tests](Integration-Tests.md).
## InMemory Storage

The InMemory storage packages implement all store roles in one thread-safe class. They use `TimeProvider` for lease expiry simulation.

### Inbox unit test setup

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddCommandModule(c => c.Register<ProcessPaymentCommandHandler>());
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
    });
});
```

Resolve `IInbox`, call `AcceptAsync`, then resolve `IInboxProcessor` and call `ProcessPendingAsync` to execute the handler in the same test.

### Outbox unit test setup

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddEventModule(e => e.Register<OrderSubmittedEventHandler>());
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
    });
});
```

When using `UseEventOutboxDispatcher`, the real event pipeline runs. Mock `IEventMediator` only when testing code outside the dispatch package.

### Lease and retry behavior

InMemory stores honor `InboxProcessorOptions.LeaseDuration` and `OutboxProcessorOptions.LeaseDuration`. Advance time with a custom `TimeProvider` registered in DI to test lease reclaim and retry visibility without `Task.Delay`.

## Shared Store Contract Tests

`LiteBus.Storage.Testing` (`tests/LiteBus.Storage.Testing/`, `IsTestProject=false`) defines abstract `InboxStoreContractTests` and `OutboxStoreContractTests` suites.

## PostgreSQL Integration Tests

PostgreSQL storage integration tests use Testcontainers with `postgres:16-alpine`. v6 schema is version **1** only (create + validate; no upgrade scripts).

### Example registration

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<MyCommand>("my.command", 1);
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
    });
});
```

## AMQP Integration Tests

AMQP dispatch and ingress tests use Testcontainers with RabbitMQ and LavinMQ images. Wire-level ingress scenarios (including batch accept and the richest failure suite) live in `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` and `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests`.

## Durable Transport Integration Tests

`LiteBus.DurableTransport.IntegrationTests` is the unified broker matrix for InMemory, Kafka, AWS SQS, and Azure Service Bus (emulator plus optional live namespace). Registration-only cases and fast InMemory wire tests are tagged `TransportFast`. Kafka and LocalStack scenarios use `TransportDocker`. Azure emulator and optional live tests use `TransportAzure`.

### Ack policy (ingress)

`TransportInboxIngressConsumer` and `AmqpInboxConsumer` discard (do not requeue) when acceptance throws:

- `MessageContractNotRegisteredException`
- `InboxDispatchException` (missing or invalid transport headers)
- `InboxStorageException` (store capacity and persistence rejections)
- `InvalidOperationException`, `ArgumentException`, `FormatException`, `JsonException`

All other failures honor `RequeueOnFailure` (default `true`). Unit coverage: `LiteBus.Inbox.Ingress.UnitTests/TransportInboxIngressConsumerTests.cs`.

### CI filters

```bash
# Fast subset (no Docker)
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportFast"

# Kafka + LocalStack SQS (Docker required)
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportDocker"

# Azure Service Bus emulator + optional live overlay (Docker required for emulator)
dotnet test tests/LiteBus.DurableTransport.IntegrationTests --filter "Category=TransportAzure"
```

Optional live Azure tests additionally require `LITEBUS_TEST_AZURE_SERVICEBUS_CONNECTION_STRING` and `LITEBUS_TEST_AZURE_SERVICEBUS_QUEUE`.

### Ingress coverage matrix

| Scenario | InMemory | Kafka | AWS | Azure | AMQP |
|----------|:--------:|:-----:|:---:|:-----:|:----:|
| Happy-path E2E | yes | yes | yes | yes | yes (sibling project) |
| Unknown contract | yes | yes | yes | yes | yes |
| Invalid JSON | yes | yes | yes | yes | yes |
| Store full | yes | yes | yes | yes | yes |
| Duplicate MessageId | yes | yes | yes | — | yes (PG+AMQP) |
| Header edge cases | yes | — | — | — | unit |
| Requeue on/off | yes | — | yes | — | — |

### Dispatch coverage matrix

| Scenario | InMemory | Kafka | AWS | Azure | AMQP |
|----------|:--------:|:-----:|:---:|:-----:|:----:|
| Inbox E2E | yes | yes | yes | yes | yes (sibling) |
| Outbox E2E | yes | yes | yes | yes | yes (sibling) |
| Full header propagation (outbox) | yes | yes | yes | yes | yes |
| Contract-name route fallback | yes | yes | yes | yes | yes |
| Unreachable broker failure | — | yes | yes | — | transport IT |
| Circuit breaker open | — | yes | yes | — | unit |

### Project map

| Project | Role |
|---------|------|
| `LiteBus.DurableTransport.IntegrationTests` | Unified broker matrix |
| `LiteBus.DurableTransport.IntegrationTesting` | Shared messages, traits, `FlakyInbox`, polling helpers |
| `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` | AMQP ingress E2E, failures, batch accept |
| `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests` | AMQP inbox/outbox dispatch |
| `LiteBus.Transport.InMemory.IntegrationTests` | **Deprecated**; ported to `DurableTransport/InMemory/` |

## Next

See [Integration Tests](Integration-Tests.md) for the full project and scenario reference, [Cookbook and Scenarios](Cookbook-and-Scenarios.md), or [Migration Guide v6](Migration-Guide-v6.md).
