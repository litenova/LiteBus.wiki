# Inbox Entity Framework Core storage

`LiteBus.Inbox.Storage.EntityFrameworkCore` implements the inbox store roles (`IInboxStore`, `IInboxLeaseStore`, `IInboxStateStore`) using Entity Framework Core. Applications keep ownership of the `DbContext`, migrations, and connection strings.

## Package

| Project | NuGet id (v6) |
|---|---|
| `LiteBus.Inbox.Storage.EntityFrameworkCore` | `LiteBus.Inbox.Storage.EntityFrameworkCore` |

## Dependencies

- `LiteBus.Inbox.Abstractions`
- `Microsoft.EntityFrameworkCore`
- Application database provider (for example `Npgsql.EntityFrameworkCore.PostgreSQL`)

## Model

Map inbox rows with `InboxMessageEntity` and expose them from a context that implements `IInboxDbContext`:

```csharp
public sealed class AppDbContext : DbContext, IInboxDbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<InboxMessageEntity> InboxMessages => Set<InboxMessageEntity>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.GetModelBuilderConfiguration(new EfCoreInboxStoreOptions
        {
            SchemaName = "app",
            TableName = "inbox_messages"
        });
    }
}
```

`GetModelBuilderConfiguration()` applies column names, indexes, and the partial unique index on `idempotency_key` that match the PostgreSQL canonical schema.

## Registration

Register the store with LiteBus module composition:

```csharp
services.AddLiteBus(lb =>
{
    lb.AddInboxModule(/* ... */);
    lb.AddEfCoreInboxStorage(ef =>
    {
        ef.UseDbContext<AppDbContext>();
        ef.UseOptions(new EfCoreInboxStoreOptions { SchemaName = "app" });
    });
});
```

The application must register `AppDbContext` (and `IServiceScopeFactory`) with Microsoft dependency injection before LiteBus builds modules.

## Leasing behavior

| Provider | Strategy |
|---|---|
| `Npgsql.EntityFrameworkCore.PostgreSQL` | `FOR UPDATE SKIP LOCKED` via parameterized SQL |
| `Microsoft.EntityFrameworkCore.InMemory` | Process lock plus LINQ updates (unit tests) |

Other providers throw `NotSupportedException` from `LeasePendingAsync` until a provider-specific strategy is added.

## Options

| Property | Default | Purpose |
|---|---|---|
| `SchemaName` | `litebus` | Database schema for inbox tables |
| `TableName` | `inbox_messages` | Inbox table name |

## Testing

- `tests/LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests` uses the in-memory EF provider.
- `tests/LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests` uses Testcontainers PostgreSQL with the Npgsql EF provider.
- Both inherit `InboxStoreContractTests` from `LiteBus.Storage.Testing`.

Set `LITEBUS_TEST_POSTGRES_CONNECTION_STRING` to run integration tests against a local database without Docker.

## Related docs

- [Command Inbox](Command-Inbox.md)
- [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md)
