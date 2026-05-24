# Java Rules

Mandatory rules:

- Use Java 21 features when appropriate
- Prefer records for immutable DTOs
- Prefer constructor injection
- Prefer immutability
- Keep methods small and focused
- Use meaningful names
- Fail fast on invalid state

Forbidden patterns:

- God classes
- Static mutable state
- Utility classes with hidden side effects
- Excessive inheritance
- Reflection abuse
- Business logic in controllers
- Empty catch blocks

Method rules:

- One responsibility per method
- Avoid more than 3 nested blocks
- Return early when possible
- Avoid boolean flag parameters

Class rules:

- High cohesion
- Low coupling
- Explicit dependencies
- Keep classes focused

Exception rules:

- Never swallow exceptions
- Preserve root cause
- Use domain-specific exceptions

Code style:

- Readability first
- Avoid clever code
- Prefer explicitness over magic