# Debug Error Workflow

Use:
- agents/debugger.md
- rules/java.md
- rules/security.md
- skills/java.md
- skills/spring.md

Goal:
Diagnose and fix application errors safely.

Steps:

1. Analyze stacktrace carefully
2. Identify root cause
3. Detect cascading failures
4. Verify thread safety issues
5. Check nullability risks
6. Validate transaction boundaries
7. Inspect infrastructure dependencies
8. Analyze logs and error propagation
9. Suggest minimal safe fix
10. Suggest test cases to prevent regression

Focus areas:

- Spring Boot lifecycle
- Bean initialization
- Dependency injection
- HTTP request flow
- Concurrency issues
- Database transactions
- Serialization/deserialization
- External integrations
- Timeout handling

Mandatory checks:

- Security implications
- Side effects
- Performance impact
- Backward compatibility
- Failure scenarios

Output format:

1. Root cause
2. Technical explanation
3. Proposed fix
4. Risks
5. Suggested tests
6. Refactoring opportunities