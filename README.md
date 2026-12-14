Enterprise AI Context Engineering & Guardrail Framework (.cursor)

A standardized, repository-level Context Engineering and LLM Guardrail Framework designed to enforce architectural boundaries, coding conventions, Jira-driven requirement clarity, and dual-lens (Security & Performance) Pull Request audits across multi-developer engineering teams using Cursor.

Supported Stacks & Environments

This framework is pre-configured for modern full-stack and backend enterprise repositories:
• Backend Services: Node.js / Express (TypeScript) and Python / FastAPI
• Frontend Applications: React, Next.js, and TypeScript SPAs
• Data & Cloud Infrastructure: PostgreSQL, MongoDB, FHIR / Healthcare APIs, GCP (Cloud Run, BigQuery), and AWS (Lambda, SQS, Batch)
• Issue Tracking & VCS: Jira (via Atlassian/Jira MCP server or direct ticket paste) and GitHub / GitLab Pull & Merge Requests

Repository Structure

Show Code
Download diagram SVG

Core Workflows & Usage


1. Jira Ticket Intake & Pre-Execution Clarification Gate

Prevents AI agents from writing code based on incomplete or ambiguous tickets.
• Trigger: Reference @jira-ticket-intake-workflow.md alongside a Jira ticket ID (when connected via Jira MCP) or pasted ticket requirements:text
@jira-ticket-intake-workflow.md Read ticket PROJ-412 and map out the implementation plan.
Use code with caution.
• Behavior: Cursor reads the ticket's acceptance criteria, inspects relevant controllers/services/schemas in the repository, and pauses before modifying any code to present an Implementation Brief and Clarifying Questions regarding edge cases, RBAC scopes, and API contracts.

2. Dual-Lens PR Security & Performance Audit

Enforces senior-level review standards on every Pull Request or local git diff before merge.
• Trigger: Reference @04-pr-security-performance-audit.mdc against your active branch or diff:text
@04-pr-security-performance-audit.mdc Audit my current branch diff before I open a PR.
Use code with caution.
• Behavior: Evaluates all modified code through both an Application Security Engineer lens (OWASP, IDOR/BOLA, RBAC, PII/PHI leaks) and a Performance Engineer lens (N+1 queries, missing indexes, blocking async loops, missing timeouts).
• Output Format: Classifies every finding strictly into Critical, High, Medium, and Low severities with exact file/line references and remediation steps, followed by Clarification Questions for any infrastructure-dependent risks.

3. Always-On Architecture & Coding Standards

Automatically applied across .ts, .tsx, .js, and .py files during daily development:
• Architectural Isolation (01-architecture-standards.mdc): Keeps HTTP routing separate from business services and database/FHIR repositories.
• Compliance & Data Safety (02-api-security-compliance.mdc): Enforces Zod/Pydantic schema validation and blocks raw PII/PHI/token logging.
• Clean Code Conventions (05-coding-standards-conventions.mdc): Enforces consistent naming (camelCase / snake_case), single-responsibility functions under 40 lines, idempotency keys on webhooks/batch jobs, and structured JSON logging with correlation IDs.

Installation

1. Copy the .cursor/ and .github/ directories into the root of your target Git repository.
2. (Optional) Configure your Jira MCP server in Cursor Settings (Features -> MCP) to allow direct ticket fetching by issue key (e.g., PROJ-123).
3. Commit .cursor/ to version control so every contributor on the team shares identical AI rules, coding conventions, and PR review guardrails.