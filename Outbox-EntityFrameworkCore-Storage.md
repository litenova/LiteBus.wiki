# Entity Framework Core outbox storage

`LiteBus.Outbox.Storage.EntityFrameworkCore` persists outbox messages through Entity Framework Core so they can share the same database transaction as your domain model.

## Package

```text
LiteBus.Outbox.Storage.EntityFrameworkCore
```

Depends on:

- `LiteBus.Outbox.Abstractions`
- `Microsoft.EntityFrameworkCore`
- `Microsoft.EntityFrameworkCore.Relational`

Register storage separately from the core outbox module and from dispatch packages such as `LiteBus.Outbox.Dispatch.InProcess` or `LiteBus.Outbox.Dispatch.Amqp`.

## DbContext contract

Implement `IOutboxDbContext` on your application `DbContext`:

```csharp
public sealed class OrdersDbContext : DbContext, IOutboxDbContext
{
    private readonly EfCoreOutboxStoreOptions _outboxOptions = new()
    {
        SchemaName = "app",
        TableName = "litebus_outbox_messages"
    };

    public DbSet<OutboxMessageEntity> OutboxMessages => Set<OutboxMessageEntity>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.GetModelBuilderConfiguration(_outboxOptions);
    }
}
```

`OutboxMessageEntity` maps one-to-one to `OutboxEnvelope`. Use `GetModelBuilderConfiguration()` when generating EF migrations so column names match the PostgreSQL storage schema.

## Registration

```csharp
builder.Services.AddLiteBus(lb =>
{
    lb.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.EnableOutboxProcessor();
    });

    lb.AddEfCoreOutboxStorage(ef =>
    {
        ef.UseDbContext<OrdersDbContext>();
        ef.UseOptions(new EfCoreOutboxStoreOptions
        {
            SchemaName = "app",
            TableName = "litebus_outbox_messages"
        });
    });

    lb.AddOutboxInProcessDispatcher();
});
```

The module registers `IOutboxStore`, `IOutboxLeaseStore`, and `IOutboxStateStore`. Each resolves to `EfCoreOutboxStore`, which opens a scoped context per store operation through `IServiceScopeFactory`.

## Store behavior

### Append

`AddAsync` inserts a pending row. Duplicate message identifiers are treated as idempotent appends and return the existing row.

### Lease

On PostgreSQL, leasing uses `FOR UPDATE SKIP LOCKED` through raw SQL for the same concurrency semantics as `LiteBus.Outbox.Storage.PostgreSql`. The in-memory provider uses a process lock with the same visibility rules for unit tests.

Eligible rows:

- `Pending` or `Failed` when `VisibleAfter` is null or in the past
- `Publishing` when the lease has expired

### State transitions

After dispatch, the processor calls `MarkPublishedAsync`, `MarkFailedAsync` with the next `VisibleAfter`, or `MoveToDeadLetterAsync`.

## Transaction boundary

Create or resolve your `DbContext`, mutate domain entities, call `IOutbox.AddAsync`, then call `SaveChangesAsync` on the same context. When the factory returns a scoped context from the current unit of work, the outbox row commits with your state change.

## Migrations

Copy the model configuration into your migration project:

```csharp
modelBuilder.GetModelBuilderConfiguration(options);
```

Default table name: `litebus_outbox_messages` in schema `public`. Override through `EfCoreOutboxStoreOptions`.

## Testing

Contract tests live in `LiteBus.Storage.Testing` as `OutboxStoreContractTests`. EF Core unit tests use the in-memory provider; integration tests use Testcontainers PostgreSQL.

```bash
dotnet test tests/LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests/LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests.csproj
dotnet test tests/LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests/LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests.csproj
```

Set `LITEBUS_TEST_POSTGRES_CONNECTION_STRING` to run integration tests against an existing PostgreSQL instance instead of Testcontainers.

## Related docs

- [Outbox](Outbox.md)
- [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md)
- [Domain Events and Unit of Work](Domain-Events-and-Unit-of-Work.md)
