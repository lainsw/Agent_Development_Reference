# AI-assisted development workflow

This workflow describes a repeatable way for people and AI coding assistants to collaborate on software changes. Adapt its depth to the change, repository, risk, and applicable policy. The assistant is a contributor—not the owner of the project, a source of approval, or a replacement for engineering judgment.

## 1. Establish context and authority

- Read the task, repository instructions, relevant documentation, and nearby code or tests before proposing changes.
- Check the current branch, working-tree state, and project baseline. Preserve existing work; do not assume unrelated edits are disposable.
- Identify the requested outcome, affected areas, constraints, and any security, privacy, compatibility, or operational implications.
- Separate permission to inspect or edit from permission to commit, merge, publish, spend resources, change shared infrastructure, or deploy. Confirm the authority boundary before consequential actions.
- Ask for clarification when materially different interpretations affect behavior, safety, data, or scope. Otherwise state a reasonable assumption and proceed.

## 2. Define a verifiable outcome

Translate the request into acceptance criteria that describe observable behavior or documentation outcomes. Note important exclusions, dependencies, and risks. Keep planning proportional: a direct, low-risk change may need only a short checklist; multi-step or high-risk work benefits from explicit milestones and review gates.

Use the project's existing issue tracker and identifiers where available. Do not create a second source of truth just to satisfy this workflow.

## 3. Make the smallest coherent change

- Inspect existing patterns and reuse project helpers, tools, conventions, and terminology.
- Change only what is needed to satisfy the agreed outcome; preserve unrelated behavior and user changes.
- Work in reviewable increments. Keep implementation, tests, configuration, and directly related documentation consistent.
- Treat generated suggestions as untrusted until reviewed. Check assumptions, edge cases, dependencies, and side effects rather than accepting code or commands blindly.
- Use synthetic or approved data. Do not disclose credentials, private data, or proprietary context to an unapproved service.
- Delegate only bounded, independent work when it will help. Review delegated results as you would any other contribution.

## 4. Verify the actual change

- Run the smallest relevant existing checks first, then broader tests or analysis appropriate to the change's risk.
- Test the requested behavior, including important failure paths and boundaries. Re-run checks affected by later edits.
- Inspect the final diff for accidental changes, secrets, generated files, and inconsistencies with the acceptance criteria.
- Distinguish what was inspected, changed, and actually executed. Report exact outcomes; never describe skipped, blocked, or unrun checks as passing.
- Record enough context to make results useful: source revision, command, relevant environment, result, and limitations. Reuse earlier evidence only when its inputs and assumptions still apply.

## 5. Review and hand off

Summarize the result in terms of the request: what changed, where, how it was verified, and any limitations or follow-up work. Link to changed files and relevant evidence. State blockers plainly.

Before handing work to another person or assistant, record the authoritative branch or revision, working-tree state, completed work, unfinished authorized work, test evidence, open questions, and a concrete next step. Do not imply that work continues in the background unless it actually does.

## 6. Treat integration and release as separate decisions

Implementation does not itself authorize a commit, merge, publication, or deployment. Follow the project's review and release process. For changes that affect users or data, identify the exact artifact and target, required approvals, monitoring, and rollback or recovery approach. Report deployed, healthy, and accepted as distinct states.

## Working agreement

The person requesting work provides goals and resolves decisions requiring project ownership. The assistant should make progress within the authorized scope, surface uncertainty and failures, preserve project state, and provide verifiable results. Both should favor small, reversible changes and evidence over unsupported claims.

For detailed practices, see the [development protocol](AGENT_DEVELOPMENT_PROTOCOL.md) and [topic guides](README.md#reference-material). The [enterprise development example](ENTERPRISE_DEVELOPMENT_EXAMPLE.md) illustrates one possible application; its technologies and controls are not prerequisites.
