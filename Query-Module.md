# Query Module

## Core Concepts

Queries in LiteBus represent requests to retrieve data from the system without modifying state. Following the CQS principle, queries:

- Return data but don't change state
- Have exactly one handler per query type
- Can return single results or streams of data
- Are typically idempotent (same query produces same result)

## Query Contracts

LiteBus provides two primary interfaces for queries:

### `IQuery<TQueryResult>`

```csharp
public interface IQuery<TQueryResult> : IQuery
{
}
```

Use this interface for queries that return a single result of type `TQueryResult`.

### `IStreamQuery<TQueryResult>`

```csharp
public interface IStreamQuery<TQueryResult> : IQuery
{
}
```

Use this interface for queries that return multiple results as a stream (`IAsyncEnumerable<TQueryResult>`). This is useful for:
- Large result sets
- Paginated data
- Real-time data streams

## Query Handlers

### Regular Query Handlers

For queries returning a single result:

```csharp
public class GetProductQueryHandler : IQueryHandler<GetProductQuery, ProductDto>
{
    private readonly IProductRepository _repository;
    
    public GetProductQueryHandler(IProductRepository repository)
    {
        _repository = repository;
    }
    
    public async Task<ProductDto> HandleAsync(GetProductQuery query, CancellationToken cancellationToken = default)
    {
        var product = await _repository.GetByIdAsync(query.ProductId, cancellationToken);
        if (product == null)
            throw new ProductNotFoundException(query.ProductId);
            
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

### Stream Query Handlers

For queries returning multiple results:

```csharp
public class SearchProductsQueryHandler : IStreamQueryHandler<SearchProductsQuery, ProductDto>
{
    private readonly IProductRepository _repository;
    
    public SearchProductsQueryHandler(IProductRepository repository)
    {
        _repository = repository;
    }
    
    public async IAsyncEnumerable<ProductDto> StreamAsync(
        SearchProductsQuery query, 
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        var productStream = _repository.SearchAsync(query.SearchTerm, cancellationToken);
        
        await foreach (var product in productStream.WithCancellation(cancellationToken))
        {
            yield return new ProductDto
            {
                Id = product.Id,
                Name = product.Name,
                Price = product.Price,
                Description = product.Description
            };
        }
    }
}
```

### Pre-Handlers

Pre-handlers execute before the main query handler, useful for validation, logging, or enriching queries:

#### Type-specific pre-handler:

```csharp
public class GetProductQueryValidator : IQueryPreHandler<GetProductQuery>
{
    public Task PreHandleAsync(GetProductQuery query, CancellationToken cancellationToken = default)
    {
        if (query.ProductId == Guid.Empty)
            throw new ValidationException("Product ID must be specified");
            
        return Task.CompletedTask;
    }
}
```

#### Global pre-handler:

```csharp
public class QueryLoggingPreHandler : IQueryPreHandler
{
    private readonly ILogger<QueryLoggingPreHandler> _logger;
    
    public QueryLoggingPreHandler(ILogger<QueryLoggingPreHandler> logger)
    {
        _logger = logger;
    }
    
    public Task PreHandleAsync(IQuery query, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Query of type {QueryType} received at {Timestamp}", 
            query.GetType().Name, DateTime.UtcNow);
        return Task.CompletedTask;
    }
}
```

### Post-Handlers

Post-handlers execute after the main query handler, useful for caching, metrics, or result transformation:

#### Type-specific post-handler:

```csharp
public class GetProductQueryCacheHandler : IQueryPostHandler<GetProductQuery, ProductDto>
{
    private readonly ICache _cache;
    
    public GetProductQueryCacheHandler(ICache cache)
    {
        _cache = cache;
    }
    
    public Task PostHandleAsync(GetProductQuery query, ProductDto? result, 
                             CancellationToken cancellationToken = default)
    {
        if (result != null)
        {
            // Cache the result for future requests
            _cache.Set($"Product:{result.Id}", result, TimeSpan.FromMinutes(10));
        }
        return Task.CompletedTask;
    }
}
```

#### Global post-handler:

```csharp
public class QueryMetricsPostHandler : IQueryPostHandler
{
    private readonly IMetricsRecorder _metrics;
    
    public QueryMetricsPostHandler(IMetricsRecorder metrics)
    {
        _metrics = metrics;
    }
    
    public Task PostHandleAsync(IQuery query, object? result, 
                             CancellationToken cancellationToken = default)
    {
        _metrics.RecordQueryExecution(query.GetType().Name);
        return Task.CompletedTask;
    }
}
```

### Error Handlers

Error handlers catch and process exceptions thrown during query execution:

#### Type-specific error handler:

```csharp
public class GetProductQueryErrorHandler : IQueryErrorHandler<GetProductQuery>
{
    private readonly ILogger<GetProductQueryErrorHandler> _logger;
    
    public GetProductQueryErrorHandler(ILogger<GetProductQueryErrorHandler> logger)
    {
        _logger = logger;
    }
    
    public Task HandleErrorAsync(GetProductQuery query, object? result,
                              Exception exception, CancellationToken cancellationToken = default)
    {
        if (exception is ProductNotFoundException)
        {
            _logger.LogWarning("Product not found: {ProductId}", query.ProductId);
        }
        else
        {
            _logger.LogError(exception, "Error retrieving product {ProductId}", query.ProductId);
        }
        
        return Task.CompletedTask;
    }
}
```

#### Global error handler:

```csharp
public class GlobalQueryErrorHandler : IQueryErrorHandler
{
    private readonly ILogger<GlobalQueryErrorHandler> _logger;
    
    public GlobalQueryErrorHandler(ILogger<GlobalQueryErrorHandler> logger)
    {
        _logger = logger;
    }
    
    public Task HandleErrorAsync(IQuery query, object? result,
                              Exception exception, CancellationToken cancellationToken = default)
    {
        _logger.LogError(exception, "Error executing query of type {QueryType}", 
            query.GetType().Name);
        return Task.CompletedTask;
    }
}
```

## Query Mediator

The `IQueryMediator` interface provides methods to execute queries:

```csharp
public interface IQueryMediator : IRegistrableQueryConstruct
{
    Task<TQueryResult?> QueryAsync<TQueryResult>(IQuery<TQueryResult> query, 
                                              QueryMediationSettings? queryMediationSettings = null, 
                                              CancellationToken cancellationToken = default);
                                              
    IAsyncEnumerable<TQueryResult> StreamAsync<TQueryResult>(IStreamQuery<TQueryResult> query, 
                                                          QueryMediationSettings? queryMediationSettings = null, 
                                                          CancellationToken cancellationToken = default);
}
```

### Usage Examples

```csharp
// Execute a regular query
var product = await _queryMediator.QueryAsync(new GetProductQuery { ProductId = productId });

// Execute a stream query
await foreach (var product in _queryMediator.StreamAsync(
    new SearchProductsQuery { SearchTerm = "phone" }))
{
    // Process each product as it arrives
    Console.WriteLine(product.Name);
}

// Execute a query with tag
var result = await _queryMediator.QueryAsync(
    new GetProductQuery { ProductId = productId }, 
    "CacheEnabled");
```

## Advanced Features

### Execution Context

Like with commands, the execution context is available throughout the query handling process:

```csharp
// Access execution context in any handler
var executionContext = AmbientExecutionContext.Current;
```

Example of using execution context for caching decisions:

```csharp
public class CachingPreHandler : IQueryPreHandler<GetProductQuery>
{
    private readonly ICache _cache;
    
    public CachingPreHandler(ICache cache)
    {
        _cache = cache;
    }
    
    public Task PreHandleAsync(GetProductQuery query, CancellationToken cancellationToken = default)
    {
        // Check if caching is enabled via tag
        if (AmbientExecutionContext.Current.Tags.Contains("CacheEnabled"))
        {
            var cachedProduct = _cache.Get<ProductDto>($"Product:{query.ProductId}");
            if (cachedProduct != null)
            {
                // Return the cached result and skip further processing
                AmbientExecutionContext.Current.Abort(cachedProduct);
            }
        }
        return Task.CompletedTask;
    }
}
```

### Generic Queries

LiteBus supports generic queries for flexible data retrieval:

```csharp
public class GetEntityByIdQuery<TEntity, TKey> : IQuery<TEntity> 
    where TEntity : class
{
    public required TKey Id { get; init; }
}

public class GetEntityByIdQueryHandler<TEntity, TKey> : IQueryHandler<GetEntityByIdQuery<TEntity, TKey>, TEntity> 
    where TEntity : class
{
    private readonly IRepository<TEntity, TKey> _repository;
    
    public GetEntityByIdQueryHandler(IRepository<TEntity, TKey> repository)
    {
        _repository = repository;
    }
    
    public Task<TEntity> HandleAsync(GetEntityByIdQuery<TEntity, TKey> query, 
                                   CancellationToken cancellationToken = default)
    {
        return _repository.GetByIdAsync(query.Id, cancellationToken);
    }
}
```

Usage:

```csharp
var product = await _queryMediator.QueryAsync(
    new GetEntityByIdQuery<Product, Guid> { Id = productId });
```

### Tag-Based Query Handling

Filter query handlers based on the execution context using tags:

```csharp
[HandlerTag("DetailedView")]
public class DetailedProductQueryHandler : IQueryHandler<GetProductQuery, ProductDto>
{
    // Return detailed product information
}

[HandlerTag("SummaryView")]
public class SummaryProductQueryHandler : IQueryHandler<GetProductQuery, ProductDto>
{
    // Return simplified product information
}
```

Execute with specific tag:

```csharp
// Using settings object
var result = await _queryMediator.QueryAsync(query, new QueryMediationSettings
{
    Filters = { Tags = ["DetailedView"] }
});

// Or using extension method
var result = await _queryMediator.QueryAsync(query, "DetailedView");
```

### Handler Ordering

Control the execution sequence of pre-handlers and post-handlers using the `HandlerOrder` attribute:

```csharp
// Pre-handlers execute in ascending order
[HandlerOrder(1)]
public class SecurityPreHandler : IQueryPreHandler<GetUserQuery>
{
    // Executes first - check permissions
}

[HandlerOrder(2)]
public class LoggingPreHandler : IQueryPreHandler<GetUserQuery>
{
    // Executes second - log the request
}

// Post-handlers also execute in ascending order
[HandlerOrder(1)]
public class MetricsPostHandler : IQueryPostHandler<GetUserQuery, UserDto>
{
    // Executes first after main handler - record metrics
}

[HandlerOrder(2)]
public class EnrichmentPostHandler : IQueryPostHandler<GetUserQuery, UserDto>
{
    // Executes second after main handler - enrich the result
}
```

### Aborting Query Execution

Query execution can be aborted during any phase:

```csharp
public class CacheCheckPreHandler : IQueryPreHandler<GetProductQuery>
{
    private readonly ICache _cache;
    
    public CacheCheckPreHandler(ICache cache)
    {
        _cache = cache;
    }
    
    public Task PreHandleAsync(GetProductQuery query, CancellationToken cancellationToken = default)
    {
        var cachedResult = _cache.Get<ProductDto>($"Product:{query.ProductId}");
        if (cachedResult != null)
        {
            // Return cached result and abort query execution
            AmbientExecutionContext.Current.Abort(cachedResult);
        }
        return Task.CompletedTask;
    }
}
```

For stream queries, aborting will stop the stream generation:

```csharp
public class AuthorizationPreHandler : IQueryPreHandler<StreamProductsQuery>
{
    public Task PreHandleAsync(StreamProductsQuery query, CancellationToken cancellationToken = default)
    {
        if (!UserHasPermission())
        {
            // Abort the stream query - will return empty stream
            AmbientExecutionContext.Current.Abort();
        }
        return Task.CompletedTask;
    }
}
```

### Polymorphic Handler Dispatch

LiteBus supports polymorphic handler dispatch in query pre-handlers, post-handlers, and error handlers, allowing you to create handlers that process entire hierarchies of queries:

```csharp
// Base query for all entity retrieval operations
public abstract class EntityQuery<TResult> : IQuery<TResult>
{
    public Guid Id { get; set; }
    public bool IncludeDeleted { get; set; }
}

// Derived queries for specific entity types
public class GetProductQuery : EntityQuery<ProductDto> { }
public class GetCustomerQuery : EntityQuery<CustomerDto> { }
public class GetOrderQuery : EntityQuery<OrderDto> { }

// A single pre-handler that handles all entity queries
public class EntityQueryCachePreHandler<TResult> : IQueryPreHandler<EntityQuery<TResult>>
{
    private readonly ICacheService _cacheService;
    
    public EntityQueryCachePreHandler(ICacheService cacheService)
    {
        _cacheService = cacheService;
    }
    
    public Task PreHandleAsync(EntityQuery<TResult> query, CancellationToken cancellationToken = default)
    {
        var cacheKey = $"{query.GetType().Name}:{query.Id}";
        var cachedResult = _cacheService.Get<TResult>(cacheKey);
        
        if (cachedResult != null && (!query.IncludeDeleted || _cacheService.Get<bool>($"{cacheKey}:IsDeleted") == false))
        {
            AmbientExecutionContext.Current.Abort(cachedResult);
        }
        
        return Task.CompletedTask;
    }
}
```

Take the following example of a financial reporting application where polymorphic handler dispatch enables consistent validation and authorization:

```csharp
// Base financial report query
public abstract class FinancialReportQuery<TResult> : IQuery<TResult>
{
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public string UserId { get; set; }
}

// Specific report queries
public class RevenueForecastQuery : FinancialReportQuery<RevenueForecastDto> 
{
    public List<string> ProductLines { get; set; } = new();
}

public class ExpenseReportQuery : FinancialReportQuery<ExpenseReportDto> 
{
    public List<string> Departments { get; set; } = new();
}

// Permission validation for all financial reports
public class FinancialReportPermissionPreHandler<TResult> : IQueryPreHandler<FinancialReportQuery<TResult>>
{
    private readonly IPermissionService _permissionService;
    
    public FinancialReportPermissionPreHandler(IPermissionService permissionService)
    {
        _permissionService = permissionService;
    }
    
    public async Task PreHandleAsync(FinancialReportQuery<TResult> query, CancellationToken cancellationToken = default)
    {
        var permissions = await _permissionService.GetUserPermissions(query.UserId);
        
        if (!permissions.Contains("ViewFinancialReports"))
        {
            throw new UnauthorizedAccessException("User does not have permission to view financial reports");
        }
        
        // Additional checks for specific report types
        if (query is ExpenseReportQuery && !permissions.Contains("ViewExpenseReports"))
        {
            throw new UnauthorizedAccessException("User does not have permission to view expense reports");
        }
    }
}

// Date range validation for all financial reports
public class DateRangeValidationPreHandler<TResult> : IQueryPreHandler<FinancialReportQuery<TResult>>
{
    public Task PreHandleAsync(FinancialReportQuery<TResult> query, CancellationToken cancellationToken = default)
    {
        if (query.StartDate > query.EndDate)
        {
            throw new ValidationException("Start date must be before end date");
        }
        
        var threeYearsAgo = DateTime.UtcNow.AddYears(-3);
        if (query.StartDate < threeYearsAgo)
        {
            throw new ValidationException("Historical data is only available for the past 3 years");
        }
        
        return Task.CompletedTask;
    }
}
```

This polymorphic behavior is enabled by the type system's contravariance, indicated by the `in` keyword in handler interfaces like `IQueryPreHandler<in TQuery>`. When multiple handlers could apply to a query based on its inheritance hierarchy, LiteBus selects the most specific applicable handler first.

## Query Mediation Settings

`QueryMediationSettings` controls how queries are processed:

```csharp
var settings = new QueryMediationSettings
{
    Filters = 
    {
        Tags = ["DataMart", "ReadOnly"]  // Only handlers with these tags will execute
    }
};

var result = await _queryMediator.QueryAsync(query, settings);
```

## Best Practices

1. **Keep queries focused** - Each query should retrieve a specific set of data
2. **Use descriptive names** - Name queries with nouns describing the data (e.g., `GetProductQuery`)
3. **Return DTOs** - Return data transfer objects rather than domain entities
4. **Consider caching** - Use post-handlers to cache query results when appropriate
5. **Use stream queries for large datasets** - Avoid loading large result sets into memory at once
6. **Keep queries side-effect free** - Queries should never modify state
7. **Consider pagination** - For large collections, implement pagination parameters
8. **Use appropriate error handling** - Define clear error handling strategies for queries