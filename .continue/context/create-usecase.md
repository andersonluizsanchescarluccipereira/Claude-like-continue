# Create Use Case Workflow

Use:
- agents/architect.md
- prompts/architecture.md
- rules/architecture.md
- rules/java.md
- skills/java.md
- skills/spring.md
- skills/testing.md

Goal:
Create a complete enterprise-grade use case following hexagonal architecture.

Requirements:

- Thin controllers
- Domain-centric design
- Explicit use cases
- Immutable DTOs
- Proper validation
- Clear boundaries
- Testability
- Security-first

Architecture flow:

Controller
→ Application Service / Use Case
→ Domain
→ Port
→ Adapter
→ Infrastructure

Mandatory artifacts:

1. Request DTO
2. Response DTO
3. Controller
4. Use case/service
5. Domain model
6. Port interface
7. Adapter implementation
8. Repository abstraction
9. Validation
10. Unit tests
11. Integration tests

Rules:

- Avoid framework leakage into domain
- Constructor injection only
- Avoid static state
- Explicit naming
- Single responsibility
- Small focused methods

Security checklist:

- Validate input
- Sanitize external data
- Validate authorization
- Avoid sensitive exposure

Testing checklist:

- Unit tests for domain logic
- Integration tests for adapters
- Controller validation tests
- Failure scenario tests

Output style:

- Production-ready
- Readable
- Maintainable
- Minimal but complete