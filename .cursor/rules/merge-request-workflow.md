---
description: Scoped diff rules, testing requirements, and MR preparation standards
globs: ["**/*"]
alwaysApply: false
---

# Merge Request & Delivery Standards

1. **Minimal Scoped Diffs**:
   - Modify only files directly required by the active task. Do not reformat unrelated files or alter existing public API contracts without explicit approval.

2. **Mandatory Verification**:
   - Every new service method or bug fix must include corresponding unit/integration tests covering both the happy path and validation/error edge cases.

3. **MR Summary Output**:
   - When asked to summarize changes for an MR, structure the output into: **Business Context**, **Technical Changes**, **Security/Migration Impact**, and **Verification Steps**.
