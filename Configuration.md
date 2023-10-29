# Configuration

Below, you can find the details on configuring litebus in your application.

## Nuget Packages

LiteBus modules and features are released in separate **Nuget Packages**. Follow the instructions to install packages:

### Metapackage

The metapackage contains all the features. You can find the configuration of this package in **Configuration** section.

* [`LiteBus`](https://www.nuget.org/packages/LiteBus.Commands) contains the implementation of all features
* [`LiteBus.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection)
  provides integration with Microsoft Dependency Injection. It's useful for ASP.NET Core applications.

### Commands

The commands feature consists of the following packages:

* [`LiteBus.Commands.Abstractions`](https://www.nuget.org/packages/LiteBus.Commands.Abstractions) - contains command
  abstractions such as `ICommand`, `ICommandHandler`, etc.
* [`LiteBus.Commands`](https://www.nuget.org/packages/LiteBus.Commands) - contains the implementation of commands
* [`LiteBus.Commands.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection) -
  provides integration with Microsoft Dependency Injection. It's useful for ASP.NET Core applications.

### Queries

The queries feature consists of the following packages:

* [`LiteBus.Queries.Abstractions`](https://www.nuget.org/packages/LiteBus.Queries.Abstractions) - contains query
  abstractions such as `IQuery`, `IStreamQuery`, `IQueryHandler`, etc.
* [`LiteBus.Queries`](https://www.nuget.org/packages/LiteBus.Queries) - contains the implementation of queries
* [`LiteBus.Queries.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection) -
  provides integration with Microsoft Dependency Injection. It's useful for ASP.NET Core applications.

### Events

The events feature consists of the following packages:

* [`LiteBus.Events.Abstractions`](https://www.nuget.org/packages/LiteBus.Events.Abstractions) - contains event
  abstractions such as `IEvent`, `IEventHandler`, etc.
* [`LiteBus.Events`](https://www.nuget.org/packages/LiteBus.Events) - contains the implementation of events
* [`LiteBus.Events.Extensions.MicrosoftDependencyInjection`](https://www.nuget.org/packages/LiteBus.Extensions.MicrosoftDependencyInjection) -
  provides integration with Microsoft Dependency Injection. It's useful for ASP.NET Core applications.

## Microsoft Dependency Injection (ASP.NET Core, etc.)

You can configure each module of LiteBus as needed in the `ConfigureServices` method of `Startup.cs`:

```csharp
services.AddLiteBus(builder =>
{
    builder.AddCommandModule(builder =>
           {
               builder.RegisterFromAssembly(typeof(CreateProductCommand).Assembly) // Register all handlers from the specified Assembly
                      .Register<ProductValidationHandler>()
                      .Register<ProductAuditingHandler>();
           })
           .AddQueryModule(builder =>
           {
               builder.RegisterFromAssembly(typeof(GetAllProducts).Assembly); 
           })
           .AddEventModule(builder =>
           {
               builder.RegisterFromAssembly(typeof(NumberCreatedEvent).Assembly);
           });
});
```