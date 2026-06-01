This page covers testing durable messaging in LiteBus v6: InMemory storage for fast unit tests, shared store contract harnesses, and Testcontainers for PostgreSQL and AMQP integration tests.

## InMemory Storage

The InMemory storage packages implement all three store roles (`IInboxStore` / `IInboxLeaseStore` / `IInboxStateStore` and the outbox equivalents) in one thread-safe class. They use `TimeProvider` for lease expiry simulation.

### Inbox unit test setup

```csharp
services.AddLiteBus(lb =>
{
    lb.AddCommandModule(c => c.Register<ProcessPaymentCommandHandler>());
    lb.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
    });
    lb.AddInMemoryInboxStorage();
    lb.AddInboxInProcessDispatcher();
});
```

Resolve `IInbox`, call `AddAsync`, then resolve `IInboxProcessor` and call `ProcessPendingAsync` to execute the handler in the same test.

### Outbox unit test setup

```csharp
services.AddLiteBus(lb =>
{
    lb.AddEventModule(e => e.Register<OrderSubmittedEventHandler>());
    lb.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
    });
    lb.AddInMemoryOutboxStorage();
    lb.AddOutboxInProcessDispatcher();
});
```

Register a mock or spy `IEventPublisher` only when testing code outside the dispatch package. When using `AddOutboxInProcessDispatcher`, the real event pipeline runs.

### Lease and retry behavior

InMemory stores honor `InboxProcessorOptions.LeaseDuration` and `OutboxProcessorOptions.LeaseDuration`. Advance time with a custom `TimeProvider` registered in DI to test lease reclaim and retry visibility without `Task.Delay`.

```csharp
services.AddSingleton<TimeProvider>(new ManualTimeProvider(DateTimeOffset.UtcNow));
```

## Shared Store Contract Tests

`LiteBus.Storage.Testing` defines abstract `InboxStoreContractTests` and `OutboxStoreContractTests` suites. `LiteBus.Inbox.Storage.InMemory.UnitTests` inherits the inbox contract tests against `InMemoryInboxStore`, covering append, idempotency, leasing, completion, retry visibility, dead-letter, lease expiry reclaim, and concurrent disjoint leases.

Run the inbox in-memory store tests without Docker:

```bash
dotnet test tests/LiteBus.Inbox.Storage.InMemory.UnitTests/LiteBus.Inbox.Storage.InMemory.UnitTests.csproj
```

## PostgreSQL Integration Tests

PostgreSQL storage integration tests use Testcontainers with `postgres:16-alpine`. They cover:

- writer idempotency and duplicate keys
- lease exclusivity across concurrent processors
- retry visibility and dead-letter transitions
- schema bootstrap, upgrade scripts, and drift validation
- end-to-end flows with explicit `AddInboxInProcessDispatcher` and `AddOutboxInProcessDispatcher`

### Requirements

- Docker must be running locally and in CI.
- CI reports Docker availability before running integration tests and skips them when Docker is unavailable.

### Example registration in integration tests

```csharp
await using var container = new PostgreSqlBuilder("postgres:16-alpine").Build();
await container.StartAsync();

var dataSource = NpgsqlDataSource.Create(container.GetConnectionString());

services.AddLiteBus(lb =>
{
    lb.AddInboxModule(inbox => inbox.Contracts.Register<MyCommand>("my.command", 1));
    lb.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
    lb.AddInboxInProcessDispatcher();
});
```

## AMQP Integration Tests

AMQP dispatch and ingress tests use Testcontainers with:

- `rabbitmq:4-management` for RabbitMQ
- `cloudamqp/lavinmq` for LavinMQ

The same test suite runs against both images because both speak AMQP 0.9.1 through `RabbitMQ.Client`.

Tests cover publish, consume, ack, nack/requeue, and connection recovery in `LiteBus.Amqp.IntegrationTests`, `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests`, and `LiteBus.Inbox.Ingress.Amqp.IntegrationTests`.

## Mediator Integration Tests

For command and query pipeline tests without durable storage, see [Testing LiteBus](Testing-LiteBus). That page covers handler unit tests, full pipeline integration tests, and the `MessageRegistryAccessor.Instance.Clear()` workaround for `WebApplicationFactory`.

## WebApplicationFactory Isolation

When multiple integration tests host the same process, clear the static message registry between factory instances:

```csharp
MessageRegistryAccessor.Instance.Clear();
```

Without this call, stale handler registrations from a previous test host can cause intermittent `InvalidOperationException` failures.

## Code coverage

Collect line coverage for shipping libraries under `src/` (tests and samples are excluded):

```bash
dotnet test LiteBus.slnx --collect:"XPlat Code Coverage" --results-directory ./coverage --settings coverlet.runsettings
```

Unit tests only (no Docker):

```bash
dotnet test LiteBus.slnx --collect:"XPlat Code Coverage" --results-directory ./coverage --settings coverlet.runsettings --filter "FullyQualifiedName!~IntegrationTests"
```

On Windows, `scripts/run-coverage.ps1` runs the same command and writes a summary under `coverage/report/` via ReportGenerator. Use `-UnitTestsOnly` to skip integration tests when Docker is unavailable.

`coverlet.runsettings` sets a 90% line threshold for CI-style runs (`scripts/run-coverage.ps1 -EnforceThreshold`). For local measurement without failing below threshold, use `coverlet.measure.runsettings` or omit `-EnforceThreshold` when running the script.

## Next

See [Cookbook and Scenarios](Cookbook-and-Scenarios) for composed registration recipes, or [Migration Guide v6](Migration-Guide-v6) for test migration from v5 hand-rolled store doubles.
