# LiteBus Analyzers

`LiteBus.Analyzers` is an optional Roslyn analyzer package that catches common LiteBus registration and handler design mistakes at compile time.

```xml
<ItemGroup>
  <PackageReference Include="LiteBus.Analyzers" PrivateAssets="all" />
</ItemGroup>
```

## Rule reference

| ID | Severity | Description |
|---|---|---|
| LB1001 | Error | More than one command handler is registered for the same command type. |
| LB1003 | Warning | A query handler depends on a side-effecting mediator or durable writer. |
| LB1004 | Error | A command that implements `ICommand<TResult>` is stored through `IInbox.AcceptAsync`. |
| LB1005 | Error | An open generic handler exposes an unsupported number of type parameters. |
| LB1007 | Warning | A handled command or event type lacks durable contract registration. |
| LB1008 | Error | A command type has no main command handler in the compilation. |
| LB1009 | Error | A query type has no main query handler in the compilation. |
| LB1010 | Error | More than one query handler is registered for the same query type. |

## LB1003 Query handler impurity

Query handlers should be side-effect free. The analyzer reports impure types injected through the handler constructor on:

- `ICommandMediator`
- `IEventMediator`
- `IInbox`
- `IOutbox`

## LB1004 Command with result accepted to inbox

`IInbox.AcceptAsync` stores commands for later execution and discards handler results.

**Invalid**

```csharp
await inbox.AcceptAsync(new CreateUserCommand("Ada"));
// where CreateUserCommand : ICommand<Guid>
```

**Fix:** Use a void command (`ICommand`) for inbox storage, or send immediately through `ICommandMediator`.

## LB1007 Missing message contract registration

Register durable contracts explicitly during module configuration or apply `[MessageContract]`. Runtime on-demand resolution still works; analyzers push explicit registration for production code.

```csharp
inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
```

## Related docs

- [Inbox](Inbox.md)
- [Outbox](Outbox.md)
