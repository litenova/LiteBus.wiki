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
| LB1002 | Warning | More than one event handler handles the same event with overlapping routing tags. |
| LB1003 | Warning | A query handler depends on a side-effecting mediator or durable writer. |
| LB1004 | Error | A command that implements `ICommand<TResult>` is stored through `IInbox.AddAsync`. |
| LB1005 | Error | An open generic handler exposes an unsupported number of type parameters. |
| LB1006 | Warning | Two handlers for the same message and pipeline stage share the same priority value. |
| LB1007 | Warning | A handled command or event type lacks durable contract registration. |

## LB1001 Duplicate command handler

LiteBus allows exactly one main command handler per command type.

**Invalid**

```csharp
public sealed class FirstHandler : ICommandHandler<CreateUserCommand> { /* ... */ }
public sealed class SecondHandler : ICommandHandler<CreateUserCommand> { /* ... */ }
```

**Fix:** Keep one handler or merge the logic into a single class.

## LB1002 Duplicate event handler routing

Event handlers may coexist for the same event only when their routing tags do not overlap. Untagged handlers always overlap with each other.

**Invalid**

```csharp
public sealed class AuditHandler : IEventHandler<OrderCreated> { /* ... */ }
public sealed class MetricsHandler : IEventHandler<OrderCreated> { /* ... */ }
```

**Fix:** Apply distinct `[HandlerTag]` or `[HandlerTags]` values, or merge the handlers.

## LB1003 Query handler impurity

Query handlers should be side-effect free. The analyzer reports constructor, field, or property dependencies on:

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

## LB1006 Handler priority conflict

When two handlers for the same message type and pipeline stage share a priority value, execution order is undefined.

**Invalid**

```csharp
[HandlerPriority(1)]
public sealed class FirstValidation : ICommandPreHandler<CreateUserCommand> { /* ... */ }

[HandlerPriority(1)]
public sealed class SecondValidation : ICommandPreHandler<CreateUserCommand> { /* ... */ }
```

**Fix:** Assign distinct `[HandlerPriority]` values when order matters.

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
