# LiteBus Analyzers

`LiteBus.Analyzers` is an optional Roslyn analyzer package that catches common LiteBus registration and handler design mistakes at compile time.

Install it in application projects that use LiteBus handlers, inbox storage, or outbox storage:

```xml
<ItemGroup>
  <PackageReference Include="LiteBus.Analyzers" PrivateAssets="all" />
</ItemGroup>
```

The analyzers do not change runtime behavior. They report diagnostics during build and in the IDE.

## Rule reference

| ID | Severity | Description |
|---|---|---|
| LB1001 | Error | More than one command handler is registered for the same command type. |
| LB1003 | Warning | A query handler depends on a side-effecting mediator or durable writer. |
| LB1004 | Error | A command that implements `ICommand<TResult>` is stored through `IInbox.AddAsync`. |
| LB1005 | Error | An open generic handler exposes an unsupported number of type parameters. |
| LB1007 | Warning | A handled command or event type lacks durable contract registration. |
| LB1008 | Error | A command type has no main command handler in the compilation. |
| LB1009 | Error | A query type has no main query handler in the compilation. |
| LB1010 | Error | More than one query handler is registered for the same query type. |

## LB1001 Duplicate command handler

LiteBus allows exactly one main command handler per command type.

**Invalid**

```csharp
public sealed class FirstHandler : ICommandHandler<CreateUserCommand> { /* ... */ }
public sealed class SecondHandler : ICommandHandler<CreateUserCommand> { /* ... */ }
```

**Fix:** Keep one handler or merge the logic into a single class.

## LB1003 Query handler impurity

Query handlers should be side-effect free. The analyzer reports impure types injected through the handler constructor on:

- `ICommandMediator`
- `IEventMediator` or `IEventPublisher`
- `IInbox`
- `IOutbox`

**Fix:** Move state changes to a command handler, event handler, or application service invoked by the caller.

## LB1004 Command with result scheduled to inbox

`IInbox.AddAsync` stores commands for later execution and discards handler results.

**Invalid**

```csharp
await inbox.AddAsync(new CreateUserCommand("Ada"));
// where CreateUserCommand : ICommand<Guid>
```

**Fix:** Use a void command (`ICommand`) for inbox storage, or send the command immediately through `ICommandMediator`.

## LB1005 Unsupported open generic handler

Open generic handlers must expose exactly one type parameter that matches the handled message type, such as `CommandLogger<T> : ICommandPreHandler<T>`.

**Invalid**

```csharp
public sealed class InvalidLogger<TCommand, TContext> : ICommandPreHandler<TCommand> { /* ... */ }
```

**Fix:** Reduce the handler to one type parameter or register a closed generic handler instead.

## LB1007 Missing message contract registration

Commands and events that are handled in the application and may be stored in the inbox or outbox need a durable contract registration.

Register the contract explicitly during module configuration:

```csharp
inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
```

Or apply the analyzer attribute shipped with the package:

```csharp
[MessageContract("payments.process-payment", 1)]
public sealed record ProcessPaymentCommand(int PaymentId) : ICommand;
```

**Fix:** Add `[MessageContract("name", version)]` to the message type or call `Contracts.Register<TMessage>(...)` during module setup.

## LB1008 Missing command handler

Each concrete command type needs exactly one main handler in the project. A handler registered for a base command type or an open generic `ICommandHandler<TCommand>` also satisfies this rule.

**Invalid**

```csharp
public sealed record CreateUserCommand(string Name) : ICommand;
```

**Fix:** Add `ICommandHandler<CreateUserCommand>` or register a handler for a base type that covers the command.

## LB1009 Missing query handler

Each concrete query type needs exactly one main handler in the project. A handler registered for a base query type or an open generic `IQueryHandler<TQuery, TResult>` also satisfies this rule.

**Invalid**

```csharp
public sealed record GetUserQuery(int UserId) : IQuery<string>;
```

**Fix:** Add `IQueryHandler<GetUserQuery, string>` or register a handler for a base type that covers the query.

## LB1010 Duplicate query handler

LiteBus allows exactly one main query handler per query type.

**Invalid**

```csharp
public sealed class FirstGetUserQueryHandler : IQueryHandler<GetUserQuery, string> { /* ... */ }
public sealed class SecondGetUserQueryHandler : IQueryHandler<GetUserQuery, string> { /* ... */ }
```

**Fix:** Keep one handler or merge the logic into a single class.

## Suppressing diagnostics

Use the standard Roslyn suppression attributes when a rule does not apply to intentional code:

```csharp
#pragma warning disable LB1007
public sealed record LegacyCommand(int Id) : ICommand;
#pragma warning restore LB1007
```

## Related docs

- [Inbox](Inbox.md)
- [Outbox](Outbox.md)
- [Handler Priority](Handler-Priority.md)
- [Handler Filtering](Handler-Filtering.md)
- [Generic Messages and Handlers](Generic-Messages-and-Handlers.md)
