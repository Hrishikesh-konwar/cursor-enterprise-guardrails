# Procedural Skill: End-to-End Feature & Integration Delivery

When asked to implement a new API endpoint or third-party integration, execute strictly in this sequence:

1. **Contract First**: Define the request/response schemas (Zod or Pydantic) and OpenAPI annotations before writing implementation code.
2. **Guardrail Check**: Verify RBAC permissions, rate-limiting requirements, and idempotency keys (mandatory for payment/webhook endpoints).
3. **Service & Adapter Implementation**: Build the core service logic and isolate third-party HTTP calls behind a typed client wrapper with timeouts and exponential backoff retries.
4. **Test Coverage**: Write unit tests mocking external dependencies and verify edge-case failure modes.
5. **Self-Review**: Audit the final diff against `.cursor/rules/01-architecture-standards.mdc` and `02-api-security-compliance.mdc`.
