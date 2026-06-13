# Inbox AMQP dispatch

## Header

- **ID**: `dispatch.inbox.amqp`
- **Name**: Inbox AMQP dispatch
- **Maturity**: GA
- **Summary**: Publish leased inbox envelopes to RabbitMQ through `TransportInboxDispatcher` and `LiteBus.Transport.Amqp`.

## What it does

`UseAmqpDispatch(configure, connectionOptions)` on `InboxModuleBuilder` registers `TransportInboxDispatchModule` with `AmqpTransportModule`. The inbox processor still leases from storage; dispatch publishes serialized command payloads to the configured exchange and routing key instead of invoking local handlers.

Typical pattern: central service accepts commands into inbox storage, processor publishes to a worker queue, remote consumers use inbox ingress or raw AMQP consumers to execute handlers. Pair with idempotency keys because dispatch is at-least-once.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.Amqp` | Registration glue |
| `LiteBus.Inbox.Dispatch` | Shared transport inbox dispatcher |
| `LiteBus.Transport.Amqp` | RabbitMQ client |

## Requires

- `dispatch.transport-core`
- `transport.amqp`
- `durable-core.inbox`

## Invariants

- Registers one AMQP transport module with the dispatcher (one transport module per process).
- Route defaults to contract name when no custom resolver or tenant strategy is set.
- AMQP publish uses `Persistent` and `Mandatory` from dispatcher options.

## Non-goals

- Does not consume from queues (use `ingress.inbox.amqp` on the worker).
- Does not combine with `UseInProcessDispatch` on the same inbox module.

## Public surface

### `InboxModuleBuilder.UseAmqpDispatch(Action<TransportInboxDispatcherOptions>, AmqpConnectionOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch.Amqp` |
| Registers | `TransportInboxDispatchModule` + `AmqpTransportModule` |
| Dispatcher | `TransportInboxDispatcher` as `IInboxDispatcher` |

### `TransportInboxDispatcherOptions` (configured in `configure` callback)

| Property | AMQP meaning |
| --- | --- |
| `DefaultDestination` | Exchange name (`""` = default direct exchange) |
| `ResolveRoute` | Per-envelope routing key override |
| `Persistent` | Durable delivery mode (default `true`) |
| `Mandatory` | Fail when unroutable (default `false`) |

Dispatch behavior is defined on `TransportInboxDispatcher.DispatchAsync` (see `dispatch.transport-core`).

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | Activity source `LiteBus.Transport`; tags destination (exchange), route (routing key), message id |
| `litebus.transport.circuit_breaker.open` | Tag `litebus.transport.broker="amqp"`; tied to `AmqpConnectionManager` publish and connection paths |
| `litebus.transport.circuit_breaker.failure_count` | Same broker tag; consecutive publish/connection failures |
| `litebus.inbox.processor.dispatch_duration` | Wraps full dispatch including AMQP publish latency |
| `litebus.inbox.processor.succeeded` / `failed` | Terminal processor outcomes after publish success or failure |

Register AMQP metrics via `AddLiteBusAmqpMetrics()` from `LiteBus.Transport.Amqp.Extensions.OpenTelemetry`.

## Deep docs

- [Architecture.md: Transport platform](../../Architecture.md#transport-platform)
- [Integration-Tests.md](../../Integration-Tests.md) (AMQP sibling projects)
- [Amqp-Transport.md](../../Amqp-Transport.md)

## Test coverage

### `UseAmqpDispatch(...)`

| Test method | Project |
| --- | --- |
| `InboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` (AMQP Theory case) |

### `TransportInboxDispatcher.DispatchAsync` (AMQP broker)

| Test method | Project | Fixture |
| --- | --- | --- |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToAmqpQueue` | `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests` | RabbitMQ and LavinMQ subclasses |
| `ProcessPendingAsync_ShouldPublishToAmqpAndMarkPostgreSqlEnvelopeCompleted` | `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests` | PostgreSQL + RabbitMQ |

**Untested:** AMQP unreachable broker and circuit-breaker failure in `DurableTransport.IntegrationTests`; custom `ResolveRoute` beyond contract-name default; `Persistent`/`Mandatory` flag combinations.

### Out-of-scope

- Consuming from AMQP queues (`ingress.inbox.amqp` on workers)
- Combining `UseInProcessDispatch` and `UseAmqpDispatch` on the same inbox module
