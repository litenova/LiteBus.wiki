Commands are intended to perform actions that change the state of the system. To use commands follow the instructions below.

#### Command Contracts 

Specify your commands by implementing them.

* `ICommand` is a command without a result
* `ICommand<TCommandResult>` a command with result

#### Command Handler Contracts

* `ICommandHandler<TCommand>` an asynchronous command handler that does not return a result
* `ICommandHandler<TCommand, TCommandResult>` an asynchronous command handler that returns a result
* `ISyncCommandHandler<TCommand>` a synchronous command handler that does not return a result
* `ISyncCommandHandler<TCommand, TCommandResult>` a synchronous command handler that returns a result

#### Command Mediator/Dispatcher

You can execute your commands using the `ICommandMediator` or `ICommandDispatcher`. Use them by Injecting one of the interfaces into your desired class.

#### Command Pre Handlers

Pre-handlers allow you to perform actions before a command gets handled. They are handy for performing validation and starting transactions. By implementing the pre-handlers, the pre-handlers are executed automatically when executing a command. 

* `ICommandPreHandler<TCommand>` This generic pre-handler is executed on the pre-handle phase of the specified `TCommand`. This pre-handler supports generic variance. 
* `ICommandPreHandler` This pre-handler acts as a global command pre-handler. It's executed on every command pre-handle phase.

#### Command Post-Handlers

Post-handlers allow you to perform actions after a command gets handled. They are handy for committing transactions and auditing. By implementing the post-handlers, the post-handlers are executed automatically when executing a command.

* `ICommandPostHandler<TCommand>` This generic post-handler is executed on the post-handle phase of the specified `TCommand`. This post-handler supports generic variance.
* `ICommandPostHandler<TCommand, TCommandResult>` This generic post-handler is executed on the post-handle phase of the specified `TCommand`, which has the `TCommandResult` type.
* `ICommandPostHandler` This post-handler acts as a global command post-handler. It's executed on every command post-handle phase.

#### Command Error Handlers

Error handlers allow you to catch and handle any errors thrown during the pre-handle, handle, and post-handle phases of a command. You can implement error handlers by deriving from the following:

* `ICommandErrorHandler<TCommand>` This generic post-handler is executed on any phase of the specified command that runs into an error. It supports generic variance.
* `ICommandErrorHandler` Acts as the global command error handler.

#### Examples

A Command without Result

```c#
    // A command without a result
    public class CreateProductCommand : ICommand
    {
        public string Title { get; set; }
    }

    // The async handler
    public class CreateProductCommandHandler : ICommandHandler<CreateProductCommand>
    {
        public Task HandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
        {
            // Process here...
        }
    }
    
    // The sync handler
    public class CreateProductSyncCommandHandler : ISyncCommandHandler<CreateProductCommand>
    {
        public void Handle(CreateProductCommand command)
        {
            // Process here...
        }
    }
    
    // The pre handler
    public class ProductCommandPreHandler : ICommandPreHandler<CreateProductCommand>
    {
        public Task PreHandleAsync(IHandleContext<CreateProductCommand> context)
        {
            // You can access the command through the context
            // Process here...
        }
    }
    
    // The post handler
    public class ProductCommandPostHandler : ICommandPostHandler<CreateProductCommand, long>
    {
        public Task PostHandleAsync(IHandleContext<CreateProductCommand, long> context)
        {
            // You can access the command and its result through the context
            // Process here...
        }
    }    
```

A command with the result
```c#
    // A command with the result
    public class CreateProductCommand : ICommand<long>
    {
        public string Title { get; set; }
    }

    // The async handler
    public class CreateProductCommandHandler : ICommandHandler<CreateProductCommand, long>
    {
        public Task<long> HandleAsync(CreateProductCommand command, CancellationToken cancellationToken = default)
        {
            // Process here...
        }
    }
    
    // The sync handler
    public class CreateProductSyncCommandHandler : ISyncCommandHandler<CreateProductCommand, long>
    {
        public long Handle(CreateProductCommand command)
        {
            // Process here...
        }
    }
    
    // The pre handler
    public class ProductCommandPreHandler : ICommandPreHandler<CreateProductCommand>
    {
        public Task PreHandleAsync(IHandleContext<CreateProductCommand> context)
        {
            // You can access the command through the context
            // Process here...
        }
    }
    
    // The post handler
    public class ProductCommandPostHandler : ICommandPostHandler<CreateProductCommand>
    {
        public Task PostHandleAsync(IHandleContext<CreateProductCommand> context)
        {
            // You can access the command through the context
            // Process here...
        }
    }    
```