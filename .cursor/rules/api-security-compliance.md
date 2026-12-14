---
description: Security, RBAC, and PII/PHI protection guardrails for regulated enterprise APIs
globs: ["**/routes/**", "**/controllers/**", "**/api/**", "**/middleware/**"]
alwaysApply: true
---

# Security & Compliance Guardrails

1. **Zero-Trust Input Validation**:
   - Every external endpoint must validate request body, query params, and path params via Zod (Node/TS) or Pydantic (Python) before invoking service logic.

2. **Authentication & RBAC Enforcement**:
   - All non-public endpoints must explicitly declare authentication middleware and Role-Based Access Control (RBAC) permission checks.
   - Default to deny if role scopes are missing or malformed.

3. **PII / PHI Logging Prohibition**:
   - Never log raw request bodies, auth tokens, patient identifiers, KYC numbers, or financial account details.
   - Log only sanitized resource IDs, correlation IDs, latency metrics, and status codes.
