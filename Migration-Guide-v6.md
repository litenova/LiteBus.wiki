# Migration Guide v6

Greenfield v6 replaces v5 writer APIs, module composition, and PostgreSQL schema v1. This guide covers **both** the original v6 break from v5 and the **pre-GA naming pass** documented under [Changelog](../Changelog.md) `## Unreleased`. Renames ship incrementally before v6.0.0 GA; until your package version includes a row below, the **Current** column still applies at compile time.

**Related:** [API design](API-Design.md) (suffix taxonomy, CLR kind rules, inbox/outbox `Message` model), [v6 feature index](v6-Feature-Index.md), [Dependency graph](Dependency-Graph.md).

Historical upgrades: [Migration Guide v5](Migration-Guide-v5.md), [Migration Guide v4](Migration-Guide-v4.md).

---

## Greenfield v6 (from v5)

Adopt v6 as a fresh integration:

| Area | v5 | v6 |
| --- | --- | --- |
| Target framework | .NET 8/9 | `net10.0` only |
| Command scheduling | `ICommandScheduler.ScheduleAsync` | `IInbox.AcceptAsync` with `InboxAcceptItem` |
| Event publication (durable) | `IOutboxWriter.AddAsync` | `IOutbox.EnqueueAsync` with `OutboxEnqueueItem` |
| Module registration | Flat storage/dispatch registrars | Nested `AddInboxModule` / `AddOutboxModule` builders |
| PostgreSQL schema | Upgrade scripts from v5 | Schema **v1** greenfield (`GetCreateScript`; no in-place v5 upgrade) |
| Processors | Sequential legacy loops | Pipelined processors only |
| Registry | Process-wide `MessageRegistry` | One registry per `IModuleConfiguration` |
| Removed | `IEventPublisher`, `IIdempotentCommand`, v5 scheduler aliases | See [Changelog v6.0.0](../Changelog.md) |

Writer items use `*Metadata` for idempotency, visibility, trace, and tenant concerns. `InboxOptions`, `OutboxOptions`, `IInboxScheduler`, and `IOutboxScheduler` are removed.

---

## Pre-GA naming pass (Unreleased)

The tables below list **Current → Target** renames accepted for v6 GA. Search-and-replace against this inventory when upgrading sample code or fixing analyzer/build breaks after pulling latest.

### Mediation and handlers

| Current | Target | Notes |
| --- | --- | --- |
| `MessageMediationRequest<TMessage, TResult>` | `MessageMediationRequest<TMessage, TResult>` | `CancellationToken` only on `IMessageMediator.Mediate(..., cancellationToken)` |
| `MultipleCommandHandlerFoundException` | *(removed)* | Consolidated into `MultipleHandlerFoundException` |
| `MultipleMessageHandlerFoundException` | *(removed)* | Consolidated into `MultipleHandlerFoundException` |
| `MultipleHandlerFoundException` (command/query variants) | `MultipleHandlerFoundException` in `LiteBus.Messaging.Abstractions` | Single type for all axes |
| `IRegistrableEventConstruct` ordering | First constraint on all event handler interfaces | Aligns with command/query handler shapes |

### In-process dispatch (module builders)

| Current | Target |
| --- | --- |
| `UseInProcessDispatch()` | `UseInProcessDispatch()` |
| `UseInProcessDispatch()` | `UseInProcessDispatch()` |

Both inbox and outbox in-process dispatch packages register through the same extension name on their respective module builders.

### Entity Framework Core storage

| Current | Target |
| --- | --- |
| `UseEntityFrameworkCoreStorage(...)` | `UseEntityFrameworkCoreStorage(...)` |
| `EntityFrameworkCoreInboxStoreOptions` / `EntityFrameworkCoreOutboxStoreOptions` (and related `EfCore*` public options) | `EntityFrameworkCoreInboxStoreOptions` / `EntityFrameworkCoreOutboxStoreOptions` |

### AWS SQS packages (NuGet IDs and project names)

| Current package ID | Target package ID |
| --- | --- |
| `LiteBus.Transport.AwsSqs` | `LiteBus.Transport.AwsSqs` |
| `LiteBus.Inbox.Dispatch.AwsSqs` | `LiteBus.Inbox.Dispatch.AwsSqsSqs` |
| `LiteBus.Outbox.Dispatch.AwsSqs` | `LiteBus.Outbox.Dispatch.AwsSqsSqs` |
| `LiteBus.Inbox.Ingress.AwsSqs` | `LiteBus.Inbox.Ingress.AwsSqsSqs` |

Extension method names (`UseAwsSqsDispatch`, `UseAwsSqsIngress`) stay; only package and transport module IDs gain the `AwsSqs` suffix to match existing `AwsSqs*` types.

### ASP.NET management bindings

| Current | Target |
| --- | --- |
| `*QueryParameters` (inbox/outbox management HTTP) | `*QueryBinding` |
| `*PurgeParameters` | `*PurgeBinding` |

`*Binding` types are adapter-edge HTTP input; see [API design](API-Design.md).

### Durable writer items (inbox/outbox symmetry)

| Current | Target | Notes |
| --- | --- | --- |
| Inbox `InboxAcceptItem.Message` | *(unchanged)* | Already `Message` |
| Outbox `OutboxEnqueueItem.Event` | `Message` | **Do not use `Payload`**; durable vocabulary is message-centric |
| Outbox untyped `EventType` | `MessageType` | Aligns with `InboxReceipt.MessageType` |
| `OutboxEnqueueItem<TEvent>` generic parameter | **Keep `TEvent`** | CQRS asymmetry at type/method layer only (`EnqueueAsync`, `IEventMediator`) |
| Item declaration order (outbox) | Typed `OutboxEnqueueItem<TEvent>` first, non-generic second | Matches inbox |
| `InboxAcceptMetadata.Immediate` | `InboxAcceptMetadata.Immediate` | Named variant for immediate visibility |
| `InboxReceipt` only | Add `InboxReceipt<TMessage>`; keep non-generic for batch | `AcceptAsync<TMessage>` returns typed receipt |
| `InboxAcceptItems` / `OutboxEnqueueItems` companions | *(removed)* | Use static factories on `InboxAcceptItem` / `OutboxEnqueueItem`; body-only `AcceptAsync(message)` / `EnqueueAsync(message)` sugar overloads for default metadata |

### Event mediation settings

| Current | Target |
| --- | --- |
| `EventRoutingSettings` | `EventRoutingSettings` |
| `EventExecutionSettings` | `EventExecutionSettings` |
| `EventHandlerFilter` | `EventHandlerFilter` |

`EventMediationSettings` keeps `Routing` and `Execution` properties; nested type names flatten.

### Transport telemetry types

| Current | Target |
| --- | --- |
| `LiteBusTransportAmqpTelemetry` | `LiteBusTransportAmqpTelemetry` |
| `LiteBusTransportKafkaTelemetry` | `LiteBusTransportKafkaTelemetry` |
| `LiteBusTransportAzureServiceBusTelemetry` | `LiteBusTransportAzureServiceBusTelemetry` |
| AWS transport telemetry types | `LiteBusTransportAwsSqsTelemetry` (pattern) |

Public **meter name string constants** on these types are consumer contract; they are not renamed without an explicit Changelog callout.

### Saga module extensions

| Current | Target |
| --- | --- |
| `InboxModuleBuilderExtensions` (saga package, duplicate simple name) | `InboxModuleBuilderSagaExtensions` |
| `InboxModuleBuilderExtensions` (PostgreSQL saga) | `InboxModuleBuilderPostgreSqlSagaExtensions` |

### Testing doubles (`LiteBus.Testing`)

| Current | Target |
| --- | --- |
| `TestCommandMediator`, `TestQueryMediator`, etc. | `TestCommandMediator`, `TestQueryMediator`, etc. |
| Other `Fake*` types in `LiteBus.Testing` | Matching `Test*` names |

### Immutable module options (CLR kind)

Immutable `*Options` types with `init`-only properties become **`sealed record`**. Mutable host bags (`*HostOptions` with `get`/`set`) stay **`sealed class`**. See [API design: CLR kind selection](API-Design.md#clr-kind-selection).

### API-Design backlog (after durable core)

| Current | Target |
| --- | --- |
| `ILeaseRenewable.RenewLeaseAsync(Guid, string, DateTimeOffset, …)` | `RenewLeaseAsync(LeaseRenewalRequest, …)` |
| `ISagaStore.SaveAsync(correlation, state, expectedVersion, …)` | `SaveAsync(SagaSaveItem<TState>, …)` |
| `IAsyncMessageErrorHandler.HandleError(message, exception, messageResult)` | `HandleError(MessageErrorContext<TMessage, TResult>)` |

---

## Intentionally unchanged

- `SendAsync` / `PublishAsync` / `QueryAsync` on semantic mediators
- `IOutbox.EnqueueAsync` method name
- `OutboxEnqueueItem<TEvent>` type name and `TEvent` type parameter
- Granular package split (inbox vs outbox, per broker, per store)
- `Use*` registration pattern on module builders

---

## Verification checklist (maintainers)

Before v6.0.0 GA, `src/` and `tests/` must contain **zero** occurrences of:

- `MessageMediationRequest`
- `UseInProcessDispatch` / `UseInProcessDispatch`
- `UseEntityFrameworkCoreStorage`
- `FakeCommand` and other replaced `Fake*` test doubles
- `*QueryParameters` / `*PurgeParameters` on public ASP.NET types
- `InboxAcceptMetadata.Immediate`
- `item.Event` / `EventType` on outbox enqueue items
- `MultipleCommandHandlerFoundException`

Run `dotnet build LiteBus.slnx` and the full test matrix after each rename batch.

---

## Next

- [Getting started](Getting-Started.md) — mediator and durable quickstart
- [Inbox](Inbox.md) / [Outbox](Outbox.md) — writer and processor guides
- [API design](API-Design.md) — suffix taxonomy and CLR kinds
