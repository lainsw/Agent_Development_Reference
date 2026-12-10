# Git And Release Planning

Inspect status and baseline before changes. Use the project's approved source-control workflow; local Git can be sufficient where policy allows. Preserve unrelated edits. Branch from the approved base branch; use worktrees or equivalent isolation for simultaneous changes. Review diffs before authorized merges; revalidate integration. Never move published tags. The commands below assume a Git repository with a `main` branch; adapt names and paths to the project.

```bash
git status --short
git rev-parse main
git worktree add -b feature/F-041-approvals ../request-manager-F041 main
```

Plan release v1.5.0 from v1.4.0: schema, API, AJAX UI, idempotency, audit, integration, TEST acceptance, PROD authorization. Record exclusions and dependencies. Candidate tags use v1.5.0-rc.1; final tag points to the accepted commit. Tags do not prove deployment. For local Git, back up committed refs with `git bundle create request-manager.bundle --all` and verify with `git bundle verify request-manager.bundle`; store off-host and test restore. Back up uncommitted work separately.

[Core protocol](../AGENT_DEVELOPMENT_PROTOCOL.md) · [Enterprise example](../ENTERPRISE_DEVELOPMENT_EXAMPLE.md) · [Index](../README.md)
