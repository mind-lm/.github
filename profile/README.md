# Mind

**Mind is a grounded, multi-tenant AI knowledge platform.** It helps individuals and teams collect trusted sources, ask questions with verifiable citations, synthesize understanding, and turn evidence into notes, study materials, briefings, and reusable knowledge assets.

## What we are building

Mind is designed around a simple chain of value:

**Trusted sources → cited answers → useful insights → reusable knowledge assets**

The product prioritizes evidence traceability over plausible-sounding generation. Users can see what an answer is based on, open citations in context, understand processing states, and control workspace access and data lifecycle.

## Capabilities

- **Source ingestion** — documents, media transcription, web pages, and Google Drive connector imports with staged processing pipelines and per-source status.
- **Grounded chat** — streamed answers with citations back to exact source passages; abstains when evidence is insufficient.
- **Notes & summary artifacts** — AI-assisted notes anchored to evidence.
- **Study Studio** — generated flashcard decks, quizzes, and mind maps with chunk-level provenance and review/practice flows.
- **Audio briefings** — spoken briefings generated from workspace sources.
- **Workspaces & collaboration** — role-based membership (`owner`/`editor`/`viewer`), email invites, and workspace export/duplicate portability.
- **Billing & monetization** — plans, subscriptions, usage quotas with ops-side overrides, invoices, and provider webhooks.
- **Enterprise** — organization provisioning, SSO (OIDC) configuration and enforcement, org-scoped audit.
- **Privacy & compliance** — account data export, retention policies, deletion reports, and audit events.
- **Operations console** — least-privilege operator roles, platform health visibility, billing/webhook/API-key abuse workflows, workspace and organization support operations, and mandatory audit attribution.
- **Discovery & onboarding** — workspace-scoped global search (command palette), first-run milestone checklists, keyboard shortcuts.
- **Bilingual** — English and Vietnamese are first-class UI, documentation, and transactional-email languages.

## Repository fleet

| Repository | Role |
|---|---|
| `mind` | Workspace meta-repo: specifications, architecture documentation, Docker development stack, shared tooling, parent-owned platform/test infrastructure, the `apps/web-admin` ops console, and submodule pins |
| `mind-api` | NestJS modular monolith exposing the HTTP/SSE API for identity, workspaces, sources, retrieval, grounded chat, notes, studio, billing, privacy, enterprise SSO, and admin operations; owns the Prisma schema and migrations |
| `mind-workers` | BullMQ workers for ingestion, document/media processing, chunking, embedding, generation, briefing, billing, retention, privacy, and connector jobs |
| `mind-web` | React/Vite user client for workspace, source, chat, citation, notes, studio, briefing, billing, and discovery experiences |
| `mind-shared` | Shared zod schemas, TypeScript types, constants, queue names, job payloads, and API wire contracts |
| `apps/web-admin` *(inside `mind`)* | Internal operations console — operator lifecycle, user/workspace/organization support, billing reconciliation and abuse operations, platform visibility, privacy reports, and audit-aware admin workflows |

Most product repositories are currently private while the platform is under active development.

## Engineering principles

- **Spec-driven development** — business rules and acceptance criteria are specified before implementation (`specs/` + Spec Kit).
- **Grounded AI** — retrieval, citation, abstention, evaluation, and cost controls are product requirements, not afterthoughts.
- **Explicit boundaries** — API, workers, frontend, and shared contracts have clear ownership; admin and user API audiences are separated deliberately (`aud=web-admin` vs user JWT).
- **Local-first verification** — lint, typecheck, unit/integration tests, coverage ratchets, Docker health checks, Playwright end-to-end runs, AI evals, and local hermetic k6 performance gates are executed locally and recorded in pull requests; CI is manual-trigger.
- **Security and privacy by default** — tenant isolation, least-privilege access, secret hygiene, retention, export, and deletion are treated as core behavior.
- **Bilingual product thinking** — English and Vietnamese are first-class documentation and product languages; `docs/guides/{en,vi}` are enforced file-for-file mirrors.

## Documentation

Architecture, feature, operations, and troubleshooting guides live in the workspace repository under `docs/guides/` with English and Vietnamese editions, following the `docs/DOC-GUIDE.md` style guide (12-section feature pages, Mermaid diagrams, contract references). Agent-facing engineering standards live in `AGENTS.md` and `.devin/skills/` across the workspace.

## Contact

Public contact: [dang.nguyen.it@outlook.com](mailto:dang.nguyen.it@outlook.com)
