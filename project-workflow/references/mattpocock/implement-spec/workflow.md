# Implement Spec

Read the spec and its tickets. Resolve the dependency references and distinguish completed work, open work with satisfied dependencies, and blocked work. Use verified tracker state, accepted changes, or checks as evidence of completion. If the remaining dependency graph has a cycle or a missing prerequisite, report the affected tickets and continue any independent work in scope.

## Work from the ready tickets

- Use [implement](../implement/workflow.md) for each ticket whose dependencies are satisfied. In a single-agent run, take one ready ticket at a time and re-evaluate the remaining tickets after verifying each result.
- When working in parallel, the integrator gives each worker a ready ticket, its acceptance criteria, the baseline commit, and links to the spec and applicable ADRs, plus the absolute paths of the memory and index in the integration checkout, which worktrees do not contain. Use a separate worktree for each writer. Workers return the change or commit, actual verification results, blockers, and any durable findings.
- Verify and integrate each result before treating its dependent tickets as ready. Preserve unrelated working-tree changes. Keep ticket status in the configured tracker or local ticket file when authorized.

## Verify the combined result

Run the relevant checks on the combined diff and apply [code-review](../code-review/workflow.md) against the original spec and repository standards. Fix in-scope findings and rerun affected checks. The integrator re-reads and updates shared project memory and the index on the integration checkout. Apply [pr](../pr/workflow.md) when a PR is in scope.
