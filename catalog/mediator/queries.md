# Queries

**ID**: `mediator.queries`  
**Name**: Queries  
**Maturity**: GA  
**Summary**: Reads state through exactly one handler, with optional streaming for large or incremental result sets.

## What it does

Queries follow command-style pipeline rules but model read operations. `IQuery<TResult>` returns a single awaitable result. `IStreamQuery<TResult>` returns `IAsyncEnumerable<TResult>` for large sets, live feeds, or server-driven paging. Stream handlers use `IStreamQueryHandler<TQuery, TResult>` with `[EnumeratorCancellation]` on the cancellation token parameter. Mediation enforces exactly one main handler per query type.

Pre-handlers can short-circuit with a cached value via `AmbientExecutionContext.Current.Abort(result)`, skipping the main handler. Post-handlers can replace the returned value through `MessageResult` on the execution context.

## Public surface

### Consumer contracts

- **`IQuery<TResult>`** — single-result query message. Implement for reads that return one composed DTO or scalar.
- **`IStreamQuery<TResult>`** — streaming query message. Implement when results are too large or incremental for a single response.
- **`IQueryHandler<TQuery, TResult>`** — main handler for single-result queries.
- **`IStreamQueryHandler<TQuery, TResult>`** — stream handler; implements `StreamAsync` returning `IAsyncEnumerable<TResult>`.
- **`IQueryPreHandler`**, **`IQueryPostHandler`**, **`IQueryErrorHandler`** — optional pipeline handlers for authorization, caching, enrichment, and error recovery.

### Invocation

- **`IQueryMediator.QueryAsync`** — returns `Task<TResult>` for `IQuery<TResult>`. Optional `QueryMediationSettings` and `CancellationToken`. Typical call sites: API controllers, report generators, other handlers.
- **`IQueryMediator.StreamAsync`** — returns `IAsyncEnumerable<TResult>` for `IStreamQuery<TResult>`. Caller consumes the stream; pipeline runs before enumeration yields items.
- **`QueryMediatorExtensions`** — overloads without settings or with a single routing tag.

### Registration

- **`IModuleRegistry.AddQueryModule(Action<QueryModuleBuilder>)`** — compose-time registration inside `AddLiteBus`.
- **`QueryModuleBuilder.Register`**, **`RegisterFromAssembly`** — register query types and handlers. Requires prior `AddMessageModule()`.

### Configuration

- **`QueryMediationSettings`** — per-call only. `Routing` for tag and predicate filtering; `Items` for execution context seeding. No event-style execution knobs.

### Extension points

- Cache-aside pre-handlers via `Abort(result)`.
- Post-handler result enrichment through `MessageResult`.
- Polymorphic pipeline handlers on shared query base types or interfaces.
- Open generic pipeline handlers (see `mediator.open-generic-handlers`).

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Queries.Abstractions` | Contracts, mediator, settings |
| `LiteBus.Queries` | `QueryMediator`, `QueryModule` |
| `LiteBus.Queries.Extensions.Microsoft.DependencyInjection` | DI registration |

## Requires

- `mediator.module-registration`
- `mediator.handler-pipeline`
- `mediator.execution-context` (for cache abort and result override patterns)

## Invariants

- Exactly one main handler per `IQuery` or `IStreamQuery` type.
- Side-effect-free reads are a design discipline; LiteBus does not enforce read-only behavior at runtime.
- Stream queries must not be registered with `IQueryHandler`; stream handlers use `IStreamQueryHandler` only (LB1009).
- Abort with a result is required for result-returning queries; abort without a value throws `InvalidOperationException`.

## Non-goals

- Does not implement caching; applications implement cache lookup in pre-handlers.
- Does not provide pagination primitives on the mediator; paging belongs in query DTOs and handlers.
- Does not join or aggregate across multiple query types in one call.
- Does not persist queries for later replay (unlike inbox commands).

## Observability

No built-in OpenTelemetry meters or activity sources for in-process query mediation.

**What to use instead**

- Application metrics on stream consumption (item count, duration) in the stream handler or caller.
- Pre-handler logging for cache hits and authorization denials.
- `QueryHandlerImpurityAnalyzer` (LB family) at compile time to catch command or inbox dependencies in query handlers.

**Compile-time diagnostics** (package `LiteBus.Analyzers`)

| ID | Kind | When emitted | How to enable | Operational note |
| --- | --- | --- | --- | --- |
| LB1009 | Analyzer warning | Query or stream query type lacks a matching handler | Reference `LiteBus.Analyzers` | Covers both `IQuery` and `IStreamQuery` shapes |
| LB1010 | Analyzer warning | Duplicate main query handlers | Reference `LiteBus.Analyzers` | Same rule family as commands |
| Query handler impurity | Analyzer warning | Query handler constructor injects command mediator or inbox types | Reference `LiteBus.Analyzers` | Enforces read-side purity at design time |

## Deep docs

- [Query Module](../../Query-Module.md)
- [Execution Context](../../Execution-Context.md) (cache abort pattern)

## Test coverage

### Covered use cases

#### `QueryModuleTests.Mediating_GetProductQuery_ShouldGoThroughHandlersCorrectly`

- **Use case**: When a client requests a single-result query, the mediator runs pre, main, and post handlers in order.
- **Test kind**: Unit
- **Description**: `AddLiteBus` with query assembly scan; `GetProductQuery` fixture.
- **Behavior**: `IQueryMediator.QueryAsync` for `IQuery<TResult>`.
- **Expected outcome**: Six handlers execute in documented order; result is non-null.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

#### `QueryModuleTests.Mediating_GetProductByCriteriaQuery_ShouldGoThroughHandlersCorrectly`

- **Use case**: When a query carries criteria, the matching handler returns the composed result.
- **Test kind**: Unit
- **Description**: Parameterized query with criteria DTO in fixture assembly.
- **Behavior**: `QueryAsync` on criteria-based query.
- **Expected outcome**: Pipeline completes with expected handler chain.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

#### `QueryModuleTests.Mediating_StreamProductsQuery_ShouldGoThroughHandlersCorrectly`

- **Use case**: When a large result set is streamed, `StreamAsync` yields items from `IStreamQueryHandler`.
- **Test kind**: Unit
- **Description**: `StreamProductsQuery` with stream handler registered.
- **Behavior**: `IQueryMediator.StreamAsync` for `IStreamQuery<TResult>`.
- **Expected outcome**: Stream enumeration runs handlers; items are produced.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

#### `QueryModuleTests.mediating_a_stream_query_that_is_aborted_in_pre_handler_goes_through_correct_handlers`

- **Use case**: When a stream query is aborted in a pre-handler, the main stream handler never runs.
- **Test kind**: Unit
- **Description**: Stream query fixture with pre-handler calling `Abort`.
- **Behavior**: `StreamAsync` with abort in pre-stage.
- **Expected outcome**: Empty stream; only pre-handlers recorded.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

#### `QueryModuleTests.Mediating_StreamQuery_WithNoHandler_ShouldThrowNoHandlerFoundException`

- **Use case**: When no handler is registered for a stream query, mediation throws at runtime.
- **Test kind**: Unit
- **Description**: Stream query type registered without `IStreamQueryHandler`.
- **Behavior**: `StreamAsync` without a main handler.
- **Expected outcome**: `NoHandlerFoundException`.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

#### `MissingQueryHandlerAnalyzerTests.QueryWithoutHandler_ProducesDiagnostic`

- **Use case**: When a query type has no registered handler, the missing-handler analyzer reports at compile time.
- **Test kind**: Analyzer
- **Description**: Source with `IQuery<TResult>` and no handler.
- **Behavior**: `MissingQueryHandlerAnalyzer` (LB1009).
- **Expected outcome**: Diagnostic on the unhandled query type.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

#### `MissingQueryHandlerAnalyzerTests.StreamQueryWithoutHandler_ProducesDiagnostic`

- **Use case**: When a stream query type has no stream handler, the missing-handler analyzer reports at compile time.
- **Test kind**: Analyzer
- **Description**: Source with `IStreamQuery<TResult>` and no `IStreamQueryHandler`.
- **Behavior**: LB1009 for stream shape.
- **Expected outcome**: Diagnostic on the stream query type.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

#### `QueryHandlerImpurityAnalyzerTests.QueryHandlerWithCommandMediator_ProducesDiagnostic`

- **Use case**: When a query handler injects command or inbox dependencies, the impurity analyzer reports at compile time.
- **Test kind**: Analyzer
- **Description**: Query handler constructor with `ICommandMediator` or inbox types.
- **Behavior**: `QueryHandlerImpurityAnalyzer`.
- **Expected outcome**: Diagnostic on impure query handler constructor.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`; also covers stream handlers and inbox types.

#### `QueryMediatorValidationTests.QueryAsync_WithNullQuery_ThrowsArgumentNullException`

- **Use case**: When `QueryAsync` receives null, argument validation fails before mediation.
- **Test kind**: Unit
- **Description**: `IQueryMediator` with null query argument.
- **Behavior**: Null guard on entry API.
- **Expected outcome**: `ArgumentNullException`.
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When a cache pre-handler aborts a single-result query with a cached DTO, `QueryAsync` returns the cache without hitting the main handler | Yes | Stream abort is tested; `IQuery<TResult>` cache abort has no dedicated query-module test | Unit | Medium |
| When a post-handler replaces the query result via `MessageResult`, the caller receives the enriched DTO | Yes | Covered for commands in `PostHandlerResultOverrideTests`; no query-module-local test | Unit | Low |
| When duplicate main handlers are registered, `QueryAsync` throws `MultipleHandlerFoundException` at runtime | Yes | Tag-filter ambiguity test exists; explicit duplicate registration runtime test is analyzer-only (LB1010) | Unit | Low |

### Out-of-scope use cases

- No built-in caching layer: cache-aside belongs in pre-handlers or application code.
- No GraphQL or OData integration on the mediator.
- No cross-query join or aggregation in one mediator call.
- Stream queries do not add backpressure beyond `IAsyncEnumerable` and caller consumption speed.
- Queries are not persisted for later replay (unlike inbox commands).
