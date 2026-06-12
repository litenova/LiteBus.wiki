# Glossary

This page defines terms used across the LiteBus v6 documentation. Each entry links to the page that explains it in depth.

## Core concepts

| Term | Definition |
| --- | --- |
| Mediator | The in-process component that routes a message to its handlers. LiteBus exposes typed mediators (`ICommandMediator`, `IQueryMediator`, `IEventMediator`) over a shared `IMessageMediator`. See [Architecture](Architecture.md). |
| Command | A message expressing an intention to change state. Resolves to exactly one main handler. See [Command Module](Command-Module.md). |
| Query | A message that reads state and returns a result. Resolves to exactly one main handler. See [Query Module](Query-Module.md). |
| Event | A message reporting a fact. Broadcasts to every matching handler, or none. See [Event Module](Event-Module.md). |
| Handler | A class that processes a message. The single class that does the work is the main handler. |

## Pipeline

| Term | Definition |
| --- | --- |
| Pipeline | Pre-handlers, main handler, post-handlers, and error-handlers for one message. See [The Handler Pipeline](The-Handler-Pipeline.md). |
| Pre-handler | Runs before the main handler. |
| Post-handler | Runs after the main handler. |
| Error-handler | Runs when a stage throws. |
| Execution context | Ambient per-mediation state (`AsyncLocal`). See [Execution Context](Execution-Context.md). |

## Reliable messaging entry points

LiteBus keeps domain-specific names instead of one generic "store" verb:

| Term | API | Meaning |
| --- | --- | --- |
| Accept | `IInbox.AcceptAsync` | Store a command-shaped message for later **execution** by the inbox processor. |
| Enqueue | `IOutbox.EnqueueAsync` | Store an event-shaped message for later **publication** by the outbox processor. |
| Schedule | `IInboxScheduler.ScheduleAfterAsync` / `IOutboxScheduler.ScheduleAfterAsync` | Accept or enqueue with a future `VisibleAfter` timestamp. |

| Term | Definition |
| --- | --- |
| Inbox | Storage that accepts messages through `IInbox.AcceptAsync` for later execution. See [Inbox](Inbox.md). |
| Outbox | Storage that records messages through `IOutbox.EnqueueAsync` for later publication. See [Outbox](Outbox.md). |
| Stable contract | Persisted message identity: name + integer version. See [Architecture Decisions](Architecture-Decisions.md). |
| Lease | Temporary row ownership so concurrent workers do not process the same envelope twice. |
| Dispatcher | `IInboxDispatcher` or `IOutboxDispatcher`; executes or publishes a leased envelope. |
| Processor | `PipelinedInboxProcessor` or `PipelinedOutboxProcessor`; leases rows and invokes dispatchers. |
| At-least-once | Messages may be delivered more than once; handlers must be idempotent. See [Reliable Messaging](Reliable-Messaging.md). |
| Dead-letter | Terminal state after retry exhaustion. |

## Registration vocabulary

| Term | Definition |
| --- | --- |
| `ILiteBusBuilder` | Fluent entry for shared `Contracts` and `Modules` during `AddLiteBus`. |
| `Use*` extension | Nested registration on `InboxModuleBuilder` / `OutboxModuleBuilder` (storage, dispatch, ingress). Each maps to one NuGet package. See [Dependency Graph](Dependency-Graph.md). |
| Manifest | `LiteBusHostManifest` listing `IStartupTask`, `IBackgroundService`, and `IDiagnosticCheck` types. See [Hosted services](Hosted-services.md). |
| `UseInProcessDispatch` | Nested inbox builder extension registering `LiteBus.Inbox.Dispatch.InProcess`; replays leased envelopes through `ICommandMediator`. See [Inbox](Inbox.md). |
| `UseInProcessDispatch` | Nested outbox builder extension registering `LiteBus.Outbox.Dispatch.InProcess`; publishes leased envelopes through `IEventMediator`. See [Outbox](Outbox.md). |

## PostgreSQL schema v1 (greenfield)

| Term | Definition |
| --- | --- |
| Schema version 1 | Canonical inbox/outbox/saga table shape for new v6 deployments. `PostgreSqlInboxSchema.CurrentSchemaVersion` and outbox/saga equivalents are **1**. No in-place upgrade from LiteBus v5 table shapes. |
| Create script | `GetCreateScript()` renders v1 DDL for migration-owned pipelines. See [PostgreSQL schema management](PostgreSQL-Schema-Management.md). |
| `EnsureAsync` / `ValidateAsync` | Opt-in host bootstrap or validate-only startup for PostgreSQL stores. |

## Delivery semantics

| Term | Definition |
| --- | --- |
| At-least-once | Processors and brokers may deliver the same message more than once. Handlers must be idempotent. See [Reliable messaging](Reliable-Messaging.md). |
| Exactly-once effect | Application responsibility: idempotency keys, deduplication, and handler design; not a broker guarantee. |
| Idempotency key | `InboxAcceptMetadata.Idempotency` / `OutboxEnqueueMetadata.Idempotency` for store-level deduplication on accept/enqueue. |

## Next

See [Migration Guides](Migration-Guides.md) for historical upgrades, or [Migration Guide v6](Migration-Guide-v6.md) for greenfield adoption.
