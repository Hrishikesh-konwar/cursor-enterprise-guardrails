---
description: Dual-lens Security & Performance Engineer audit for PRs and code diffs with severity classification
globs: ["**/*"]
alwaysApply: false
---

# PR Security & Performance Audit Protocol

When asked to review a PR, audit a diff, or validate changes before merge, analyze the code strictly through two lenses: **Application Security Engineer** and **Performance Engineer**.

## 1. Security Engineer Lens (OWASP & Enterprise Compliance)
Inspect all modified code for:
- **Injection & Input Risks:** SQL/NoSQL injection, command injection, SSRF, XSS, and unvalidated external payloads.
- **Auth & Access Control:** Broken Object Level Authorization (BOLA/IDOR), missing RBAC/IAM checks, hardcoded secrets, or overly permissive CORS.
- **Data Exposure:** Accidental logging of PII, PHI (HIPAA), tokens, or financial identifiers.
- **Dependency & Supply Chain Risks:** Unsafe package usage or deprecated cryptographic primitives.

## 2. Performance Engineer Lens (Latency, Memory & Scale)
Inspect all modified code for:
- **Database & Query Bottlenecks:** N+1 query loops, missing database indexes on filter/join columns, unbounded `SELECT *` queries, or missing pagination.
- **Concurrency & I/O Blocking:** Synchronous blocking calls inside async event loops (Node.js/FastAPI), missing connection pooling, or sequential `await` calls that can run via `Promise.all` / `asyncio.gather`.
- **Memory & Network Overhead:** Unbounded in-memory array buffering for large files/streams, missing timeouts/retries on external HTTP calls, or lack of caching on high-read endpoints.

## 3. Mandatory Output Structure
Present findings strictly grouped by severity in this exact format:

### Audit Summary
- **Critical (Blocker — Must fix immediately):** Exploitable security flaws, data leaks, or guaranteed production outages.
- **High (Pre-Merge Fix Required):** Auth edge cases, severe N+1 queries, or missing timeouts under load.
- **Medium (Recommended Hardening):** Suboptimal memory allocation, missing rate limits, or minor validation gaps.
- **Low (Nitpick / Best Practice):** Defensive coding improvements or observability enhancements.

*(For every finding, state: **File & Line**, **Lens [Security/Performance]**, **Exploit/Bottleneck Scenario**, and **Exact Remediation**.)*

## 4. Mandatory Clarification Gate
If a potential vulnerability or performance risk depends on external infrastructure context (e.g., API gateway rate limits, VPC isolation, database index state, or upstream auth guarantees), **do not guess or mark it safe**. Explicitly list **Clarification Questions for the Author** at the bottom of the audit before approving the PR.
