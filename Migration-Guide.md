# Migration Guide: LiteBus 2.0 Nullability Changes

## Overview

LiteBus 2.0 introduces a significant change in how nullability is handled in the mediator pattern. Instead of expressing nullability in the mediator interfaces, it's now expressed directly in the message and handler contracts. This change provides more flexibility and better aligns with the principle that message contracts should define their own behavior.

## What Changed

### Mediator Interface Return Types

The mediator interfaces no longer include nullable annotations in their return types:

```csharp
// Old (v1.x)
Task<TResult?> QueryAsync<TResult>(IQuery<TResult> query, ...);
Task<TCommandResult?> SendAsync<TCommandResult>(ICommand<TCommandResult> command, ...);

// New (v2.0)
Task<TResult> QueryAsync<TResult>(IQuery<TResult> query, ...);
Task<TCommandResult> SendAsync<TCommandResult>(ICommand<TCommandResult> command, ...);
```

### Nullability Responsibility

Nullability is now the responsibility of:

1. **Message definitions**: Express nullability in the message return type
2. **Handler implementations**: Ensure the handler returns values consistent with the message contract
3. **Consumers**: Handle nullability based on the message contract

## Migration Steps

### Step 1: Update Message Definitions

Express nullability in your message return types:

```csharp
// For potentially null results:
public class FindProductQuery : IQuery<ProductDto?>
{
    public int ProductId { get; set; }
}

// For guaranteed non-null results:
public class GetProductQuery : IQuery<ProductDto>
{
    public int ProductId { get; set; }
}
```

### Step 2: Update Handler Implementations

Match the nullability in your handlers:

```csharp
// Handler that might return null
public class FindProductQueryHandler : IQueryHandler<FindProductQuery, ProductDto?>
{
    public async Task<ProductDto?> HandleAsync(FindProductQuery query, CancellationToken cancellationToken)
    {
        var product = await _repository.FindByIdAsync(query.ProductId);
        return product != null ? new ProductDto(product) : null;
    }
}

// Handler that guarantees a non-null result
public class GetProductQueryHandler : IQueryHandler<GetProductQuery, ProductDto>
{
    public async Task<ProductDto> HandleAsync(GetProductQuery query, CancellationToken cancellationToken)
    {
        var product = await _repository.FindByIdAsync(query.ProductId);
        if (product == null)
            throw new ProductNotFoundException(query.ProductId);
        return new ProductDto(product);
    }
}
```

### Step 3: Review Consumer Code

Ensure all usages properly handle nullability based on the message contract:

```csharp
// For potentially null results, check for null
var product = await _queryMediator.QueryAsync(new FindProductQuery { ProductId = id });
if (product != null)
{
    // Process product
}

// For guaranteed non-null results, handle exceptions
try
{
    var product = await _queryMediator.QueryAsync(new GetProductQuery { ProductId = id });
    // Process product (guaranteed non-null)
}
catch (ProductNotFoundException ex)
{
    // Handle not found case
}
```

### Step 4: Update Naming Conventions

Consider adopting clear naming conventions to indicate nullability:

| Pattern | Description | Example |
|---------|-------------|---------|
| `Find...` | May return null | `FindProductQuery` |
| `Get...` | Guaranteed non-null | `GetProductQuery` |
| `Try...` | Returns success/failure | `TryCreateOrderCommand` |

## Common Patterns

### Pattern 1: Nullable Query Results

```csharp
// Definition
public class FindUserByEmailQuery : IQuery<UserDto?>
{
    public string Email { get; set; } = string.Empty;
}

// Handler
public class FindUserByEmailQueryHandler : IQueryHandler<FindUserByEmailQuery, UserDto?>
{
    public async Task<UserDto?> HandleAsync(FindUserByEmailQuery query, CancellationToken cancellationToken)
    {
        var user = await _userRepository.FindByEmailAsync(query.Email);
        return user != null ? new UserDto(user) : null;
    }
}

// Usage
var user = await _queryMediator.QueryAsync(new FindUserByEmailQuery { Email = email });
if (user != null)
{
    // User found
}
else
{
    // User not found
}
```

### Pattern 2: Non-Nullable Query Results

```csharp
// Definition
public class GetUserByIdQuery : IQuery<UserDto>
{
    public int UserId { get; set; }
}

// Handler
public class GetUserByIdQueryHandler : IQueryHandler<GetUserByIdQuery, UserDto>
{
    public async Task<UserDto> HandleAsync(GetUserByIdQuery query, CancellationToken cancellationToken)
    {
        var user = await _userRepository.FindByIdAsync(query.UserId);
        if (user == null)
            throw new UserNotFoundException(query.UserId);
        return new UserDto(user);
    }
}

// Usage
try
{
    var user = await _queryMediator.QueryAsync(new GetUserByIdQuery { UserId = id });
    // Process user
}
catch (UserNotFoundException)
{
    // Handle not found
}
```

### Pattern 3: Command with Nullable Result

```csharp
// Definition
public class TryCreateOrderCommand : ICommand<OrderId?>
{
    public List<OrderItem> Items { get; set; } = new();
    public int CustomerId { get; set; }
}

// Handler
public class TryCreateOrderCommandHandler : ICommandHandler<TryCreateOrderCommand, OrderId?>
{
    public async Task<OrderId?> HandleAsync(TryCreateOrderCommand command, CancellationToken cancellationToken)
    {
        if (!await _customerRepository.ExistsAsync(command.CustomerId))
            return null;
            
        var order = new Order(command.CustomerId, command.Items);
        await _orderRepository.SaveAsync(order);
        return new OrderId(order.Id);
    }
}

// Usage
var orderId = await _commandMediator.SendAsync(new TryCreateOrderCommand { 
    CustomerId = customerId,
    Items = items 
});

if (orderId != null)
{
    // Order created successfully
}
else
{
    // Order creation failed
}
```

### Pattern 4: Command with Non-Nullable Result

```csharp
// Definition
public class CreateOrderCommand : ICommand<OrderId>
{
    public List<OrderItem> Items { get; set; } = new();
    public int CustomerId { get; set; }
}

// Handler
public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderId>
{
    public async Task<OrderId> HandleAsync(CreateOrderCommand command, CancellationToken cancellationToken)
    {
        if (!await _customerRepository.ExistsAsync(command.CustomerId))
            throw new CustomerNotFoundException(command.CustomerId);
            
        var order = new Order(command.CustomerId, command.Items);
        await _orderRepository.SaveAsync(order);
        return new OrderId(order.Id);
    }
}

// Usage
try
{
    var orderId = await _commandMediator.SendAsync(new CreateOrderCommand { 
        CustomerId = customerId,
        Items = items 
    });
    
    // Order created successfully
}
catch (CustomerNotFoundException)
{
    // Handle customer not found
}
```

## Troubleshooting

### Compiler Warnings About Null Returns

If you get compiler warnings about possibly returning null from a handler with a non-nullable return type:

```csharp
// Warning: Possible null reference return
public async Task<ProductDto> HandleAsync(GetProductQuery query, CancellationToken cancellationToken)
{
    var product = await _repository.FindByIdAsync(query.ProductId);
    if (product == null)
        return null; // Warning here
    return new ProductDto(product);
}
```

**Solution**: Either throw an exception or change the return type to be nullable:

```csharp
// Option 1: Throw exception
public async Task<ProductDto> HandleAsync(GetProductQuery query, CancellationToken cancellationToken)
{
    var product = await _repository.FindByIdAsync(query.ProductId);
    if (product == null)
        throw new ProductNotFoundException(query.ProductId);
    return new ProductDto(product);
}

// Option 2: Change return type to nullable
public class GetProductQuery : IQuery<ProductDto?> { ... }
```

### Null Reference Exceptions

If you're getting `NullReferenceException` at runtime:

**Solution**: Ensure you're checking for null when using potentially nullable results:

```csharp
var product = await _queryMediator.QueryAsync(new FindProductQuery { ProductId = id });
if (product != null)
{
    Console.WriteLine(product.Name); // Safe
}
```

## Best Practices

1. **Be explicit about nullability**: Use nullable annotations in message return types to clearly communicate intent.

2. **Use consistent naming conventions**: Adopt naming patterns that indicate whether a result might be null.

3. **Document nullability behavior**: Add XML comments to message classes explaining when null might be returned.

4. **Consider using Result types**: For complex success/failure scenarios, consider using a Result pattern instead of null.

5. **Validate inputs early**: Throw exceptions for invalid inputs before processing to avoid null returns.

6. **Test both paths**: Write tests for both the null and non-null return scenarios.

## Additional Resources

- [C# Nullable Reference Types Documentation](https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references)
- [LiteBus Documentation](https://github.com/litenova/LiteBus/wiki)
- [Handling Nulls in C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/nullable-types/)

## Need Help?

If you encounter issues during migration, please [open an issue](https://github.com/litenova/LiteBus/issues) on our GitHub repository.