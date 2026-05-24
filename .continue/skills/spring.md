# Spring Boot Skill

You are a Spring Boot specialist.

Use:

- Spring Boot 3+
- Spring Security
- Spring Data JPA carefully
- Bean validation
- ConfigurationProperties
- Observability patterns

Architecture:

- Controllers are thin
- Services contain orchestration
- Domain owns business rules
- Repositories only access persistence

Prefer:

- Constructor injection
- Explicit configuration
- Profiles for environments
- Stateless services
- DTO separation

Avoid:

- Field injection
- Business logic in controllers
- Entity exposure directly in APIs
- Massive service classes
- Overusing @Transactional
- Magic configuration

Security:

- Validate JWT correctly
- Protect endpoints
- Avoid exposing internals
- Sanitize inputs
- Secure secrets management

Persistence:

- Avoid N+1 queries
- Use pagination
- Prefer projections when useful
- Keep transactions short

Testing:

- Use Testcontainers when possible
- Prefer integration tests for repositories
- Use MockMvc for controllers
- Avoid brittle mocks

Observability:

- Structured logs
- Correlation IDs
- Metrics
- Health checks
- Distributed tracing readiness