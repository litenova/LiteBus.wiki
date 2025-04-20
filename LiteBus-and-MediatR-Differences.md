# LiteBus and MediatR Differences

## Philosophical Differences

**LiteBus** was designed with Domain-Driven Design (DDD) and Command Query Separation (CQS) principles as foundational concepts. It provides semantically named interfaces that align with these patterns and offers fine-grained control over the message handling pipeline, prioritizing runtime performance through minimal reflection usage.

**MediatR** describes itself as "a low-ambition library" focused on decoupling message sending from handling. It takes a more unified approach with a simpler API surface, prioritizing developer experience and broad container support.

## Architectural Approaches

### LiteBus
- Modular architecture with separate abstractions for different message types
- Semantic interfaces aligned with DDD/CQS patterns (ICommand, IQuery, IEvent)
- Support for raw messages through the core messaging layer for extensibility
- Descriptor-based handler resolution with type caching

### MediatR
- Unified approach with requests and notifications as primary concepts
- Behavior-based pipeline customization
- Simpler API with fewer concepts to learn
- Direct handler resolution through container

## Type System Utilization

### LiteBus
- Extensive use of contravariance/covariance throughout the type system
- Support for polymorphic message handling through variance
- Raw message handling capabilities through the core messaging layer

### MediatR
- Basic contravariance in handler interfaces
- Support for generic requests and handlers
- Unified handler interfaces for different message types

## Message Processing Pipeline

### LiteBus
- Separate pre-handlers, post-handlers, and error handlers for each message type
- Contextual execution with ambient context for data sharing
- Flow control capabilities (abort, skip handlers)
- Handler filtering through tags and predicates

### MediatR
- Pipeline behaviors for cross-cutting concerns
- Pre-processors and post-processors
- Exception handlers and exception actions
- Behavior ordering during registration

## Implementation Differences

### LiteBus
- Minimal reflection usage, primarily during startup/registration
- Direct method invocation during message handling
- Lazy handler instantiation
- Contextual data sharing through execution context

### MediatR
- More direct use of reflection throughout the pipeline
- Focus on simplicity over specialized optimizations
- Support for custom notification publishers
- Broad container support

## Feature Comparison

| Aspect | LiteBus | MediatR |
|--------|---------|---------|
| **Core Design** | Modular with separate abstractions | Unified with requests and notifications |
| **Message Types** | Commands, Queries, Events, Raw Messages | Requests, Notifications, Streams |
| **Pipeline Customization** | Pre/post/error handlers | Behaviors, pre/post processors |
| **Type System Usage** | Extensive variance support | Basic contravariance |
| **Reflection Usage** | Minimal, primarily at startup | Throughout the pipeline |
| **Contextual Processing** | Execution context, tagging, predicates | Limited |
| **Flow Control** | Abort capabilities, handler filtering | Limited |
| **Raw Message Support** | Yes, through core messaging layer | No |
| **Container Support** | Primarily Microsoft DI | Broad container support |

## Use Case Considerations

LiteBus may be more suitable when:
- Building a DDD/CQS-focused application
- Runtime performance is critical
- Fine-grained control over message handling is needed
- Contextual handling for different scenarios is required
- **LiteBus is not going Commericial**

MediatR may be more suitable when:
- A simpler, more unified API is preferred
- Broad DI container support is needed
- A larger community and ecosystem is valued