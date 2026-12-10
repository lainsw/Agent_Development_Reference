# AI-assisted development procedures

A practical, tool- and language-independent reference for working with AI coding assistants across the software development lifecycle. It covers how to frame work, collaborate safely, make and verify changes, and hand work off. It is guidance to adapt to a project, not a prescribed toolchain or a substitute for organizational policy.

## Start here

1. Read the [AI-assisted development workflow](AI_ASSISTED_DEVELOPMENT_WORKFLOW.md) for the end-to-end procedure.
2. Use the [development protocol](AGENT_DEVELOPMENT_PROTOCOL.md) for traceability, verification, release controls, and recovery.
3. Adapt the [startup](templates/AGENT_STARTUP.md) and [handoff](templates/DEVELOPMENT_HANDOFF.md) templates to your project.

## Reference material

### Topic guides

- [Specification and backlog](guides/01_SPECIFICATION_AND_BACKLOG.md)
- [Git and release planning](guides/02_GIT_AND_RELEASE_PLANNING.md)
- [Environments and security](guides/03_ENVIRONMENTS_AND_SECURITY.md)
- [Build, test, and evidence](guides/04_BUILD_TEST_AND_EVIDENCE.md)
- [Release, deployment, and rollback](guides/05_RELEASE_DEPLOYMENT_AND_ROLLBACK.md)
- [Session recovery and agent authority](guides/06_SESSION_RECOVERY_AND_AGENT_AUTHORITY.md)
- [Optional Jenkins CI/CD](guides/07_JENKINS_OPTIONAL_CI_CD.md)

The topic guides provide supporting procedures; technology-specific details are examples, not requirements.

### Worked example

- [Enterprise development example](ENTERPRISE_DEVELOPMENT_EXAMPLE.md) — one illustrative application and infrastructure profile. Its stack, roles, and release gates are not universal defaults.

### Templates

- [Agent startup](templates/AGENT_STARTUP.md)
- [Development handoff](templates/DEVELOPMENT_HANDOFF.md)
- [Release record](templates/RELEASE_RECORD.md)

### Historical editions

- [Protocol v1.0](history/AGENT_DEVELOPMENT_PROTOCOL_v1.0.md)
- [Enterprise example v1.0](history/ENTERPRISE_DEVELOPMENT_EXAMPLE_v1.0.md)

## Scope and adaptation

Use the lightest process that adequately manages the task's risk. A small documentation fix does not need a release plan; a production-impacting change may need formal review, testing, approval, and rollback preparation. Follow the repository's existing conventions and applicable security, privacy, accessibility, licensing, and change-management policies. Resolve conflicts in favor of those policies.

This repository contains documentation and templates only. It does not provide executable deployment scripts, certify a particular AI service, or authorize changes to any project or environment.
