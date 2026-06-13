# Processor and dispatcher coupling

## analyzers.processor-dispatcher-coupling

- **ID**: `analyzers.processor-dispatcher-coupling`
- **Name**: Processor requires dispatcher registration
- **Diagnostic**: LB1014 (Error)
- **Maturity**: GA
- **Summary**: Reports when inbox or outbox module configuration enables the background processor without registering a dispatcher in the same scope.

### What it does

When `EnableInboxProcessor()` or `EnableOutboxProcessor()` is invoked on the respective module builder, the analyzer checks the enclosing configuration scope for a dispatcher registration call. If none is found, reports an error at the enablement call.

Recognized dispatcher registrations include:

- `UseInProcessDispatch`
- `UseAmqpDispatch`
- `UseInMemoryDispatch`
- `UseAzureServiceBusDispatch`
- `UseAwsSqsDispatch`
- `UseKafkaDispatch`
- `RegisterDispatcher`

Extension methods must target `InboxModuleBuilder` or `OutboxModuleBuilder` (or named equivalents in `LiteBus.Inbox.Abstractions` / `LiteBus.Outbox.Abstractions`).

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1014 |
| Title | Processor enabled without dispatcher |
| Severity | Error |
| Category | LiteBus.Configuration |
| Timing | Invocation (syntax node) |

**Triggers when** `EnableInboxProcessor()` or `EnableOutboxProcessor()` is invoked and no dispatcher registration (`UseInProcessDispatch`, broker `Use*Dispatch`, or `RegisterDispatcher`) appears in the same syntactic configuration scope.

**Message:** `{0} enables the background processor but does not register a dispatcher in the same configuration scope. Call {2}, a broker-specific Use*Dispatch extension, or RegisterDispatcher before Enable{1}Processor.`

### Packages

- `LiteBus.Analyzers`
- Dispatch packages at runtime (`LiteBus.Inbox.Dispatch.*`, `LiteBus.Outbox.Dispatch.*`)

### Requires

- `durable-core.inbox-processor` or `durable-core.outbox-processor`
- `dispatch.inbox-dispatch` or `dispatch.outbox-dispatch`

### Invariants

- A running inbox or outbox processor must have a dispatcher registered to execute or publish leased messages.

### Out-of-scope

- Does not verify dispatcher broker connectivity or credentials.
- Dispatcher registered in a different module callback or separate method may not satisfy the syntactic scope check.
- Does not warn when processor is disabled.

### Observability

Build output only. No runtime telemetry. LB1014 appears in the IDE error list and `dotnet build` output under category `LiteBus.Configuration`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/ProcessorEnabledWithoutDispatcherAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `InboxProcessorWithoutDispatcher_ProducesDiagnostic` | `EnableInboxProcessor()` without dispatcher in scope reports LB1014 |
| `InboxProcessorWithDispatcher_ProducesNoDiagnostic` | `RegisterDispatcher` in the same scope before enablement passes |
| `InboxProcessorWithUseInProcessDispatch_ProducesNoDiagnostic` | `UseInProcessDispatch` in the same scope before inbox enablement passes |
| `OutboxProcessorWithoutDispatcher_ProducesDiagnostic` | `EnableOutboxProcessor()` without dispatcher in scope reports LB1014 |
| `OutboxProcessorWithUseInProcessDispatch_ProducesNoDiagnostic` | `UseInProcessDispatch` in the same scope before outbox enablement passes |

#### Untested

- Broker-specific `UseAmqpDispatch`, `UseKafkaDispatch`, and other named dispatch extensions (recognized by analyzer; only `UseInProcessDispatch` and `RegisterDispatcher` have fixtures).
- Processor disabled with no dispatcher (pass path; out of scope by design).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Hosted-services.md](../../Hosted-services.md)
- [Architecture.md](../../Architecture.md) (processor pipeline)
