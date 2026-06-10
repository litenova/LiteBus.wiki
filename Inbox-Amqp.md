# Inbox AMQP patterns

Two AMQP patterns cover most command flows:

| Direction | Package | Role |
| --- | --- | --- |
| Ingress (consume into inbox) | `LiteBus.Inbox.Ingress.Amqp` | Broker queue → `IInbox.AcceptAsync` |
| Dispatch (publish leased inbox) | `LiteBus.Inbox.Dispatch.Amqp` | `PipelinedInboxProcessor` → broker (registers `LiteBus.Transport.Amqp` internally) |

## Local development without a broker

```csharp
inbox.UseInMemoryStorage();
inbox.UseCommandInboxDispatcher();
```

## Remote ingress, local execution

```text
External producer → AMQP queue → UseAmqpIngress → IInbox.AcceptAsync → store
  → PipelinedInboxProcessor → UseCommandInboxDispatcher → ICommandMediator
```

## Remote execution (inbox as outbound command bus)

```text
IInbox.AcceptAsync → store → PipelinedInboxProcessor → UseAmqpDispatch → AMQP exchange
  → remote service UseAmqpIngress → IInbox.AcceptAsync
```

See [Inbox AMQP Ingress](Inbox-Amqp-Ingress.md) and [AMQP Transport](Amqp-Transport.md).
