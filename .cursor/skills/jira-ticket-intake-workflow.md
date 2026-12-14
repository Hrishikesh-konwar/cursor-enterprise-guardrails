# Procedural Skill: Jira Ticket Intake & Pre-Execution Clarification

When the user provides a Jira ticket key (via Jira MCP/integration) or pastes Jira ticket details and asks to implement it, **DO NOT write or modify code immediately**. Follow this two-phase intake protocol strictly:

## Phase 1: Ticket Ingestion & Requirement Extraction
1. **Fetch / Read Ticket Context:** Read the full Jira ticket summary, description, acceptance criteria, linked subtasks, and comments.
2. **Map to Codebase:** Inspect the relevant controllers, services, database schemas, and tests in the workspace to understand how the ticket impacts existing architecture.
3. **Identify Ambiguities & Risks:** Check for missing edge cases across:
   - API request/response contracts & status codes
   - Auth/RBAC permissions and data privacy (PII/PHI)
   - Failure modes, retries, and backward compatibility
   - Database migrations or indexing needs

## Phase 2: Pre-Code Alignment Gate (Mandatory Pause)
Before creating or editing any files, present a concise **Implementation Brief** to the user containing:
1. **Understood Scope:** A 3–4 bullet summary of what will be built and which files will be touched.
2. **Clarifying Questions:** Specific, numbered questions covering any ambiguous acceptance criteria, security assumptions, or edge cases found in Phase 1.
3. **Execution Confirmation:** End with: *"Please clarify the points above or confirm if you'd like me to proceed with this plan."*

**Rule:** Only begin modifying code once the user answers the clarifying questions or explicitly confirms the implementation plan.
