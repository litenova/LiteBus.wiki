# Generic messages and handlers

**ID**: `mediator.generic-messages`  
**Name**: Generic messages and handlers  
**Maturity**: GA  
**Summary**: Defines messages and main handlers parameterized by type arguments for reusable CRUD and repository patterns.

## What it does

A generic message such as `CreateEntityCommand<TEntity, TKey>` pairs with a matching generic handler `CreateEntityCommandHandler<TEntity, TKey>`. At send time the caller closes the generic with concrete types (`CreateEntityCommand<Product, Guid>`). LiteBus resolves the closed handler from DI the same way as a hand-written concrete handler.

Register open generic handler definitions with `module.Register(typeof(MyHandler<,>))` or discover them via `RegisterFromAssembly`. LiteBus closes handlers per registered message type at startup. Generic constraints on messages and handlers are enforced by the compiler and again when open generics are closed.

Durable messaging requires closed contract registration per concrete generic instantiation; open generic contract names are rejected at startup.

## Public surface

### Consumer contracts

- **Generic `ICommand<TResult>`**, **`IQuery<TResult>`**, event types — parameterized message contracts. Close type parameters at the call site.
- **`ICommandHandler<TCommand, TResult>`** where `TCommand` is generic — matching generic main handler closed per message instantiation.
- Generic pipeline handlers — same pattern with one type parameter (see `mediator.open-generic-handlers`).

### Invocation

Callers pass **closed generic message instances** to `SendAsync`, `QueryAsync`, or `PublishAsync`. Example: `SendAsync(new LogActivityCommand<AuditPayload>(...))`.

### Registration

- **`CommandModuleBuilder.Register(typeof(OpenHandler<,>))`** — register open generic handler definitions.
- **`RegisterFromAssembly`** — discovers closed messages and open generic handlers; closes at startup.
- **`IContractWriter.Register<T>(name, version)`** — compose-time closed durable contract per generic instantiation.

### Configuration

No generic-specific settings. Per-call mediation settings and durable contract registration follow the same rules as non-generic messages.

### Extension points

- Generic constraints on messages and handlers control which open handlers close for which messages.
- Combine generic main handlers with open generic pipeline handlers on the same message family.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Commands.Abstractions`, `LiteBus.Queries.Abstractions`, `LiteBus.Events.Abstractions` | Generic-capable contracts |
| `LiteBus.Commands`, `LiteBus.Queries`, `LiteBus.Events` | Mediation and module builders |
| `LiteBus.Messaging.Abstractions` | Contract writer for durable closed types |

## Requires

- `mediator.module-registration`
- `mediator.commands` or `mediator.queries` or `mediator.events` (depending on message kind)

## Invariants

- Caller must supply closed generic message types at mediation time; open generic message instances are not sent directly.
- Open generic main handlers must be registered by open generic type definition.
- Durable inbox/outbox requires a distinct closed contract name and version per stored CLR type; never register `ArchiveCommand<>`.
- Generic pipeline handlers can combine with open generic cross-cutting handlers on the same message.

## Non-goals

- Does not infer entity types from payload at runtime without caller-supplied type arguments.
- Does not auto-generate CRUD handlers; applications author generic handler templates.
- Does not support multi-parameter open generic pipeline handlers (see open generic handlers capability).

## Observability

No generic-specific telemetry.

**Compile-time diagnostics**

| ID | Kind | When emitted | How to enable | Operational note |
| --- | --- | --- | --- | --- |
| LB1007 | Analyzer warning | Handled durable message lacks contract registration | Reference `LiteBus.Analyzers` | Register closed contract per instantiation |

**What to use instead**

- Application metrics tagged by closed generic CLR type name at handler entry.

## Deep docs

- [Generic Messages and Handlers](../../Generic-Messages-and-Handlers.md)
- [Open Generic Handlers](../../Open-Generic-Handlers.md)

## Test coverage

### Covered use cases

#### `CommandModuleTests.Send_LogActivityCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When a closed generic auditable command is sent, the matching closed handler runs.
- **Test kind**: Unit
- **Description**: `LogActivityCommand<TPayload>` closed generic command in fixture assembly.
- **Behavior**: Closed generic `ICommand` mediation.
- **Expected outcome**: Generic handler executes in full pipeline.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `OpenGenericAssemblyScanTests.RegisterFromAssembly_DiscoversOpenGenericPreHandler_AndExecutesIt`

- **Use case**: When assembly scan finds an open generic pre-handler, it closes against scanned command types.
- **Test kind**: Unit
- **Description**: Assembly scan with open generic pre-handler and concrete commands.
- **Behavior**: Generic pipeline handler closing via scan.
- **Expected outcome**: Open generic pre-handler runs at send time.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `OpenGenericAssemblyScanTests.RegisterFromAssembly_OpenGenericHandlers_ApplyToMultipleCommandTypes`

- **Use case**: When one open generic handler is registered, it applies to multiple concrete command types.
- **Test kind**: Unit
- **Description**: Single open generic definition with two concrete command types.
- **Behavior**: One definition, many closed messages.
- **Expected outcome**: Both command types receive the handler.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `OpenGenericAssemblyScanTests.RegisterFromAssembly_OpenGenericHandlers_RespectConstraints_DoNotApplyToUnrelatedCommands`

- **Use case**: When generic constraints exclude a command, the open handler is not closed for it.
- **Test kind**: Unit
- **Description**: Open handler with `where T : IAuditableCommand` and unrelated command type.
- **Behavior**: Constraint filtering at close time.
- **Expected outcome**: Unrelated command types skip the handler.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `MessageRegistryTests.Register_GenericRecordClass_ShouldRegisterGenericTypeDefinition`

- **Use case**: When a generic record is registered, the generic type definition is stored.
- **Test kind**: Unit
- **Description**: Register generic record message type on `MessageRegistry`.
- **Behavior**: Generic message registration shape.
- **Expected outcome**: Open generic definition in registry.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MissingMessageContractRegistrationAnalyzerTests.HandledMessageWithoutContractRegistration_ProducesDiagnostic`

- **Use case**: When a handled command type lacks contract registration for durable messaging, the analyzer reports LB1007.
- **Test kind**: Analyzer
- **Description**: Handled message without `Contracts.Register` or attribute.
- **Behavior**: `MissingMessageContractRegistrationAnalyzer`.
- **Expected outcome**: Diagnostic on unhandled durable command.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`; durable cross-axis rule.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When `FakeGenericCommand<T>` is sent with a closed payload type, main and pipeline handlers resolve from DI | Yes | Fixture types exist under `MessageModule.UnitTests/Data/FakeGenericCommand/` but no end-to-end send test | Unit | Medium |
| When a closed generic query is mediated, `QueryAsync` returns the closed handler result | Yes | Stream and concrete queries tested; generic `IQuery<T>` main handler send not isolated | Unit | Medium |
| When an open generic contract name is registered for a generic definition, startup rejects it for durable use | Yes | Documented invariant; no automated rejection test in mediator tests | Unit | Low |

### Out-of-scope use cases

- Caller must supply closed generic message types at send time; open generic message instances are not sent directly.
- No runtime inference of entity types from payload without caller-supplied type arguments.
- No auto-generated CRUD handlers; applications author generic handler templates.
