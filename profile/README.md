# Mind

**Mind is a grounded, multi-tenant "chat with your sources" learning platform.** Users upload documents or ingest links, ask questions, and receive streamed answers grounded in their own materials with citations.

Mind is inspired by source-grounded learning tools such as NotebookLM, while being engineered as a multi-tenant product with workspaces, role-based sharing, plan entitlements, privacy controls, and explicit operational boundaries.

## Product capabilities

- **Workspaces and collaboration** — workspace-scoped tenancy with owner, editor, and viewer roles; invitations, ownership transfer, archiving, and restore flows.
- **Source ingestion** — PDF, DOCX, PPTX, text, and URL ingestion with extraction, OCR, chunking, embedding, indexing, retries, and user-visible status events.
- **Grounded retrieval and chat** — hybrid retrieval over pgvector and full-text search with reranking, followed by streamed answers with source citations.
- **Notes and study artifacts** — notes, save-to-note flows, summaries, flashcards, quizzes, and mind maps generated from selected source material.
- **Audio briefings** — generated briefing scripts, text-to-speech synthesis, audio stitching, and citation metadata.
- **Plans, quotas, and billing** — plan quotas, usage reservations and ledger entries, subscriptions, webhook processing, and Stripe, VNPay, and SePay integrations.
- **Privacy and compliance workflows** — audit trails, retention policy enforcement, account data export, deletion verification, and tombstone cleanup.

## Architecture

The implementation is coordinated through the meta-repository [`mind-lm/mind`](https://github.com/mind-lm/mind), a pnpm + Turborepo workspace that pins the main implementation repositories as versioned git submodules.

| Repository | Role |
| --- | --- |
| [`mind-lm/mind`](https://github.com/mind-lm/mind) | Meta-repository: workspace orchestration, submodule pins, local infrastructure, specifications, root tooling, and the operations console application. |
| [`mind-lm/mind-api`](https://github.com/mind-lm/mind-api) | NestJS modular monolith and the product's only end-user HTTP/SSE surface; owns API modules, platform ports and adapters, Prisma schema, and migrations. |
| [`mind-lm/mind-workers`](https://github.com/mind-lm/mind-workers) | BullMQ worker deployable for ingestion, parsing, OCR, embeddings, artifact generation, briefings, billing workflows, cleanup, and metrics jobs. |
| [`mind-lm/mind-web`](https://github.com/mind-lm/mind-web) | React single-page application for the product experience. |
| [`mind-lm/mind-shared`](https://github.com/mind-lm/mind-shared) | Contract package containing zod schemas, enums, queue names, payload definitions, shared types, and browser-safe helpers. |

The platform is built around Postgres with pgvector, Redis and BullMQ, MinIO/S3-compatible object storage, provisioned Kafka infrastructure, and OpenTelemetry-oriented observability. Long-running and CPU-intensive work is isolated in workers; the API enqueues work after commit and streams status back to clients.

## Development philosophy

- **Spec-driven development** — feature work is framed by written specifications, plans, and task breakdowns before implementation.
- **Hexagonal backend boundaries** — backend modules separate domain, application, infrastructure, and transport concerns; external capabilities sit behind ports and adapters.
- **Contract-first integration** — HTTP, queue, event, and telemetry shapes are shared as versioned zod contracts, with producer and consumer changes coordinated together.
- **Tenancy and security as defaults** — workspace authorization is enforced at boundaries and re-validated by asynchronous consumers.
- **Layered verification** — linting, typechecking, builds, unit tests, adapter integration tests, end-to-end tests, and AI regression evaluations are treated as release-quality signals rather than optional extras.

The implementation repositories are currently private while the product is under active development. This profile is the public window into the system's architecture and engineering standards.
