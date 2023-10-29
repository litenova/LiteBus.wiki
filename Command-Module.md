Commands represent actions meant to change the state of the system. Below is a guide on how to implement and manage commands in your application.

### Command Contracts

Commands can either produce a result or not:

- `ICommand`: Represents a command that doesn't return a result.
- `ICommand<TCommandResult>`: Represents a command that returns a result.

### Command Handler Contracts

Handlers are responsible for the execution of commands. Here's how you define them:

- `ICommandHandler<TCommand>`: An asynchronous handler that does not return a result.
- `ICommandHandler<TCommand, TCommandResult>`: An asynchronous handler that returns a result.

### Main Handlers

The primary handlers perform the main logic of the command. 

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
public class CreateProductCommandWithResultHandler : ICommandHandler<CreateProductCommand, long>
{
    public Task<long> HandleAsync(CreateProductCommand message, CancellationToken cancellationToken = default)
    {
        // Core command processing logic...
    }
}
```

### Command Mediator

The `ICommandMediator` is responsible for sending commands to their respective handlers. 

- `SendAsync(ICommand command)`: Dispatches a command without a result to its appropriate handler.
- `SendAsync<TCommandResult>(ICommand<TCommandResult> command)`: Sends a command to its handler and returns the result.

```csharp
public interface ICommandMediator
{
    Task SendAsync(ICommand command, CancellationToken cancellationToken = default);
    Task<TCommandResult> SendAsync<TCommandResult>(ICommand<TCommandResult> command, CancellationToken cancellationToken = default);
}
```

### Command Pre Handlers

Pre-handlers run before the main handler. Useful for actions like validation or setup. 

```csharp
public class ProductCommandPreHandler : ICommandPreHandler<CreateProductCommand>
{
    public Task PreHandleAsync(CreateProductCommand message, CancellationToken cancellationToken = default)
    {
        // Actions prior to the main handler
    }
}
```

_Global Pre-Handler_: Acts on every command's pre-handle phase.

```csharp
public class GlobalCommandPreHandler : ICommandPreHandler
{
    public Task PreHandleAsync(ICommand message, CancellationToken cancellationToken = default)
    {
        // Global pre-handling actions
    }
}
```

### Command Post-Handlers

Post-handlers function after the main handler. Suitable for cleanup, logging, or wrapping up tasks.

```csharp
public class ProductCommandPostHandler : ICommandPostHandler<CreateProductCommand>
{
    public Task PostHandleAsync(CreateProductCommand message, CancellationToken cancellationToken = default)
    {
        // Actions after the main handler
    }
}
```

_Global Post-Handler_: Acts on every command's post-handle phase.

```csharp
public class GlobalCommandPostHandler : ICommandPostHandler
{
    public Task PostHandleAsync(ICommand message, CancellationToken cancellationToken = default)
    {
        // Global post-handling actions
    }
}
```

### Command Error Handlers

Error handlers catch issues arising during all command handling phases (pre, main, post). They provide a mechanism for graceful error management.

```csharp
public class ProductCommandErrorHandler : ICommandErrorHandler<CreateProductCommand>
{
    public Task HandleErrorAsync(CreateProductCommand message, Exception exception, CancellationToken cancellationToken = default)
    {
        // Error handling logic
    }
}
```

_Global Error Handler_: Captures any error during any phase for all commands.

```csharp
public class GlobalCommandErrorHandler : ICommandErrorHandler
{
    public Task HandleErrorAsync(ICommand message, Exception exception, CancellationToken cancellationToken = default)
    {
        // Global error handling logic
    }
}
```

Thanks to their covariance, handlers can act on a type that's less derived, thereby managing all more derived types.
