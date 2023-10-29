The LiteBus library offers a range of advanced features that can be utilized for more specialized cases, ensuring flexibility and scalability.

## Covariant Handling

LiteBus resolves handlers based on the actual type of a message. This offers a lot of flexibility when dealing with base and derived types.

#### Message and Handler Inheritance Example

Consider the given inheritance structure:

```csharp
// The base command
public class CreateFileCommand : ICommand
{
    public string Name { get; set; }
}

// The derived command
public class CreateImageCommand : CreateFileCommand
{
    public int Width { get; set; }
    public int Height { get; set; }
}

// Another derived command without a specific handler
public class CreateDocumentCommand : CreateFileCommand
{
    public string Author { get; set; }
}

// Base command handler
public class CreateFileCommandHandler : ICommandHandler<CreateFileCommand>
{
    public Task HandleAsync(CreateFileCommand command, CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}

// Derived command handler
public class CreateImageCommandHandler : ICommandHandler<CreateImageCommand>
{
    public Task HandleAsync(CreateImageCommand command, CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}
```

#### Handler Resolution for Derived Types

If a `CreateImageCommand` instance is cast to `CreateFileCommand` and then sent, LiteBus will intelligently resolve and deliver it to the `CreateImageCommandHandler`.

```csharp
CreateFileCommand command = new CreateImageCommand();
_mediator.SendAsync(command);
```

#### Handler Resolution for Base Types

For cases like the `CreateDocumentCommand`, which doesn't have a specific handler, LiteBus will deliver it to the closest handler up the inheritance chain, which in this case is `CreateFileCommandHandler`.

```csharp
CreateFileCommand command = new CreateDocumentCommand();
_mediator.SendAsync(command);

// or

var command = new CreateDocumentCommand();
_mediator.SendAsync(command);
```

**Note:** LiteBus will only route the message to the immediate base class' handler if one exists. It won't traverse further up the inheritance chain.

## ExecutionContext

The `ExecutionContext` in LiteBus offers a context representing the current operational scope. This can be especially valuable for tasks that might need to be cancelled partway, offering cooperative cancellation.

#### Accessing the ExecutionContext

Within your handlers, the current `ExecutionContext` can be accessed through the `AmbientExecutionContext`:

```csharp
var currentExecutionContext = AmbientExecutionContext.Current;
var cancellationToken = currentExecutionContext?.CancellationToken;
```

## Generic Messages Support

LiteBus supports the use of generic messages, allowing for a flexible and dynamic crafting of commands, queries, and events based on specific types. This feature is especially beneficial when working with functionalities that need to cater to different data structures, such as logging diverse activities in an application.

Imagine an application where different user actions lead to distinct activity logs:

```csharp
public sealed class LogActivityCommand<TPayload> : ICommand
{
    public string ActivityName { get; set; }
    public TPayload Payload { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}

// Payload structure for product-related activities
public class ProductActivityPayload
{
    public int ProductId { get; set; }
    public string Action { get; set; }
}

// Payload structure for user-related activities
public class UserActivityPayload
{
    public int UserId { get; set; }
    public string UserName { get; set; }
    public string UserAction { get; set; }
}

public sealed class LogActivityCommandHandler<TPayload> : ICommandHandler<LogActivityCommand<TPayload>>
{
    private readonly ActivityLogger _activityLogger;

    public LogActivityCommandHandler(ActivityLogger activityLogger)
    {
        _activityLogger = activityLogger;
    }

    public async Task HandleAsync(LogActivityCommand<TPayload> command, 
                                  CancellationToken cancellationToken = default)
    {
        await _activityLogger.LogAsync(command.ActivityName, command.Payload, cancellationToken);
    }
}
```

In this example, the `LogActivityCommand` employs a generic approach to log various activities. The handler, `LogActivityCommandHandler`, then processes the command, using the underlying `ActivityLogger` to store the log entry. With this generic command structure, you can effortlessly log various activities with different payload structures without having to create multiple command types and handlers.

Pre, post, and error handlers for these generic messages will function as expected, providing a consistent handling experience regardless of the payload's nature.


