## Generic Result Type 
```c#
Task<TCommandResult> SendAsync<TCommandResult>(ICommand<TCommandResult> command, CancellationToken cancellationToken = default);
```

## Generic Message and Result Type
```c#
Task<TCommandResult> SendAsync<TCommand, TCommandResult>(TCommand command, CancellationToken cancellationToken = default) where TCommand : ICommand<TCommandResult>;
```

