# UC Open Edge Agent Instructions

<!-- BEGIN PORTABLE AGENT RULES -->

## Tracked Instruction Sources

- This tracked `AGENTS.md` applies to contributors and repository automation. Keep required policies and references in this repository; never depend on machine-specific paths or private workspace files.
- Keep instructions suitable for a public, vendor-neutral open-source project. Do not publish private organization policies, internal architecture, credentials, or private release procedures here.

## Completion and Communication

- Complete the full requested, authorized scope, including relevant validation and follow-through. Track requirements internally; do not silently narrow the task or turn unfinished requirements into optional follow-ups.
- Continue through routine fixes, failing checks, and long-running dependencies within the authorized scope. Defer work only when the user changes scope or an actual blocker remains after available authorized alternatives are exhausted.
- Honor explicit workflow stages: when a bounded implementation invocation delegates validation or publication to separate jobs, preserve that boundary and hand off the patch accurately. Never claim unperformed checks passed.
- Describe an actual blocker briefly: what is blocked, why, and the specific user action needed. State partial completion accurately and resume when unblocked.
- Default final replies to 1–3 short sentences or at most 3 compact bullets covering the outcome, essential validation, and any actual blocker. Expand only when requested or necessary for a decision.
- Keep required progress updates to one brief sentence about a meaningful change, blocker, or next action. Avoid repeated status lists, unchanged counts, workflow IDs, and narrated polling.
- Do not create unsolicited reports, audit documents, work logs, or roadmaps to recap a task. Write concise documentation when requested, required by repository rules, or part of the deliverable. Keep routine tool output internal.

## Git Safety

- Never stage, commit, push, publish, or deploy unless the user explicitly authorizes it. Carry out already-authorized steps without repeated permission requests; honor any requested review hold and workflow-owned publication boundary.
- Use a normal feature branch for changes; do not edit `main` directly. Preserve unrelated local edits and existing artifacts, and never bypass branch protection, required checks, reviews, or release gates.

## Secret-Safe Builds

- Never commit credentials or real environment values. Treat inherited environment values as potentially live secrets and never print unredacted environment/config dumps or shell traces.
- Never pass credentials through Docker build arguments, Dockerfile environment declarations, Compose build arguments, command-line arguments, or URLs. Use BuildKit secret mounts and runtime service secret mounts where supported.
- Keep any required credential config temporary and permission-restricted; remove it in the same build step and never copy it into image layers or build contexts. Run documented repository policy checks before builds and never bypass failures.
- Validate Compose with `docker compose config --quiet`. If a secret is exposed, stop using it, do not repeat it, recommend revocation/rotation, and treat associated logs and artifacts as potentially exposed.

<!-- END PORTABLE AGENT RULES -->

## Scope and Architecture

- UC Open Edge is an Apache-2.0 local edge integration framework, independent of any specific business platform or cloud vendor. Preserve its public, standalone deployment model.
- Connectors capture operational events; the pipeline validates, normalizes, deduplicates, and stores them in PostgreSQL; the worker delivers them with retries to configurable destinations. Preserve event identity, deduplication, retry safety, and connector/destination boundaries.
- Keep API behavior in `apps/api`, delivery execution in `apps/worker`, administration UI in `apps/admin`, shared packages under `packages`, and adapters under `connectors` and `destinations`. Follow existing interfaces before adding dependencies.
- Keep secrets server-side and preserve API authentication, administrative sessions, input validation, and destination configuration safety. Never add dependencies on private packages or a particular cloud service.
- Schema and migration tooling belong in `packages/db`. Use the documented `db:*` scripts; destructive resets or persistent-database seeding require explicit authorization.

## Validation

- Read `README.md`, `CONTRIBUTING.md`, and `SECURITY.md` for setup, contribution, and security guidance.
- Use the pinned package manager from `package.json`. Run the smallest relevant checks for the change; available commands include `pnpm typecheck`, `pnpm lint`, `pnpm test`, `pnpm build`, and `pnpm db:validate` for schema changes.
- Keep documentation changes scoped and verify their links and examples. Preserve the Apache-2.0 license and public contribution workflow.
