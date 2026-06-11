# API design reference

This page is the **concrete inventory** for LiteBus public API shapes: named types, package placement, method signatures, and the v6 durable-messaging exemplar. The **rules** that govern every axis (suffix taxonomy, banned shapes, parameter budget, mapping boundary) live in [AGENTS.md](../AGENTS.md) under **API and value object design**. Read that section first when adding or renaming types; use this page when you need examples and placement.

## Who this is for

- Contributors adding public types to `*.Abstractions` packages
- Reviewers checking whether a new API matches an existing pattern
- Agents and maintainers aligning legacy surfaces during feature work

**Prerequisites:** [Architecture](Architecture.md) (layer model), [Dependency graph](Dependency-Graph.md) (package inventory).

## Model taxonomy (with examples)

| Suffix | Responsibility | Examples |
|--------|----------------|----------|
| `*Item` | One command unit (message payload + metadata) | `InboxAcceptItem`, `OutboxEnqueueItem` |
| `*Metadata` | Per-message durable annotations on an `*Item` | `InboxAcceptMetadata`, `OutboxEnqueueMetadata` |
| `*Request` | Operation input without a message body | `InboxLeaseRequest`, `TransportPublishRequest` |
| `*Settings` | Per-invocation mediation tuning | `CommandMediationSettings`, `EventMediationSettings` |
| `*Options` | Module, host, processor, or adapter configuration | `ProcessorOptions`, `PostgreSqlInboxStoreOptions` |
| `*HostOptions` | Background-service lifecycle | `InboxProcessorHostOptions` |
| `*Filter` | Query or purge predicates | `InboxMessageFilter` |
| (no suffix) | Small, shared value objects | `SagaCorrelation`, `MessageIdentity` |

### Mediation vs durable writers

- **Mediation** keeps `*Settings` (`CommandMediationSettings`, `EventMediationSettings`, `QueryMediationSettings`) for per-call pipeline tuning.
- **Durable writers** use `*Item` plus `*Metadata`. Scheduling and visibility belong on metadata (`MessageVisibility`), not separate scheduler interfaces. `IInboxScheduler`, `IOutboxScheduler`, `InboxOptions`, and `OutboxOptions` are removed in v6.

## Discriminated value objects (durable messaging)

Shared durable primitives live in `LiteBus.Messaging.Abstractions.DurableMessaging`:

| Type | Role |
| --- | --- |
| `MessageIdentity` | Stable message id and correlation handles |
| `Idempotency` | Idempotency key and deduplication scope |
| `MessageVisibility` | Delayed or scheduled availability (`visible_after`) |
| `MessageTrace` | Distributed trace context propagation |
| `TenantScope` | Tenant partition for routing and lease filters |
| `MessageContractReference` | Contract name and version for persisted envelopes |

Outbox adds `PublicationTarget` in `LiteBus.Outbox.Abstractions` for destination routing.

`*Item` types compose these value objects through `*Metadata`. Internal mappers (for example `DurableEnvelopeMetadataMapper` in `LiteBus.Messaging`) project metadata fields onto envelope columns. Receipt types (`InboxReceipt`, `OutboxReceipt`) expose `MessageContractReference`, `MessageTrace`, and `TenantScope` rather than duplicating primitive fields.

## Writer method shape

Writer facades use a small, predictable surface:

```csharp
Task<InboxReceipt> AcceptAsync<TMessage>(InboxAcceptItem<TMessage> item, CancellationToken cancellationToken)
    where TMessage : notnull;

Task<IReadOnlyList<InboxReceipt>> AcceptBatchAsync(
    IReadOnlyList<InboxAcceptItem> items,
    CancellationToken cancellationToken);
```

Outbox mirrors the pattern with `EnqueueAsync` / `EnqueueBatchAsync` and `OutboxEnqueueItem`.

- The message body is the generic argument on `*Item<TMessage>` when typed; untyped batch paths use non-generic `InboxAcceptItem`.
- `CancellationToken` is always the last parameter.
- Batch methods accept `IReadOnlyList<*Item>`, not params arrays or parallel option bags.
- Store, lease, and processor APIs use `*Request` for operation inputs that are not full message accepts.

## Package placement

| Kind | Package |
| --- | --- |
| Shared durable value objects | `LiteBus.Messaging.Abstractions` (`DurableMessaging` namespace) |
| Axis-specific items, metadata, receipts | `LiteBus.Inbox.Abstractions`, `LiteBus.Outbox.Abstractions` |
| Mediation settings | `LiteBus.Commands.Abstractions`, `LiteBus.Events.Abstractions`, `LiteBus.Queries.Abstractions` |
| Module and host options | Feature or adapter package that registers the service |
| Internal envelope projection | Core feature package (`LiteBus.Messaging`, `LiteBus.Inbox`, `LiteBus.Outbox`) as `internal` helpers |

Abstractions packages own the public value-object types. Adapters map them; they do not define alternate option bags for the same concern.

## Durable messaging exemplar

### Accept (inbox)

```csharp
await inbox.AcceptAsync(
    InboxAcceptItems.From(
        command,
        new InboxAcceptMetadata
        {
            Idempotency = Idempotency.Keyed("order-123"),
            Visibility = MessageVisibility.After(TimeSpan.FromMinutes(5)),
            Trace = MessageTrace.Correlated(correlationId),
            Tenant = TenantScope.Isolated(tenantId),
        }),
    cancellationToken);
```

### Enqueue (outbox)

```csharp
await outbox.EnqueueAsync(
    OutboxEnqueueItems.WithMetadata(
        integrationEvent,
        new OutboxEnqueueMetadata
        {
            PublicationTarget = PublicationTarget.Topic("orders.events"),
            Idempotency = Idempotency.Keyed(eventId),
        }),
    cancellationToken);
```

Feature guides ([Inbox](Inbox.md), [Outbox](Outbox.md), [Transactional messaging writes](Transactional-Messaging-Writes.md)) show end-to-end usage. [Migration guide v6](Migration-Guide-v6.md) documents the break from `InboxOptions` / `OutboxOptions` and scheduler interfaces.

## Ergonomics

- Prefer factory or static helpers on collection types (`InboxAcceptItems.From`, `OutboxEnqueueItems.WithTopic`) when constructing batches from heterogeneous messages. Writer method signatures stay on `IReadOnlyList<InboxAcceptItem>` / `IReadOnlyList<OutboxEnqueueItem>`.
- Keep module-builder configuration on `*Options` types registered at compose time. Do not thread those options through accept or enqueue calls.
- When a feature needs both mediation and durable persistence, call `ICommandMediator.SendAsync` with `*Settings` separately from `ITransactionalOutbox.EnqueueAsync` with `OutboxEnqueueItem`; do not merge the two concerns into one type.

## Alignment backlog (v6)

The following surfaces predate the current taxonomy and are **not** rewritten in the v6 writer pass. Align them when their area is next touched:

| Surface | Target direction |
| --- | --- |
| `MediateOptions` | Rename or split toward `*Settings` or explicit request types |
| `IAsyncMessageErrorHandler` | Consistent error-context value object if parameters grow |
| `ILeaseRenewable` | Lease renewal as `*Request` where applicable |
| `ISagaStore.SaveAsync` | Saga persistence item or metadata if save payload expands |

Track broader roadmap items in [Roadmap](Roadmap.md). When implementation lands, update the matching feature guide and this table.

## What this does not cover

- Layer dependency rules (see [Dependency graph](Dependency-Graph.md))
- Module registration and hosted-service manifest (see [Hosted services](Hosted-services.md))
- Mediation pipeline behavior (see [The handler pipeline](The-Handler-Pipeline.md))

## Next

- [Architecture](Architecture.md) — storage accept/process paths and system layers
- [Inbox](Inbox.md) / [Outbox](Outbox.md) — feature guides for durable messaging
- [Migration guide v6](Migration-Guide-v6.md) — greenfield API break summary
