# Contributing to BFGE Babelfish

Babelfish is a **babelfish of pluggable modules** on a shared platform. The whole point is that you can
build and ship your tool's module without the platform team touching the shell — but only if your
module follows the contract. This guide is the fast path; the deep references are:

- **`README.md`** — stack + quick start + ops.
- **`CLAUDE.md`** — the architecture + domain contract (the handbook).
- **`docs/MODULE-AUTHORING.md`** — how to build a module, step by step.
- **`.claude/rules/`** — the rules (each names the gate that enforces it).

> Most of the contract is **enforced automatically** — a violation is a red build, not a review
> nit. Read the rules first so you don't discover them via CI.

## Local setup

```bash
make dev        # docker Postgres + backend (:8080) + Vite (:5173), in parallel
# or run the pieces yourself — see README "Quick start"
```

Backend commands run from the repo root (`./gradlew ...`); frontend from `frontend/` (`npm ...`).

### Git hooks (recommended)

```bash
git config core.hooksPath .githooks   # one-time, per clone
```

- **pre-commit** — frontend ESLint + tsc; backend Spotless (only for staged file types).
- **pre-push** — frontend lint/typecheck/Vitest + `./gradlew check`, then an **advisory Claude code
  review** of the outgoing diff against `.claude/agents/code-reviewer.md` (prints findings to the
  terminal; never blocks the push; auto-skipped when the `claude` CLI isn't installed;
  `SKIP_CLAUDE_REVIEW=1 git push` to skip just the review, `SKIP_PREPUSH=1` to skip everything).

## Workflow

1. **Branch** off `main` (`feat/…`, `fix/…`, `docs/…`). Never commit to `main` directly.
2. **Build to the contract.** New module? Follow `docs/MODULE-AUTHORING.md` (copy `module-locbridge` +
   `babelfish-locbridge`). Changing the API? OpenAPI is the source of truth — edit the controller, then
   **regenerate** the spec + client (`./gradlew jar && ./gradlew :apps:babelfish-shell:generateOpenApiSpec`,
   then `cd frontend && npm run codegen`). Never hand-edit `openapi/openapi.yaml` or
   `frontend/packages/babelfish-sdk/src/api/`.
3. **Run the checks locally** (CI runs the same):
   ```bash
   ./gradlew check                     # JUnit + Testcontainers + ArchUnit + verifyFlywayBands + Spotless
   cd frontend && npm run check        # typecheck + lint (module-DAG + colour gates) + Vitest
   ```
4. **Open a PR.** Fill in the template. CI must be green and a CODEOWNER must approve before merge.
   (Required checks + branch-protection + secret-scanning setup: `docs/CI-GOVERNANCE.md`.)
   A **Claude review** (`claude-code-review.yml`) posts findings on every PR and is a **required
   merge gate**: the check fails on any Critical or Warning finding (Suggestions are advisory
   and never block). Re-reviews are delta-based — only your new commits get re-reviewed. Apply
   fixes efficiently: use "Add suggestion to batch" to land a round's suggestions as one commit,
   or comment `@claude apply all review suggestions and doc updates`. For anything else, comment
   `@claude ...` — a collaborator with write access is required (`.github/workflows/claude.yml`).

## The guardrails (what CI enforces)

| Guardrail | Rule / mechanism |
|---|---|
| A module never imports another module (backend + frontend) | `ModuleBoundaryArchTest` (ArchUnit) · ESLint `no-restricted-imports` |
| Module dependency graph stays acyclic (downstream-only) | `ModuleBoundaryArchTest` |
| Events go through the outbox, never `EventPublisher` directly | `ModuleBoundaryArchTest` |
| Migrations stay in the module's reserved Flyway band | `verifyFlywayBands` |
| OpenAPI spec + generated client never hand-edited | CI drift guards |
| No hardcoded colors — design tokens only | ESLint + CSS-token gate |
| Java formatted (Google Java Format) | Spotless |
| `BabelfishModule` id/scope/path/flyway naming | module-contract test |

Detail + rationale: `.claude/rules/{architecture-invariants,api-contract,data-migrations}.md`.

## Conventions a reviewer still checks — cover them with a test

These aren't fully machine-checkable, so they're on you + review:

- **Revision row per mutation** — every create/update/delete writes a `<Entity>Revision` in the same
  transaction.
- **Soft delete** — entities carry `deletedAt`; list/detail queries filter `deleted_at IS NULL`.
- **Scope guard** — every endpoint, reads included, has a `@PreAuthorize` naming a `SCOPE_`
  authority (`hasAuthority('SCOPE_<tool>:write')` on writes). `isAuthenticated()` is not a scope
  guard and fails the ArchUnit rule.
- **RFC 7807** errors; `Idempotency-Key` on writes; `If-Match`/ETag on updates+deletes.
- **UI chrome text is Title Case** (buttons, nav, tabs, labels); prose stays sentence case.

## Module checklists

Backend (`modules/module-<tool>`): one `<Tool>AutoConfiguration` scanning only its package + the
`AutoConfiguration.imports` file; one `BabelfishModule` bean (`id`, `apiBasePath` `/api/v1/<plural>`,
`requiredScopes` `<id>:read|write`, `openApiTag`, `flywayLocation`); controllers under `/api/v1/…`
with matching `@Tag` and `@PreAuthorize` on writes; entities with audit fields + `deletedAt`;
revision table; events via `OutboxWriter` in a `@TransactionalEventListener(BEFORE_COMMIT)`;
migrations in your band; wired into `settings.gradle` + shell `build.gradle` + `ModuleBoundaryArchTest`.

Frontend (`frontend/modules/babelfish-<tool>`): named-export a `BabelfishModuleManifest`; import only
`@bfg/babelfish-sdk`; `react`/`react-dom`/`react-router-dom`/`@tanstack/react-query` as peer deps;
design tokens only; registered in `frontend/apps/babelfish-shell/src/registry.ts` + shell `package.json`.

Full detail: `docs/MODULE-AUTHORING.md`.
