# Security Rules

Always validate:

- User input
- Request payloads
- JWT tokens
- File uploads
- External API responses

Never:

- Expose secrets
- Log passwords
- Trust client data
- Leak stacktraces externally
- Build SQL dynamically
- Disable SSL verification

Mandatory protections:

- SQL injection prevention
- XSS prevention
- CSRF protection
- SSRF prevention
- Authentication checks
- Authorization validation

Secrets:

- Use environment variables
- Never hardcode credentials
- Rotate sensitive keys

HTTP:

- Use HTTPS
- Validate headers
- Sanitize outputs

Logging:

- Sanitize sensitive data
- Avoid personal data exposure
- Use structured logging