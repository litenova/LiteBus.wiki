# Contextual Scenario Handling

LiteBus provides `HandlerTag` and `HandlerTags` attributes to manage different operational contexts effectively in Command Query Separation (CQS) patterns. These attributes are essential for applications where the execution context varies, such as differentiating between operations initiated from a user interface versus those from a service bus or other sources.

## Why Contextual Scenario Handling is Useful

Contextual scenario handling is crucial in complex applications where the same command or query might need to be handled differently based on where or how it's invoked. For instance, a command to update a user profile might require additional validations when coming from an external API compared to when it's executed internally. The `HandlerTag` and `HandlerTags` attributes provide a simple yet powerful way to handle such scenarios, ensuring that the right set of validations and operations are performed based on the context of the command or query.

## HandlerTagAttribute

`HandlerTagAttribute` can specify that a particular validator should only be applied to commands tagged with a matching context.

### Example

```csharp
[HandlerTag("PublicAPI")]
public class PublicAPIProfileUpdateValidator : ICommandPreHandler<UpdateUserProfileCommand>
{
    // Validation logic specific to public API requests
    public Task PreHandleAsync(UpdateUserProfileCommand command, CancellationToken cancellationToken = default)
    {
        // Public API validation logic
    }
}

[HandlerTag("Internal")]
public class InternalProfileUpdateValidator : ICommandPreHandler<UpdateUserProfileCommand>
{
    // Validation logic specific to internal requests
    public Task PreHandleAsync(UpdateUserProfileCommand command, CancellationToken cancellationToken = default)
    {
        // Internal validation logic
    }
}
```

## HandlerTagsAttribute for Multi-Context Scenarios

When a validator is relevant to multiple contexts, `HandlerTagsAttribute` allows it to be associated with all applicable scenarios.

### Example

```csharp
[HandlerTags("Internal", "PublicAPI")]
public class GeneralProfileUpdateValidator : IPreHandler<UpdateUserProfileCommand>
{
    // General validation logic applicable to both internal and public API requests
    public Task PreHandleAsync(UpdateUserProfileCommand command, CancellationToken cancellationToken = default)
    {
        // General validation logic
    }
}
```

## Unconditional Validators

Validators without `HandlerTag` or `HandlerTags` are considered universal and are applied to all commands, regardless of their context.

## Specifying Context When Mediating

To invoke context-specific validators, specify the context tag when sending a command.

### Example

```csharp
await _commandMediator.SendAsync(new UpdateUserProfileCommand
{
    UserId = userId,
    NewProfileData = profileData
},
tag: "PublicAPI",
cancellationToken);
```
**Please note** the same API can be found on `IEventMediator` and `IQueryMediator`.
