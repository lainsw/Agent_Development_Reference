# Build Test And Evidence

Run focused tests on the changed branch, then affected regression, integration, migration, security and concurrency checks as relevant. Use controlled fixtures and a test environment appropriate to production risk. Record source revision, dependencies, environment, commands, test IDs, results, exit codes, timestamps and artifact identity.

Reuse trustworthy evidence for unchanged inputs; do not repeat baseline tests or superseded audits just because an agent session changed. Invalidate evidence affected by source, dependency, configuration, test or environment changes. Mandatory corporate checks always apply. Never treat skipped or blocked as passed.

Example: evidence for unchanged schema tests may be reused at a later phase; after API changes, run new API tests and affected schema/integration tests. Record why any evidence is reused. Build a release candidate from the approved source and test the actual candidate before promotion.

[Core protocol](../AGENT_DEVELOPMENT_PROTOCOL.md) · [Enterprise example](../ENTERPRISE_DEVELOPMENT_EXAMPLE.md) · [Index](../README.md)
