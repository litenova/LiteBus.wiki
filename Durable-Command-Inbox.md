# Durable Command Inbox

The command inbox stores `ICommand` instances for deferred processing. It is for state-changing work where the caller can accept that the handler will run later.

## Contract

Only `ICommand` is accepted by the inbox. A command marked with `[StoreInInbox]` that also implements `ICommand<TResult>` throws `ResultCommandInboxNotSupportedException`.

```csharp
[StoreInInbox]
public sealed record ProcessPaymentCommand(Guid PaymentId, decimal Amount) : ICommand;
```

Do not model `HTTP 202 Accepted` as a default command result. Return the tracking resource from the API layer instead.

```csharp
public sealed record AcceptedCommand(Guid CommandId, string StatusUrl);

[HttpPost]
public async Task<ActionResult<AcceptedCommand>> SubmitPayment(ProcessPaymentCommand command)
{
    await _commandMediator.SendAsync(command);

    return Accepted(new AcceptedCommand(command.PaymentId, $"/payments/{command.PaymentId}/status"));
}
```

When an inbox command is sent, LiteBus awaits `ICommandInbox.StoreAsync`. Storage exceptions are returned to the caller. If no `ICommandInbox` service is registered, LiteBus throws `CommandInboxNotConfiguredException`.

## Registration

Register an inbox store, a processor, and the hosted service.

```csharp
builder.Services.AddScoped<ICommandInbox, DatabaseCommandInbox>();
builder.Services.AddScoped<ICommandInboxProcessor, DatabaseCommandInboxProcessor>();
builder.Services.AddHostedService<CommandInboxProcessorHostedService>();
```

The hosted service sends stored commands through the regular `ICommandMediator`. It marks the context with `CommandInboxExecutionContextKeys.IsInboxExecution`, whose value is `__LiteBus.CommandInbox.IsInboxExecution`, so the mediator runs the handler instead of storing the command again.

## Processing Flow

1. The caller sends a command marked with `[StoreInInbox]`.
2. `CommandMediator` verifies that the command is not a result command.
3. `CommandMediator` resolves `ICommandInbox` and awaits `StoreAsync`.
4. `ICommandInboxProcessor` fetches a batch from storage.
5. `CommandInboxProcessorHostedService` creates a DI scope and sends each command with the inbox execution key.
6. The normal command pipeline runs: pre-handlers, the main handler, post-handlers, and error handlers.
7. The processor records completion or failure in storage.

## Storage Record

An inbox implementation should store enough metadata to make at-least-once processing explicit.

| Field | Purpose |
| --- | --- |
| command id | Unique stored command identity |
| command type name | Deserialization and diagnostics |
| serialized payload | Command data |
| schema version | Payload migration support |
| created timestamp | Age and ordering diagnostics |
| visible-after timestamp | Delayed retry support |
| attempt count | Retry policy input |
| last error | Failure diagnostics |
| processing lease owner | Worker identity |
| processing lease expiration | Crash recovery |
| status | pending, processing, completed, failed, dead-lettered |
| idempotency key | Duplicate detection |
| correlation id | Trace grouping |
| causation id | Parent operation tracking |
| tenant id | Tenant isolation, when needed |

## Retry and Dead Letter

The processor owns retry policy because storage engines and hosting models differ. A reference implementation should include bounded retries, backoff, poison message handling, manual replay, permanent and transient failure classification, and structured failure records.

At-least-once processing means a command handler can run more than once. Handlers that change state should use a business key or an idempotency store. For example, a payment handler can record `PaymentId` before calling the payment provider and skip a later retry with the same key.

## Transaction Boundary

Store an inbox command in the same database transaction as the state change that creates the need for the command. If the command is created from an HTTP request without a preceding state change, storage of the inbox row is the acceptance point for the request.

Use an outbox for domain events or integration events that must be published after a state change. The inbox schedules command execution; the outbox records facts that need publication.