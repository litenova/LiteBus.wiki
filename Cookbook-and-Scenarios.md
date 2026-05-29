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
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddCommandModule(module =>
    {
        // Discovers both open generic and concrete handlers
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

If they're in a **different assembly** (e.g., a shared infrastructure library), register them explicitly:

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddCommandModule(module =>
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
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddCommandModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly); // picks up FluentValidationPreHandler<> too
    });
});

// Register your FluentValidation validators
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

If the handler is in a **different assembly**, register it explicitly:

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddCommandModule(module =>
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

## Recipe: Deferred Commands and Integration Events with PostgreSQL

**Problem**: A payment or order workflow must survive process restarts. Commands should run later from a durable inbox, and integration events must publish reliably after the business transaction commits.

**Solution**: Register PostgreSQL inbox and outbox stores, stable message contracts, optional schema bootstrap, and separate processor hosting modules. Schedule commands with `ICommandScheduler`; store cross-boundary events with `IIntegrationOutbox`.

### 1. Define commands and integration events

```csharp
public sealed record ProcessPaymentCommand(Guid PaymentId, decimal Amount) : ICommand;

public sealed record PaymentProcessedIntegrationEvent : IIntegrationEvent
{
    public required Guid PaymentId { get; init; }
}
```

Register handlers as usual. Inbox handlers must be **idempotent** because the processor may deliver the same command more than once after lease expiry or state-update failures.

### 2. Wire LiteBus modules and PostgreSQL stores

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddCommandModule(commands =>
    {
        commands.RegisterFromAssembly(typeof(ProcessPaymentCommand).Assembly);
    });

    liteBus.AddCommandInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>("payments.commands.process-payment", 1);
    });

    liteBus.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<PaymentProcessedIntegrationEvent>("payments.events.payment-processed", 1);
        outbox.UseLiteBusEventDispatcher();
    });

    liteBus.AddPostgreSqlCommandInboxStore(postgres => postgres.UseDataSource(dataSource));
    liteBus.AddPostgreSqlOutboxStore(postgres => postgres.UseDataSource(dataSource));

    // Optional: bootstrap schema on host startup (prefer migration-owned DDL in production).
    liteBus.AddPostgreSqlCommandInboxSchemaHosting();
    liteBus.AddPostgreSqlOutboxSchemaHosting();

    // Processor loops (separate hosting packages; register schema hosting before these).
    liteBus.AddCommandInboxProcessorHosting(host => host.PollInterval = TimeSpan.FromSeconds(1));
    liteBus.AddOutboxProcessorHosting(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

Reference `LiteBus.Inbox.PostgreSql`, `LiteBus.Outbox.PostgreSql`, `LiteBus.Inbox.Extensions.Microsoft.Hosting`, `LiteBus.Outbox.Extensions.Microsoft.Hosting`, and the PostgreSQL schema hosting packages as needed.

For production, copy `PostgreSqlInboxSchema.GetCreateScript` and `PostgreSqlOutboxSchema.GetCreateScript` into your migration pipeline instead of relying on host bootstrap. See [PostgreSQL Schema Management](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management).

### 3. Schedule work and store events in the same transaction

```csharp
await using var transaction = await connection.BeginTransactionAsync(cancellationToken);

var receipt = await commandScheduler.ScheduleAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new CommandScheduleOptions
    {
        IdempotencyKey = $"payment:{paymentId}",
        CorrelationId = correlationId
    },
    cancellationToken);

await integrationOutbox.AddAsync(
    new PaymentProcessedIntegrationEvent { PaymentId = paymentId },
    new OutboxOptions
    {
        MessageId = eventId,
        Topic = "payments",
        CorrelationId = correlationId
    },
    cancellationToken);

await transaction.CommitAsync(cancellationToken);
```

`CommandReceipt<TCommand>` and `OutboxReceipt<TEvent>` confirm storage acceptance, not handler or subscriber completion.

### 4. Package references

```bash
dotnet add package LiteBus.Inbox.PostgreSql
dotnet add package LiteBus.Outbox.PostgreSql
dotnet add package LiteBus.Inbox.Extensions.Microsoft.Hosting
dotnet add package LiteBus.Outbox.Extensions.Microsoft.Hosting
dotnet add package LiteBus.Inbox.PostgreSql.Extensions.Microsoft.Hosting
dotnet add package LiteBus.Outbox.PostgreSql.Extensions.Microsoft.Hosting
```

**Result**: Commands queue in PostgreSQL and execute through `ICommandMediator` when the inbox processor runs. Integration events queue in PostgreSQL and publish through the configured outbox dispatcher when the outbox processor runs. See [Command Inbox](https://github.com/litenova/LiteBus/wiki/Command-Inbox), [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox), and [Processor Hosting](https://github.com/litenova/LiteBus/wiki/Processor-Hosting) for retry, dead-letter, and health-check details.

## Next

Read [Troubleshooting](https://github.com/litenova/LiteBus/wiki/Troubleshooting) for the exceptions these recipes can surface, then [Best Practices](https://github.com/litenova/LiteBus/wiki/Best-Practices) for conventions.
