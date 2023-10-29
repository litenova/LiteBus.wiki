Commands signify actions meant to alter the state of the system. Below, you'll find the components and particulars for implementing and managing commands in your system.

### Command Contracts

Commands can either yield a result or not:

- `ICommand`: Depicts a command that doesn't return a result.
- `ICommand<TCommandResult>`: Depicts a command that does return a result.

### Command Handler Contracts

Handlers bear the responsibility for the execution of commands. Here's how you can define them:

- `ICommandHandler<TCommand>`: Asynchronous handler that does not return a result.
- `ICommandHandler<TCommand, TCommandResult>`: Asynchronous handler that does return a result.

### Main Handlers

The primary handlers execute the core logic of the command. 

```csharp
public class CreateProductCommandHandler : ICommandHandler<CreateProductCommand>
{
    public Task HandleAsync(CreateProductCommand message, CancellationToken cancellationToken = default)
    {
        // Core command processing logic...
    }
}
```

```csharp
public class CreateProductCommandHandler : ICommandHandler<CreateProductCommand, long>
{
    public Task<long> HandleAsync(CreateProductCommand message, CancellationToken cancellationToken = default)
    {
        // Core command processing logic...
    }
}
```

_Note: Synchronous handlers are on the development roadmap and are not present in the current version._

### Command Mediator/Dispatcher

To execute commands, utilize:

- `ICommandMediator`: For mediation.
- `ICommandDispatcher`: For dispatching commands.

Inject either of the above interfaces into your desired class to use them.

### Command Pre Handlers

Pre-handlers function before the main handler gets executed. These are beneficial for tasks like validation, initialization, or setting up resources. 

```csharp
public class ProductCommandPreHandler : ICommandPreHandler<CreateProductCommand>
{
    public Task PreHandleAsync(CreateProductCommand message, CancellationToken cancellationToken = default)
    {
        // Actions to perform before the main handler
    }
}
```

### Command Post-Handlers

Post-handlers execute after the main handler. They can be used for cleanup actions, logging, notifications, or wrapping up processes like committing a transaction.

Given their covariance support, if you target a type that's less derived, it can handle all the more derived types.

```csharp
public class ProductCommandPostHandler : ICommandPostHandler<CreateProductCommand>
{
    public Task PostHandleAsync(CreateProductCommand message, CancellationToken cancellationToken = default)
    {
        // Actions to perform after the main handler
    }
}

public class ProductCommandPostHandlerWithResult : ICommandPostHandler<CreateProductCommand, long>
{
    public Task PostHandleAsync(CreateProductCommand message, long result, CancellationToken cancellationToken = default)
    {
        // Actions to perform after the main handler with access to the result
    }
}
```

### Command Error Handlers

Error handlers capture any issues that emerge during all phases of command handling (pre, main, post). They provide a mechanism to gracefully manage errors and ensure system robustness.

```csharp
public class ProductCommandErrorHandler : ICommandErrorHandler<CreateProductCommand>
{
    public Task HandleErrorAsync(CreateProductCommand message, Exception exception, CancellationToken cancellationToken = default)
    {
        // Error handling logic
    }
}
```

Thanks to covariance, if you target a type that's less derived, this error handler can manage all more derived types.
