LiteBus is an in-process mediator for .NET that separates what your application does (commands), what it reads (queries), and what it announces (events) into three distinct message types, each with its own handler pipeline. It is free under the MIT license and runs on .NET 8, 9, and 10.

This wiki is the reference for LiteBus v6. It is written for three readers: a developer evaluating LiteBus for the first time, an engineer running it in production, and a contributor reading the internals. Each page states who it is for and links to the next page in reading order.

## The three message types

LiteBus models every interaction as a command, a query, or an event. The split is the Command Query Separation (CQS) principle made explicit in your type system: a method either changes state or returns data, never both, and the interface a message implements tells the reader which it is.

| Message type | Intent | Handler count | Returns | Marker |
| --- | --- | --- | --- | --- |
| Command | Change state | Exactly one | `Task` or `Task<TResult>` | `ICommand`, `ICommand<TResult>` |
| Query | Read state, no side effects | Exactly one | `Task<TResult>` or `IAsyncEnumerable<TResult>` | `IQuery<TResult>`, `IStreamQuery<TResult>` |
| Event | Announce a fact that already happened | Zero, one, or many | nothing | `IEvent`, or any POCO |

A command such as `CreateProductCommand` is handled by one handler and may return the new product id. A query such as `GetProductByIdQuery` reads data and returns a DTO. An event such as `ProductCreatedEvent` notifies every interested handler and returns nothing. Events do not require an interface, so a domain model can publish plain C# objects without referencing modules.

## Why teams choose LiteBus

- **Semantic contracts.** `ICommand<TResult>`, `IQuery<TResult>`, and `IEvent` say what a message is for. Code reviewers see intent without reading the handler.
- **A typed pipeline per message.** Each message type has its own pre-handlers, post-handlers, and error-handlers. Cross-cutting steps such as validation, logging, and metrics attach to the stage where they belong rather than to one generic behavior chain. See [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).
- **Handler resolution cached at startup.** Reflection runs once during registration to build descriptors. Mediation reads cached metadata and resolves handler instances from the container on demand. See [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals).
- **Event concurrency you control.** Order event handlers into priority groups and run each group, and the handlers within it, either one after another or in parallel. See [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority).
- **Durable boundaries when you need them.** The inbox stores work for later execution and the outbox stores messages for later publication, both with at-least-once delivery and composable storage and dispatch packages. See [Reliable Messaging Overview](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging).
- **DI-agnostic core.** The runtime depends on no container. Adapters integrate Microsoft.Extensions.DependencyInjection and Autofac. See [Architecture](https://github.com/litenova/LiteBus/wiki/Architecture).

## Reading order

Read top to bottom for a first pass, or jump to the section that matches your task.

| # | Page | What you get |
| --- | --- | --- |
| 1 | [LiteBus vs. MediatR](https://github.com/litenova/LiteBus/wiki/LiteBus-and-MediatR-Differences) | Whether LiteBus fits, and how concepts map if you know MediatR |
| 2 | [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started) | Install, register, and run your first command, query, and event |
| 3 | [Cheat Sheet](https://github.com/litenova/LiteBus/wiki/LiteBus-Cheat-Sheet) | Every interface, attribute, and setting on one page |
| 4 | [Command](https://github.com/litenova/LiteBus/wiki/Command-Module), [Query](https://github.com/litenova/LiteBus/wiki/Query-Module), [Event](https://github.com/litenova/LiteBus/wiki/Event-Module) Modules | The contracts and handlers for each message type |
| 5 | [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline) | Pre, main, post, and error stages; ordering, errors, cancellation, abort |
| 6 | [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context) | Share state across handlers and override results |
| 7 | [Handler Composition](https://github.com/litenova/LiteBus/wiki/Handler-Priority) | Priority, filtering, polymorphism, generics, open generics |
| 8 | [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) | Inbox, outbox, domain events, storage, dispatch, processor hosting |
| 9 | [Operating LiteBus](https://github.com/litenova/LiteBus/wiki/Testing-LiteBus) | Testing, performance, troubleshooting, best practices, recipes |
| 10 | [Internals & Extending](https://github.com/litenova/LiteBus/wiki/Architecture) | Architecture, resolution internals, package graph, custom modules |

## How the packages fit together

LiteBus ships as small packages so you install only what you use. The layers build on each other:

- **`modules.Runtime`** registers modules and dependencies without knowing your DI container.
- **`modules.Messaging`** holds the message registry, handler descriptors, mediation pipeline, and execution context.
- **`modules.Commands`, `modules.Queries`, `modules.Events`** add the three semantic mediators on top of messaging.
- **`modules.Inbox`, `modules.Outbox`** add durable orchestration. Storage, dispatch, and ingress are separate packages.

The `LiteBus` meta-package pulls in core modules including inbox and outbox orchestration, but not PostgreSQL storage, InProcess dispatch, or AMQP transport. Compose those explicitly when you need durability.

The full reference, including every abstraction package and DI adapter, is in the [Dependency Graph](https://github.com/litenova/LiteBus/wiki/Dependency-Graph).

## Next

Start with [LiteBus vs. MediatR](https://github.com/litenova/LiteBus/wiki/LiteBus-and-MediatR-Differences) to decide whether LiteBus fits your project, then move to [Getting Started](https://github.com/litenova/LiteBus/wiki/Getting-Started).
