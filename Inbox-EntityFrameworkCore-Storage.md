# Inbox Entity Framework Core storage

`LiteBus.Inbox.Storage.EntityFrameworkCore` provides `EfCoreInboxStore`, which implements `IInboxStore`, `IInboxLeaseStore`, and `IInboxStateStore` on a single `DbContext`.

## Schema ownership

LiteBus does not create or upgrade inbox tables for EF Core. Your application owns migrations and deployment timing. Use `InboxEntityFrameworkCoreModelExtensions.GetModelBuilderConfiguration()` in `OnModelCreating` (or an `IEntityTypeConfiguration<InboxMessageEntity>`) so column names and indexes match what `EfCoreInboxStore` expects.

For PostgreSQL-backed apps that use raw Npgsql inbox storage instead, see [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

## Registration

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddEfCoreInboxStorage(options => options.UseDbContext<AppDbContext>());

    liteBus.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<PlaceOrder>("orders.place", 1);
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });

    liteBus.AddInboxInProcessDispatcher();
});
```

`AppDbContext` must implement `IInboxDbContext` and expose `DbSet<InboxMessageEntity> InboxMessages`.

## Default table and columns

| Setting | Default |
| --- | --- |
| Schema | `public` |
| Table | `litebus_inbox_commands` |

`GetModelBuilderConfiguration()` maps entity properties to the same snake_case columns as the PostgreSQL inbox scripts:

| Column | Role |
| --- | --- |
| `command_id` | Primary key (`Guid`, application-assigned) |
| `contract_name`, `contract_version` | Stable message contract |
| `payload` | `jsonb` serialized command |
| `created_at`, `visible_after`, `attempt_count`, `status` | Scheduling and lifecycle |
| `idempotency_key` | Optional deduplication (unique index with `IS NOT NULL` filter) |
| `lease_owner`, `lease_expires_at` | Processor leasing |
| `last_error` | Last failure message |
| `correlation_id`, `causation_id`, `tenant_id` | Optional metadata |

Indexes: unique filtered index on `idempotency_key`; composite index on `(status, visible_after, lease_expires_at, created_at)` for leasing.

Override names with `EfCoreInboxStoreOptions`:

```csharp
liteBus.AddEfCoreInboxStorage(options =>
{
    options.UseDbContext<AppDbContext>();
    options.UseOptions(new EfCoreInboxStoreOptions
    {
        SchemaName = "messaging",
        TableName = "litebus_inbox_commands"
    });
});
```

## Alignment with PostgreSQL `CurrentSchemaVersion`

`PostgreSqlInboxSchema.CurrentSchemaVersion` is **2**. Version 2 adds nullable `trace_context jsonb`. The shipped EF fluent configuration maps `trace_context` as optional `jsonb`; `EfCoreInboxStore` does not read or write it yet.

If you created migrations before this column existed, add it in a new migration (same shape as `add_trace_context_column.sql`):

```csharp
migrationBuilder.AddColumn<string>(
    name: "trace_context",
    schema: "public",
    table: "litebus_inbox_commands",
    type: "jsonb",
    nullable: true);
```

Use a `jsonb` column type on PostgreSQL. The column can remain unused until a future LiteBus release consumes it.

## Processing notes

`EfCoreInboxStore` uses EF for writes and state updates. On PostgreSQL it uses raw SQL with `FOR UPDATE SKIP LOCKED` for leasing, qualified with your configured schema and table names. Other providers may need a different storage adapter.

Register dispatchers before `EnableInboxProcessor()`. Schema initializers from the PostgreSQL package do not apply to EF storage.

## Related docs

- [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox)
- [Hosted services](Hosted-services.md)
- [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md)
- [Outbox Entity Framework Core Storage](Outbox-EntityFrameworkCore-Storage.md)
