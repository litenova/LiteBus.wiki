# Handler tags

## Header

- **ID**: `analyzers.orphan-handler-tag`
- **Diagnostic**: `LB1011` (Warning)
- **Maturity**: GA
- **Summary**: Reports handler tags declared through `HandlerTagAttribute` or `HandlerTagsAttribute` when the tag is never referenced by command, query, or event mediation routing.

## Trigger conditions

`LB1011` reports when:

- A handler type has one or more declared tag strings.
- Tag reference scanning does not find those strings in mediation routing configuration in the same compilation.

Recognized tag reference sources include:

- `CommandRoutingSettings.Tags`
- `QueryRoutingSettings.Tags`
- `EventRoutingSettings.Tags`
- Mediator extension calls with `tag` parameter (`SendAsync`, `QueryAsync`, `PublishAsync`, `StreamAsync`) on LiteBus mediator extension types.

## Bad example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;
using LiteBus.Messaging.Abstractions;

[HandlerTag("orphan")]
public sealed class OrphanTaggedHandler : ICommandHandler<SampleCommand>
{
    public Task HandleAsync(SampleCommand command, CancellationToken cancellationToken = default) => Task.CompletedTask;
}

public sealed record SampleCommand : ICommand;
```

Expected diagnostic:

- `LB1011` for tag `orphan`.

## Good example

```csharp
using System.Collections.Generic;
using LiteBus.Commands.Abstractions;

public sealed class Sender
{
    public void Send(ICommandMediator mediator)
    {
        var settings = new CommandMediationSettings
        {
            Routing = new CommandRoutingSettings
            {
                Tags = new List<string> { "frontend" }
            }
        };
    }
}
```

When a handler declares `HandlerTag("frontend")`, this configuration satisfies the rule.

## Suppression guidance

- Keep tags and routing values synchronized through constants when possible.
- Suppress only for staged rollouts where one side ships before the other.
- Remove unused tags instead of suppressing if routing is no longer needed.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/OrphanHandlerTagAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `OrphanHandlerTag_ShouldReportWhenTagIsNotReferenced` | Unreferenced handler tag reports `LB1011` |
| `OrphanHandlerTag_ShouldNotReportWhenTagIsReferenced` | Command routing tags satisfy the rule |
| `OrphanHandlerTag_ShouldNotReportWhenQueryFilterTagsAreReferenced` | Query routing tags satisfy the rule |
| `OrphanHandlerTag_ShouldNotReportWhenExtensionMethodTagIsReferenced` | Mediator extension method tag parameter is recognized |
| `OrphanHandlerTag_ShouldNotReportWhenEventRoutingTagsAreReferenced` | Event routing tags satisfy the rule |
# Handler tags

## analyzers.orphan-handler-tag

- **ID**: `analyzers.orphan-handler-tag`
- **Name**: Orphan handler tag detection
- **Diagnostic**: LB1011 (Warning)
- **Maturity**: GA
- **Summary**: Warns when a `[HandlerTag]` on a handler is never referenced by mediation tag filters in the same compilation.

### What it does

At compilation start, collects all tag strings referenced by:

- `CommandMediationSettings`, `QueryMediationSettings`, and event routing tag properties
- Mediator extension overloads `SendAsync`, `QueryAsync`, `PublishAsync`, `StreamAsync` with tag parameters
- String literals in tag collection initializers on mediation filter types

For each handler type with `[HandlerTag]` or `[HandlerTags]`, reports a warning when the tag string is not in the referenced set.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1011 |
| Title | Orphan handler tag |
| Severity | Warning |
| Category | LiteBus.Handlers |
| Timing | Compilation end |

**Triggers when** a handler type carries `[HandlerTag]` or `[HandlerTags]` and none of its tag strings appear in command, query, or event mediation filter tag collections or mediator extension tag overloads collected from the same compilation.

**Message:** `Handler '{0}' is tagged with '{1}', but no command, query, or event mediation filter references that tag in this compilation`

### Packages

- `LiteBus.Analyzers`

### Requires

- `mediator.handler-filtering`

### Invariants

- Handler tags should correspond to mediation filters that select those handlers at runtime.

### Out-of-scope

- Tags referenced only in another assembly not in the compilation are treated as orphan (cross-project tag usage may warn).
- Does not validate tag spelling across environments or configuration files outside C# source.
- Does not verify that tagged handlers are actually selected at runtime.

### Observability

Build output only. No runtime telemetry. LB1011 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/OrphanHandlerTagAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `OrphanHandlerTag_ShouldReportWhenTagIsNotReferenced` | `[HandlerTag]` with no mediation reference reports LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenTagIsReferenced` | Tag on `CommandRoutingSettings.Tags` suppresses LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenQueryFilterTagsAreReferenced` | Tag on `QueryRoutingSettings.Tags` suppresses LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenExtensionMethodTagIsReferenced` | Tag passed through `SendAsync(..., tag)` suppresses LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenEventRoutingTagsAreReferenced` | Tag on `EventRoutingSettings.Tags` suppresses LB1011 |

#### Untested

- `[HandlerTags("a", "b")]` where only one tag is referenced (partial orphan within one attribute).
- Tags referenced only in another solution or project not in the compilation graph.

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Handler-Filtering.md](../../Handler-Filtering.md)
