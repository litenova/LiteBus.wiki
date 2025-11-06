# LiteBus Cheat Sheet

This document provides a concise overview of LiteBus's core constructs, features, and APIs.

---

### Core Concepts

-   **Command**: An intent to change system state. Handled by **exactly one** handler.
-   **Query**: A request for data that does not change state. Handled by **exactly one** handler.
-   **Event**: A notification that something has occurred. Handled by **zero or more** handlers.

---

### Installation & Configuration

**NuGet Packages (for Microsoft DI):**
```shell
dotnet add package LiteBus.Commands.Extensions.Microsoft.DependencyInjection
dotnet add package LiteBus.Queries.Extensions.Microsoft.DependencyInjection
dotnet add package LiteBus.Events.Extensions.Microsoft.DependencyInjection
```

**Configuration (`Program.cs`):**
```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddLiteBus(liteBus =>
{
    // Scan an assembly for all commands, queries, events, and their handlers
    liteBus.AddCommandModule(module => module.RegisterFromAssembly(typeof(Program).Assembly));
    liteBus.AddQueryModule(module => module.RegisterFromAssembly(typeof(Program).Assembly));
    liteBus.AddEventModule(module => module.RegisterFromAssembly(typeof(Program).Assembly));
});

var app = builder.Build();
```

---

### Message & Handler Definitions

| Type | Message Definition | Handler Definition |
| :--- | :--- | :--- |
| **Command** (void) | `public sealed record ShipOrderCommand(...) : ICommand;` | `public sealed class ShipOrderHandler : ICommandHandler<ShipOrderCommand>` |
| **Command** (result) | `public sealed record CreateProductCommand(...) : ICommand<Guid>;` | `public sealed class CreateProductHandler : ICommandHandler<CreateProductCommand, Guid>` |
| **Query** | `public sealed record GetProductQuery(...) : IQuery<ProductDto>;` | `public sealed class GetProductHandler : IQueryHandler<GetProductQuery, ProductDto>` |
| **Stream Query** | `public sealed record StreamProductsQuery(...) : IStreamQuery<ProductDto>;` | `public sealed class StreamProductsHandler : IStreamQueryHandler<StreamProductsQuery, ProductDto>` |
| **Event** | `public sealed record OrderShippedEvent(...) : IEvent;` | `public sealed class OrderShippedHandler : IEventHandler<OrderShippedEvent>` |
| **POCO Event** | `public sealed record OrderShipped { ... };` | `public sealed class OrderShippedHandler : IEventHandler<OrderShipped>` |

---

### Mediator Usage

Inject `ICommandMediator`, `IQueryMediator`, and `IEventPublisher` into your services.

**Commands:**
```csharp
// Fire-and-forget
await _commandMediator.SendAsync(new ShipOrderCommand(...));

// With result
Guid productId = await _commandMediator.SendAsync(new CreateProductCommand(...));
```

**Queries:**
```csharp
// Single result
ProductDto dto = await _queryMediator.QueryAsync(new GetProductQuery(id));

// Stream result
await foreach (var item in _queryMediator.StreamAsync(new StreamProductsQuery()))
{
    // ... process each item
}
```

**Events:**
```csharp
await _eventPublisher.PublishAsync(new OrderShippedEvent(...));
```

---

### Handler Pipeline

Handlers execute in a specific order: **Pre-Handlers → Main Handler → Post-Handlers**.

| Handler Type | Interface / Purpose |
| :--- | :--- |
| **Pre-Handler** | `ICommandPreHandler<T>`, `IQueryPreHandler<T>`, `IEventPreHandler<T>`. For validation, permissions, caching checks. |
| **Validator** | `ICommandValidator<T>`, `IQueryValidator<T>`. Semantic sugar for pre-handlers. |
| **Post-Handler** | `ICommandPostHandler<T, TResult>`, `IQueryPostHandler<T, TResult>`, `IEventPostHandler<T>`. For side effects like notifications, cache invalidation. |
| **Error Handler** | `ICommandErrorHandler<T>`, `IQueryErrorHandler<T>`, `IEventErrorHandler<T>`. Centralized exception logic. |

**Example Validator:**
```csharp
public sealed class CreateProductValidator : ICommandValidator<CreateProductCommand>
{
    public Task ValidateAsync(CreateProductCommand command, CancellationToken ct)
    {
        if (command.Price <= 0)
        {
            throw new ValidationException("Price must be positive.");
        }
        return Task.CompletedTask;
    }
}
```

---

### Advanced Features

**Handler Priority:**
Control execution order for pre/post/event handlers. Lower numbers run first (default: `0`).
```csharp
[HandlerPriority(10)]
public class ValidationHandler : ICommandPreHandler<MyCommand> { /*...*/ }

[HandlerPriority(20)]
public class EnrichmentHandler : ICommandPreHandler<MyCommand> { /*...*/ }
```

**Handler Filtering:**
Select handlers at runtime.
-   **Tags**: Static labels. Untagged handlers always run.
    ```csharp
    [HandlerTag("PublicAPI")]
    public class StrictValidator : ICommandValidator<MyCommand> { /*...*/ }

    // Mediate with tag
    await _commandMediator.SendAsync(command, "PublicAPI");
    ```
-   **Predicates**: Dynamic logic (most powerful with events).
    ```csharp
    var settings = new EventMediationSettings
    {
        Routing = { HandlerPredicate = d => d.HandlerType.Namespace.StartsWith("MyProject.Core") }
    };
    await _eventPublisher.PublishAsync(e, settings);
    ```

**Polymorphic Dispatch:**
A handler for a base type can process derived messages. Applies to **pre/post/error handlers only**.
```csharp
// 1. Define base interface
public interface IAuditableCommand : ICommand { }

// 2. Implement on commands
public record CreateProductCmd(...) : IAuditableCommand, ICommand<Guid>;
public record DeleteUserCmd(...) : IAuditableCommand;

// 3. Handle the base interface
public class AuditingHandler : ICommandPreHandler<IAuditableCommand> { /*...*/ }
```

**Generic Messages & Handlers:**
Create reusable components for common operations (e.g., CRUD).
```csharp
// Generic Message
public record CreateEntityCommand<T>(T Entity) : ICommand<Guid>;

// Generic Handler
public class CreateEntityHandler<T> : ICommandHandler<CreateEntityCommand<T>, Guid> { /*...*/ }

// Register open generic type in module configuration
module.Register(typeof(CreateEntityHandler<>));
```

**Execution Context:**
Share data and control flow within a single mediation pipeline.
```csharp
// Access anywhere in the pipeline
IExecutionContext context = AmbientExecutionContext.Current;

// Share data between handlers
context.Items["UserId"] = "user-123";
var userId = context.Items["UserId"];

// Abort pipeline (e.g., from a pre-handler)
context.Abort(); // For void commands/events
context.Abort(cachedResult); // For queries or commands with results
```

---

### Durable Command Inbox

Guarantees at-least-once execution for critical commands.
-   **Usage**: Add `[StoreInInbox]` attribute to a command.
    ```csharp
    [StoreInInbox]
    public sealed record ProcessPaymentCommand(...) : ICommand;
    ```
-   **Behavior**: `SendAsync` persists the command and returns immediately.
    -   For `ICommand<TResult>`, it returns `Task.FromResult(default(TResult))`.
    -   Ideal for returning an `HTTP 202 Accepted` response.
-   **Configuration**: Requires implementing and registering:
    1.  `ICommandInbox` (stores the command)
    2.  `ICommandInboxProcessor` (fetches and processes commands)
    3.  `CommandInboxProcessorHostedService` (runs the processor)

---

### Advanced Event Mediation

Fine-grained control over event handler execution via `EventMediationSettings`.

```csharp
var settings = new EventMediationSettings
{
    // How handlers are selected
    Routing = new EventMediationRoutingSettings
    {
        Tags = new[] { "Notifications" },
        HandlerPredicate = d => d.Priority < 100
    },
    // How selected handlers are executed
    Execution = new EventMediationExecutionSettings
    {
        // How priority groups run relative to each other (e.g., group 1 vs group 2)
        PriorityGroupsConcurrencyMode = ConcurrencyMode.Sequential, // or Parallel

        // How handlers within the same priority group run
        HandlersWithinSamePriorityConcurrencyMode = ConcurrencyMode.Parallel // or Sequential
    }
};
await _eventPublisher.PublishAsync(myEvent, settings);
```

---

### Testing

-   **Unit Tests**: Test handlers in isolation. Mock dependencies (`IRepository`, etc.). No LiteBus infrastructure is needed.
-   **Integration Tests**: Test the full pipeline.
    -   Inherit from `LiteBusTestBase` (from the `LiteBus.Testing` package) for test isolation.
    -   Use `ServiceCollection` to register handlers and mock dependencies.
    -   Resolve and use the real mediator (`ICommandMediator`, etc.) to send messages.