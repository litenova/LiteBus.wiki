# Outbox Entity Framework Core storage

`LiteBus.Outbox.Storage.EntityFrameworkCore` provides `EfCoreOutboxStore`, which implements `IOutboxStore`, `IOutboxLeaseStore`, and `IOutboxStateStore` on a single `DbContext`.

## Schema ownership

LiteBus does not create or upgrade outbox tables for EF Core. Your application owns migrations. Apply `OutboxEntityFrameworkCoreModelExtensions.GetModelBuilderConfiguration()` in `OnModelCreating` so columns and indexes match `EfCoreOutboxStore`.

For Npgsql outbox storage and shared PostgreSQL schema helpers, see [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

## Registration

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddEfCoreOutboxStorage(options => options.UseDbContext<AppDbContext>());

    liteBus.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);
        outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });

    liteBus.AddOutboxInProcessDispatcher();
});
```

`AppDbContext` must implement `IOutboxDbContext` and expose `DbSet<OutboxMessageEntity> OutboxMessages`.

## Default table and columns

| Setting | Default |
| --- | --- |
| Schema | `public` |
| Table | `litebus_outbox_messages` |

`GetModelBuilderConfiguration()` maps:

| Column | Role |
| --- | --- |
| `message_id` | Primary key (`Guid`, application-assigned) |
| `contract_name`, `contract_version` | Stable message contract |
| `payload` | `jsonb` serialized event |
| `topic` | Optional routing hint for external dispatchers |
| `created_at`, `visible_after`, `attempt_count`, `status` | Scheduling and lifecycle |
| `lease_owner`, `lease_expires_at` | Processor leasing |
| `last_error` | Last failure message |
| `correlation_id`, `causation_id`, `tenant_id` | Optional metadata |

Indexes: composite index on `(status, visible_after, lease_expires_at, created_at)`; filtered index on `topic` where `topic IS NOT NULL`.

Override names with `EfCoreOutboxStoreOptions` when needed.

## Alignment with PostgreSQL `CurrentSchemaVersion`

`PostgreSqlOutboxSchema.CurrentSchemaVersion` is **2**. Version 2 adds nullable `trace_context jsonb`. The shipped EF fluent configuration maps `trace_context` as optional `jsonb`; `EfCoreOutboxStore` does not read or write it yet.

Add the column in your migration when you need the same physical schema as LiteBus PostgreSQL scripts:

```csharp
migrationBuilder.AddColumn<string>(
    name: "trace_context",
    schema: "public",
    table: "litebus_outbox_messages",
    type: "jsonb",
    nullable: true);
```

## Processing notes

`EfCoreOutboxStore` reloads rows after insert on PostgreSQL so returned payloads match `jsonb` normalization. Leasing uses `FOR UPDATE SKIP LOCKED` with your configured qualified table name.

Register dispatchers before `EnableOutboxProcessor()`.

## Related docs

- [Outbox](Outbox.md)
- [Hosted services](Hosted-services.md)
- [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md)
- [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md)
