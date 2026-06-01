LiteBus stays an in-process mediator for application-layer work. The command, query, and event APIs remain separate because they model different CQS concepts.

## v6 Reliability Platform (implemented)

v6 restructures durable messaging into orthogonal packages and completes neutral inbox/outbox naming.

### Core orchestration

- `IInbox.AddAsync` stores messages for later execution and returns `InboxReceipt<T>`.
- `IOutbox.AddAsync` stores events for later publication and returns `OutboxReceipt<T>`.
- `ICommandMediator.SendAsync` always executes immediately in process.
- `IEventPublisher.PublishAsync` always publishes to in-process handlers immediately.
- Core inbox and outbox modules register writers and processors only. Dispatchers are explicit.
- Processor background services validate that exactly one `IInboxDispatcher` or `IOutboxDispatcher` is registered.

### Storage adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Storage.PostgreSql` | Shared PostgreSQL schema helpers |
| `LiteBus.Inbox.Storage.PostgreSql` | Npgsql inbox store |
| `LiteBus.Outbox.Storage.PostgreSql` | Npgsql outbox store |
| `LiteBus.Inbox.Storage.EntityFrameworkCore` | EF Core inbox store |
| `LiteBus.Outbox.Storage.EntityFrameworkCore` | EF Core outbox store |
| `LiteBus.Inbox.Storage.InMemory` | In-memory inbox store for tests |
| `LiteBus.Outbox.Storage.InMemory` | In-memory outbox store for tests |

Schema helpers support migration-owned DDL (`GetCreateScript`, `GetUpgradeScript`), explicit bootstrap (`EnsureAsync`), opt-in host bootstrap, version metadata, advisory-locked upgrades, and startup validation.

### Dispatch adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.Commands` | Default inbox dispatcher through `ICommandMediator` |
| `LiteBus.Outbox.Dispatch.Events` | In-process outbox dispatcher through `IEventPublisher` |
| `LiteBus.Inbox.Dispatch.Amqp` | Publish leased inbox envelopes to AMQP |
| `LiteBus.Outbox.Dispatch.Amqp` | Publish outbox envelopes to AMQP |

RabbitMQ and LavinMQ use the same AMQP 0.9.1 implementations through alias registration extensions.

### Ingress adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Ingress.Amqp` | Consume AMQP messages into `IInbox` |
| `LiteBus.Amqp` | Shared connection, publish, and consume primitives |

### Developer tooling (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Analyzers` | Roslyn rules for duplicate handlers, query impurity, missing contracts, inbox misuse |

Analyzer rules include LB1001, LB1003, LB1004, LB1005, LB1007, LB1008, LB1009, and LB1010 (duplicate command and query handlers, missing command and query handlers, query impurity, result commands in inbox, unsupported open generics, missing contract registration).

## Domain Events and Unit of Work

LiteBus can publish POCO events, so domain models do not need a LiteBus dependency. The recommended pattern is documented in [Domain Events and Unit of Work](Domain-Events-and-Unit-of-Work): aggregates collect domain events, the application layer drains them near the transaction boundary, and `IOutbox.AddAsync` stores cross-process notifications in the same database transaction as the state change.

Command handlers own state changes. Query handlers should not send commands, publish events, or write through repositories. Event handlers should be idempotent when retries or durability are part of the application.

## Idempotency

At-least-once processing requires duplicate-safe handlers. Applications supply `InboxOptions.IdempotencyKey` for acceptance-level deduplication. Event handlers that update projections or call external systems should use a similar local key.

The v5 `IIdempotentCommand` marker was removed. Idempotency keys belong in inbox options or application logic, not command type hierarchies.

## Future Work

These items remain outside the v6 scope:

- `LiteBus.Inbox.Storage.SqlServer` and `LiteBus.Outbox.Storage.SqlServer`
- `LiteBus.Testing` as a published package with fake mediators and assertion helpers
- `LiteBus.OpenTelemetry` with activities, metrics, and correlation propagation
- `LiteBus.Validation.FluentValidation`, `LiteBus.Authorization`, `LiteBus.Caching`
- Kafka, Azure Service Bus, or MassTransit adapters (stay outside core packages)
- Source generation and AOT-first registration (opt-in future work)

## Compatibility

Reflection-based registration remains the default developer path. AOT and trimming work should stay opt-in and linker-friendly.

## Next

Read [Migration Guide v6](Migration-Guide-v6) to upgrade from v5, or [Contributing](Contributing) to help with future packages.
