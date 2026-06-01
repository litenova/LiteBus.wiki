In-process mediation runs handlers in the current call. If the process crashes mid-handler, that work is lost. The inbox and outbox add durability: they persist a message to a store first, then a background processor executes or publishes it with at-least-once delivery, leases, retries, and idempotency. This page maps the reliable-messaging pieces and links to the page that owns each one. Read it before [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox) and [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox).

:::info
The inbox and outbox are opt-in modules. Plain `SendAsync`, `QueryAsync`, and `PublishAsync` stay fully in-process and do not touch a store. You add durability only where you need it, message by message.
:::

## In-process versus durable

LiteBus keeps the two paths explicit so a method call never silently becomes a database write:

| Path | API | Execution | Survives a crash |
| --- | --- | --- | --- |
| In-process command | `ICommandMediator.SendAsync` | Now, in the caller | No |
| Durable message (inbox) | `IInbox.AddAsync` | Later, by the inbox processor | Yes |
| In-process event | `IEventPublisher.PublishAsync` | Now, in the caller | No |
| Durable message (outbox) | `IOutbox.AddAsync` | Later, by the outbox processor | Yes |

The durable APIs return a receipt that confirms the message was stored, not a business result. When a caller needs the outcome, it queries for the final state later.

For command-shaped inbox messages, the in-process dispatcher validates `ICommand` at execution time. Commands with results (`ICommand<TResult>`) cannot be stored through `IInbox.AddAsync`; the LB1004 analyzer catches this at compile time.

## The inbox: deferred execution

The inbox stores any registered message type and replays it later through a background processor and `IInboxDispatcher`. The common case stores `ICommand` messages for out-of-band execution with idempotency keys. See [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox).

v6 splits inbox into core orchestration, storage adapters, and dispatch adapters:

| Layer | Package examples | Role |
| --- | --- | --- |
| Core | `LiteBus.Inbox` | `IInbox`, `IInboxProcessor`, contract registry |
| Storage | `LiteBus.Inbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` | `IInboxStore`, lease, and state roles |
| Dispatch | `LiteBus.Inbox.Dispatch.InProcess`, `LiteBus.Inbox.Dispatch.Amqp` | Execute or forward leased envelopes |
| Ingress | `LiteBus.Inbox.Ingress.Amqp` | Consume broker messages into `IInbox.AddAsync` |

## The outbox: reliable publication

The outbox stores a message after a state change commits, then a processor publishes it through `IOutboxDispatcher`. This solves the dual-write problem: write your domain change and the outbox row in the same transaction, so a message is never published for a change that rolled back, and never lost for a change that committed. See [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox).

| Layer | Package examples | Role |
| --- | --- | --- |
| Core | `LiteBus.Outbox` | `IOutbox`, `IOutboxProcessor`, contract registry |
| Storage | `LiteBus.Outbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` | `IOutboxStore`, lease, and state roles |
| Dispatch | `LiteBus.Outbox.Dispatch.InProcess`, `LiteBus.Outbox.Dispatch.Amqp` | Publish to in-process handlers or a broker |

## Domain events and the unit of work

The common pattern is to raise domain events while handling a command, then publish them after the aggregate is saved. The [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work) page shows how to collect events on an aggregate, commit them with the state change, and hand them to the outbox so publication and persistence succeed or fail together.

## Durable contracts

Every durable message needs a stable contract: a name and an integer version registered at startup. The stored row holds that name and version plus the concrete CLR type used to deserialize the payload. Treat each name and version pair as persisted data; renaming or reusing one changes how old rows deserialize. Generic durable messages must be registered closed, never as an open generic; see [Generic Messages and Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers#durable-generic-messages).

## Stores, dispatchers, and processors

The modules define orchestration roles; storage packages implement `IInboxStore` / `IOutboxStore` plus lease and state interfaces against one table. Dispatch packages register `IInboxDispatcher` or `IOutboxDispatcher`. Processor background services lease pending rows, call the dispatcher, and apply retry visibility on failure.

Register storage and dispatch before enabling `EnableInboxProcessor()` or `EnableOutboxProcessor()`. When the generic host builds `InboxProcessorBackgroundService` or `OutboxProcessorBackgroundService`, DI must resolve `IInboxProcessor` / `IOutboxProcessor`, which require a registered dispatcher. Missing dispatch registration surfaces as `InvalidOperationException` at hosted service construction, not at the first processing pass.

Hosting, schema creation, and migration for PostgreSQL are covered on [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services) and [PostgreSQL Schema Management](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management).

```mermaid
flowchart LR
    A[Application] -->|AddAsync| B[(Store)]
    B --> C[Processor leases pending rows]
    C -->|inbox| D[IInboxDispatcher executes message]
    C -->|outbox| E[IOutboxDispatcher publishes message]
    D -->|records result| B
    E -->|marks dispatched| B
    C -.failure: retry visibility.-> B
```

## Composition footgun

The `LiteBus` meta-package includes inbox and outbox **core** modules but not storage or dispatch adapters. A working durable path needs at minimum:

1. Core module (`AddInboxModule` / `AddOutboxModule`) with contracts registered
2. Storage adapter (`AddPostgreSqlInboxStorage`, `AddInMemoryOutboxStorage`, etc.)
3. Dispatch adapter (`AddInboxInProcessDispatcher`, `AddOutboxAmqpDispatcher`, etc.)
4. Optional processor background service (`EnableInboxProcessor()` / `EnableOutboxProcessor()`)

See [Dependency Graph](Dependency-Graph.md) for the full package map.

## Next

Read [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox) for deferred execution, then [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox) for reliable publication.
