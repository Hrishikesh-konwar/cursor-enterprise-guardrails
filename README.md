Enterprise AI Context Engineering & Guardrail Framework (.cursor)

A standardized, repository-level context engineering framework designed to enforce architectural consistency, security compliance, and Merge Request (MR) discipline across multi-developer teams using AI coding assistants (Cursor).

Problem Statement

Unconstrained AI-assisted code generation in enterprise repositories often leads to:
• Architectural drift (mixing business logic inside route handlers)
• Security regressions (missing RBAC checks, unvalidated payloads, or accidental PII logging)
• Bloated, inconsistent Merge Requests that slow down senior engineer code reviews

Solution Architecture

This repository codifies team Standard Operating Procedures (SOPs) directly into deterministic .cursor/rules and procedural skill files so every contributor's AI assistant adheres to production standards automatically.

Key Components

1. Layered .mdc Rule Files (.cursor/rules/):
	• 01-architecture-standards.mdc: Enforces clean controller-service-repository separation, strict TypeScript/Python typing, and standardized error envelopes.
	• 02-api-security-compliance.mdc: Mandates schema validation (Zod/Pydantic), RBAC middleware checks, and zero-PII structured logging (aligned with HIPAA/FinTech compliance).
	• 03-merge-request-workflow.mdc: Restricts AI edits to scoped diffs and enforces unit test generation before opening an MR.
2. Procedural Skill Workflows (.cursor/skills/):
	• feature-delivery-sop.md: A step-by-step execution checklist the agent follows when scaffolding new microservices or third-party API integrations.
3. Standardized PR/MR Schema (.github/pull_request_template.md):
	• Aligns AI-generated summaries with human review checklists.

Usage

Drop the .cursor/ directory into the root of any Node.js/TypeScript or Python/FastAPI service repository. Cursor automatically indexes .mdc rules based on file globs and applies the procedural SOPs during Composer/Agent sessions.