LiteBus provides a way to specify the order in which handlers should be executed when multiple handlers are present for a given message. This is particularly useful when the order of operations is critical, such as in transactional operations or when one handler's output is dependent on another's.

### Using `HandlerOrderAttribute`

Handlers can be ordered using the `HandlerOrderAttribute`. By decorating your handler classes with this attribute, you indicate the relative order in which they should be invoked.

#### How It Works

When you apply the `HandlerOrderAttribute` to your handlers, LiteBus will inspect these attributes and sort the handlers accordingly before executing them. The lower the value, the earlier the handler will be executed.

#### Example

Consider the following example where multiple event handlers are assigned an order of execution for a `ProductCreatedEvent`:

```csharp
[HandlerOrder(1)]
public class InventoryUpdateEventHandler : IEventHandler<ProductCreatedEvent>
{
    public Task HandleAsync(ProductCreatedEvent @event, CancellationToken cancellationToken = default)
    {
        // Update inventory logic here...
    }
}

[HandlerOrder(2)]
public class NotificationEventHandler : IEventHandler<ProductCreatedEvent>
{
    public Task HandleAsync(ProductCreatedEvent @event, CancellationToken cancellationToken = default)
    {
        // Send notification logic here...
    }
}

[HandlerOrder(3)]
public class ReportingEventHandler : IEventHandler<ProductCreatedEvent>
{
    public Task HandleAsync(ProductCreatedEvent @event, CancellationToken cancellationToken = default)
    {
        // Update reporting system logic here...
    }
}
```

In the above example, when a `ProductCreatedEvent` is published, the `InventoryUpdateEventHandler` will be executed first, followed by `NotificationEventHandler`, and finally `ReportingEventHandler`. This sequence is determined by the order specified in their respective `HandlerOrderAttribute`.
