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

```csharp
services.AddLiteBus(litebus =>
{
    litebus.AddOutboxModule(outbox =>
    {
        outbox.EnableOutboxProcessor();
        outbox.UseAwsSqsDispatch(
            options =>
            {
                options.DefaultDestination = "https://sqs.us-east-1.amazonaws.com/111122223333/events";
                options.ResolveRoute = envelope => envelope.Topic ?? envelope.ContractName;
            },
            new AwsSqsTransportOptions
            {
                Region = "us-east-1",
                LongPollWaitTimeSeconds = 20
            });
    });
});
```

| API | Role |
| --- | --- |
| `OutboxModuleBuilder.UseAwsSqsDispatch(Action<TransportOutboxDispatcherOptions>, AwsSqsTransportOptions)` | Registers outbox transport dispatcher and SQS transport module |
| `TransportOutboxDispatchModule.DefaultHookFailurePolicy` | Defaults to `CompleteDespiteHookFailure` |
| `TransportOutboxDispatcher.DispatchAsync(OutboxEnvelope, CancellationToken)` | Shared outbox publish logic |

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

### Covered

| Test method | Project |
| --- | --- |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.Durable.IntegrationTests` (`Registration/`) |
| `ProcessPendingAsync_ShouldPublishEnvelopeToSqsQueue` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/AwsSqs/`) |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/AwsSqs/`) |
| `ProcessPendingAsync_WhenBrokerUnreachable_ShouldMarkFailedWithVisibleAfter` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/AwsSqs/`) |
| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/AwsSqs/`) |

### Untested

- Crash after successful SQS publish but before terminal persist.
- After-dispatch hook failure branch with `CompleteDespiteHookFailure`.
- SNS fan-out behavior, which is outside current SQS dispatcher package scope.

### Out-of-scope

- IAM policies and queue provisioning
- SNS fan-out (SQS publish only)
