# Release Deployment And Rollback

Build once, promote the same artifact. Publish immutable candidate and protected manifest containing source SHA, artifact identity, platform, dependencies and evidence. Without registry, save image archive, verify SHA-256 and loaded image ID; with registry, deploy by digest. Never promote test database or secrets.

Proposed scripts (not supplied executables): dev-start.sh, local-test.sh, release-build.sh, verify-release.sh, deploy.sh, health-check.sh, rollback.sh. Jenkins optionally calls these same scripts. Restrict production execution to authorized operator/service.

Deploy TEST, verify migration and health, record UAT against exact artifact. Require production approval, backup/restore readiness and schema-compatible rollback or forward repair. Acquire environment lock; inspect actual image/schema/health on retry; reconcile uncertain stages. Promote exact candidate, run safe smoke checks, monitor and record. Preserve failed attempts. Final tag and release notes link actual deployment; close backlog only under agreed criteria.

[Core protocol](../AGENT_DEVELOPMENT_PROTOCOL.md) · [Enterprise example](../ENTERPRISE_DEVELOPMENT_EXAMPLE.md) · [Index](../README.md)
