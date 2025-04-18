# Getting Started

## Installation

LiteBus is distributed as NuGet packages. You can use either the all-in-one package or select specific modules based on your needs.

### All-in-One Package
```
dotnet add package LiteBus
dotnet add package LiteBus.Extensions.MicrosoftDependencyInjection
```

### Module-Specific Packages

**Command Module:**
```
dotnet add package LiteBus.Commands.Abstractions
dotnet add package LiteBus.Commands
dotnet add package LiteBus.Commands.Extensions.MicrosoftDependencyInjection
```

**Query Module:**
```
dotnet add package LiteBus.Queries.Abstractions
dotnet add package LiteBus.Queries
dotnet add package LiteBus.Queries.Extensions.MicrosoftDependencyInjection
```

**Event Module:**
```
dotnet add package LiteBus.Events.Abstractions
dotnet add package LiteBus.Events
dotnet add package LiteBus.Events.Extensions.MicrosoftDependencyInjection
```

## Basic Configuration

### ASP.NET Core Integration

Register LiteBus in your `Program.cs` or `Startup.cs`:

```csharp
// Program.cs in ASP.NET Core 8
var builder = WebApplication.CreateBuilder(args);

// Add LiteBus with all modules
builder.Services.AddLiteBus(liteBus =>
{
    // Register Command Module
    liteBus.AddCommandModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
    
    // Register Query Module
    liteBus.AddQueryModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
    
    // Register Event Module
    liteBus.AddEventModule(module =>
    {
        module.RegisterFromAssembly(typeof(Program).Assembly);
    });
});
```

### Registration Methods

LiteBus provides several ways to register your handlers:

1. **Assembly Scanning** - Register all handlers from an assembly:
   ```csharp
   module.RegisterFromAssembly(typeof(Program).Assembly);
   ```

2. **Individual Registration** - Register specific types:
   ```csharp
   module.Register<CreateProductCommandHandler>();
   module.Register<GetProductQueryHandler>();
   ```

## Quick Example

Let's implement a simple command to create a product.

### 1. Define the Command

```csharp
public class CreateProductCommand : ICommand<ProductDto>
{
    public required string Name { get; init; }
    public required decimal Price { get; init; }
    public string? Description { get; init; }
}

public class ProductDto
{
    public Guid Id { get; set; }
    public required string Name { get; set; }
    public required decimal Price { get; set; }
    public string? Description { get; set; }
}
```

### 2. Implement the Command Handler

```csharp
public class CreateProductCommandHandler : ICommandHandler<CreateProductCommand, ProductDto>
{
    private readonly IProductRepository _repository;
    
    public CreateProductCommandHandler(IProductRepository repository)
    {
        _repository = repository;
    }
    
    public async Task<ProductDto> HandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        var product = new Product
        {
            Id = Guid.NewGuid(),
            Name = command.Name,
            Price = command.Price,
            Description = command.Description
        };
        
        await _repository.SaveAsync(product, cancellationToken);
        
        return new ProductDto
        {
            Id = product.Id,
            Name = product.Name,
            Price = product.Price,
            Description = product.Description
        };
    }
}
```

### 3. Optional Pre-Handler for Validation

```csharp
public class CreateProductCommandValidator : ICommandPreHandler<CreateProductCommand>
{
    public Task PreHandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrEmpty(command.Name))
            throw new ValidationException("Product name is required");
            
        if (command.Price <= 0)
            throw new ValidationException("Product price must be greater than zero");
            
        return Task.CompletedTask;
    }
}
```

### 4. Optional Post-Handler for Additional Actions

```csharp
public class CreateProductCommandNotifier : ICommandPostHandler<CreateProductCommand, ProductDto>
{
    private readonly IEventMediator _eventMediator;
    
    public CreateProductCommandNotifier(IEventMediator eventMediator)
    {
        _eventMediator = eventMediator;
    }
    
    public async Task PostHandleAsync(CreateProductCommand command, ProductDto? result, CancellationToken cancellationToken = default)
    {
        if (result != null)
        {
            await _eventMediator.PublishAsync(new ProductCreatedEvent
            {
                ProductId = result.Id,
                ProductName = result.Name
            }, cancellationToken);
        }
    }
}
```

### 5. Using the Command Mediator

```csharp
// In a controller or service
public class ProductsController : ControllerBase
{
    private readonly ICommandMediator _commandMediator;
    
    public ProductsController(ICommandMediator commandMediator)
    {
        _commandMediator = commandMediator;
    }
    
    [HttpPost]
    public async Task<ActionResult<ProductDto>> CreateProduct(CreateProductCommand command)
    {
        var product = await _commandMediator.SendAsync(command);
        return Ok(product);
    }
}
```

## Next Steps

After setting up LiteBus and implementing your first command, explore:

- Adding queries for data retrieval
- Publishing events for notifications
- Implementing error handlers
- Using handler tags for conditional execution
- Working with generic commands/queries
