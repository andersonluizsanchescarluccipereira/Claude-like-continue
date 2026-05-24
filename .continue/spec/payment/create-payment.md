# Create Payment Specification

Business goal:
Allow customers to create payments securely.

Rules:

- Amount must be greater than zero
- Currency is mandatory
- Customer must exist
- Customer must be active
- Payments above 10k require manual review
- Duplicate payments within 5 minutes must be rejected
- Idempotency key is mandatory
- Payment status starts as PENDING

Security:

- Validate JWT
- Validate customer ownership
- Sanitize metadata fields

Failure scenarios:

- Invalid customer
- Insufficient balance
- Duplicate payment
- Currency mismatch

Expected output:

- paymentId
- status
- createdAt