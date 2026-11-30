# Mind

**Mind is a grounded, multi-tenant AI knowledge platform.** It helps individuals and teams collect trusted sources, ask questions with verifiable citations, synthesize understanding, and turn evidence into notes, study materials, briefings, and reusable knowledge assets.

## What we are building

Mind is designed around a simple chain of value:

**Trusted sources → cited answers → useful insights → reusable knowledge assets**

The product prioritizes evidence traceability over plausible-sounding generation. Users can see what an answer is based on, open citations in context, understand processing states, and control workspace access and data lifecycle.

## Repository fleet

| Repository | Role |
|---|---|
| `mind` | Workspace meta-repo: specifications, architecture documentation, Docker development stack, shared tooling, and submodule pins |
| `mind-api` | NestJS modular monolith exposing the HTTP/SSE API for identity, workspaces, sources, retrieval, grounded chat, notes, studio, billing, privacy, and admin operations |
| `mind-workers` | BullMQ workers for ingestion, document/media processing, chunking, embedding, generation, briefing, billing, retention, and privacy jobs |
| `mind-web` | React/Vite user client for workspace, source, chat, citation, notes, studio, briefing, and billing experiences |
| `mind-shared` | Shared zod schemas, TypeScript types, constants, queue names, job payloads, and API wire contracts |

Most product repositories are currently private while the platform is under active development.

## Engineering principles

- **Spec-driven development** — business rules and acceptance criteria are specified before implementation.
- **Grounded AI** — retrieval, citation, abstention, evaluation, and cost controls are product requirements, not afterthoughts.
- **Explicit boundaries** — API, workers, frontend, and shared contracts have clear ownership; admin and user API audiences are separated deliberately.
- **Local-first verification** — lint, typecheck, unit/integration tests, Docker health checks, and targeted end-to-end validation are run locally and recorded in pull requests.
- **Security and privacy by default** — tenant isolation, least-privilege access, secret hygiene, retention, export, and deletion are treated as core behavior.
- **Bilingual product thinking** — English and Vietnamese are first-class documentation and product languages.

## Development documentation

Architecture, feature, operations, and troubleshooting guides live in the workspace repository under `docs/guides/` with English and Vietnamese editions. Agent-facing engineering standards live in `AGENTS.md` and `.devin/skills/` across the workspace.

## Contact

Public contact: [dang.nguyen.it@outlook.com](mailto:dang.nguyen.it@outlook.com)
