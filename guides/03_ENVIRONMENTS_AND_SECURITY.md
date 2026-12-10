# Environments and security

Choose environments and controls appropriate to the change and its impact. Keep development and tests separate from live systems where feasible; make any shared-environment risks explicit and approved.

- Use least-privilege accounts and separate credentials for development, testing, and production.
- Do not give an AI assistant access to production secrets, live data, or privileged infrastructure unless explicitly approved and technically necessary.
- Use synthetic or approved, minimized data in development and tests. Protect logs, prompts, outputs, and artifacts from accidental disclosure.
- Scope network, filesystem, and tool access to the task. Review commands that modify shared state, delete data, or contact external services before running them.
- Keep dependencies and build inputs identifiable; use the project's approved vulnerability and license checks.
- Define backups, recovery, monitoring, and rollback before changes that can affect persistent data or service availability.
- Record residual risks and seek authorization when required safeguards cannot be met. Never treat a container, branch, or environment name alone as a security boundary.

Follow organizational policy for AI service approval, data retention, and external processing. A local client does not necessarily mean model inference is local; confirm the actual service and data-handling terms.

The [enterprise development example](../ENTERPRISE_DEVELOPMENT_EXAMPLE.md) provides one concrete environment layout. Its Flask, Docker, and infrastructure choices are illustrative, not requirements.

[Core protocol](../AGENT_DEVELOPMENT_PROTOCOL.md) · [Workflow](../AI_ASSISTED_DEVELOPMENT_WORKFLOW.md) · [Index](../README.md)
