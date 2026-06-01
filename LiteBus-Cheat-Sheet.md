This page is the quick reference for LiteBus v5, organized by message type. Each section covers the contracts, handler interfaces, and settings for one pillar. For setup, see [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started). For the full pipeline mechanics, see [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).

---

## Architecture

LiteBus has three message types, each with one rule:

- **Command**: changes state, handled by exactly one handler. Zero or multiple registered handlers throw on mediation.
- **Query**: reads state without side effects, exactly one handler.
- **Event**: notification that something happened, zero or more handlers.

Inject `ICommandMediator`, `IQueryMediator`, or `IEventPublisher` into your services. Handlers and pipeline stages (pre, post, error) are discovered by `RegisterFromAssembly` and resolved from the DI container per mediation call.

---

## Installation

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    var assembly = typeof(Program).Assembly;
    liteBus.AddCommandModule(module => module.RegisterFromAssembly(assembly));
    liteBus.AddQueryModule(module => module.RegisterFromAssembly(assembly));
    liteBus.AddEventModule(module => module.RegisterFromAssembly(assembly));
});
```

`RegisterFromAssembly` discovers all handlers, pre-handlers, post-handlers, error-handlers, validators, and open generic handlers in the assembly. To register a type or open generic not in the scanned assembly:

```csharp
module.Register<MyCommandHandler>();
module.Register(typeof(CommandLogger<>)); // open generic
```

---

## Commands

A command expresses intent to change state. Exactly one main handler must be registered; zero or multiple throw on mediation. Name commands as imperatives: `CreateProductCommand`, `CancelSubscriptionCommand`.

### Contracts

```csharp
public sealed record DeleteProductCommand(Guid ProductId) : ICommand;                          // no result
public sealed record CreateProductCommand(string Name, decimal Price) : ICommand<ProductDto>;  // with result
```

### Handler Interfaces

| Role | Interface | Method |
| :--- | :--- | :--- |
| Main handler (void) | `ICommandHandler<TCommand>` | `Task HandleAsync(TCommand, CancellationToken)` |
| Main handler (result) | `ICommandHandler<TCommand, TResult>` | `Task<TResult> HandleAsync(TCommand, CancellationToken)` |
| Pre-handler | `ICommandPreHandler<TCommand>` | `Task PreHandleAsync(TCommand, CancellationToken)` |
| Validator (alias for pre) | `ICommandValidator<TCommand>` | `Task ValidateAsync(TCommand, CancellationToken)` |
| Post-handler (untyped result) | `ICommandPostHandler<TCommand>` | `Task PostHandleAsync(TCommand, object?, CancellationToken)` |
| Post-handler (typed result) | `ICommandPostHandler<TCommand, TResult>` | `Task PostHandleAsync(TCommand, TResult?, CancellationToken)` |
| Error handler | `ICommandErrorHandler<TCommand>` | `Task HandleErrorAsync(TCommand, object?, Exception, CancellationToken)` |

The pipeline runs: pre-handlers → main handler → post-handlers. Error handlers run when any stage throws. The full order, including indirect (polymorphic) handlers, is in [Pipeline Mechanics](#pipeline-mechanics) below.

### Sending a Command

Inject `ICommandMediator` and call `SendAsync`. The overload you call depends on whether the command returns a result.

```csharp
await _commandMediator.SendAsync(new DeleteProductCommand(id));
var product = await _commandMediator.SendAsync(new CreateProductCommand("Laptop", 999));
```

### `CommandMediationSettings`

Pass as the second argument to `SendAsync` to filter which handlers run or seed data into the pipeline before it starts.

```csharp
var settings = new CommandMediationSettings
{
    Filters = { Tags = new[] { "PublicAPI" } }, // tagged handlers run only when a tag matches; untagged always run
    Items   = { ["CorrelationId"] = correlationId }  // accessible via AmbientExecutionContext.Current.Items
};
await _commandMediator.SendAsync(command, settings);

// shorthand for a single tag
await _commandMediator.SendAsync(command, "PublicAPI");
```

| Property | Type | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `Filters.Tags` | `IEnumerable<string>` | empty | Untagged handlers always run; tagged handlers run only when a tag matches. |
| `Items` | `IDictionary<string, object>` | empty | Data seeded into `AmbientExecutionContext.Current.Items` before the pipeline runs. |

### Deferred Execution: Command Inbox

`SendAsync` executes immediately in the current process. To accept a command, store it, and execute it later with at-least-once delivery, inject `ICommandScheduler` and call `ScheduleAsync`. Only `ICommand` (no result) can be scheduled because the processor discards handler results during replay.

```csharp
var receipt = await commandScheduler.ScheduleAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new CommandScheduleOptions
    {
        IdempotencyKey = $"payment:{paymentId}",
        VisibleAfter   = DateTimeOffset.UtcNow.AddSeconds(30),
        CorrelationId  = correlationId,
        CausationId    = causationId,
        TenantId       = tenantId
    },
    cancellationToken);
```

`CommandScheduleOptions`:

| Property | Type | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `CommandId` | `Guid?` | generated | Stable envelope id. Supply when the upstream request already has an operation id. |
| `IdempotencyKey` | `string?` | `null` | Acceptance-level duplicate guard. Copied from `IIdempotentCommand.IdempotencyKey` when the command implements it and this property is `null`. |
| `VisibleAfter` | `DateTimeOffset?` | `null` | Earliest time the processor may lease this command. `null` means due immediately. |
| `CorrelationId` | `string?` | `null` | Groups related messages in logs and traces. |
| `CausationId` | `string?` | `null` | Identifies the message or request that caused this command. |
| `TenantId` | `string?` | `null` | Tenant scope for multi-tenant applications. |

The returned `CommandReceipt<TCommand>` confirms acceptance. It carries `CommandId`, `CommandType`, `ContractName`, `ContractVersion`, `AcceptedAt`, and the trace fields. It does not carry a business result.

Commands that own their idempotency key implement `IIdempotentCommand` instead of passing the key through options:

```csharp
public sealed record ProcessPaymentCommand(Guid PaymentId, decimal Amount)
    : ICommand, IIdempotentCommand
{
    public string IdempotencyKey => $"payment:{PaymentId}";
}
```

The inbox processor adds `CommandInboxExecutionContextKeys.IsInboxExecution = true` to `AmbientExecutionContext.Current.Items` during replay. Check this key to skip non-idempotent side effects:

```csharp
if (AmbientExecutionContext.Current.Items.ContainsKey(CommandInboxExecutionContextKeys.IsInboxExecution))
{
    // replaying from inbox; skip external notifications
}
```

### Inbox Registration

The inbox module, a PostgreSQL store, and inbox processor background service are registered together in `Program.cs`. The command handlers must also be registered so the processor can resolve them when replaying.

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddCommandModule(commands =>
    {
        commands.RegisterFromAssembly(typeof(ProcessPaymentCommand).Assembly);
    });

    liteBus.AddInboxModule(inbox =>
    {
        // Register a stable contract name and version for each schedulable command type.
        // The name and version are persisted in the inbox row; changing them breaks deserialization of stored rows.
        inbox.Contracts.Register<ProcessPaymentCommand>(
            name: "payments.commands.process-payment",
            version: 1);

        // Processor options control how the processor leases and retries rows.
        inbox.UseProcessorOptions(new CommandInboxProcessorOptions
        {
            BatchSize     = 50,                         // commands leased per pass
            LeaseDuration = TimeSpan.FromMinutes(2),    // lease expiry; another processor can re-claim after this
            LeaseOwner    = Environment.MachineName     // identifies this instance in the store
        });

        // Runs InboxProcessorBackgroundService inside the generic host.
        inbox.EnableInboxProcessor(host =>
        {
            host.PollInterval       = TimeSpan.FromSeconds(1);  // wait between passes when the previous pass was not a full batch
            host.StartupDelay       = TimeSpan.FromSeconds(5);  // delay after host start before the first pass
            host.UseAdaptivePolling = true;                     // skip PollInterval after a full batch (back-pressure)
        });
    });

    liteBus.AddPostgreSqlInboxStorage(postgres =>
    {
        postgres.UseDataSource(dataSource);             // or .UseConnectionString(connectionString)
        postgres.UseOptions(new PostgreSqlInboxStoreOptions
        {
            SchemaName = "app",
            TableName  = "litebus_inbox_commands"
        });
        postgres.EnsureSchemaCreationOnStartup();       // registers PostgreSqlInboxSchemaInitializer
    });
});
```

Schema creation options (choose one):

```csharp
// Option A: explicit during startup or a CI deploy job — run before the host starts
await PostgreSqlInboxSchema.EnsureAsync(dataSource, inboxOptions, cancellationToken);

// Option B: host-managed bootstrap — EnsureSchemaCreationOnStartup on AddPostgreSqlInboxStorage
// Disable with postgres.DisableSchemaInitialization() when DDL is migration-owned
```

---

## Queries

A query reads state without side effects. Exactly one main handler must be registered. Name queries for the data they return: `GetProductByIdQuery`, `SearchProductsQuery`.

### Contracts

```csharp
public sealed record GetProductByIdQuery(Guid ProductId) : IQuery<ProductDto>;          // single result
public sealed record SearchProductsQuery(string SearchTerm) : IStreamQuery<ProductDto>; // streaming result
```

Use `IStreamQuery<T>` when the result set is large enough that materializing it all in memory is wasteful, for real-time feeds, or for server-driven paging.

### Handler Interfaces

| Role | Interface | Method |
| :--- | :--- | :--- |
| Main handler | `IQueryHandler<TQuery, TResult>` | `Task<TResult> HandleAsync(TQuery, CancellationToken)` |
| Stream handler | `IStreamQueryHandler<TQuery, TResult>` | `IAsyncEnumerable<TResult> StreamAsync(TQuery, [EnumeratorCancellation] CancellationToken)` |
| Pre-handler | `IQueryPreHandler<TQuery>` | `Task PreHandleAsync(TQuery, CancellationToken)` |
| Post-handler (untyped result) | `IQueryPostHandler<TQuery>` | `Task PostHandleAsync(TQuery, object?, CancellationToken)` |
| Post-handler (typed result) | `IQueryPostHandler<TQuery, TResult>` | `Task PostHandleAsync(TQuery, TResult?, CancellationToken)` |
| Error handler | `IQueryErrorHandler<TQuery>` | `Task HandleErrorAsync(TQuery, object?, Exception, CancellationToken)` |

Mark the stream handler's cancellation token with `[EnumeratorCancellation]` so the token the caller passes flows into the `await foreach`.

### Sending a Query

Inject `IQueryMediator`:

```csharp
var dto = await _queryMediator.QueryAsync(new GetProductByIdQuery(id));

await foreach (var item in _queryMediator.StreamAsync(new SearchProductsQuery("laptop")))
{
    // each item arrives as the handler yields it
}
```

### `QueryMediationSettings`

Same structure as `CommandMediationSettings`. Pass as the second argument to `QueryAsync` or `StreamAsync`.

```csharp
var settings = new QueryMediationSettings
{
    Filters = { Tags = new[] { "Internal" } },
    Items   = { ["IncludeArchived"] = true }
};
var result = await _queryMediator.QueryAsync(query, settings);
```

| Property | Type | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `Filters.Tags` | `IEnumerable<string>` | empty | Untagged handlers always run; tagged handlers run only when a tag matches. |
| `Items` | `IDictionary<string, object>` | empty | Data seeded into `AmbientExecutionContext.Current.Items`. |

### Cache Pattern

The standard read-through cache: a pre-handler checks the cache and aborts with the cached value on a hit, so the main handler never runs. A post-handler populates the cache after a miss.

```csharp
public class ProductCacheLookup : IQueryPreHandler<GetProductByIdQuery>
{
    public async Task PreHandleAsync(GetProductByIdQuery query, CancellationToken ct = default)
    {
        var cached = await _cache.TryGetAsync(query.ProductId, ct);
        if (cached is not null)
            AmbientExecutionContext.Current.Abort(cached); // pipeline stops; cached value is returned to caller
    }
}
```

---

## Events

An event announces that something happened. Zero or more handlers may be registered; publishing with no handlers is not an error by default. Name events in the past tense: `ProductCreatedEvent`, `OrderShipped`.

### Contracts

```csharp
// Marked event — lives in the application layer
public sealed record ProductCreatedEvent(Guid ProductId, string Name) : IEvent;

// POCO event — no LiteBus reference; use this in domain projects to avoid coupling
public sealed record OrderShipped(Guid OrderId, string TrackingNumber, DateTime ShippedAt);
```

POCO events are published via the generic overload `PublishAsync<TEvent>(myPocoEvent)`. Marked `IEvent` types work with both overloads.

### Handler Interfaces

| Role | Interface | Method |
| :--- | :--- | :--- |
| Main handler | `IEventHandler<TEvent>` | `Task HandleAsync(TEvent, CancellationToken)` |
| Pre-handler | `IEventPreHandler<TEvent>` | `Task PreHandleAsync(TEvent, CancellationToken)` |
| Post-handler | `IEventPostHandler<TEvent>` | `Task PostHandleAsync(TEvent, CancellationToken)` |
| Error handler | `IEventErrorHandler<TEvent>` | `Task HandleErrorAsync(TEvent, Exception, CancellationToken)` |

### Publishing

`IEventPublisher : IEventMediator` — both names are interchangeable. Inject whichever reads better at the call site.

```csharp
// IEvent type
await _eventPublisher.PublishAsync(new ProductCreatedEvent(product.Id, product.Name));

// POCO type
await _eventPublisher.PublishAsync(new OrderShipped(order.Id, tracking, DateTime.UtcNow));
```

### `EventMediationSettings`

Events have richer mediation settings than commands and queries because multiple handlers can run, and their concurrency can be controlled per call.

```csharp
var settings = new EventMediationSettings
{
    ThrowIfNoHandlerFound = false,          // default; set true in tests to assert a handler exists
    Items = { ["CorrelationId"] = id },     // seeded into AmbientExecutionContext.Current.Items

    // Routing selects which handlers participate
    Routing = new EventMediationRoutingSettings
    {
        Tags             = new[] { "Notifications" },
        HandlerPredicate = d => d.HandlerType.Namespace!.StartsWith("MyApp.Core") // applied after tag filtering
    },

    // Execution controls how selected handlers run
    Execution = new EventMediationExecutionSettings
    {
        // Sequential (default): priority group 1 finishes before group 2 starts
        // Parallel: all groups run concurrently
        PriorityGroupsConcurrencyMode = ConcurrencyMode.Sequential,

        // Sequential (default): handlers in one group run one by one
        // Parallel: handlers in one group run concurrently
        HandlersWithinSamePriorityConcurrencyMode = ConcurrencyMode.Parallel
    }
};
await _eventPublisher.PublishAsync(myEvent, settings);
```

| Property | Type | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `ThrowIfNoHandlerFound` | `bool` | `false` | Throw `NoHandlerFoundException` when no handlers match. |
| `Items` | `IDictionary<string, object>` | empty | Data seeded into the pipeline. |
| `Routing.Tags` | `IEnumerable<string>` | empty | Untagged handlers always run; tagged handlers run only when a tag matches. |
| `Routing.HandlerPredicate` | `Func<IHandlerDescriptor, bool>?` | `null` | Predicate evaluated per candidate handler, applied after tag filtering. |
| `Execution.PriorityGroupsConcurrencyMode` | `ConcurrencyMode` | `Sequential` | How priority groups run relative to each other. |
| `Execution.HandlersWithinSamePriorityConcurrencyMode` | `ConcurrencyMode` | `Sequential` | How handlers inside one priority group run. |

`IHandlerDescriptor` properties, available inside `HandlerPredicate`:

| Property | Type | Purpose |
| :--- | :--- | :--- |
| `HandlerType` | `Type` | The handler's CLR type. |
| `MessageType` | `Type` | The message type the handler is registered for. |
| `Priority` | `int` | The handler's priority value. |
| `Tags` | `IReadOnlyCollection<string>` | Tags applied to the handler. |

### Domain Events and Unit of Work

Aggregates can raise POCO events without any LiteBus dependency. The application layer dispatches them near the transaction boundary.

```csharp
public abstract class AggregateRoot
{
    private readonly List<IDomainEvent> _domainEvents = [];
    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents;
    protected void AddDomainEvent(IDomainEvent e) => _domainEvents.Add(e);
    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

Three timing choices for dispatching domain events:

| Timing | Use when | Trade-off |
| :--- | :--- | :--- |
| Before commit | Handlers must join the same transaction. | Handler failure rolls back the command. |
| After commit | Handlers run after state is saved. | Handler failure needs separate retry logic. |
| Outbox | Events must survive a process crash. | Requires an outbox table and background processor. |

See [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work) for the EF Core `SaveChangesInterceptor` shape.

### Reliable Publication: Outbox

`PublishAsync` is in-process only. To survive a process crash, write the event to the outbox in the same transaction as the state change. The background processor publishes it later with at-least-once delivery.

`IOutboxWriter` accepts any non-null event type. `IIntegrationOutbox` narrows to `IIntegrationEvent` so cross-boundary publication is opt-in at the type level.

```csharp
public sealed record OrderSubmittedIntegrationEvent : IIntegrationEvent
{
    public required Guid OrderId { get; init; }
}

var receipt = await integrationOutbox.AddAsync(
    new OrderSubmittedIntegrationEvent { OrderId = orderId },
    new OutboxOptions
    {
        MessageId     = eventId,
        CorrelationId = correlationId,
        CausationId   = causationId,
        TenantId      = tenantId,
        Topic         = "orders",
        VisibleAfter  = null            // null = due immediately
    },
    cancellationToken);
```

`OutboxOptions`:

| Property | Type | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `MessageId` | `Guid?` | generated | Stable id for idempotent writes. |
| `CorrelationId` | `string?` | `null` | Groups related messages in logs and traces. |
| `CausationId` | `string?` | `null` | Identifies the message that caused this event. |
| `TenantId` | `string?` | `null` | Tenant scope for multi-tenant applications. |
| `Topic` | `string?` | `null` | Dispatcher target, such as a broker topic or channel name. |
| `VisibleAfter` | `DateTimeOffset?` | `null` | Earliest publication time. |

When `UseLiteBusEventDispatcher()` is configured on the outbox module, the processor copies `CorrelationId`, `CausationId`, and `TenantId` from the stored envelope into `EventMediationSettings.Items` under `MessageTraceContextKeys` before calling `PublishAsync`.

### Outbox Registration

The outbox module, a PostgreSQL store, and outbox processor background service are registered together in `Program.cs`. When dispatching through LiteBus event handlers, the event module must also be registered.

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

builder.Services.AddLiteBus(liteBus =>
{
    // Register event handlers when using the LiteBus in-process dispatcher.
    liteBus.AddEventModule(events =>
    {
        events.RegisterFromAssembly(typeof(Program).Assembly);
    });

    liteBus.AddOutboxModule(outbox =>
    {
        // Register a stable contract name and version for each outbox event type.
        // The name and version are persisted in the outbox row; changing them breaks deserialization of stored rows.
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            name: "orders.events.order-submitted",
            version: 1);

        // Dispatch stored events through LiteBus IEventPublisher in the same process.
        // Remove this line when dispatching to an external broker instead.
        outbox.UseLiteBusEventDispatcher();

        // Processor options control how the processor leases and retries rows.
        outbox.UseProcessorOptions(new OutboxProcessorOptions
        {
            BatchSize     = 100,                        // messages leased per pass
            LeaseDuration = TimeSpan.FromMinutes(2),    // lease expiry
            LeaseOwner    = Environment.MachineName
        });

        // Runs OutboxProcessorBackgroundService inside the generic host.
        outbox.EnableOutboxProcessor(host =>
        {
            host.PollInterval       = TimeSpan.FromSeconds(1);
            host.StartupDelay       = TimeSpan.FromSeconds(5);
            host.UseAdaptivePolling = true;                     // skip PollInterval after a full batch
        });
    });

    liteBus.AddPostgreSqlOutboxStorage(postgres =>
    {
        postgres.UseDataSource(dataSource);             // or .UseConnectionString(connectionString)
        postgres.UseOptions(new PostgreSqlOutboxStoreOptions
        {
            SchemaName = "app",
            TableName  = "litebus_outbox_messages"
        });
        postgres.EnsureSchemaCreationOnStartup();       // registers PostgreSqlOutboxSchemaInitializer
    });
});
```

Schema creation options (choose one):

```csharp
// Option A: explicit during startup or a CI deploy job
await PostgreSqlOutboxSchema.EnsureAsync(dataSource, outboxOptions, cancellationToken);

// Option B: host-managed bootstrap — EnsureSchemaCreationOnStartup on AddPostgreSqlOutboxStorage
// Disable with postgres.DisableSchemaInitialization() when DDL is migration-owned
```

---

## Pipeline Mechanics

These features apply to all three message types. Examples below use the command context; the same interfaces and attributes exist for queries (`IQueryPreHandler`, etc.) and events (`IEventPreHandler`, etc.).

### Execution Order

"Indirect" means a handler registered against a base type or interface the message implements (polymorphic/global). "Direct" means registered against the concrete message type.

| Stage | Order |
| :--- | :--- |
| **Pre-handlers** | Indirect first, then direct. Each group ascending by `[HandlerPriority]`. |
| **Main handler(s)** | The single handler for commands and queries; all matching handlers for events. |
| **Post-handlers** | Direct first, then indirect. Each group ascending by `[HandlerPriority]`. |
| **Error handlers** | On exception only. Indirect first, then direct. If none registered, the exception is rethrown via `ExceptionDispatchInfo`. |

The pre/post asymmetry is intentional: a global pre-handler (e.g., authentication) wraps message-specific ones on both sides.

### Handler Priority

`[HandlerPriority(n)]` orders handlers within a stage. Lower numbers run first. Default is `0`.

```csharp
[HandlerPriority(10)]
public class ValidateProduct : ICommandPreHandler<CreateProductCommand> { } // runs first

[HandlerPriority(20)]
public class EnrichProduct : ICommandPreHandler<CreateProductCommand> { }   // runs second
```

For events, handlers with the same priority value form a group. `EventMediationSettings.Execution` decides whether groups and handlers within a group run sequentially or in parallel. Define priority levels as constants to keep them readable:

```csharp
public static class HandlerPriorities
{
    public const int Validation = 10;
    public const int Enrichment = 20;
    public const int Auditing   = 100;
}
```

### Handler Filtering

Two mechanisms control which handlers run for a given call.

**Tags (compile time).** Untagged handlers always run. Tagged handlers run only when the call supplies at least one matching tag.

```csharp
[HandlerTag("PublicAPI")]
public class StrictValidator : ICommandPreHandler<CreateUserCommand> { }

[HandlerTags("Admin", "Internal")]  // runs when either tag is present
public class AdminEnrichment : IQueryPostHandler<GetUserQuery> { }
```

**Predicate (runtime, events only).** Applied after tag filtering. Receives an `IHandlerDescriptor` per candidate handler.

```csharp
var settings = new EventMediationSettings
{
    Routing = { HandlerPredicate = d => d.HandlerType.IsAssignableTo(typeof(IHighPriorityEventHandler)) }
};
```

### Execution Context

`AmbientExecutionContext.Current` is available anywhere inside a pipeline call. It is stored in `AsyncLocal<T>` so it flows correctly across `async`/`await` without being passed as a parameter.

| Member | Purpose |
| :--- | :--- |
| `Items` (`IDictionary<string, object>`) | Shared state across handlers in one call. Pre-handlers write; main and post-handlers read. |
| `Tags` (`IReadOnlyCollection<string>`) | Active tags for this call. |
| `CancellationToken` | The token passed to the mediator. |
| `MessageResult` (`object?`) | Set by `Abort(result)` or a post-handler to override the value returned to the caller. |
| `Abort()` | Stops the pipeline immediately. For void commands and events. |
| `Abort(result)` | Stops the pipeline and returns `result` to the caller. For result-returning commands and queries. |

```csharp
// Pre-handler writing context
AmbientExecutionContext.Current.Items["UserId"] = resolvedUserId;

// Post-handler reading context
if (AmbientExecutionContext.Current.Items.TryGetValue("UserId", out var v) && v is string uid)
    await _audit.LogAsync(uid, "created product");

// Post-handler overriding the returned value
AmbientExecutionContext.Current.MessageResult = new Envelope<ProductDto>(result);
```

`MessageTraceContextKeys` constants injected by the outbox dispatcher and available to all downstream handlers:

| Constant | Purpose |
| :--- | :--- |
| `MessageTraceContextKeys.CorrelationId` | Groups related messages. |
| `MessageTraceContextKeys.CausationId` | Identifies the causing message. |
| `MessageTraceContextKeys.TenantId` | Tenant scope. |

### Polymorphic Dispatch

A handler registered against a base type or interface runs for every concrete message that implements it. Applies to pre-, post-, and error handlers. Does not apply to main handlers — each concrete message still needs its own.

Use polymorphic dispatch when the handler needs to read properties defined on a shared interface (e.g., `UserId`, `TenantId`).

```csharp
public interface IAuditableCommand : ICommand
{
    Guid CorrelationId { get; }
    string UserId { get; }
}

// One pre-handler covers every command implementing IAuditableCommand
public sealed class AuditingPreHandler : ICommandPreHandler<IAuditableCommand>
{
    public Task PreHandleAsync(IAuditableCommand command, CancellationToken ct = default)
    {
        _audit.Log(command.UserId, command.GetType().Name, command.CorrelationId);
        return Task.CompletedTask;
    }
}
```

The same pattern applies to events (`IEventPostHandler<IAuditableEvent>`) and queries (`IQueryPreHandler<IPaginatedQuery>`).

### Open Generic Handlers

An open generic handler carries a type parameter. LiteBus closes it at startup for every concrete message satisfying its constraints. Use this when behavior applies universally and needs no shared interface on messages (logging, metrics, tracing).

```csharp
public sealed class CommandLogger<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    public Task PreHandleAsync(TCommand message, CancellationToken ct = default)
    {
        _logger.LogInformation("Executing {CommandType}", typeof(TCommand).Name);
        return Task.CompletedTask;
    }
}
```

Register explicitly when the handler is in a different assembly from the scanned one:

```csharp
module.Register(typeof(CommandLogger<>));
```

One type parameter only. Handlers with more than one open type parameter throw `UnsupportedOpenGenericHandlerException`.

**Choosing between polymorphic dispatch and open generic handlers:**

| | Polymorphic dispatch | Open generic handler |
| :--- | :--- | :--- |
| Messages must implement a shared interface | Yes | No |
| Handler receives | Base type (shared properties accessible directly) | Concrete type |
| Scope | Opt-in: only messages implementing the interface | Opt-out: all messages satisfying the constraint |
| Best for | Behavior that reads shared data (`UserId`, `TenantId`) | Universal behavior (logging, metrics) |

### Generic Messages

A message can itself be generic, letting one command and one handler cover many entity types. This suits CRUD and generic repository patterns.

```csharp
public sealed class CreateEntityCommand<TEntity, TKey> : ICommand<TKey>
    where TEntity : IEntity<TKey>
{
    public required TEntity EntityData { get; init; }
}

public sealed class CreateEntityCommandHandler<TEntity, TKey>
    : ICommandHandler<CreateEntityCommand<TEntity, TKey>, TKey>
    where TEntity : class, IEntity<TKey>
{
    public async Task<TKey> HandleAsync(CreateEntityCommand<TEntity, TKey> command, CancellationToken ct = default)
    {
        await _repository.AddAsync(command.EntityData, ct);
        return command.EntityData.Id;
    }
}
```

```csharp
module.Register(typeof(CreateEntityCommandHandler<,>));

var id = await _commandMediator.SendAsync(new CreateEntityCommand<Product, Guid> { EntityData = product });
```

Durable messages (inbox or outbox) must be registered **closed**, never as an open generic:

```csharp
inbox.Contracts.Register<ProcessPaymentCommand>("payments.commands.process-payment", version: 1);
```

---

## Next

Read [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module), [Query Module](https://github.com/litenova/LiteBus/wiki/Query-Module), and [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module) for the full contract of each message type, then [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) for the precise execution order and abort semantics.
