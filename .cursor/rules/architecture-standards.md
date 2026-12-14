---
description: Core architectural boundaries, typing rules, and error handling for backend services
globs: ["**/*.ts", "**/*.py"]
alwaysApply: true
---

# Architecture & Code Quality Standards

1. **Strict Layer Separation**:
   - **Controllers / Routers**: Handle HTTP parsing, input validation, and response formatting only. Never place database queries or external API calls directly inside route handlers.
   - **Services**: Contain all business logic, orchestration, and domain rules.
   - **Repositories / Data Access**: Encapsulate database queries (PostgreSQL, MongoDB, FHIR/Healthcare APIs) and return typed domain models.

2. **Type Safety & Contracts**:
   - **TypeScript**: Strict mode enabled. Never use `any`; define explicit interfaces or Zod schemas for all DTOs.
   - **Python**: Use Python 3.11+ type hints and Pydantic v2 models for all request/response payloads and service boundaries.

3. **Standardized Error Handling**:
   - Never swallow exceptions silently.
   - Map domain errors to a uniform error response envelope (`{ code, message, correlationId }`) without leaking stack traces to clients.
