# transport.consumer-handler-invoker

- **ID**: `transport.consumer-handler-invoker`
- **Name**: Consumer handler invoker
- **Maturity**: GA
- **Summary**: Default wrapper that requeues transport deliveries when a raw consumer handler throws unexpectedly.

## What it does

`TransportConsumerHandlerInvoker.InvokeAsync` runs the user handler inside a try/catch boundary. When the handler throws a non-cancellation exception, the invoker calls `TransportMessage.ReturnToQueueAsync` and continues the consume loop. Cooperative shutdown (`OperationCanceledException` when the stop token is requested) propagates without requeue so unacknowledged deliveries follow broker close semantics.

Inbox ingress does not rely on this default for poison policy; it applies `RequeueOnFailure`, contract validation, and discard rules after accept failures. Raw `IMessageConsumer` hosts that bypass ingress inherit infinite broker redelivery unless handlers call `DiscardAsync`.

## Public surface

| API | Role |
| --- | --- |
| `TransportConsumerHandlerInvoker.InvokeAsync(message, handler, cancellationToken)` | Run handler with default requeue on failure |
| `TransportConsumerHandlerInvoker.ShouldRequeueOnFailure(exception, cancellationToken)` | Classify whether to requeue vs propagate shutdown cancel |

## Packages

- `LiteBus.Transport`

## Requires

- `transport.manual-acknowledgement`
- `transport.publish-consume-contracts`

## Invariants

- Broad exception catch at this boundary is intentional; requeue is the default recovery for raw consumers.
- Handler must still ack successful processing explicitly; the invoker does not auto-ack on success.

## Non-goals

- Retry count limits or dead-letter routing at transport layer.
- Exception classification beyond cancellation vs other failures.
- Replacing ingress poison and idempotency policy.

## Observability

- No dedicated metrics or activities on the invoker.
- Failed handlers may appear as increased redelivery or `Redelivered=true` on subsequent consume attempts.
- AMQP uses `AmqpConsumerAckPolicy` separately for nack decisions at the adapter layer.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `HandlerThrow_ShouldRequeueMessageByDefault` | `LiteBus.Transport.InMemory.UnitTests` |
| `ShouldNack_when_handlerFails_ShouldReturnTrue` | `LiteBus.Transport.Amqp.UnitTests` |
| `ShouldNack_when_shutdownCanceled_ShouldReturnFalse` | `LiteBus.Transport.Amqp.UnitTests` |

### Untested

- `InvokeAsync` with `OperationCanceledException` when stop token is requested (InMemory or integration).
- `ShouldRequeueOnFailure` with non-cancellation `OperationCanceledException`.
- Invoker used on AMQP, Kafka, SQS, or Service Bus raw consumer hosts in integration tests.

### Out-of-scope

- Retry count limits or dead-letter routing at transport layer.
- Exception classification beyond cancellation vs other failures.
- Replacing ingress poison and idempotency policy.

## Deep docs

- [Architecture.md](../../Architecture.md) (Transport resilience capability matrix, Poison message handling)
