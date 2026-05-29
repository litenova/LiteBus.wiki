In-process mediation runs handlers in the current call. If the process crashes mid-handler, that work is lost. The inbox and outbox add durability: they persist a message to a store first, then a background processor executes or publishes it with at-least-once delivery, leases, retries, and idempotency. This page maps the reliable-messaging pieces and links to the page that owns each one. Read it before the [Command Inbox](https://github.com/litenova/LiteBus/wiki/Command-Inbox) and [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox) pages.

:::info
The inbox and outbox are opt-in modules. Plain `SendAsync`, `QueryAsync`, and `PublishAsync` stay fully in-process and do not touch a store. You add durability only where you need it, message by message.
:::

## In-process versus durable

LiteBus keeps the two paths explicit so a method call never silently becomes a database write:

| Path | API | Execution | Survives a crash |
| --- | --- | --- | --- |
| In-process command | `ICommandMediator.SendAsync` | Now, in the caller | No |
| Durable command | `ICommandScheduler.ScheduleAsync` | Later, by the inbox processor | Yes |
| In-process event | `IEventPublisher.PublishAsync` | Now, in the caller | No |
| Durable event | `IOutboxWriter.AddAsync` / `IIntegrationOutbox.AddAsync` | Later, by the outbox processor | Yes |

The durable APIs return a receipt that confirms the message was stored, not a business result. When a caller needs the outcome, it queries for the final state later.

## The inbox: deferred command execution

The command inbox stores an `ICommand` and replays it later through a background processor. Use it to accept work at the edge (an HTTP request) and process it reliably out of band, with idempotency keys to make retries safe. The inbox accepts only commands without a result, because the processor discards handler results when it replays. See [Command Inbox](https://github.com/litenova/LiteBus/wiki/Command-Inbox).

## The outbox: reliable event publication

The outbox stores an event after a state change commits, then a processor publishes it. This solves the dual-write problem: write your domain change and the outbox row in the same transaction, so an event is never published for a change that rolled back, and never lost for a change that committed. `IIntegrationOutbox` narrows the API to `IIntegrationEvent` so cross-boundary publication is opt-in at the type level. See [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox).

## Domain events and the unit of work

The common pattern is to raise domain events while handling a command, then publish them after the aggregate is saved. The [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work) page shows how to collect events on an aggregate, commit them with the state change, and hand them to the outbox so publication and persistence succeed or fail together.

## Durable contracts

Every durable message needs a stable contract: a name and an integer version registered at startup. The stored row holds that name and version plus the concrete CLR type used to deserialize the payload. Treat each name and version pair as persisted data; renaming or reusing one changes how old rows deserialize. Generic durable messages must be registered closed, never as an open generic; see [Generic Messages and Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers#durable-generic-messages).

## Stores and the processor

The modules define the roles; a store package provides the storage. The inbox writes through `ICommandInboxWriter`, leases through `ICommandInboxLeaseStore`, and records results through `ICommandInboxStateStore`. The outbox writes through `IOutboxWriter` and publishes through `IOutboxDispatcher`. The PostgreSQL package implements the store roles against one table per module; you can also implement the roles yourself or write a dispatcher that forwards to a broker. See [Custom Stores and Dispatchers](https://github.com/litenova/LiteBus/wiki/Custom-Stores-and-Dispatchers).

A background processor leases pending rows, runs the command or publishes the event, and applies retry visibility on failure. Hosting it is covered on [Processor Hosting](https://github.com/litenova/LiteBus/wiki/Processor-Hosting). Schema creation and migration for the PostgreSQL store are covered on [PostgreSQL Schema Management](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management).

```mermaid
flowchart LR
    A[Application] -->|ScheduleAsync / AddAsync| B[(Store)]
    B --> C[Processor leases pending rows]
    C -->|inbox| D[Command handler runs]
    C -->|outbox| E[Dispatcher publishes event]
    D -->|records result| B
    E -->|marks dispatched| B
    C -.failure: retry visibility.-> B
```

## Next

Read [Command Inbox](https://github.com/litenova/LiteBus/wiki/Command-Inbox) for deferred command execution, then [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox) for reliable event publication.
