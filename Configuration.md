## Nuget Packages

`LiteBus` has different **Nuget Packages** for its various modules and features. Add these packages to your project as needed:

### All-in-One Package

* [`LiteBus`](https://www.nuget.org/packages/LiteBus.Commands) - Contains all feature implementations.
* [`LiteBus.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection) - Integrates with Microsoft Dependency Injection. Suitable for ASP.NET Core applications.

### Command Module Packages

These packages provide components for handling commands, which include:

  - `ICommand`: A command without a result.
  - `ICommand<TResult>`: A command that returns a result.

* [`LiteBus.Commands.Abstractions`](https://www.nuget.org/packages/LiteBus.Commands.Abstractions) - Holds abstractions like `ICommand`, and `ICommand<TResult>`.
* [`LiteBus.Commands`](https://www.nuget.org/packages/LiteBus.Commands) - Contains the command implementations.
* [`LiteBus.Commands.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection) - Integrates with Microsoft Dependency Injection. Suitable for ASP.NET Core projects.

### Query Module Packages

These packages provide components for handling queries, including:

  - `IQuery<TResult>`: Standard query.
  - `IStreamQuery<TResult>`: Query that yields `IAsyncEnumerable<TResult>`.

* [`LiteBus.Queries.Abstractions`](https://www.nuget.org/packages/LiteBus.Queries.Abstractions) - Contains abstractions like `IQuery<TResult>` and `IStreamQuery<TResult>`.
* [`LiteBus.Queries`](https://www.nuget.org/packages/LiteBus.Queries) - Holds the query implementations.
* [`LiteBus.Queries.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection) - Integrates with Microsoft Dependency Injection.

### Event Module Packages

These packages offer components for handling events:

  - `IEvent`: Represents an event.

* [`LiteBus.Events.Abstractions`](https://www.nuget.org/packages/LiteBus.Events.Abstractions) - Contains event abstractions like `IEvent`.
* [`LiteBus.Events`](https://www.nuget.org/packages/LiteBus.Events) - Implements the events.
* [`LiteBus.Events.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection) - Integrates with Microsoft Dependency Injection.

## Configuring with Microsoft Dependency Injection (For ASP.NET Core)

To set up `LiteBus` modules for ASP.NET Core, use the `ConfigureServices` method in `Startup.cs`:

```csharp
services.AddLiteBus(builder =>
{
    builder.AddCommandModule(builder =>
    {
        builder.RegisterFromAssembly(typeof(CreateProductCommand).Assembly) // Registers all handlers from a specific assembly.
               .Register<ProductValidationHandler>()
               .Register<ProductAuditingHandler>();
    })
    .AddQueryModule(builder =>
    {
        builder.RegisterFromAssembly(typeof(GetAllProducts).Assembly); 
    })
    .AddEventModule(builder =>
    {
        builder.RegisterFromAssembly(typeof(ProductCreatedEvent).Assembly);
    });
});
```

``RegisterFromAssembly``: This method registers all handlers from a specified assembly.

``Register<T>``: This method registers a specific handler. Any type of handler or message can be registered via this method.