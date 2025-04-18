# Cross-Cutting Concerns

This section covers features and patterns that apply across all LiteBus modules.

## Execution Context

The execution context is a central component in LiteBus that provides access to contextual information during message processing. It's available throughout the entire pipeline (pre-handlers, main handlers, post-handlers, and error handlers).

### Accessing the Execution Context

```csharp
// Access the current execution context in any handler
var executionContext = AmbientExecutionContext.Current;
```

LiteBus uses `AsyncLocal<T>` to maintain the execution context across asynchronous operations, ensuring it follows the logical execution flow even across await points.

### Execution Context Properties

The execution context provides:

#### Cancellation Token

```csharp
public Task HandleAsync(MyCommand command, CancellationToken cancellationToken = default)
{
    // The cancellation token provided here is also available in the execution context
    var tokenFromContext = AmbientExecutionContext.Current.CancellationToken;
    
    // Both are the same token
    Debug.Assert(cancellationToken == tokenFromContext);
    
    return DoSomethingAsync(cancellationToken);
}
```

#### Items Dictionary

The execution context provides a dictionary for sharing data between handlers:

```csharp
// In a pre-handler
public Task PreHandleAsync(MyCommand command, CancellationToken cancellationToken = default)
{
    // Store data for later handlers
    AmbientExecutionContext.Current.Items["UserId"] = GetCurrentUserId();
    AmbientExecutionContext.Current.Items["Timestamp"] = DateTime.UtcNow;
    return Task.CompletedTask;
}

// In a main handler
public Task HandleAsync(MyCommand command, CancellationToken cancellationToken = default)
{
    // Access data from pre-handler
    if (AmbientExecutionContext.Current.Items.TryGetValue("UserId", out var userId))
    {
        // Use the userId
    }
    return Task.CompletedTask;
}
```

#### Tags Collection

The execution context exposes the tags specified during message mediation:

```csharp
public Task HandleAsync(MyCommand command, CancellationToken cancellationToken = default)
{
    var tags = AmbientExecutionContext.Current.Tags;
    
    if (tags.Contains("AdminAction"))
    {
        // Apply special handling for admin actions
    }
    
    return Task.CompletedTask;
}
```

#### Abort Method

The execution context provides an `Abort` method to terminate execution early:

```csharp
public Task PreHandleAsync(GetProductQuery query, CancellationToken cancellationToken = default)
{
    var cachedResult = _cache.Get<ProductDto>($"Product:{query.ProductId}");
    if (cachedResult != null)
    {
        // Return cached result and abort further processing
        AmbientExecutionContext.Current.Abort(cachedResult);
    }
    return Task.CompletedTask;
}
```

### Creating Execution Context Scopes

For advanced scenarios, you can create custom execution context scopes:

```csharp
// Create a new execution context
var executionContext = new ExecutionContext(CancellationToken.None, new[] { "CustomTag" });

// Use the context within a scope
using (AmbientExecutionContext.CreateScope(executionContext))
{
    // Code here has access to the execution context via AmbientExecutionContext.Current
    
    // Perform operations with the context
}
// Previous context (if any) is automatically restored here
```

## Handler Tags

LiteBus supports tagging handlers to selectively execute them based on the execution context.

### Applying Tags to Handlers

There are two attributes for applying tags:

#### Single Tag

```csharp
[HandlerTag("Reporting")]
public class ReportingEventHandler : IEventHandler<DataUpdatedEvent>
{
    // This handler only executes when the "Reporting" tag is specified
}
```

#### Multiple Tags

```csharp
[HandlerTags("Admin", "Reporting")]
public class AdminReportingHandler : IEventHandler<SystemMetricsEvent>
{
    // This handler executes when either "Admin" or "Reporting" tags are specified
}

// You can also apply multiple HandlerTag attributes
[HandlerTag("Admin")]
[HandlerTag("Reporting")]
public class MultiTaggedHandler : IEventHandler<SystemMetricsEvent>
{
    // Same effect as above
}
```

### Specifying Tags During Mediation

Tags can be specified when sending commands, executing queries, or publishing events:

```csharp
// Using the tag parameter in extension methods
await _commandMediator.SendAsync(command, "Admin");
var result = await _queryMediator.QueryAsync(query, "Reporting");
await _eventPublisher.PublishAsync(event, "Notifications");

// Using settings objects
await _commandMediator.SendAsync(command, new CommandMediationSettings
{
    Filters = { Tags = ["Admin", "HighPriority"] }
});

await _queryMediator.QueryAsync(query, new QueryMediationSettings
{
    Filters = { Tags = ["Reporting", "ReadOnly"] }
});

await _eventPublisher.PublishAsync(event, new EventMediationSettings
{
    Filters = { Tags = ["Notifications", "External"] }
});
```

### Tag Selection Logic

When tags are specified during mediation:

1. Handlers with no tags are always executed
2. Handlers with at least one matching tag are executed
3. Handlers with tags but no matching tags are skipped

This allows for flexible handler selection based on execution context.

## Handler Ordering

Control the execution sequence of handlers using the `HandlerOrder` attribute:

```csharp
[HandlerOrder(1)]
public class FirstHandler : IEventHandler<SystemEvent>
{
    // Executes first
}

[HandlerOrder(2)]
public class SecondHandler : IEventHandler<SystemEvent>
{
    // Executes second
}

// If no order is specified, default is 0
public class DefaultOrderHandler : IEventHandler<SystemEvent>
{
    // Executes before FirstHandler
}
```

For event handlers, this controls the execution order of all handlers for an event.

For pre-handlers and post-handlers (across all modules), this controls the sequence in which they execute:

```csharp
[HandlerOrder(1)]
public class ValidationPreHandler : ICommandPreHandler<CreateUserCommand>
{
    // Executes first
}

[HandlerOrder(2)]
public class EnrichmentPreHandler : ICommandPreHandler<CreateUserCommand>
{
    // Executes second
}
```

## Testing with LiteBus

### Unit Testing Handlers

To unit test handlers, you can instantiate them directly:

```csharp
[Fact]
public async Task CreateProductCommandHandler_ShouldCreateProduct()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    mockRepository.Setup(r => r.SaveAsync(It.IsAny<Product>(), It.IsAny<CancellationToken>()))
                 .Returns(Task.CompletedTask);
    
    var handler = new CreateProductCommandHandler(mockRepository.Object);
    var command = new CreateProductCommand { Name = "Test Product", Price = 9.99m };
    
    // Act
    var result = await handler.HandleAsync(command, CancellationToken.None);
    
    // Assert
    Assert.NotNull(result);
    Assert.Equal("Test Product", result.Name);
    mockRepository.Verify(r => r.SaveAsync(It.IsAny<Product>(), It.IsAny<CancellationToken>()), Times.Once);
}
```

### Integration Testing with LiteBus

For integration tests, you can configure LiteBus with test services:

```csharp
public class CommandIntegrationTests
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ICommandMediator _commandMediator;
    
    public CommandIntegrationTests()
    {
        // Set up service collection
        var services = new ServiceCollection();
        
        // Add test repositories
        services.AddSingleton<IProductRepository, InMemoryProductRepository>();
        
        // Add LiteBus
        services.AddLiteBus(liteBus =>
        {
            liteBus.AddCommandModule(builder =>
            {
                builder.RegisterFromAssembly(typeof(CreateProductCommand).Assembly);
            });
        });
        
        _serviceProvider = services.BuildServiceProvider();
        _commandMediator = _serviceProvider.GetRequiredService<ICommandMediator>();
    }
    
    [Fact]
    public async Task CreateProductCommand_ShouldCreateProduct()
    {
        // Arrange
        var repository = _serviceProvider.GetRequiredService<IProductRepository>();
        var command = new CreateProductCommand { Name = "Test Product", Price = 9.99m };
        
        // Act
        var result = await _commandMediator.SendAsync(command);
        
        // Assert
        Assert.NotNull(result);
        var savedProduct = await repository.GetByIdAsync(result.Id);
        Assert.NotNull(savedProduct);
        Assert.Equal("Test Product", savedProduct.Name);
    }
}
```

### Mocking Mediators

To test code that uses mediators, you can mock them:

```csharp
[Fact]
public async Task ProductController_CreateProduct_ShouldReturnCreatedProduct()
{
    // Arrange
    var mockMediator = new Mock<ICommandMediator>();
    mockMediator.Setup(m => m.SendAsync(It.IsAny<CreateProductCommand>(), null, It.IsAny<CancellationToken>()))
               .ReturnsAsync(new ProductDto { Id = Guid.NewGuid(), Name = "Test Product" });
    
    var controller = new ProductController(mockMediator.Object);
    var command = new CreateProductCommand { Name = "Test Product", Price = 9.99m };
    
    // Act
    var result = await controller.CreateProduct(command);
    
    // Assert
    var actionResult = Assert.IsType<OkObjectResult>(result);
    var returnValue = Assert.IsType<ProductDto>(actionResult.Value);
    Assert.Equal("Test Product", returnValue.Name);
}
```

## Performance Considerations

### Handler Resolution

LiteBus optimizes handler resolution by:

1. Caching message descriptors and handler registrations
2. Using lazy initialization of handlers
3. Minimizing reflection usage during message processing

### Reducing Allocations

To minimize allocations in performance-critical paths:

- Consider using object pools for frequently used message types
- Be mindful of closures in async handlers which may capture variables

### Generic Message Handling

When using generic messages, be aware that LiteBus creates different handler instances for each type parameter combination:

```csharp
// These will be handled by different handler instances
await _commandMediator.SendAsync(new GenericCommand<Product> { /* ... */ });
await _commandMediator.SendAsync(new GenericCommand<User> { /* ... */ });
```

For high-throughput scenarios with many generic type parameters, this can increase memory usage.

### Cancellation Support

Always respect cancellation tokens in long-running handlers:

```csharp
public async Task HandleAsync(ProcessLargeDataCommand command, CancellationToken cancellationToken = default)
{
    foreach (var batch in command.DataBatches)
    {
        // Check cancellation token regularly
        cancellationToken.ThrowIfCancellationRequested();
        
        await ProcessBatchAsync(batch, cancellationToken);
    }
}
```

### Parallel Event Processing

For events with multiple handlers, LiteBus processes handlers sequentially by default. For advanced scenarios requiring parallel processing, consider implementing a custom mediation strategy.

## Best Practices

1. **Maintain Handler Independence** - Handlers should function independently, avoiding shared mutable state
2. **Use Execution Context for Cross-Cutting Concerns** - Leverage Items dictionary for passing contextual data between handlers
3. **Respect Cancellation Tokens** - Always propagate and check cancellation tokens in longer operations
4. **Tag Handlers Consistently** - Develop a consistent tagging strategy for your application
5. **Control Handler Order Intentionally** - Use explicit ordering when handler sequence matters