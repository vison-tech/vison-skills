---
name: project-workflow
description: Initialize a repository for shared agent work and route repository feature work, bug fixes, and reviews through the relevant Matt Pocock engineering skills using shared project memory, existing specs, tickets, diffs, and verification to start or resume at the right phase.
---

# Project Workflow

## Start or resume

1. Read [Project Memory](../project-memory/SKILL.md) or the installed `project-memory` skill. Load the project's shared memory and use its index to find the relevant code, tests, and decisions. When the companion skill is unavailable, read `.memory/project-memory.md` and consult `.memory/project-index.md` directly when present. If the repository has no shared entry block in `AGENTS.md` or no memory yet, run the companion's repository bootstrap first; never copy skill directories into the repository.
2. Identify the requested deliverable and any boundary the user set, such as design only, implement a named ticket, or review an existing diff. Read the relevant artifacts in the current checkout or tracker. An artifact counts as complete only if it matches the current task and its contents or verification support that conclusion.
3. Start with the first applicable unfinished phase below. Read its linked guide and any dependencies it calls for. After it completes, follow the next step within the request. Carry forward completed phases and revisit one when new evidence invalidates its output.

## Choose the phase

The table lists entry points, not a priority order. Match the deliverable to a row, then begin at the earliest of its prerequisites that is still unfinished: unresolved requirements before a spec, a spec before tickets, tickets before implementation, and implementation before review or a PR.

| Current task and evidence | Read and apply | Next step within scope |
| --- | --- | --- |
| Write or publish a PR for an existing change | [pr](references/mattpocock/pr/workflow.md) | Use the verified diff and evidence to prepare the body. Publish when authorized. |
| Review an existing change | [code-review](references/mattpocock/code-review/workflow.md) | Compare standards and spec. In a review-only task, report findings. |
| Investigate or fix a reported bug, regression, or performance problem | [diagnosing-bugs](references/mattpocock/diagnosing-bugs/workflow.md) | Obtain a useful failure signal, verify the cause, and fix and verify it if requested. Review changes if any. |
| An unresolved requirement materially changes the requested behavior or design | [grill-with-docs](references/mattpocock/grill-with-docs/workflow.md) | Resolve the blocking decision. Reuse the outcome when synthesizing a spec or implementing. |
| Scope and outcomes are settled, and a required spec is missing or stale | [to-spec](references/mattpocock/to-spec/workflow.md) | Draft or update the spec. Continue to tickets if the scope calls for them. |
| An agreed plan or spec needs tickets, and the needed tickets are missing or stale | [to-tickets](references/mattpocock/to-tickets/workflow.md) | Reuse matching tickets and resolve real dependencies. |
| Implement a whole spec with multiple related tickets | [implement-spec](references/mattpocock/implement-spec/workflow.md) | Work only on unblocked tickets and verify the integrated result. |
| Implement a ready ticket or a clear, self-contained change | [implement](references/mattpocock/implement/workflow.md) | Use [tdd](references/mattpocock/tdd/workflow.md) when test-first is requested or useful for a behavior change. Run relevant checks, then review the resulting diff. |

For a request with multiple deliverables, start with the earliest unfinished prerequisite. A spec is required when requested or when the build needs a durable agreement across sessions. After implementation or a fix, review the resulting diff, address findings in scope, and rerun affected checks. If the request includes a PR, then apply the PR guide. End once the requested deliverable is verified or an indispensable decision is pending. A spec-only request ends once the spec is ready. A ready ticket with known behavior can go straight to implementation.

## Artifacts and handoff

- Use the repository's existing tracker and domain documentation conventions. Read `docs/agents/issue-tracker.md` and `docs/agents/domain.md` if present. Without a tracker, use local Markdown when a spec or tickets are useful. Work with `.scratch/<feature>/spec.md` and one file per ticket in `.scratch/<feature>/issues/`. Publishing, committing, and opening a PR follow the task's authorization.
- Use the current ticket or spec for acceptance criteria and progress, `GLOSSARY.md` for domain terms, and ADRs for durable design decisions. Link to those sources from memory when a future session needs them.
- In parallel work, pass each agent the ticket, baseline commit, the absolute paths of the memory and index in the integration checkout (memory is untracked, so worktrees do not contain it), and relevant decisions. The receiving agent uses its own checkout for code and reads memory from those paths without writing it. Ensure linked artifacts are present at that revision or include them in the handoff. Workers return the change or commit, observed checks, remaining blockers, and proposed durable findings.
- When the task permits repository edits, the single executor or the integrator after combined verification updates the shared memory and affected index entries. Re-read the files on the target checkout before writing. Apply the companion skill's update rules, or add only verified, durable facts to the existing files when the companion is unavailable. For read-only work, include durable findings in the report.
