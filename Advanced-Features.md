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

LiteBus supports generic messages, enabling you to craft commands, queries, and events that can be tailored based on specific types. This ensures a flexible, type-safe mechanism for structuring your messages with varying payloads.

Imagine you're developing an e-commerce system, and you want to log different activities in a unified manner:

\```csharp
public sealed class ActivityLogCommand<TActivityDetail> : ICommand
{
    public TActivityDetail Detail { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}

public sealed class ProductViewedActivity
{
    public string ProductName { get; set; }
    public string ViewerUserId { get; set; }
}

public sealed class OrderPlacedActivity
{
    public string OrderId { get; set; }
    public decimal TotalAmount { get; set; }
}

public sealed class ActivityLogCommandHandler<TActivityDetail> : ICommandHandler<ActivityLogCommand<TActivityDetail>>
{
    public Task HandleAsync(ActivityLogCommand<TActivityDetail> command, 
                            CancellationToken cancellationToken = default)
    {
        // ... log the activity to a database or an external service ...
    }
}
\```

Using the generic `ActivityLogCommand`, you can easily log different types of activities without needing separate command definitions for each activity type. The generic handler processes the log command, regardless of the specific activity detail.

Moreover, the associated pre, post, and error handlers for generic messages operate as anticipated, ensuring you have the same reliable functionality and behavior irrespective of the message's generic nature.
