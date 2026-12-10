# Enterprise development workflow — full and minimal stacks

Version 1.1 — revised infrastructure profiles

Companion to [Agent Development Protocol v1.1](AGENT_DEVELOPMENT_PROTOCOL.md). Illustrative design, not an executed deployment. Corporate policy takes precedence.

## Stack and environments

AJAX frontend served by Flask, Gunicorn for non-debug runtime, PostgreSQL, Alembic migrations, pytest and browser tests. VS Code and corporate-approved Claude Code endpoint. Local Git is required for this example; a corporate Git remote, Jenkins or equivalent CI/CD orchestrator, and OCI registry are optional infrastructure. Version-controlled scripts implement the same release gates in either profile.

| Environment | Application | Database | Data |
|---|---|---|---|
| DEV | Editable source, Flask debug | Dedicated local volume | Synthetic |
| LTEST | Built branch image, Gunicorn | Dedicated disposable database per run | Versioned fixtures |
| TEST | CI candidate image by digest | Separate corporate test database | Approved synthetic/representative data |
| PROD | Same approved image digest | Separate production database | Live data |

No shared credentials or database volumes; deny development-to-production network access by default. On a shared host, logical isolation is not equivalent to independent machines. Keep secrets in approved secret stores; bind local ports to loopback. Claude may inspect and modify authorized local files and run local tests; no production credentials, external uploads, remote pushes or deployments without policy and authorization. Local Claude Code client does not imply local model inference: verify endpoint, retention and corporate approval.

## Repository

Use a single application repository initially: app/ (api, services, models, templates, static/js), migrations/, tests/ (unit, integration, regression, browser, fixtures), docker/Dockerfile, compose.dev.yaml, compose.localtest.yaml, deploy/, scripts/, docs/, releases/, .vscode/, dependency lockfile, AGENTS.md, CLAUDE.md, AGENT_DEVELOPMENT_PROTOCOL.md, DEVELOPMENT_HANDOFF.md. Reference existing corporate issue tracker and infrastructure repository instead of duplicating them.

## Example release

Production v1.4.0; target v1.5.0. F-041 multi-level approvals, F-042 AJAX status updates, B-017 duplicate submissions, E-023 audit history; F-043 notification preferences deferred. P01 schema, P02 API, P03 frontend, P04 idempotency, P05 audit, P06 integration, P07 TEST, P08 PROD. Each item has acceptance criteria and test IDs. Approval of implementation does not authorize merge or deployment.

## Local Git workflow

Inspect `git status --short`, `git branch --show-current`, `git remote -v`; preserve unrelated changes. For the full stack, with authorized fetch, `git fetch origin`, then create isolated worktree: `git worktree add -b feature/F-041-approvals ../request-manager-F041 origin/main`. Open that folder in VS Code. Use a separate branch for independent work; integrate dependent features via reviewed PRs. Record baseline commit, selected items and evidence. Do not rerun unchanged baseline tests just because a session changes.

Use `docker compose -p rm-dev-f041 -f compose.dev.yaml up -d --build` for editable development. Local branch tests use a different Compose project and database, e.g. `docker compose -p rm-ltest-f041-001 -f compose.localtest.yaml up -d --build --wait`. The test configuration must define health checks, migration/seed steps and a test service using the built app image; then `docker compose -p rm-ltest-f041-001 -f compose.localtest.yaml run --rm test`. Capture logs and exit status before teardown. Remove only explicitly disposable test resources after verifying project identity; never delete DEV or PROD volumes. These commands assume the named files/services have been implemented; they are examples, not runnable project deliverables.

## Test and release gates

Test F-041 role authorization, approval transitions and invalid requests; F-042 AJAX updates and browser errors; B-017 concurrent retries with durable idempotency keys and unique constraints; E-023 audit history. Test migrations from previous schema, failure recovery, integration and cumulative regression. Record actual commit/tree, dependency and image identities, environment, commands, timestamps, results and limitations. Inherit valid evidence; rerun affected tests and mandatory CI gates. Local success does not replace testing the merge result or remote environment.

Commit focused changes referencing issue IDs; push and PR only when authorized and a remote exists. Full-stack protected main requires review and CI. Minimal-stack main uses documented local review and merge gates, not server-enforced protection. The selected release runner builds from the approved merge commit, runs required tests and security checks, publishes an immutable OCI image with digest, SBOM and provenance to the selected artifact store. Example candidate tag v1.5.0-rc.1 identifies source; record digest separately. Deploy exact digest to TEST, run migrations and smoke/integration tests, obtain UAT approval. If code changes, create rc.2 and retest affected scope. No rebuilding for production.

## Production promotion

Require approval, verified TEST evidence, target identity, backup/restore readiness, migration compatibility, rollback plan, monitoring and responsible owner. Deploy same application digest using production secrets/config. PostgreSQL data is never promoted from TEST. Apply controlled migrations once with locking; verify schema, health, metrics and safe smoke tests. Prefer backward-compatible expand/contract migrations; rolling back application image does not automatically reverse database changes. Record actual deployment and health; tag approved source v1.5.0 according to policy, never move published tags. Reconcile backlog and preserve historical evidence.

## Example evidence record (illustrative, not actual)

Release v1.5.0-rc.1; source commit <actual SHA>; artifact <actual registry digest>; dependency lock <hash>; local test report <URI>; release-runner report <URI>; TEST deployment <ID>; UAT <approval>; PROD approval <ID>; production deployment <ID>; rollback <previous digest and schema plan>. Record actual counts and outcomes, not assumed passes.

## Session handoff

Record current branch and commit, dirty state, completed/unfinished authorized tasks, backlog, evidence references, blockers, next commands and authorization boundaries. New agent verifies current authoritative checkpoint only. Never repeat historical audits or baseline tests solely because the session changed. Do not skip mandatory organizational gates.

## Claude startup instruction

Read AGENT_DEVELOPMENT_PROTOCOL.md and this example. Inspect existing repository and corporate constraints. Propose an adoption plan mapping DEV/LTEST/TEST/PROD, Git protections or local review gates, optional CI/CD, secrets, database isolation, artifact promotion, test evidence and approvals to existing tooling. Do not modify source, push, create remote resources or deploy during assessment. Identify missing information and present phases for approval.

## Infrastructure profiles

| Component | Full stack | Minimal stack |
|---|---|---|
| Development | Separate workstation or VM | Persistent shared VM, dedicated development user |
| Source control | Local Git plus corporate remote | Local Git only; approved off-host backup |
| Orchestration | Jenkins or approved equivalent | Version-controlled scripts invoked by authorized operator |
| Artifact storage | Corporate OCI registry | Restricted local OCI/Docker image archive and manifest |
| TEST and PROD | Prefer separate hosts | Separate Compose projects on same VM |
| Review | Protected branches and PRs | Recorded diff review and explicit merge approval |
| Deployment | Restricted CI/CD identity | Restricted operator or deployment service identity |
| Evidence | CI and release records | Durable local reports plus approved off-host backup |

Preferred intermediate topology: separate development workstation with local Git, and a separate runtime VM hosting TEST and PROD. Transfer the immutable candidate and manifest through an approved channel. Neither Jenkins nor a Git server is needed. Prefer separate TEST and PROD hosts when feasible.

### Full-stack example

DEV/LTEST workstation -> corporate Git -> optional Jenkins -> artifact registry -> TEST -> approval -> PROD. Jenkins runs the same scripts used locally. Branch jobs have no production credentials; deployment jobs use separately controlled identities and trusted pipeline definitions. If an existing corporate pipeline service meets requirements, use it instead of Jenkins. Required corporate CI gates cannot be bypassed by selecting the minimal profile.

### Minimal-stack example

One persistent Linux VM, accessed via approved VS Code Remote SSH or a local desktop, with corporate-approved Claude Code. A local Git repository and worktrees hold source; separate runtime directories hold deployment configuration. Example layout:

```text
/srv/request-manager/
  source/                 # local Git main worktree
  worktrees/F-041/        # feature branch
  runtime/dev/
  runtime/ltest/
  runtime/test/
  runtime/prod/
  artifacts/              # immutable release archives and manifests
  evidence/               # test and deployment records
  backups/                # staging area, not sole backup location
```

Use dedicated development and deployment identities. Production configuration, secrets, database volumes and artifact publication must not be writable by Claude or ordinary development processes. A shared rootful Docker socket or membership in the Docker group can effectively grant host root access; do not give the development agent access to the production daemon. Use separately scoped rootless engines or another approved isolation mechanism, and restricted deployment service accounts. If this cannot be enforced, use a separate production host. Separate Compose project names alone are not a security boundary. Shared-host administrators remain trusted; obtain corporate approval for the residual risk.

| Environment | Example access | Isolation |
|---|---|---|
| DEV | 127.0.0.1:5000 | Editable source; persistent synthetic DB |
| LTEST | 127.0.0.1:5100 | Unique run/project; disposable fixture DB |
| TEST | 127.0.0.1:5200 or authenticated test proxy | Candidate image; persistent test DB |
| PROD | HTTPS via approved reverse proxy | Approved image; live DB; restricted network |

Use distinct DB credentials, networks, volumes and secret files; no production mounts in development containers. Do not publish PostgreSQL ports unless required and authorized. Disable debug in LTEST/TEST/PROD. Use resource limits, disk quotas/monitoring, log rotation and maintenance windows so builds cannot exhaust production resources. Prevent test integrations from reaching live services. Do not use production data in tests without separate approval and sanitization. Back up Git, release evidence, configuration and PostgreSQL to approved off-host storage; test restore. A single VM is a shared failure domain and is not high availability.

### Local Git without a server

Inspect existing repository before initializing; do not reinitialize or overwrite existing work. For a new project only, `git init -b main`, review exclusions and staged files, and create an approved initial commit. For the existing local baseline:

```bash
git status --short
git rev-parse main
git worktree add -b feature/F-041-approvals ../request-manager-F041 main
```

No origin, fetch, push or PR is required. Review branch diffs and evidence; obtain merge authorization and integrate into main (e.g. `git merge --no-ff feature/F-041-approvals` from a clean main worktree). Revalidate the actual integration result. Record reviewer and approval; local conventions are not enforceable remote branch protection. Create annotated candidate/final tags on the exact source commit after the corresponding authorization. Back up committed refs with `git bundle create request-manager.bundle --all` to an approved backup location and verify with `git bundle verify request-manager.bundle`. Bundles do not preserve uncommitted edits or external data; checkpoint authorized work and back those up separately. Test recovery on another host. Never move released tags.

### Shared script interface (both profiles)

These are proposed interfaces, not existing executable scripts. Implement and test them before use. Jenkins, when introduced, invokes them rather than duplicating their logic.

| Script | Responsibility |
|---|---|
| scripts/dev-start.sh | Start DEV only |
| scripts/local-test.sh | Build branch and run isolated feature/regression tests |
| scripts/release-build.sh | Build approved clean commit once; record provenance |
| scripts/verify-release.sh | Validate artifact, manifest, evidence and approval scope |
| scripts/deploy.sh | Explicit TEST or PROD target; restricted execution identity |
| scripts/health-check.sh | Environment-specific safe checks |
| scripts/rollback.sh | Approved prior artifact and schema-compatible recovery |

Minimal example sequence (illustrative): `scripts/local-test.sh`; after review and merge, `scripts/release-build.sh --version 1.5.0-rc.1 --commit <approved-sha>`; `scripts/deploy.sh --env test --release 1.5.0-rc.1`; record UAT; after explicit production approval, `scripts/deploy.sh --env prod --release 1.5.0-rc.1`. Final source tag v1.5.0 identifies the approved commit without rebuilding the candidate. Actual commands and flags must be implemented and validated.

### Artifact promotion without a registry

Build from a clean approved commit with locked dependencies and pinned base images. Export the tested image with `docker image save` (or approved OCI equivalent). Record archive SHA-256, image ID/config digest, platform, source SHA, lockfile hash, build toolchain, test evidence and manifest. Archive checksums and image IDs are not interchangeable with registry manifest digests. Verify archive checksum against a trusted, access-controlled manifest before loading with `docker image load`; verify loaded image identity and platform. Use the verified local image with no rebuild or pull; confirm running container image ID. If using a registry, deploy by digest. Keep the candidate read-only to development identities, retain prior releases, and back up off-host. Use a trusted signature or independent protected manifest where policy requires. Never overwrite a published candidate. No database data or secrets in the archive. TEST and PROD receive the same verified artifact, not the same database.

### Repeat-safe release execution

Persist release/run ID, target environment, artifact identity, migration revision, completed stages and outcomes. Acquire a per-environment deployment lock; prevent concurrent deployments. Before retrying, inspect actual running image, schema revision and health, not just a success flag. Skip a completed stage only if its recorded evidence and observed state remain valid; reconcile uncertain stages before proceeding. If the same artifact is already deployed and healthy, report no change, while performing required environment checks. Migration jobs use controlled locking and revision tracking; never blindly repeat non-idempotent SQL. Record failed attempts and recovery actions. Never bypass production approval, backup readiness or required gates on a retry.

### Release gates and separation of duties

Both profiles retain specification, backlog, phased implementation, feature/regression tests, integration, immutable candidate, TEST/UAT, production approval, deployment verification, final tagging and closure. In the minimal stack an authorized human reviews the evidence and invokes restricted deployment scripts; Claude cannot self-approve or access production secrets. Record approval against exact artifact and target, with identity/time and any exceptions. Keep approval and evidence outside agent-writable storage where feasible. If independent review is required but unavailable, production is blocked. Jenkins is optional; verification and authorization are not.

### Migration from minimal to full

1. Establish local Git, review gates, isolated environments, backup/restore and shared scripts.
2. Move development off the runtime VM when available; preserve source history and artifact format.
3. Add an approved corporate Git remote; inspect history for sensitive content before authorized push; configure protected branches and reviews.
4. Add Jenkins or existing CI/CD runner invoking the same scripts, with separate trusted deployment identities.
5. Add registry and digest-based promotion; move TEST/PROD to dedicated hosts as resources permit.
6. Validate each transition and preserve existing release records. No source rewrite or change to versioning is inherently required.

### Example release record additions

Record infrastructure profile, execution mechanism (manual scripts or Jenkins build ID), source repository identity (local or remote), artifact store and verified identity, host/environment IDs, approval and reviewer, migration state, test results and backup/rollback references. Preserve prior evidence when source, dependencies and relevant environment remain valid. Host or runner migration triggers targeted environment verification, not automatic repetition of all historical tests.

### Revision history

- 1.0: Initial enterprise example.
- 1.1: Added full/minimal profiles, optional Git server and Jenkins, single-VM and split-host alternatives, local Git backup, registry-free artifact promotion, shared script interface, isolation and incremental migration path.


[Return to reference index](README.md)
