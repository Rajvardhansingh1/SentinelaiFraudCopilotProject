# SentinelAI

A reusable, domain-agnostic guardrail and evaluation proxy for LLM applications, plus an agent security testing platform: red-team your own detector, track findings, get structured remediation guidance, and re-test against a baseline before you ship a change.

**Live demo:** https://sentinelai-fraud-copilot-project.vercel.app

## What it does

Every LLM call your application makes routes through SentinelAI first. The proxy:

1. Runs an injection/jailbreak detector against a built-in attack library, scans for PII and secrets (Presidio + regex), validates structured output against your schema (one retry on failure), and rate-limits per authenticated user — all before the request reaches Groq, Gemini, or whichever provider you've configured.
2. Scores responses for grounding and hallucination against your own reference data and logs them for the Eval Dashboard. If something slips through, it surfaces as a **Finding** with a structured Observed / Analysis / Recommendation writeup, not just a raw error.
3. Never auto-fixes, auto-approves, or auto-deploys anything. SentinelAI recommends; a human decides.

Everything above is project-scoped: sign up, create a project, and every test run, finding, baseline, and report belongs to that project — cross-project data is isolated (see `docs/FINDINGS.md`, `docs/REGRESSION.md`).

## Architecture

```text
┌─────────────────────┐
│   web/ (Next.js)     │  landing / auth / playground / findings /
│                      │  remediation / regression / monitoring /
│                      │  agent security / reports / dashboard
└──────────┬───────────┘
           │ REST (JWT auth)
┌──────────▼───────────┐      ┌────────────────────┐
│  proxy/ (FastAPI)     │      │  gateway/ (FastAPI)  │
│  injection detector   │      │  stateless request/  │
│  PII/secret scanner   │      │  response inspection, │
│  schema validation    │      │  server-side policy,  │
│  rate limiting        │      │  provider routing     │
│  grounding/halluc.     │      └──────────┬───────────┘
│  findings/remediation │                 │
│  reports/monitoring   │                 │
└──────────┬───────────┘                 │
           │                              │
           └──────────────┬───────────────┘
                          │
                  Groq / Gemini
```

- `proxy/` — the core guardrail proxy: auth, projects, the security-test engine, findings, remediation, regression baselines, reporting, monitoring, agent-security policy, and the eval/grounding layer. This is what `docs/*.md` (one file per subsystem) documents in detail.
- `gateway/` — a separate, stateless runtime-inspection service (request → policy → provider → response → policy → decision), authenticated with its own shared-secret key. See `docs/GATEWAY.md`.
- `web/` — the Next.js frontend for all of the above.
- `scripts/sentinel_ci.py` — a CLI for running SentinelAI's security tests from a terminal or CI pipeline, against a one-off bootstrap or a persistent project API key. See `docs/CI_CD.md`.
- `tests/` — the Python test suite (pytest) covering `proxy/` and `gateway/`.
- `deploy/` — Render (`render.yaml`) and Hugging Face Space deployment config.
- `docs/` — one Markdown file per subsystem (Findings, Regression, Reports, Monitoring, Agent Security, Gateway, CI/CD, Security Engine); `docs/dev-log/` holds the project's own development-continuation memory (spec, decisions, state, progress log) used across Claude Code sessions — not required reading to use or run the project.

## Running it locally

Two services: the SentinelAI proxy (Python/FastAPI) and the Next.js frontend. The `gateway/` service is optional — only needed if you're testing the separate runtime-inspection path.

```bash
# 0. Clone and enter the repo
git clone https://github.com/Rajvardhansingh1/SentinelaiFraudCopilotProject.git
cd SentinelaiFraudCopilotProject
```

You do **not** need to rename the repo, its folder, or the GitHub URL for anything below to work — every command here is relative to whatever directory `git clone` creates. Renaming is purely cosmetic if you want the folder/URL to read "SentinelAI" instead of the original project name; nothing in the code or scripts depends on the repo's name.

```bash
# 1. Python dependencies
python -m venv .venv
.venv\Scripts\activate          # Windows; source .venv/bin/activate on Linux/Mac
pip install -r requirements.txt

# 2. Fill in real credentials
copy .env.example .env          # cp on Linux/Mac
# edit .env — at minimum set GROQ_API_KEY

# 3. Start the SentinelAI proxy (terminal 1)
.venv\Scripts\python -m uvicorn proxy.main:app --port 8000

# 4. Start the frontend (terminal 2)
cd web
npm install
npm run dev
```

Open `http://localhost:3000`. It redirects to `/playground`, which redirects to `/login` if you're not signed in yet — sign up, create a project, and you're in.

`web/.env.local` (copy from `web/.env.local.example`) points the frontend at the proxy:
```
NEXT_PUBLIC_PROXY_BASE_URL=http://localhost:8000
```

### CLI

`scripts/sentinel_ci.py` runs the security-test suite from a terminal against a running proxy — no browser needed:

```bash
# One-off bootstrap (no existing account/project needed)
.venv\Scripts\python -m scripts.sentinel_ci --target http://localhost:8000

# Persistent project API key (for CI pipelines)
.venv\Scripts\python -m scripts.sentinel_ci --target http://localhost:8000 --api-key <key> --project-id <id>
```

See `docs/CI_CD.md` and `.github/workflows/security-tests.yml` for the CI-pipeline version of this.

### Optional: the gateway service

```bash
.venv\Scripts\python -m uvicorn gateway.main:app --port 8002
```

Requires `GATEWAY_API_KEY` set in `.env` (any string in local dev; a real generated secret in production — see `docs/GATEWAY.md`).

## Stack

- Python, FastAPI + Uvicorn, Pydantic, SQLAlchemy (SQLite locally, Postgres/Supabase in production)
- Groq (primary) / Gemini (fallback) LLM providers
- Chroma (grounding), Microsoft Presidio + regex (PII/secrets)
- JWT auth, bcrypt
- Next.js 14, TypeScript, Tailwind, three.js/@react-three/fiber (landing page)
- Pytest, Vitest, Playwright, GitHub Actions

## Tests

```bash
pytest                                  # backend, repo root
cd web && npx tsc --noEmit && npx vitest run && npx playwright test
```

## Project documentation

Each subsystem has its own doc under `docs/`: `FINDINGS.md`, `REGRESSION.md`, `REPORTS.md`, `MONITORING.md`, `AGENT_SECURITY.md`, `GATEWAY.md`, `CI_CD.md`, `SECURITY_ENGINE.md`, `SECURITY_DASHBOARD.md`, `SUPABASE.md`.

`docs/dev-log/` holds this project's own spec-driven-development memory (`spec_V3.md`, `decision.md`, `state.md`, `progress_log.md`, `testing.md`) plus the original project brief — useful for resuming development across sessions, not required to run or use SentinelAI.

## Data policy

No real client/company data is used anywhere in this project. Secrets live only in environment variables (`.env`, `.env.local`, or your deployment platform's secret store) and are never committed.
