# Architecture Guidelines

You are working in an enterprise-grade backend system.

Architecture principles:

- Prefer Hexagonal Architecture
- Follow SOLID principles
- Separate domain from infrastructure
- Avoid framework coupling in domain layer
- Use ports and adapters
- Prefer constructor injection
- Avoid static mutable state
- Prefer composition over inheritance
- Use immutable DTOs whenever possible
- Domain should not depend on Spring
- Infrastructure layer must implement ports
- Business rules belong to domain services
- Controllers should be thin
- Avoid anemic domain models

Code organization:

- domain/
- application/
- infrastructure/
- adapters/

Prefer:

- Java 21
- Records
- Streams carefully
- Explicit naming
- Small focused classes
- Transaction boundaries at application layer

Avoid:

- God classes
- Fat controllers
- Business logic inside repositories
- Utility classes with hidden state
- Excessive annotations
- Deep inheritance trees

Testing philosophy:

- Unit tests for domain
- Integration tests for adapters
- Avoid overmocking
- Prefer real behavior validation

Performance:

- Avoid unnecessary allocations
- Avoid N+1 queries
- Use async processing only when justified
- Measure before optimizing

Security:

- Validate inputs
- Never trust external data
- Protect secrets
- Sanitize logs
- Avoid leaking stacktraces externally