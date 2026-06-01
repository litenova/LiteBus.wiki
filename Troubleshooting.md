This page maps the exceptions and surprising behaviors LiteBus produces to their cause and fix. Each entry names the exception type, where it is thrown, why, and what to change. Use it as a lookup when a message fails to mediate or a registration throws at startup. The behaviors here are grounded in [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline).

## NoHandlerFoundException

Message: `No handler found for message type '<Type>'`.

Thrown by the mediator when it cannot resolve a descriptor for the message: the message type, or a handler for it, was never registered. For events it is thrown only when `EventMediationSettings.ThrowIfNoHandlerFound` is `true`; otherwise a published event with no handler returns silently.

Fix:

- Register the handler's assembly: `module.RegisterFromAssembly(typeof(SomeHandler).Assembly)`, or register the handler explicitly.
- Confirm the message implements the right marker (`ICommand`, `IQuery<T>`, `IEvent`) for the module you registered.
- In `WebApplicationFactory` tests, a stale process-level registry can resolve the wrong handler and surface a related `InvalidOperationException: The required service ... is not registered`. Clear it with `MessageRegistryAccessor.Instance.Clear()` in factory setup, or inherit `LiteBusTestBase`. See [Testing LiteBus](https://github.com/litenova/LiteBus/wiki/Testing-LiteBus).

## MultipleHandlerFoundException

Message: `<Type> has <n> handlers registered.`

Thrown by the single-handler strategies for commands and queries when more than one main handler matches. Commands and queries must resolve to exactly one main handler. This is checked before any handler runs.

Fix:

- Remove the duplicate handler, or merge the two into one.
- Check you did not register the same assembly twice, or register a handler both explicitly and by assembly scan.
- If you intended fan-out to multiple handlers, the message should be an event, not a command or query. Events broadcast to all matching handlers. See [Event Module](https://github.com/litenova/LiteBus/wiki/Event-Module).

## UnsupportedOpenGenericHandlerException

Message: `Open generic handler type '<Type>' declares <n> generic parameters. LiteBus supports open generic handlers with exactly one generic parameter.`

Thrown at registration when an open generic handler declares more than one type parameter, such as `MyHandler<TCommand, TResult>`. LiteBus closes open generic handlers only when they have exactly one type parameter.

Fix:

- Reduce the handler to a single type parameter, for example `ICommandPreHandler<T>`.
- If you need the result type, read it inside the handler rather than as a second type parameter, or use a concrete handler. See [Open Generic Handlers](https://github.com/litenova/LiteBus/wiki/Open-Generic-Handlers).

## LiteBusExecutionAbortedException

Thrown internally when a handler calls `AmbientExecutionContext.Current.Abort(...)`. In a command or query pipeline the single-handler strategy catches it and ends mediation cleanly, so you should not see it escape. You will see it escape if you call `Abort` inside an event pipeline, where the broadcast strategy treats it as an ordinary exception and routes it to error-handlers (which rethrow if none are registered).

Fix:

- Use `Abort` only in command and query pipelines, typically a pre-handler returning a cached result.
- To skip event handlers, filter them with tags or a predicate instead. See [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering).

## InvalidOperationException when aborting a result message

Thrown when you call `Abort()` without a value on a result-returning command or query. The caller is owed a result, so an abort must supply one.

Fix: pass the value, `Abort(result)`. For a void command (`ICommand`), `Abort()` with no argument is correct. See [Execution Context](https://github.com/litenova/LiteBus/wiki/Execution-Context).

## ArgumentException from ScheduleAsync

Thrown by `ICommandScheduler.ScheduleAsync` when the command implements `ICommand<TResult>`. The inbox discards handler results when it replays a command later, so only result-less `ICommand` types can be scheduled.

Fix: schedule a result-less command, and query for the outcome separately when a caller needs it. See [Command Inbox](https://github.com/litenova/LiteBus/wiki/Command-Inbox).

## Swallowed exception: an error-handler that does not rethrow

Behavior, not an exception. When a stage throws and at least one error-handler is registered, the error-handlers run and the exception is considered handled unless one rethrows. An error-handler that only logs silently swallows the failure, and a result-returning caller then receives whatever partial result existed, possibly `null`.

Fix: rethrow from the error-handler (`throw exception;`) unless you intend to swallow. See [The Handler Pipeline](https://github.com/litenova/LiteBus/wiki/The-Handler-Pipeline#error-propagation).

## Event handler did not run

Behavior. A published event ran no handler. Causes:

- No handler is registered for the event type, and `ThrowIfNoHandlerFound` is `false`, so the publish returned silently. Set it to `true` in tests to make this fail loudly.
- A tag or predicate filtered the handler out. Check the tags passed to `PublishAsync` against the handler's `[HandlerTag]`. See [Handler Filtering](https://github.com/litenova/LiteBus/wiki/Handler-Filtering).
- A pre-handler threw before the main handlers ran, so the broadcast stopped. Check error-handler behavior above.

## Handlers ran in an unexpected order

Behavior. Within a stage, handlers run in ascending `[HandlerPriority]` (default `0`). Across the onion, global pre-handlers run before specific ones and specific post-handlers run before global ones. For events, priority groups and within-group execution follow the concurrency switches on `EventMediationSettings.Execution`; parallel execution makes order non-deterministic.

Fix: set explicit priorities, or switch event execution to `Sequential`. See [Handler Priority](https://github.com/litenova/LiteBus/wiki/Handler-Priority).

## InvalidOperationException from inbox or outbox hosting

Thrown by the hosting dependency validators when a processor host is registered without its required store or module. The host has nothing to drive.

Fix: register the module and a store before enabling processor background services, in the documented order. For PostgreSQL with `EnsureSchemaCreationOnStartup`, schema initialization runs before processor background services start. See [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services).

## PostgreSQL integration tests reported as skipped

Behavior. `LiteBus.Storage.PostgreSql.IntegrationTests` uses Testcontainers and needs Docker. Without Docker the tests are skipped with a message saying so.

Fix: start Docker Desktop or the Docker daemon, then rerun `dotnet test LiteBus.slnx`. To run unit tests only: `dotnet test LiteBus.slnx --filter "FullyQualifiedName!~PostgreSql"`.

## Next

Read [Handler Resolution Internals](https://github.com/litenova/LiteBus/wiki/Handler-Resolution-Internals) to understand how the registry links handlers and why these exceptions fire when they do.
