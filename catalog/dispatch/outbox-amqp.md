# Outbox AMQP dispatch

## Header

- **ID**: `dispatch.outbox.amqp`
- **Name**: Outbox AMQP dispatch
- **Maturity**: GA
- **Summary**: Publish leased outbox envelopes to RabbitMQ with LiteBus contract headers through `TransportOutboxDispatcher`.

## What it does

`UseAmqpDispatch(configure, connectionOptions)` on `OutboxModuleBuilder` registers `TransportOutboxDispatchModule` with `AmqpTransportModule`. After domain logic enqueues events to outbox storage, the processor publishes to the configured exchange when rows are leased.

Route resolution prefers envelope `Topic`, then custom resolver, then contract name. Headers carry contract identity and trace context for downstream ingress.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Dispatch.Amqp` | Registration glue |
| `LiteBus.Outbox.Dispatch` | Shared transport outbox dispatcher |
| `LiteBus.Transport.Amqp` | RabbitMQ client |

## Requires

- `dispatch.transport-core`
- `transport.amqp`
- `durable-core.outbox`

## Invariants

- Default hook failure policy is `CompleteDespiteHookFailure` for transport outbox modules.
- At-least-once publication: crash after broker ack but before terminal persist can duplicate messages.
- Downstream consumers must deduplicate (message id, idempotency header, or business keys).

## Non-goals

- Does not subscribe to queues.
- Does not guarantee transactional outbox with broker (two-phase ack not built in).

## Public surface

### `OutboxModuleBuilder.UseAmqpDispatch(Action<TransportOutboxDispatcherOptions>, AmqpConnectionOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Dispatch.Amqp` |
| Registers | `TransportOutboxDispatchModule` + `AmqpTransportModule` |
| `DefaultHookFailurePolicy` | `CompleteDespiteHookFailure` on transport outbox module |

### `TransportOutboxDispatcherOptions`

Same shape as inbox transport options; outbox route resolution also reads `OutboxEnvelope.Topic` before `ResolveRoute` and contract name.

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | Exchange, routing key, envelope id on AMQP publish path |
| `litebus.transport.circuit_breaker.*` | Broker tag `amqp` on shared transport meter |
| `litebus.outbox.processor.published` / `failed` / `dead_lettered` | After dispatch and terminal persist |
| `litebus.outbox.processor.dispatch_duration` | Includes AMQP publish latency |

## Deep docs

- [Outbox.md](../../Outbox.md)
- [Architecture.md](../../Architecture.md)
- [Amqp-Transport.md](../../Amqp-Transport.md)

## Test coverage

### `UseAmqpDispatch(...)`

| Test method | Project |
| --- | --- |
| `UseAmqpDispatch_WithAmqpTransportModule_ShouldRegisterTransportOutboxDispatcher` | `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` (AMQP Theory case) |

### `TransportOutboxDispatcher.DispatchAsync` (AMQP broker)

| Test method | Project | Fixture |
| --- | --- | --- |
| `ProcessPendingAsync_ShouldPublishEnvelopeToAmqpQueue` | `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` | RabbitMQ and LavinMQ subclasses |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoutingKey` | `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` | Abstract base |
| `ProcessPendingAsync_ShouldPublishToAmqpAndMarkPostgreSqlEnvelopePublished` | `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` | PostgreSQL + RabbitMQ |

**Untested:** After-dispatch hook failure with `CompleteDespiteHookFailure` under live AMQP; unreachable broker and circuit-breaker in dispatch projects; cross-service outbox-to-inbox chain (`PostgreSqlReliableMessagingEndToEndTests` spans axes).

### Out-of-scope

- Subscribing to or consuming AMQP queues
- Two-phase transactional outbox with broker acknowledgment persisted before terminal store state
