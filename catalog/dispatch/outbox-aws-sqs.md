# Outbox AWS SQS dispatch

## Header

- **ID**: `dispatch.outbox.aws-sqs`
- **Name**: Outbox AWS SQS dispatch
- **Maturity**: GA
- **Summary**: Publish leased outbox envelopes to Amazon SQS with LiteBus headers via `UseAwsSqsDispatch`.

## What it does

Registers `TransportOutboxDispatchModule` with `AwsSqsTransportModule`. Processor publication sends integration event payloads to the configured queue URL. Topic metadata on outbox envelopes influences routing attributes where the shared dispatcher applies it.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Dispatch.AwsSqs` | Registration glue |
| `LiteBus.Outbox.Dispatch` | Shared dispatcher |
| `LiteBus.Transport.AwsSqs` | AWS SDK adapter |

## Requires

- `dispatch.transport-core`
- `transport.aws-sqs`
- `durable-core.outbox`

## Invariants

- Default hook failure policy: `CompleteDespiteHookFailure`.
- DeleteMessage on ack happens on consumer/ingress side, not on dispatch publish.
- At-least-once downstream delivery expected.

## Non-goals

- Does not manage IAM policies or queue creation.
- Does not support SNS fan-out directly (publish to SQS only).

## Public surface

### `OutboxModuleBuilder.UseAwsSqsDispatch(Action<TransportOutboxDispatcherOptions>, AwsSqsTransportOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Dispatch.AwsSqs` |
| Registers | `TransportOutboxDispatchModule` + `AwsSqsTransportModule` |

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | SQS send activity with queue URL and message id |
| `litebus.transport.circuit_breaker.open` / `failure_count` | Tag `sqs`; exercised in failure integration tests |
| `litebus.outbox.processor.failed` | Row marked failed with `VisibleAfter` when broker unreachable |
| `litebus.outbox.processor.published` | Success after send and terminal persist |

## Deep docs

- [Outbox.md](../../Outbox.md)
- [Integration-Tests.md](../../Integration-Tests.md)

## Test coverage

### `UseAwsSqsDispatch(...)`

| Test method | Project |
| --- | --- |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` (AWS SQS Theory case) |

### `TransportOutboxDispatcher.DispatchAsync` (SQS)

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishEnvelopeToSqsQueue` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_WhenBrokerUnreachable_ShouldMarkFailedWithVisibleAfter` | `LiteBus.DurableTransport.IntegrationTests` |
| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.DurableTransport.IntegrationTests` |

**Untested:** Crash after successful SQS publish before terminal persist (InMemory outbox covers at-least-once persist skip); SNS fan-out.

### Out-of-scope

- IAM policies and queue provisioning
- SNS fan-out (SQS publish only)
