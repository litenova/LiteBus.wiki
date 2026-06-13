# Mediator axis

LiteBus is an in-process mediator. The mediator axis covers commands, queries, and events: how messages are defined, how handlers are registered, and how a single call flows through pre-handlers, main handlers, post-handlers, and error-handlers. Semantic modules sit on the shared messaging layer (`IMessageRegistry`, handler descriptors, execution context) without pulling in brokers, storage, or host frameworks.

Applications compose the axis through `AddLiteBus` and module builders. `AddMessageModule()` must run once before any semantic module. Each of `AddCommandModule()`, `AddQueryModule()`, and `AddEventModule()` registers message types and handlers for one message kind. DI adapters translate runtime descriptors into Microsoft DI or Autofac registrations; mediator code stays container-neutral.

## How the axis fits LiteBus

| Concern | Mediator axis | Other axes |
| --- | --- | --- |
| In-process dispatch | `ICommandMediator`, `IQueryMediator`, `IEventMediator` | Durable inbox/outbox replay into mediators |
| Handler pipeline | Pre, main, post, error stages | Processor passes use separate pipeline abstractions |
| Registration | `MessageModule`, semantic module builders | Storage, dispatch, ingress register as composite child modules |
| Cross-cutting behavior | Priority, filtering, polymorphic and open generic handlers | Telemetry meters target durable and transport paths, not mediation itself |

Commands and queries enforce exactly one main handler. Events allow zero or many handlers with optional concurrency control. All three share pipeline mechanics documented under handler pipeline, execution context, priority, and filtering.

## Capability doc template

Each capability file uses a shared structure:

- **Public surface** — consumer contracts, invocation entry points, registration, per-call configuration, and extension points (replaces the older "Entry APIs" table).
- **Observability** — explicit statement when no mediation telemetry exists, plus compile-time analyzer diagnostics or application alternatives where relevant.
- **Test coverage** — one block per automated test method (`ClassName.MethodName`) with use case, test kind, description, behavior, expected outcome, and remarks; untested and out-of-scope gaps remain in tables or bullet lists.

## Capabilities

| ID | Capability | Summary |
| --- | --- | --- |
| [mediator.module-registration](module-registration.md) | Module registration | Register messages and handlers through `AddMessageModule` and semantic module builders. |
| [mediator.commands](commands.md) | Commands | Send state-changing messages with exactly one handler. |
| [mediator.queries](queries.md) | Queries | Read state with one handler; stream large result sets with `IStreamQuery`. |
| [mediator.events](events.md) | Events | Publish facts to zero or many handlers with optional concurrency. |
| [mediator.handler-pipeline](handler-pipeline.md) | Handler pipeline | Four-stage pipeline shared by commands, queries, and events. |
| [mediator.execution-context](execution-context.md) | Execution context | Share state, abort, and override results within one mediation call. |
| [mediator.handler-priority](handler-priority.md) | Handler priority | Order handlers within a pipeline stage. |
| [mediator.handler-filtering](handler-filtering.md) | Handler filtering | Select handlers per call with tags and predicates. |
| [mediator.mediation-settings](mediation-settings.md) | Mediation settings | Per-invocation routing, execution, and context items. |
| [mediator.polymorphic-dispatch](polymorphic-dispatch.md) | Polymorphic dispatch | Target base types or interfaces for pipeline handlers. |
| [mediator.generic-messages](generic-messages-and-handlers.md) | Generic messages | Messages and handlers parameterized by entity or payload type. |
| [mediator.open-generic-handlers](open-generic-handlers.md) | Open generic handlers | One handler class closed for every matching message at startup. |

## Test coverage

Automated proof for this axis lives in each capability file under **Test coverage** (covered test blocks, untested gaps, and out-of-scope bullets). Axis totals from those mappings: **92** covered test methods with automated proof, **37** supported gaps without dedicated tests, plus deliberate out-of-scope entries per capability. There is no separate axis-level test inventory file.

## Deep docs

- [Architecture](../../Architecture.md) (mediation pipeline section)
- [Command Module](../../Command-Module.md), [Query Module](../../Query-Module.md), [Event Module](../../Event-Module.md)
- [The Handler Pipeline](../../The-Handler-Pipeline.md)
- [Handler Resolution Internals](../../Handler-Resolution-Internals.md)
- [Analyzers](../../Analyzers.md) (handler and tag rules LB1001–LB1012)
