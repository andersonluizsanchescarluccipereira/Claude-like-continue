# Architecture Rules

Architecture style:

- Hexagonal Architecture
- Clean Architecture principles
- Domain-driven organization

Mandatory separation:

- Domain must not depend on framework
- Infrastructure implements ports
- Controllers remain thin
- Business rules stay in domain

Dependency direction:

- infrastructure -> application -> domain

Forbidden:

- Cyclic dependencies
- Business logic in repositories
- Framework annotations inside domain
- Shared mutable global state

Design principles:

- SOLID
- Composition over inheritance
- Explicit boundaries
- Immutable data where possible

Package organization:

- domain/
- application/
- infrastructure/
- adapters/

Performance:

- Avoid premature optimization
- Measure bottlenecks first
- Avoid unnecessary abstraction

Scalability:

- Prefer stateless services
- Externalize state when needed
- Design for observability