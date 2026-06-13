# Inbox AWS SQS dispatch

## Header

- **ID**: `dispatch.inbox.aws-sqs`
- **Name**: Inbox AWS SQS dispatch
- **Maturity**: GA
- **Summary**: Publish leased inbox envelopes to Amazon SQS queue URLs through `UseAwsSqsDispatch`.

## What it does

Registers `TransportInboxDispatchModule` with `AwsSqsTransportModule`. `DefaultDestination` is the queue URL. Shared transport inbox dispatcher publishes payload bytes and LiteBus headers as SQS message attributes.

Remote workers typically consume via SQS inbox ingress or custom consumers that accept into their inbox store.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.AwsSqs` | Registration glue |
| `LiteBus.Inbox.Dispatch` | Shared dispatcher |
| `LiteBus.Transport.AwsSqs` | AWS SDK adapter |

## Requires

- `dispatch.transport-core`
- `transport.aws-sqs`
- `durable-core.inbox`

## Invariants

- SQS has no routing key; route resolver affects attribute mapping where applicable.
- Requeue on consumer side uses visibility timeout change (transport layer).
- One SQS transport module per process.

## Non-goals

- Does not configure FIFO deduplication (application queue choice).
- Does not consume from SQS (ingress axis).

## Public surface

### `InboxModuleBuilder.UseAwsSqsDispatch(Action<TransportInboxDispatcherOptions>, AwsSqsTransportOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch.AwsSqs` |
| Registers | `TransportInboxDispatchModule` + `AwsSqsTransportModule` |
| `DefaultDestination` | SQS queue URL |

Public API visibility verified by unit test on the extension type.

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | Queue URL as destination; message id tag |
| `litebus.transport.circuit_breaker.*` | Broker tag `sqs` (outbox failure tests exercise breaker; inbox dispatch failure mirror absent) |
| `litebus.inbox.processor.*` | Standard inbox processor metrics around dispatch |

SQS message attributes carry LiteBus headers mapped from envelope metadata.

## Deep docs

- [Integration-Tests.md](../../Integration-Tests.md)
- [Architecture.md: Transport resilience matrix](../../Architecture.md#transport-resilience-capability-matrix)

## Test coverage

### `UseAwsSqsDispatch(...)`

| Test method | Project |
| --- | --- |
| `InboxModuleBuilderAwsDispatchExtensions_should_expose_use_aws_sqs_dispatch` | `LiteBus.Inbox.Dispatch.AwsSqs.UnitTests` |
| `InboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` (AWS SQS Theory case) |

### `TransportInboxDispatcher.DispatchAsync` (SQS)

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToSqsQueue` | `LiteBus.DurableTransport.IntegrationTests` (LocalStack) |

**Untested:** Inbox dispatch failure when queue URL or credentials are invalid (outbox `AwsSqsDispatchFailureIntegrationTests` covers outbox only); FIFO deduplication; custom `ResolveRoute`.

### Out-of-scope

- FIFO deduplication configuration (application queue choice)
- Consuming from SQS (`ingress.inbox.aws-sqs`)
