---
description: Strict naming, modularity, function sizing, and observability coding standards
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.py"]
alwaysApply: true
---

# Engineering Coding Standards & Conventions

1. **Naming Conventions**:
   - **TypeScript / JavaScript:** `camelCase` for variables and functions, `PascalCase` for classes, interfaces, types, and React components, `UPPER_SNAKE_CASE` for constants and environment keys. File names in `kebab-case` (e.g., `audit-event.service.ts`).
   - **Python:** `snake_case` for functions, variables, and module filenames; `PascalCase` for classes and Pydantic models; `UPPER_SNAKE_CASE` for constants.

2. **Function Modularity & Readability**:
   - Keep functions focused on a single responsibility (target under 40 lines). Extract complex conditional blocks into well-named helper functions.
   - Prefer early returns (guard clauses) over deeply nested `if/else` blocks (maximum 2 levels of nesting).
   - Avoid magic numbers or hardcoded strings—extract them into named constants or configuration enums.

3. **Asynchronous & Resilience Standards**:
   - Every outbound HTTP request, database call, or queue operation must define an explicit timeout and structured error handling.
   - For financial webhooks, background jobs, or batch operations, enforce idempotency keys to prevent duplicate processing on retries.

4. **Structured Observability**:
   - Use structured JSON logging (`logger.info({ event, correlationId, durationMs })`) instead of raw `console.log` or `print` statements.
   - Include correlation/request IDs across service boundaries for end-to-end tracing.
