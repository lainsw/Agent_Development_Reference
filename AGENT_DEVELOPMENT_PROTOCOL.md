# Agent-independent software development and release protocol

Version 1.1 — Proposed reusable standard

## 1. Authority and scope

Apply this protocol to human and AI contributors regardless of agent, language, platform or repository host. Project-specific instructions and organizational security, change-management and deployment policies take precedence. Record conflicts and obtain clarification before consequential action. Never infer permission to merge, publish, push, deploy, delete data or alter production from permission to implement. Continue dependent authorized tasks without unnecessary confirmation; stop at authorization boundaries, material ambiguity or unsafe conditions.

## 2. Core engineering principles

- Idempotency: repeatable imports, installers, migrations, jobs and deployment operations must not introduce unintended duplicate effects. Use durable operation identifiers, uniqueness constraints and appropriate transaction boundaries.
- Resumability: persist progress and recover from the last verified checkpoint; distinguish complete, incomplete and uncertain operations.
- Atomicity and durability: use transactions or documented compensating actions where feasible; verify committed state after interruption.
- Evidence-based incremental verification: inherit valid test evidence rather than repeating historical work simply because the agent or session changed.
- Traceability: connect requirements, backlog items, commits, tests, artifacts, approvals and deployments.
- Security: least privilege, synthetic test data, secret isolation, dependency review and no unauthorized production access.
- Truthfulness: distinguish proposed, implemented, executed, passed, failed, skipped, blocked and accepted. Never fabricate results.

## 3. Project records

Maintain equivalent records in repository Markdown, issue trackers or approved systems. Avoid competing sources of truth. AGENTS.md is a concise entry point; agent-specific files such as CLAUDE.md may reference this protocol. Keep README, specification, architecture/decision records, backlog, release plan, acceptance register, test evidence, release history, deployment runbook and development handoff current. Store sensitive evidence in approved restricted storage, with references in the repository. Preserve historical records; append corrections rather than silently rewriting history.

## 4. Specification and backlog

Assign stable identifiers to requirements, features, bugs, enhancements, technical debt and acceptance tests. Record problem, desired outcome, scope exclusions, priority, dependencies, acceptance criteria, owner, target release, status and evidence links. Specify functional and nonfunctional requirements, security, data handling, interfaces, migrations, failure behavior and operational constraints. Reproduce defects where practical; add regression tests. Do not silently close, renumber or drop outstanding items. Distinguish implementation complete from accepted and deployed.

## 5. Release planning and phasing

Define baseline commit/tag, target version, selected items, dependencies, phases, test strategy, migration and rollback strategy, and explicit exclusions. Prefer small independently verifiable increments. Identify authorization gates for implementation, merge, release and production deployment. Record scope changes and deferred items. A development checkpoint is not an operational release. Do not start unselected phases.

## 6. Recovery and inherited evidence

Recover only the authoritative baseline and required dependencies. Verify commit/tree identity or archive checksum and manifest as applicable; inspect working tree status and environment compatibility. Confirm test evidence identifies the tested source/artifact, dependency versions, relevant environment/configuration, commands, scope, outcomes and known limitations. Accept prior results when those identities and assumptions remain valid and evidence is trustworthy. Do not repeat historical lineage audits or baseline tests solely because a session changed. If evidence is absent, inconsistent, stale for a time-sensitive control, or affected by changes, run the necessary verification and record why. Never equate archive integrity with functional correctness. Mandatory organizational or regulatory gates still apply.

## 7. Git and branch management

Inspect status, current branch, remotes and baseline before changes. Preserve unrelated user edits; never reset, clean, force-push or rewrite shared history without explicit authorization. Use a protected main branch where server enforcement exists, or documented local review and merge gates otherwise, and short-lived feature/<id>-<slug>, fix/<id>-<slug> or release/<version> branches as appropriate. Branch from the approved baseline. Use focused commits referencing backlog IDs; review diffs and exclude secrets, private data, generated artifacts and local configuration. Pin dependencies and commit lockfiles where applicable. Use pull requests where available and required reviews/checks in all profiles. Revalidate the actual merge result when integration changes invalidate branch evidence. Do not create remote repositories or push without authorization or standing policy.

## 8. Implementation and build

Inspect relevant code and tests before editing. Implement the smallest coherent change satisfying acceptance criteria; preserve unrelated behavior. Add tests and update documentation, migrations and configuration together. Make migrations repeat-safe where appropriate and test recovery/rollback or forward repair. Use reproducible builds and capture toolchain, dependency and configuration identity. Build from the intended clean committed tree for release; record artifact digest and source commit. Do not embed credentials or production data.

## 9. Testing and evidence

Run targeted feature/bug tests, then risk-appropriate integration and cumulative regression tests on the changed branch. Include negative cases, boundaries, concurrency, retry/idempotency, security and migration tests where relevant. Use isolated synthetic fixtures. Record command, timestamp, commit/tree, environment, dependency/configuration identity, test IDs, counts, exit status, logs and skipped/blocked reasons. A failed build or blocked test is not a pass. Do not weaken tests to obtain green results. Reuse unaffected evidence only when its validity is justified; rerun affected tests after changes and full suites when policy or risk requires. Distinguish automated verification from user acceptance. Record any exceptions with explicit approval.

## 10. Release candidate and testing deployment

Reconcile selected items and acceptance criteria; inspect diff, build and test results, security checks, migration plan and release notes. Produce immutable versioned candidate artifacts with checksums, source identity and dependency provenance. Store and verify retrievability in approved durable storage. Deploy the exact candidate to a testing/staging environment using controlled configuration and secrets. Run environment-specific smoke, integration, migration and user acceptance checks. Record actual deployment and acceptance outcomes. If code or artifact changes, create a new candidate and invalidate affected evidence. Do not rebuild a different binary for production when artifact promotion is feasible.

## 11. Production deployment

Require explicit approval or documented standing release authority, passing required gates, verified artifact identity, target environment, backup/restore readiness, rollback or forward-repair plan, monitoring and responsible owner. Promote the tested artifact, not an unverified rebuild. Execute controlled deployment, verify migrations and health, run production-safe smoke checks, monitor and record outcome. Stop or roll back according to documented thresholds. Do not run destructive tests or expose production secrets. Record actual production version and artifact digest; distinguish deployed from healthy and accepted.

## 12. Versioning and closure

Use project-approved versioning (Semantic Versioning when suitable). Candidate tags may use vX.Y.Z-rc.N; final release tags identify the exact approved source commit. Use annotated/signed tags when policy requires; never move published tags. Record deployment separately from source tags, including environment, artifact digest, time and outcome. Link release notes, changes, tests, approvals, known issues and rollback instructions. Reconcile backlog: close only items meeting the agreed closure criteria; retain deferred and failed items. Preserve acceptance comments and historical results. A failed deployment must remain visible even if a later deployment succeeds.

## 13. Session handoff and reporting

At a safe checkpoint, record authoritative commit/branch or artifact digest and location, working-tree state, completed and authorized unfinished tasks, outstanding backlog, test evidence and limitations, dependencies, exact next commands and authorization boundaries. Verify durable storage/retrieval when transferring artifacts. Keep detailed logs in project records and conversational reports concise. If execution is blocked, state the blocker, actual work completed and next recovery step. Do not promise background work or claim unexecuted actions. Offer a bounded next-task selection where useful; do not interrupt already-authorized dependent work just to present choices.

## 14. Minimum release gate checklist

- [ ] Scope and baseline approved; backlog reconciled.
- [ ] Branch changes reviewed; required tests and security checks passed or approved exceptions recorded.
- [ ] Candidate artifact immutable, identified, retrievable and linked to source.
- [ ] Testing deployment and acceptance recorded.
- [ ] Production approval, backup and rollback/repair readiness confirmed.
- [ ] Exact candidate promoted; health checks and monitoring recorded.
- [ ] Version tag, release notes, deployment record and handoff updated.

## 15. Example evidence reuse decision

A new agent receives a checkpoint with matching SHA-256, a verified manifest and a recorded passing regression suite for that source and relevant environment. Accept that baseline evidence; do not rerun the suite before implementing solely to prove the previous agent worked. Implement the authorized feature, run targeted and appropriate cumulative regression tests, and record a new checkpoint. If dependency versions, configuration, source or environment differ materially, revalidate affected assumptions. A production deployment still requires its own environment-specific checks and approval.

## 16. Infrastructure-independent execution

Git may be local-only; a remote Git server, CI/CD orchestrator and artifact registry are optional unless organizational policy requires them. Use the same version-controlled build, test, packaging, verification and deployment scripts locally or through an approved CI/CD system. Retain equivalent release gates and evidence regardless of tooling. A local repository needs verified off-host backups and documented review/merge authorization; local conventions do not equal server-enforced protection. Use immutable artifacts with trusted manifests, checksums and verified runtime identity when a registry is unavailable.

Separate logical DEV, local branch test, TEST and PROD environments. Prefer separate development and runtime hosts, and separate TEST and PROD hosts where feasible. Shared-host deployments require explicit risk acceptance, independent identities, credentials, networks, volumes, resource controls, restricted deployment execution and off-host recovery. A shared privileged container daemon defeats isolation; do not grant development agents production daemon access. If required isolation or independent approval cannot be established, block production deployment.

Deployment scripts must be repeat-safe and resumable: persist stage outcomes, lock the target, verify actual artifact/schema/health state before retry, reconcile uncertain operations and preserve failed attempts. Do not skip mandatory checks or approvals. Keep production authorization independent of the development agent. Promote the same verified artifact, never test data.

Revision 1.1 adds infrastructure-independent execution and local-only Git alternatives; see [the enterprise development example](ENTERPRISE_DEVELOPMENT_EXAMPLE.md) for illustrative profiles.


[Return to reference index](README.md)
