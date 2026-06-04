This page defines the terms used across the LiteBus wiki. Each entry gives a one-line definition and links to the page that explains it in depth. Use it when a term on another page is unfamiliar, or as a quick reference for the project's vocabulary.

## Core concepts

| Term | Definition |
| --- | --- |
| Mediator | The in-process component that routes a message to its handlers. LiteBus exposes typed mediators (`ICommandMediator`, `IQueryMediator`, `IEventPublisher`) over a shared `IMessageMediator`. See [Architecture](https://github.com/litenova/LiteBus/wiki/Architecture). |
| Command | A message expressing an intention to change state. Resolves to exactly one main handler. See [Command Module](https://github.com/litenova/LiteBus/wiki/Command-Module). |
| Query | A message that reads state and returns a result. Resolves to exactly one main handler. See [Query Module](https://github.com/litenova/LiteBus/wiki/Query-Module). |
| Event | A message reporting a fact. Broadcasts to every matching handler, or none. Can be a plain CLR object. See [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module). |
| Message | Any command, query, or event mediated by modules. |
| Handler | A class that processes a message. The single class that does the work is the main handler. |

## Pipeline

| Term | Definition |
| --- | --- |
| Pipeline | The ordered set of pre-handlers, main handler, post-handlers, and error-handlers that run for one message. See [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline). |
| Pre-handler | Runs before the main handler. Used for validation, enrichment, or short-circuiting. |
| Post-handler | Runs after the main handler. Can read and override the result. |
| Error-handler | Runs when a stage throws. Swallows the failure unless it rethrows. See [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline#error-propagation). |
| Direct handler | A handler whose registered message type equals the message type. See [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals). |
| Indirect handler | A handler registered against a base type or marker that the message is assignable to. The mechanism behind global and polymorphic handlers. |
| Global handler | An indirect handler registered against a module marker (`ICommand`, `IEvent`) so it runs for every message in that module. |
| Handler priority | An integer (`[HandlerPriority]`, default `0`) ordering handlers within a stage, ascending. See [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority). |
| Handler tag | A label (`[HandlerTag]`) used to include or exclude handlers per call. See [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering). |
| Abort | A call on the execution context that ends a command or query pipeline early, optionally returning a result. See [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context). |
| Execution context | The ambient per-mediation state carrying cancellation, tags, `Items`, and the message result. Flows through `AsyncLocal`. See [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context). |

## Resolution and registration

| Term | Definition |
| --- | --- |
| Message registry | The process-wide store mapping message types to their handler descriptors. See [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals). |
| Descriptor | A registry record describing a handler or message type, built from a CLR type by a descriptor builder. |
| Polymorphic dispatch | Resolving a handler registered for a base type when a derived message is sent. See [Polymorphic Dispatch](https://github.com/litenova/LiteBus/wiki/Polymorphic-Dispatch). |
| Open generic handler | A handler defined as a generic type definition with one type parameter, closed by LiteBus per concrete message at registration. See [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers). |
| Generic message | A constructed generic type, such as `LogEvent<Order>`, registered per closed type. See [Generic Messages and Handlers](https://github.com/litenova/LiteBus/wiki/Generic-Messages-and-Handlers). |
| Mediation strategy | The component deciding how a message reaches its handlers: single handler for commands and queries, broadcast for events. See [Extensibility](https://github.com/litenova/LiteBus/wiki/Extensibility). |
| Module | A unit registering a message kind and its handlers. Commands, queries, and events are built-in modules; you can add your own. See [Extensibility](https://github.com/litenova/LiteBus/wiki/Extensibility). |

## Reliable messaging

| Term | Definition |
| --- | --- |
| Inbox | Storage that accepts messages through `IInbox.AddAsync` for later execution by a processor and dispatcher. See [Inbox](https://github.com/litenova/LiteBus/wiki/Inbox). |
| Outbox | Storage that records messages through `IOutbox.AddAsync` for later publication after a state change. See [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox). |
| Domain event | An event raised inside an aggregate and dispatched within the unit of work. See [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work). |
| Stable contract | A persisted message identity made of a name and integer version, independent of CLR type names. See [Architecture Decisions](https://github.com/litenova/LiteBus/wiki/Architecture-Decisions). |
| Lease | A claim a processor takes on a stored row so concurrent workers do not process it twice. See [Custom Stores and Dispatchers](https://github.com/litenova/LiteBus/wiki/Custom-Stores-and-Dispatchers). |
| Dispatcher | `IInboxDispatcher` or `IOutboxDispatcher`; executes or publishes a leased envelope (InProcess mediators, AMQP, or custom). See [Custom Stores and Dispatchers](https://github.com/litenova/LiteBus/wiki/Custom-Stores-and-Dispatchers). |
| Processor | A hosted worker that leases stored rows and runs or publishes them. See [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services). |
| Dead-letter | The state a stored row enters after its maximum attempts are exhausted. See [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox). |
| At-least-once | The delivery guarantee inbox and outbox provide: a message runs one or more times, so handlers must be idempotent. See [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging). |

## Next

Returning to v4 from v5, or upgrading, is covered in the [Migration Guides](https://github.com/litenova/LiteBus/wiki/Migration-Guides).
