# Enterprise development example

Companion to AGENT_DEVELOPMENT_PROTOCOL.md v1.0. Illustrative design, not an executed deployment. Corporate policy takes precedence.

## Stack and environments

AJAX frontend served by Flask, Gunicorn for non-debug runtime, PostgreSQL, Alembic migrations, pytest and browser tests. VS Code and corporate-approved Claude Code endpoint. Git remote and CI/CD are corporate-managed; OCI registry stores immutable images.

| Environment | Application | Database | Data |
|---|---|---|---|
| DEV | Editable source, Flask debug | Dedicated local volume | Synthetic |
| LTEST | Built branch image, Gunicorn | Dedicated disposable database per run | Versioned fixtures |
| TEST | CI candidate image by digest | Separate corporate test database | Approved synthetic/representative data |
| PROD | Same approved image digest | Separate production database | Live data |

No shared credentials, database volumes or network access between production and local environments. Keep secrets in approved secret stores; bind local ports to loopback. Claude may inspect and modify authorized local files and run local tests; no production credentials, external uploads, remote pushes or deployments without policy and authorization. Local Claude Code client does not imply local model inference: verify endpoint, retention and corporate approval.

## Repository

Use a single application repository initially: app/ (api, services, models, templates, static/js), migrations/, tests/ (unit, integration, regression, browser, fixtures), docker/Dockerfile, compose.dev.yaml, compose.localtest.yaml, deploy/, scripts/, docs/, releases/, .vscode/, dependency lockfile, AGENTS.md, CLAUDE.md, AGENT_DEVELOPMENT_PROTOCOL.md, DEVELOPMENT_HANDOFF.md. Reference existing corporate issue tracker and infrastructure repository instead of duplicating them.

## Example release

Production v1.4.0; target v1.5.0. F-041 multi-level approvals, F-042 AJAX status updates, B-017 duplicate submissions, E-023 audit history; F-043 notification preferences deferred. P01 schema, P02 API, P03 frontend, P04 idempotency, P05 audit, P06 integration, P07 TEST, P08 PROD. Each item has acceptance criteria and test IDs. Approval of implementation does not authorize merge or deployment.

## Local Git workflow

Inspect `git status --short`, `git branch --show-current`, `git remote -v`; preserve unrelated changes. With authorized fetch, `git fetch origin`, then create isolated worktree: `git worktree add -b feature/F-041-approvals ../request-manager-F041 origin/main`. Open that folder in VS Code. Use a separate branch for independent work; integrate dependent features via reviewed PRs. Record baseline commit, selected items and evidence. Do not rerun unchanged baseline tests just because a session changes.

Use `docker compose -p rm-dev-f041 -f compose.dev.yaml up -d --build` for editable development. Local branch tests use a different Compose project and database, e.g. `docker compose -p rm-ltest-f041-001 -f compose.localtest.yaml up -d --build --wait`. The test configuration must define health checks, migration/seed steps and a test service using the built app image; then `docker compose -p rm-ltest-f041-001 -f compose.localtest.yaml run --rm test`. Capture logs and exit status before teardown. Remove only explicitly disposable test resources after verifying project identity; never delete DEV or PROD volumes. These commands assume the named files/services have been implemented; they are examples, not runnable project deliverables.

## Test and release gates

Test F-041 role authorization, approval transitions and invalid requests; F-042 AJAX updates and browser errors; B-017 concurrent retries with durable idempotency keys and unique constraints; E-023 audit history. Test migrations from previous schema, failure recovery, integration and cumulative regression. Record actual commit/tree, dependency and image identities, environment, commands, timestamps, results and limitations. Inherit valid evidence; rerun affected tests and mandatory CI gates. Local success does not replace testing the merge result or remote environment.

Commit focused changes referencing issue IDs; push and PR only when authorized. Protected main requires review and CI. CI builds from approved merge commit, runs required tests and security checks, publishes immutable OCI image with digest, SBOM and provenance. Example candidate tag v1.5.0-rc.1 identifies source; record digest separately. Deploy exact digest to TEST, run migrations and smoke/integration tests, obtain UAT approval. If code changes, create rc.2 and retest affected scope. No rebuilding for production.

## Production promotion

Require approval, verified TEST evidence, target identity, backup/restore readiness, migration compatibility, rollback plan, monitoring and responsible owner. Deploy same application digest using production secrets/config. PostgreSQL data is never promoted from TEST. Apply controlled migrations once with locking; verify schema, health, metrics and safe smoke tests. Prefer backward-compatible expand/contract migrations; rolling back application image does not automatically reverse database changes. Record actual deployment and health; tag approved source v1.5.0 according to policy, never move published tags. Reconcile backlog and preserve historical evidence.

## Example evidence record (illustrative, not actual)

Release v1.5.0-rc.1; source commit <actual SHA>; artifact <actual registry digest>; dependency lock <hash>; local test report <URI>; CI report <URI>; TEST deployment <ID>; UAT <approval>; PROD approval <ID>; production deployment <ID>; rollback <previous digest and schema plan>. Record actual counts and outcomes, not assumed passes.

## Session handoff

Record current branch and commit, dirty state, completed/unfinished authorized tasks, backlog, evidence references, blockers, next commands and authorization boundaries. New agent verifies current authoritative checkpoint only. Never repeat historical audits or baseline tests solely because the session changed. Do not skip mandatory organizational gates.

## Claude startup instruction

Read AGENT_DEVELOPMENT_PROTOCOL.md and this example. Inspect existing repository and corporate constraints. Propose an adoption plan mapping DEV/LTEST/TEST/PROD, Git protections, CI/CD, secrets, database isolation, artifact promotion, test evidence and approvals to existing tooling. Do not modify source, push, create remote resources or deploy during assessment. Identify missing information and present phases for approval.
