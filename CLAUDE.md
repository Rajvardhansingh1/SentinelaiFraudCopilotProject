# SentinelAI — Claude Code Instructions

## 1. Project Context

You are working on **SentinelAI** — a reusable, domain-agnostic FastAPI proxy that sits between callers and LLM providers and applies request/response guardrails and evaluation, plus a `gateway/` runtime-inspection service and a Next.js frontend (`web/`) covering auth, projects, findings, remediation, regression testing, agent security, monitoring, and reporting.

**Fraud Copilot has been removed from this repo** (2026-09-27) — it was a paused LangGraph expense/invoice fraud-detection application built on top of SentinelAI. Its code (`agents/`, the retired Streamlit UI in `frontend/`, the synthetic receipt dataset in `data/`) is preserved unchanged on the `legacy/fraud-copilot` branch, not on `main`. Do not re-add Fraud Copilot functionality to `main` without the user explicitly resuming that project — if it's ever revived, branch from `legacy/fraud-copilot`, don't rebuild it from scratch. `web/app/review/` and `web/components/review/` (a paused receipt-review UI) still exist on disk as a known follow-up cleanup item — check with the user before removing or resuming them.

The complete original project definition is in:

**`docs/dev-log/Project 1 Spec — SentinelAI + Fraud Copilot.md`**

This is the original project specification supplied for this project. It predates the Fraud Copilot removal and still describes both halves of the original two-layer system — read it for historical/original-intent context, but `main`'s actual scope is SentinelAI only.

## 2. Original Project Specification — Important Rule

The original file above is the primary reference for the project's originally intended:
- functionality
- architecture
- requirements
- scope
- features
- technology choices
- data/evaluation requirements
- deployment plan
- build order

Do **not** modify the original specification during normal development.

`docs/dev-log/spec.md` and `docs/dev-log/spec_V3.md` are the structured **spec-driven-development implementation documents** derived from the original specification. They organize the work into development phases, requirements, acceptance criteria, test gates, and traceability. `spec_V3.md` is current; `spec.md` covers the earlier phases (1-8, both proxy and the now-removed Fraud Copilot work).

### When there is confusion or doubt

If there is any:
- confusion
- doubt
- ambiguity
- missing detail
- apparent discrepancy
- disagreement between project documents
- disagreement between documentation and implementation

**go back to the original specification first**, keeping in mind it describes a scope (Fraud Copilot included) broader than what's on `main` today.

Do not silently invent, reinterpret, remove, or change the project's intended behavior for whatever is still in scope.

If the original specification resolves the question, follow it.

If the original specification does **not** resolve the question:
1. Check `docs/dev-log/decision.md` for an existing decision.
2. If no decision exists, identify the issue as an open decision.
3. Do not silently choose an architecture-changing behavior.
4. Record the eventual decision in `docs/dev-log/decision.md`.
5. Update `docs/dev-log/spec_V3.md` if the decision changes an implementation requirement or contract.

## 3. Mandatory Files to Understand

Before starting a meaningful development task, inspect:

1. `docs/dev-log/state.md` — current project state and exact continuation point.
2. `docs/dev-log/spec_V3.md` — structured development specification (current).
3. `docs/dev-log/decision.md` — accepted decisions, conflicts, and open decisions.
4. `docs/dev-log/progress_log.md` — chronological implementation history.
5. `docs/dev-log/testing.md` — testing strategy and quality gates.

Use `project_explanation.md` when deeper architectural understanding is useful.

Use `README.md` for the human-facing project overview.

Do not scan the entire repository automatically. Read the minimum relevant context, then inspect the source files involved in the task.

## 4. Specification-First Development

Development is **spec-driven**.

For every task:

1. Identify the relevant phase in `docs/dev-log/state.md`.
2. Identify the relevant requirement in `docs/dev-log/spec_V3.md`.
3. Read that section.
4. Check `docs/dev-log/decision.md` for decisions affecting the requirement.
5. If anything is unclear or appears inconsistent, consult the original project specification.
6. Inspect the existing implementation.
7. Implement only what is currently in scope.
8. Test against the acceptance criteria.
9. Update project memory after meaningful progress.

### Important distinction

`CLAUDE.md` defines **how the agent works**.

`docs/dev-log/spec_V3.md` defines the **structured development requirements**.

The original specification (`docs/dev-log/Project 1 Spec — SentinelAI + Fraud Copilot.md`) defines the **original intended project**, a broader scope than what remains on `main`.

Never treat a generated interpretation as permission to contradict the original specification for whatever is still in scope.

## 5. Critical Architecture Invariants

- SentinelAI is domain-agnostic — it must not encode assumptions about any one calling application.
- Structured LLM outputs use Pydantic validation; invalid structured output is retried once before failure.
- Every guardrail/finding/remediation decision is a recommendation — nothing here auto-fixes, auto-approves, or auto-deploys. A human decides.
- Metrics must be measured before being presented as project results.
- Secrets must never be committed.

If implementation pressure conflicts with these rules, consult the original specification before changing behavior.

## 6. Development Phases

`docs/dev-log/spec.md` covers the original 8-phase build (Foundation, Core Proxy, Evaluation Layer, Red-Team Playground, Fraud Copilot Agents — now removed, Synthetic Dataset — now removed, Review UI & Eval Dashboard, Deployment & Hardening).

`docs/dev-log/spec_V3.md` covers the current active scope: auth + projects, target/execution model, remediation intelligence, finding/remediation UX, retesting/regression, SDK/CLI/CI, API/service integrations, reporting, monitoring, and hardening. Read `docs/dev-log/state.md` for exactly which of these are done.

Do not assume a phase is complete because its code exists.

A phase is complete only when its requirements, acceptance criteria, and test gate are satisfied and the project-memory files are updated.

## 7. Development Workflow

### Before coding
- Read `docs/dev-log/state.md`.
- Read the relevant section of `docs/dev-log/spec_V3.md`.
- Read relevant entries in `docs/dev-log/decision.md`.
- If there is any uncertainty, consult the original project specification.
- Inspect existing code.
- Identify dependencies and acceptance criteria.
- Determine what is in scope and out of scope.

### While coding
- Make the smallest coherent change.
- Preserve module boundaries.
- Keep interfaces explicit.
- Prefer simple, understandable code.
- Do not implement speculative future-phase functionality.
- Do not weaken tests to make implementation pass.
- Do not introduce secrets or real client/company data.

### After coding
- Run relevant tests.
- Run security checks when appropriate.
- Verify implementation against `docs/dev-log/spec_V3.md`.
- If behavior differs from the original specification, resolve that discrepancy before considering the task complete.
- Update `docs/dev-log/progress_log.md`.
- Update `docs/dev-log/state.md`.
- Update `docs/dev-log/decision.md` only when a durable decision/conflict was resolved.
- Update `docs/dev-log/testing.md` when the testing strategy changes.

## 8. Documentation Responsibilities

### Original project specification (`docs/dev-log/Project 1 Spec — SentinelAI + Fraud Copilot.md`)
**Original project specification.** Reference it whenever the intended behavior, architecture, scope, or requirements are uncertain. Do not modify it during normal development.

### `docs/dev-log/spec.md` / `docs/dev-log/spec_V3.md`
**Structured SDD implementation specification.** Contains requirements, development phases, acceptance criteria, test gates, cross-phase invariants, requirement traceability. Must remain consistent with the original specification.

### `docs/dev-log/decision.md`
**Why a durable design choice was made.** Record: decision ID, context, options considered, decision, rationale, consequences, status. Record conflicts and their resolutions here.

### `docs/dev-log/state.md`
**Where the project is now.** Maintain: active phase, active spec, completed phases, implementation state, blockers, known defects, exact next starting point.

### `docs/dev-log/progress_log.md`
**What happened over time.** Append chronological entries: date, phase/spec, work completed, files changed, tests/validation, problems/blockers, decisions, next step.

### `docs/dev-log/testing.md`
**How the project is tested.** Maintain the testing strategy, test matrix, security tests, evaluation methodology, and quality gates.

### `project_explanation.md`
**How the system works.** Use for detailed human-readable architecture and data-flow explanation.

### `README.md`
**How humans understand and run the project.** Keep it aligned with the actual implementation.

## 9. Handling Discrepancies

Discrepancy handling is mandatory.

If two documents, documentation and code, or two requirements appear to conflict:

1. Identify the exact conflict.
2. Consult the original project specification.
3. Check whether `docs/dev-log/decision.md` already resolves it.
4. If resolved, follow the accepted decision.
5. If unresolved, record it as an open decision.
6. Do not silently choose a behavior that changes the project's intended architecture or scope.
7. If the resolution changes requirements, update `docs/dev-log/spec_V3.md`.
8. Record the development impact in `docs/dev-log/progress_log.md`.
9. Update `docs/dev-log/state.md` with the resulting state.

### Interpretation precedence

Use this order when determining intended behavior:

1. Explicit user instruction in the current task.
2. Original project specification.
3. Accepted decision in `docs/dev-log/decision.md`.
4. `docs/dev-log/spec_V3.md` where it faithfully implements the original specification.
5. Existing tested implementation.
6. Other project documentation.
7. General engineering assumptions.

If the higher-priority source conflicts with a lower-priority source, **do not silently ignore the discrepancy**. Resolve it explicitly.

## 10. Scope Control

Do not:
- add features merely because they seem useful
- replace technologies without a recorded decision
- redesign the architecture silently
- claim metrics before measuring them
- turn the system into an autonomous security adjudicator (findings/remediation are recommendations, never auto-applied)
- use real client/company data
- create unnecessary abstractions

If a better alternative is discovered, record it as a decision before changing the project.

## 11. Error and Failure Handling

Failures must be explicit.

Do not:
- silently swallow provider errors
- present incomplete results as final
- hide rate-limit failures
- bypass guardrails
- convert failed validation into unvalidated output
- treat missing evidence as positive evidence

Follow the original specification and the relevant `docs/dev-log/spec_V3.md` requirement.

If neither defines the behavior, create/resolve a decision before locking the behavior into implementation.

## 12. Security Rules

Treat all of these as untrusted:

- visitor prompts
- LLM output
- external API responses
- user-provided filenames/content

Pay particular attention to:
- prompt injection
- PII
- API secrets
- malicious uploads
- path traversal
- unsafe configuration
- log leakage
- rate-limit bypasses

Never put secrets in source code, tests, documentation, logs, or committed sample data.

## 13. Skills

### Global skills

Use these when available and relevant:

- **Ponytail** — simpler, smaller, safer implementation changes.
- **Caveman** — concise agent communication and reduced unnecessary token usage.
- **Frontend Design** — intentional visual/product design for the Next.js application (`web/`).
- **UI/UX Pro Max** — UI/UX systems, dashboard hierarchy, interaction states, accessibility.
- **Playwright / Playwright CLI** — browser-level UI and end-to-end validation.
- **Security Review** — security analysis for proxy, uploads, secrets, PII, APIs, and adversarial inputs.
- **Superpowers / structured TDD workflow** — planning, test-driven development, debugging, and systematic implementation.

Do not allow a skill to override the original specification, `docs/dev-log/spec_V3.md`, accepted decisions, or explicit user instructions.

### Project-local skills

Project-specific skills belong in:

`.claude/skills/<skill-name>/SKILL.md`

When a local skill exists:
1. Read its `SKILL.md` when relevant.
2. Use it only for its stated purpose.
3. Add it to the Skills section here.
4. Keep detailed instructions in the local skill file.

Keep local skills separate so this file remains concise.

## 14. Phase Completion Protocol

Before marking a phase complete:

1. All phase requirements in `docs/dev-log/spec_V3.md` are implemented.
2. The implementation remains consistent with the original project specification.
3. All acceptance criteria pass.
4. The phase test gate passes.
5. Relevant security tests pass.
6. No unresolved release-blocking defect remains.
7. Documentation reflects the actual implementation.
8. `docs/dev-log/progress_log.md` contains completion evidence.
9. `docs/dev-log/state.md` points to the next phase/spec.
10. `docs/dev-log/decision.md` contains durable decisions made during the phase.

Never mark a phase complete merely because the code runs.

## 15. Session Handoff Protocol

At the end of every meaningful coding session:

### `docs/dev-log/progress_log.md`
Record what actually happened.

### `docs/dev-log/state.md`
Record: current phase, completed work, current blockers, known defects, exact next task.

### `docs/dev-log/decision.md`
Update only for durable architectural/design decisions or conflict resolutions.

### `docs/dev-log/spec_V3.md`
Update only when an implementation requirement, contract, acceptance criterion, or phase definition has explicitly changed.

### Original project specification
Do not modify it during ordinary development.

The goal is for another agent to continue by reading `docs/dev-log/state.md`, then the relevant `docs/dev-log/spec_V3.md` section, while being able to return to the original specification whenever there is uncertainty.

## User-Controlled Changes

The agent must not make high-impact architectural decisions silently.

Before:

- changing the database architecture
- replacing an AI provider
- changing authentication
- introducing a major infrastructure dependency
- changing secret storage
- changing deployment architecture
- deleting existing functionality
- introducing a new runtime service
- changing public API contracts

stop and explain the proposed change.

The user must explicitly approve major architectural changes.

## 16. Final Rule

**Do not guess when the project documentation can answer the question.**

Use:

```text
docs/dev-log/state.md
   ↓
docs/dev-log/spec_V3.md
   ↓
docs/dev-log/decision.md
   ↓
docs/dev-log/testing.md
   ↓
If anything is unclear:
   ↓
Original project specification
   ↓
existing implementation
   ↓
implement
   ↓
test
   ↓
update project memory
```

The agent's job is to implement the project faithfully, preserve consistency with the original specification, explicitly resolve genuine ambiguities, and leave enough project memory for the next development session to continue safely.
