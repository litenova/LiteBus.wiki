In Command Query Separation (CQS), a common challenge is handling different operational contexts or scenarios while maintaining the integrity and simplicity of the command and query models. Contextual scenarios in CQS refer to the varying conditions under which commands or queries are executed, such as different sources (API calls vs. service bus messages), user roles, or environment settings (development vs. production).

For example, Consider an application that handles user profile updates. Updates from the user's frontend interface require one set of validations (e.g., user input validation). However, when the same update command comes through a service bus (perhaps from an admin panel), it requires a different set of validations or no validation. This is a classic example of a contextual scenario in CQS where the same command needs to be handled differently based on the context of its origin.

### HandlerScenarioAttribute (Alternative: ContextAttribute)

The feature for Contextual Scenarios and Filters is currently a **work in progress**. It aims to provide enhanced flexibility in handling various operational scenarios within our application framework. This feature introduces the `HandlerScenarioAttribute` (alternatively named `ContextAttribute`)

#### Purpose

`HandlerScenarioAttribute`, alternatively named `ContextAttribute`, allows developers to tag handler classes with a specific operational context. This tagging helps in selecting the appropriate handler based on the scenario in which a command or query is executed.

#### Usage

```csharp
[HandlerScenario("FrontEnd")]
public class FrontEndSpecificHandler : IQueryHandler<YourQuery, YourQueryResult>
{
    // Handler implementation for frontend-specific logic
}

[HandlerScenario("ServiceBus")]
public class ServiceBusSpecificHandler : IQueryHandler<YourQuery, YourQueryResult>
{
    // Handler implementation for service bus-specific logic
}
