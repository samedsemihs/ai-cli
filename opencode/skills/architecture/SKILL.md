---
name: architecture
description: System design and architecture decisions: trade-off analysis, design patterns, scalability, microservices vs monoliths, data modeling, and API design.
compatibility: opencode
metadata:
  audience: senior-engineers
  workflow: architecture
---

## Decision framework
For every architectural decision, evaluate:
- **Scalability** — will this handle 10x growth?
- **Maintainability** — can a new team member understand this in a week?
- **Cost** — infrastructure, development time, operational overhead
- **Risk** — what breaks if this fails? blast radius?
- **Velocity** — does this speed up or slow down future development?

## Design principles
- **Separation of concerns** — each module has a clear, single responsibility
- **Loose coupling** — modules communicate through well-defined interfaces, not implementation details
- **High cohesion** — related code lives together; unrelated code is separate
- **Failures happen** — design for partial failures, retries, circuit breakers, graceful degradation
- **Data ownership** — each service owns its data; other services access via API
- **Convention over configuration** — sensible defaults, override when needed

## API design
- REST: use nouns for resources, HTTP verbs for actions, proper status codes
- gRPC: define proto contracts carefully; consider backward compatibility
- GraphQL: only expose what's needed; watch for N+1 and depth attacks
- Versioning: URL path or header-based; deprecate with sunset headers
- Pagination: cursor-based for large datasets; respect max page size
- Rate limiting: protect your API; return 429 with Retry-After

## Data modeling
- Normalize until it hurts; denormalize until it works
- Choose the right database for the access pattern (relational, document, graph, time-series)
- Indexes for query patterns, not just primary keys
- Always have a migration strategy (forward AND rollback)
- Soft deletes vs hard deletes — choose consciously

## Patterns (GoF + modern)
- **Creational**: Factory, Builder, Singleton (rare), Dependency Injection
- **Structural**: Adapter, Facade, Decorator, Proxy, Composite
- **Behavioral**: Strategy, Observer, Command, Chain of Responsibility, State
- **Modern**: CQRS, Event Sourcing, Saga, Sidecar, Strangler Fig, Circuit Breaker

## When to use me
Load when designing new features, evaluating tech choices, planning refactors, or reviewing architecture proposals.
