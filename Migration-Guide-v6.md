This guide covers the upgrade from LiteBus v5 to v6. Version 6 splits durable messaging into orthogonal **Storage**, **Dispatch**, and **Ingress** packages, completes neutral inbox and outbox naming, and requires an explicit dispatcher registration before processor background services start.

## Why v6 Changes the Shape

v5 bundled storage helpers, default dispatchers, and processor background service assumptions into core inbox and outbox modules. v6 keeps core modules focused on accept and process loops only. Applications compose persistence, execution targets, and external ingress as separate NuGet packages.

```text
v5:  AddInboxModule + AddPostgreSqlInboxStorage + UseLiteBusEventDispatcher (optional)
v6:  AddInboxModule (with EnableInboxProcessor) + AddPostgreSqlInboxStorage + AddInboxInProcessDispatcher
```

## Package Rename Table

| v5 package | v6 package |
| --- | --- |
| `modules.Storage.PostgreSql` | `modules.Storage.PostgreSql` |
| `modules.Inbox.Storage.PostgreSql` | `modules.Inbox.Storage.PostgreSql` |
| `modules.Inbox.Storage.PostgreSql.Extensions.Microsoft.Hosting` | Removed; schema bootstrap via `PostgreSqlInboxSchemaInitializer` from `AddPostgreSqlInboxStorage` |
| `modules.Outbox.Storage.PostgreSql` | `modules.Outbox.Storage.PostgreSql` |
| `modules.Outbox.Storage.PostgreSql.Extensions.Microsoft.Hosting` | Removed; schema bootstrap via `PostgreSqlOutboxSchemaInitializer` from `AddPostgreSqlOutboxStorage` |
| *(in core `modules.Outbox`)* `LiteBusEventOutboxDispatcher` | `modules.Outbox.Dispatch.InProcess` |
| *(in core `modules.Inbox`)* `CommandInboxDispatcher` | `modules.Inbox.Dispatch.InProcess` |
| *(none)* | `modules.Inbox.Storage.EntityFrameworkCore` |
| *(none)* | `modules.Outbox.Storage.EntityFrameworkCore` |
| *(none)* | `modules.Inbox.Storage.InMemory` |
| *(none)* | `modules.Outbox.Storage.InMemory` |
| *(none)* | `modules.Outbox.Dispatch.Amqp` |
| *(none)* | `modules.Inbox.Dispatch.Amqp` |
| *(none)* | `modules.Inbox.Ingress.Amqp` |
| *(none)* | `modules.Transport.Amqp` |
| *(none)* | `modules.Analyzers` |

Core packages `modules.Inbox`, `modules.Inbox.Abstractions`, `modules.Outbox`, and `modules.Outbox.Abstractions` remain but with renamed types and registration entry points.

## Type and API Rename Table

| v5 name | v6 name |
| --- | --- |
| `ICommandScheduler` | `IInbox` |
| `ScheduleAsync` | `AddAsync` |
| `CommandScheduleOptions` | `InboxOptions` |
| `CommandReceipt<T>` | `InboxReceipt<T>` |
| `CommandId` on receipt | `Id` on receipt |
| `IOutboxWriter` / `IIntegrationOutbox` | `IOutbox` (single writer API) |
| `OutboxOptions.MessageId` | `OutboxOptions.Id` |
| `OutboxReceipt<TEvent>.MessageId` | `OutboxReceipt<T>.Id` |
| `ICommandInboxWriter` | `IInboxStore` |
| `ICommandInboxLeaseStore` | `IInboxLeaseStore` |
| `ICommandInboxStateStore` | `IInboxStateStore` |
| `IOutboxMessageWriter` | `IOutboxStore` |
| `IOutboxMessageLeaseStore` | `IOutboxLeaseStore` |
| `IOutboxMessageStateStore` | `IOutboxStateStore` |
| `InboxCommandEnvelope` | `InboxEnvelope` |
| `OutboxMessageEnvelope` | `OutboxEnvelope` |
| `ICommandInboxProcessor` | `IInboxProcessor` |
| `CommandInboxProcessorOptions` | `InboxProcessorOptions` |
| `CommandInboxExecutionContextKeys` | `InboxExecutionContextKeys` |
| `CommandInboxModule` / `AddInboxModule` | `InboxModule` / `AddInboxModule` |
| `CommandScheduler` | `InboxWriter` |
| `CommandInboxProcessor` | `InboxProcessor` |
| `AddInboxProcessorHosting` | `InboxModuleBuilder.EnableInboxProcessor()` |
| `AddOutboxProcessorHosting` | `OutboxModuleBuilder.EnableOutboxProcessor()` |
| `UseLiteBusEventDispatcher()` | `AddOutboxInProcessDispatcher()` (separate package) |
| `AddPostgreSqlInboxStorage` | `AddPostgreSqlInboxStorage` |
| `AddPostgreSqlOutboxStorage` | `AddPostgreSqlOutboxStorage` |
| `AddPostgreSqlInboxStorageSchemaHosting` | Registered by `AddPostgreSqlInboxStorage` (disable with `DisableSchemaInitialization()`) |
| `AddPostgreSqlOutboxStorageSchemaHosting` | Registered by `AddPostgreSqlOutboxStorage` (disable with `DisableSchemaInitialization()`) |
| `IIdempotentCommand` | removed; pass `InboxOptions.IdempotencyKey` explicitly |

## Step 1: Replace Scheduler Calls With Inbox Writer Calls

The inbox writer accepts any non-null message. Command dispatch validates `ICommand` at execution time.

Before (v5):

```csharp
var receipt = await commandScheduler.ScheduleAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new CommandScheduleOptions
    {
        IdempotencyKey = $"payment:{paymentId}",
        CorrelationId = correlationId
    },
    cancellationToken);
```

After (v6):

```csharp
var receipt = await inbox.AddAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new InboxOptions
    {
        IdempotencyKey = $"payment:{paymentId}",
        CorrelationId = correlationId
    },
    cancellationToken);
```

Inject `IInbox` instead of `ICommandScheduler`. The receipt property is `Id`, not `CommandId`.

## Step 2: Replace Outbox Writer Facades With `IOutbox`

`IIntegrationOutbox` and the dual `IOutboxWriter` surface are replaced by one `IOutbox.AddAsync` method.

Before (v5):

```csharp
await integrationOutbox.AddAsync(
    new OrderSubmittedIntegrationEvent { OrderId = orderId },
    new OutboxOptions
    {
        MessageId = eventId,
        Topic = "orders",
        CorrelationId = correlationId
    },
    cancellationToken);
```

After (v6):

```csharp
await outbox.AddAsync(
    new OrderSubmittedIntegrationEvent { OrderId = orderId },
    new OutboxOptions
    {
        Id = eventId,
        Topic = "orders",
        CorrelationId = correlationId
    },
    cancellationToken);
```

## Step 3: Register Core Modules, Storage, Dispatch, and Background Services Separately

v6 requires explicit registrations for each durable path: core module, storage adapter, dispatcher adapter, and (optionally) processor background service on the module builder.

### Inbox (before → after)

Before (v5):

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.commands.process-payment", 1);
    });

    modules.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddInboxModule(inbox => inbox.EnableInboxProcessor());
});
```

After (v6):

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.commands.process-payment", 1);
        inbox.UseProcessorOptions(new InboxProcessorOptions { BatchSize = 50 });
        inbox.EnableInboxProcessor();
    });

    modules.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddInboxInProcessDispatcher();
});
```

### Outbox (before → after)

Before (v5):

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>("orders.events.order-submitted", 1);
        outbox.UseLiteBusEventDispatcher();
    });

    modules.AddPostgreSqlOutboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddOutboxModule(outbox => outbox.EnableOutboxProcessor());
});
```

After (v6):

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>("orders.events.order-submitted", 1);
        outbox.EnableOutboxProcessor();
    });

    modules.AddPostgreSqlOutboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddOutboxInProcessDispatcher();
});
```

For broker publication, replace `AddOutboxInProcessDispatcher()` with `AddOutboxAmqpDispatcher()` (or the RabbitMQ / LavinMQ alias extensions).

## Step 4: Register a Dispatcher Before the Processor Background Service

Core inbox and outbox modules no longer register dispatchers. Starting the host with `EnableInboxProcessor()` or `EnableOutboxProcessor()` validates that exactly one `IInboxDispatcher` or `IOutboxDispatcher` is registered.

| Path | Default in-process dispatcher | External dispatcher |
| --- | --- | --- |
| Inbox | `AddInboxInProcessDispatcher()` | `AddInboxAmqpDispatcher()` |
| Outbox | `AddOutboxInProcessDispatcher()` | `AddOutboxAmqpDispatcher()` |

Starting the host without a dispatcher throws `InvalidOperationException` when the generic host builds the processor background service and DI cannot resolve `IInboxProcessor` or `IOutboxProcessor` (which require `IInboxDispatcher` / `IOutboxDispatcher`).

## Step 5: Update Store Interface Dependencies

Application code and tests that depended on v5 store role names should switch to the neutral v6 interfaces.

```csharp
// Scheduling / writing
IInboxStore store;

// Processor leasing and state
IInboxLeaseStore leaseStore;
IInboxStateStore stateStore;
```

The same three-role split applies to outbox with `IOutboxStore`, `IOutboxLeaseStore`, and `IOutboxStateStore`.

## Step 6: Update Inbox Execution Context Checks

Replace `CommandInboxExecutionContextKeys.IsInboxExecution` with `InboxExecutionContextKeys.IsInboxExecution` in pre-handlers and post-handlers that skip side effects during replay.

## Step 7: Add Optional Ingress for External Commands

When commands arrive from RabbitMQ or LavinMQ instead of HTTP, register ingress separately from dispatch:

```csharp
modules.AddInboxAmqpIngress(ingress =>
{
    ingress.Queue = "commands.inbox";
    ingress.ConnectionUri = new Uri(configuration.GetConnectionString("Amqp")!);
});

// Ingress background work is registered by AddInboxAmqpIngress by default
```

Ingress writes through `IInbox.AddAsync`. The processor and command dispatcher execute handlers in process.

## Step 8: Use InMemory Storage in Tests

Replace hand-rolled test doubles with the published InMemory storage packages when possible:

```csharp
modules.AddInMemoryInboxStorage();
modules.AddInMemoryOutboxStorage();
```

See [Testing](Testing.md) for contract test harnesses and Testcontainers requirements.

## Step 9: Add Analyzers (Optional)

Reference the analyzer package to catch duplicate handlers, query impurity, and missing contract registration at compile time:

```xml
<PackageReference Include="modules.Analyzers" PrivateAssets="all" />
```

See [Analyzers](Analyzers.md) for rule IDs and severities.

## Step 10: Rename inbox storage table and column (breaking)

Early v6 releases used command-oriented PostgreSQL and EF defaults (`litebus_inbox_commands`, `command_id`). Current defaults match the neutral outbox layout (`litebus_inbox_messages`, `message_id`).

If you deployed with the interim names, apply a migration before upgrading to a package that expects the neutral defaults:

```sql
ALTER TABLE public.litebus_inbox_commands RENAME TO litebus_inbox_messages;
ALTER TABLE public.litebus_inbox_messages RENAME COLUMN command_id TO message_id;
```

When you use custom schema or table names, set the same values on `PostgreSqlInboxStoreOptions` / `EfCoreInboxStoreOptions` and on `GetModelBuilderConfiguration()` so lease SQL and EF migrations stay aligned. See [Inbox Entity Framework Core Storage](Inbox-EntityFrameworkCore-Storage.md).

## Checklist

- Rename inbox store table and primary key column to `litebus_inbox_messages` / `message_id`, or override store options and keep migrations aligned.
- Replace `ICommandScheduler` with `IInbox` and `ScheduleAsync` with `AddAsync`.
- Replace `IIntegrationOutbox` / `IOutboxWriter` with `IOutbox`.
- Rename `CommandScheduleOptions` → `InboxOptions` and `OutboxOptions.MessageId` → `OutboxOptions.Id`.
- Replace `AddInboxModule` with `AddInboxModule`.
- Move PostgreSQL registration to `AddPostgreSqlInboxStorage` / `AddPostgreSqlOutboxStorage`.
- Register `AddInboxInProcessDispatcher` or another inbox dispatcher before enabling `EnableInboxProcessor()` on the inbox module.
- Register `AddOutboxInProcessDispatcher`, `AddOutboxAmqpDispatcher`, or a custom dispatcher before enabling `EnableOutboxProcessor()` on the outbox module.
- Update store interface injections to `IInboxStore` / `IOutboxStore` role names.
- Update envelope types to `InboxEnvelope` / `OutboxEnvelope`.
- Remove `IIdempotentCommand`; supply `InboxOptions.IdempotencyKey` explicitly.
- Update NuGet package references using the package rename table.

## Future work

Packages and features planned after v6 (SQL Server storage, OpenTelemetry, mediator pipeline hooks, additional transports) are listed in [Roadmap](Roadmap#future-work).

## Next

Return to the [Migration Guides](Migration-Guides) index, read the [Dependency Graph](Dependency-Graph) for the full v6 package map, or open [samples/modules.Samples.V6](../samples/modules.Samples.V6/) for a composed registration example.
