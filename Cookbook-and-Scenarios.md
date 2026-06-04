This page collects recipe-style solutions to scenarios you hit when building with LiteBus: contextual handling, caching, result overriding, validation, durable wiring, and more. Each recipe is self-contained and links to the concept page behind it. Use it as a lookup once you know the basics from [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started).

## Recipe: Contextual Scenario Handling

**Problem**: You need to process the same command differently based on where the request came from. For example, a command from a public API needs stricter validation than one from an internal admin tool.

**Solution**: Use handler tags to create context-specific pipelines.

### 1. Define Your Contexts

Create a static class to hold your context tags. This avoids magic strings.

```csharp
public static class RequestContexts
{
    public const string PublicApi = "PublicAPI";
    public const string AdminPortal = "AdminPortal";
}
```

### 2. Tag Your Handlers

Apply the `[HandlerTag]` attribute to handlers that should only run in a specific context.

```csharp
// This validator only runs for requests from the public API.
[HandlerTag(RequestContexts.PublicApi)]
public class StrictUserUpdateValidator : ICommandValidator<UpdateUserCommand>
{
    public Task ValidateAsync(UpdateUserCommand command, CancellationToken cancellationToken)
    {
        // Public API cannot change a user's role.
        if (command.Role != null)
        {
            throw new ValidationException("Role cannot be changed via the public API.");
        }
        return Task.CompletedTask;
    }
}

// This handler is untagged, so it runs for ALL contexts.
public class CommonUserUpdateValidator : ICommandValidator<UpdateUserCommand>
{
    public Task ValidateAsync(UpdateUserCommand command, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(command.Email))
        {
            throw new ValidationException("Email is required.");
        }
        return Task.CompletedTask;
    }
}
```

### 3. Mediate with Context

When sending the command, specify the context tag.

```csharp
// In your Public API controller:
[HttpPut("{id}")]
public async Task<IActionResult> UpdateUser(Guid id, UpdateUserCommand command)
{
    // Send the command with the "PublicAPI" context.
    // This will trigger both the StrictUserUpdateValidator and the CommonUserUpdateValidator.
    await _commandMediator.SendAsync(command, RequestContexts.PublicApi);
    return NoContent();
}

// In your Admin Portal controller:
[HttpPut("{id}")]
public async Task<IActionResult> UpdateUserFromAdmin(Guid id, UpdateUserCommand command)
{
    // Send the command with the "AdminPortal" context.
    // This will ONLY trigger the CommonUserUpdateValidator, as the strict validator is not tagged for this context.
    await _commandMediator.SendAsync(command, RequestContexts.AdminPortal);
    return NoContent();
}
```

**Result**: You have successfully implemented different validation rules for the same command without `if/else` logic in your handlers, keeping them clean and focused.

---

## Recipe: Cross-Cutting Logging with Open Generic Handlers

**Problem**: You want every command in your application to be logged before and after execution, without modifying any existing command handlers.

**Solution**: Use open generic pre- and post-handlers that automatically apply to all commands.

### 1. Define the Open Generic Handlers

```csharp
public sealed class CommandLoggingPreHandler<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    private readonly ILogger<CommandLoggingPreHandler<TCommand>> _logger;

    public CommandLoggingPreHandler(ILogger<CommandLoggingPreHandler<TCommand>> logger)
    {
        _logger = logger;
    }

    public Task PreHandleAsync(TCommand message, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Starting command: {CommandType}", typeof(TCommand).Name);
        return Task.CompletedTask;
    }
}

public sealed class CommandLoggingPostHandler<TCommand> : ICommandPostHandler<TCommand>
    where TCommand : ICommand
{
    private readonly ILogger<CommandLoggingPostHandler<TCommand>> _logger;

    public CommandLoggingPostHandler(ILogger<CommandLoggingPostHandler<TCommand>> logger)
    {
        _logger = logger;
    }

    public Task PostHandleAsync(TCommand message, object? messageResult, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Completed command: {CommandType}", typeof(TCommand).Name);
        return Task.CompletedTask;
    }
}
```

### 2. Register

If the open generic handlers are in the same assembly you're scanning, `RegisterFromAssembly` discovers them automatically:

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(module =>
    {
        // Discovers both open generic and concrete handlers
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

If they're in a **different assembly** (e.g., a shared infrastructure library), register them explicitly:

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(module =>
    {
        // From external library
        module.Register(typeof(CommandLoggingPreHandler<>));
        module.Register(typeof(CommandLoggingPostHandler<>));

        // Scan this assembly for concrete command handlers
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

### 3. Result

Every command automatically gets logging:

```
Starting command: CreateProductCommand
Completed command: CreateProductCommand
Starting command: UpdateStockLevelCommand
Completed command: UpdateStockLevelCommand
```

No changes to existing handlers or commands are required. New commands added in the future will also be logged automatically.

---

## Recipe: Generic FluentValidation Integration

**Problem**: You have FluentValidation validators for your commands and want them to run automatically in the LiteBus pipeline without writing a pre-handler for each command.

**Solution**: Create a single open generic pre-handler that resolves the correct `IValidator<T>` from DI.

### 1. Define the Generic Validator

```csharp
public sealed class FluentValidationPreHandler<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    private readonly IEnumerable<IValidator<TCommand>> _validators;

    public FluentValidationPreHandler(IEnumerable<IValidator<TCommand>> validators)
    {
        _validators = validators;
    }

    public async Task PreHandleAsync(TCommand message, CancellationToken cancellationToken = default)
    {
        if (!_validators.Any()) return;

        var context = new ValidationContext<TCommand>(message);
        var results = await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(context, cancellationToken)));

        var failures = results
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count > 0)
        {
            throw new ValidationException(failures);
        }
    }
}
```

### 2. Register

If the open generic validator is in the same assembly you're scanning, `RegisterFromAssembly` discovers it automatically:

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly); // picks up FluentValidationPreHandler<> too
    });
});

// Register your FluentValidation validators
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

If the handler is in a **different assembly**, register it explicitly:

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(module =>
    {
        module.Register(typeof(FluentValidationPreHandler<>)); // from external library
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});

builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

**Result**: Every command is validated automatically. Commands without a registered `IValidator<T>` are passed through without validation. Commands with validators are validated before the main handler runs.

---

## Recipe: Overriding the Result from a Post-Handler

**Problem**: Your post-handler needs to replace the result returned to the caller, for example to enrich a result with data from a downstream service, or to transform an immutable result object (such as a `FluentResults` `Result<T>`). Post-handler methods return `Task`, so there is no return-value path for replacing the result directly.

**Solution**: Write the replacement result to `AmbientExecutionContext.Current.MessageResult`. After all post-handlers in the pipeline complete, the mediator inspects this property. If it is non-null, the value is cast to `TMessageResult` and returned to the caller in place of the main handler's original result.

### How It Works

1. The main handler runs and produces a result.
2. Post-handlers execute in priority order.
3. **After all post-handlers complete**, the mediator checks `AmbientExecutionContext.Current.MessageResult`.
4. If the property is non-null, its value is returned to the caller instead of the main handler's result.

> **Last Write Wins**: If multiple post-handlers each write to `MessageResult`, the value present after the _final_ post-handler in the chain is the one returned. This is by design: later post-handlers have the full picture and can correct earlier ones.

> **Scope**: This feature applies to commands with results (`ICommand<TResult>`) and queries (`IQuery<TResult>`). It does not apply to void commands (`ICommand`) or events. Writing to `MessageResult` in a void command pipeline is silently ignored.

### Example

```csharp
public class EnrichResultPostHandler(IDemoService demoService)
    : ICommandPostHandler<MyCommand, Result<MyResponse>>
{
    public async Task PostHandleAsync(
        MyCommand message,
        Result<MyResponse>? messageResult,
        CancellationToken cancellationToken = default)
    {
        if (messageResult is { IsSuccess: true })
        {
            var serviceResult = await demoService.DoWork(messageResult.Value, cancellationToken);

            if (serviceResult.IsFailed)
            {
                // Write the replacement result to the execution context.
                // The mediator will return this value to the caller instead of the original result.
                AmbientExecutionContext.Current.MessageResult =
                    messageResult.WithErrors(serviceResult.Errors);
            }
        }
    }
}
```

**Result**: The caller receives the enriched or transformed result without any changes to the command contract or the main handler.

---

## Recipe: PostgreSQL Inbox, InProcess Dispatch, and Hosted Processor

**Problem**: A payment workflow must survive process restarts. Commands accepted at the API should run later with at-least-once delivery through in-process handlers.

**Solution**: Register the inbox core module, PostgreSQL storage, the InProcess dispatcher, and inbox processor background service as separate steps. Store commands with `IInbox.AddAsync`.

### 1. Define the command and handler

```csharp
public sealed record ProcessPaymentCommand(Guid PaymentId, decimal Amount) : ICommand;

public sealed class ProcessPaymentCommandHandler : ICommandHandler<ProcessPaymentCommand>
{
    public Task HandleAsync(ProcessPaymentCommand command, CancellationToken cancellationToken = default)
    {
        // idempotent payment logic
        return Task.CompletedTask;
    }
}
```

### 2. Wire modules

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(ProcessPaymentCommand).Assembly));

    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.UseProcessorOptions(new InboxProcessorOptions { BatchSize = 50 });
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });

    modules.AddPostgreSqlInboxStorage(pg =>
    {
        pg.UseDataSource(dataSource);
        // Optional: prefer migration-owned DDL in production — use DisableSchemaInitialization()
        // pg.EnsureSchemaCreationOnStartup();
    });
    modules.AddInboxInProcessDispatcher();
});
```

### 3. Accept the command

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

**Result**: The command row persists in PostgreSQL. The processor leases it and the InProcess dispatcher executes the handler through `ICommandMediator`.

---

## Recipe: PostgreSQL Outbox with AMQP Dispatch (RabbitMQ or LavinMQ)

**Problem**: Domain events must publish to RabbitMQ or LavinMQ reliably after the database transaction commits.

**Solution**: Store events with `IOutbox.AddAsync`, persist with PostgreSQL storage, and register the AMQP outbox dispatcher.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.EnableOutboxProcessor();
    });

    modules.AddPostgreSqlOutboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddOutboxAmqpDispatcher(amqp =>
    {
        amqp.Connection.Uri = new Uri(configuration.GetConnectionString("Amqp")!);
        amqp.DefaultExchange = "orders.events";
    });
});
```

Use `AddOutboxRabbitMqDispatcher` or `AddOutboxLavinMqDispatcher` when you want broker-specific registration names; both call the same AMQP implementation.

```csharp
await outbox.AddAsync(
    new OrderSubmitted { OrderId = orderId },
    new OutboxOptions
    {
        Id = eventId,
        Topic = "orders.order-submitted",
        CorrelationId = correlationId
    },
    cancellationToken);
```

**Result**: The outbox processor leases due rows and the AMQP dispatcher publishes JSON payloads with LiteBus contract headers.

---

## Recipe: AMQP Inbox Ingress with InProcess Dispatch (RabbitMQ or LavinMQ)

**Problem**: Remote systems publish commands to a broker queue. The service must accept them into the inbox, persist them, and execute in-process handlers with at-least-once semantics.

**Solution**: Register inbox storage, InProcess dispatch, and AMQP ingress. `AddInboxAmqpIngress` registers `AmqpInboxConsumer` by default.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(ProcessPaymentCommand).Assembly));

    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.EnableInboxProcessor();
    });

    modules.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddInboxInProcessDispatcher();

    modules.AddInboxAmqpIngress(ingress =>
    {
        ingress.UseOptions(new AmqpInboxIngressOptions
        {
            QueueName = "commands.inbox",
            Connection = { Uri = new Uri(configuration.GetConnectionString("Amqp")!) }
        });
    });
});
```

Publishers must send JSON bodies with `litebus-contract-name`, `litebus-contract-version`, and optional LiteBus metadata headers. See [Inbox AMQP Ingress](Inbox-Amqp-Ingress.md).

**Result**: Ingress accepts broker messages into the inbox store, the processor leases them, and the InProcess dispatcher executes handlers through `ICommandMediator`.

---

## Recipe: EF Core Outbox with In-Process Event Dispatch

**Problem**: The application already uses EF Core for domain persistence and wants outbox rows in the same database without raw Npgsql.

**Solution**: Register EF Core outbox storage and the event dispatcher package.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddEventModule(e => e.RegisterFromAssembly(typeof(OrderSubmittedHandler).Assembly));

    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
        outbox.EnableOutboxProcessor();
    });

    modules.AddEfCoreOutboxStorage(options => options.UseDbContext<AppDbContext>());
    modules.AddOutboxInProcessDispatcher();
});
```

Apply `OutboxEntityFrameworkCoreModelExtensions.GetModelBuilderConfiguration()` in `OnModelCreating` so your migrations match `EfCoreOutboxStore`. See [Outbox EntityFrameworkCore Storage](Outbox-EntityFrameworkCore-Storage.md).

**Result**: Outbox rows live in EF-managed tables. The event dispatcher replays stored events into local `IEventPublisher` handlers.

---

## Recipe: InMemory Inbox and Outbox for Unit Tests

**Problem**: Tests need durable accept/process behavior without Docker or a database.

**Solution**: Use InMemory storage packages and explicit dispatch registration.

```csharp
services.AddLiteBus(modules =>
{
    modules.AddCommandModule(c => c.Register<ProcessPaymentCommandHandler>());
    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
    });
    modules.AddInMemoryInboxStorage();
    modules.AddInboxInProcessDispatcher();

    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
    });
    modules.AddInMemoryOutboxStorage();
    modules.AddOutboxInProcessDispatcher();
});
```

Resolve `IInboxProcessor` and `IOutboxProcessor` in tests and call `ProcessPendingAsync` directly. See [Testing](Testing.md) for contract test harnesses.

**Result**: Fast, isolated tests with the same store role contracts as production adapters.

---

## Recipe: Full Ingress → Inbox → Handler → Outbox → AMQP Pipeline

**Problem**: External systems publish commands to a queue. The service must consume them, execute handlers, and emit integration events to a broker.

**Solution**: Compose ingress, inbox storage, InProcess dispatch, outbox storage, and AMQP outbox dispatch.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(Program).Assembly));
    modules.AddEventModule(e => e.RegisterFromAssembly(typeof(Program).Assembly));

    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
        inbox.EnableInboxProcessor();
    });
    modules.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddInboxInProcessDispatcher();

    modules.AddInboxAmqpIngress(ingress =>
    {
        ingress.ConnectionUri = new Uri(configuration.GetConnectionString("Amqp")!);
        ingress.Queue = "commands.inbox";
    });

    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<PaymentProcessed>("payments.payment-processed", 1);
        outbox.EnableOutboxProcessor();
    });
    modules.AddPostgreSqlOutboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddOutboxAmqpDispatcher(amqp =>
    {
        amqp.ConnectionUri = new Uri(configuration.GetConnectionString("Amqp")!);
        amqp.DefaultExchange = "payments.events";
    });
});
```

Command handlers call `IOutbox.AddAsync` inside the same database transaction as domain writes. Ingress maps AMQP `message-id` headers to `InboxOptions.IdempotencyKey`.

**Result**: Messages flow from the command queue through inbox processing into handlers, then from outbox storage to the integration exchange with at-least-once semantics at each step.

## Next

Read [Troubleshooting](https://github.com/litenova/LiteBus/wiki/Troubleshooting) for the exceptions these recipes can surface, then [Best Practices](https://github.com/litenova/LiteBus/wiki/Best-Practices) for conventions.
