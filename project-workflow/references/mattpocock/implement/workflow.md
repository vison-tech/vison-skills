# Implement

1. Read the requested ticket and linked spec, or identify the acceptance criteria in the request. Use the project index to find the entry point and relevant tests. Confirm a referenced blocker is resolved before starting the work that depends on it.
2. Implement the smallest complete behavior that meets the criteria. Read [tdd](../tdd/workflow.md) when the request calls for test-first development or a behavior test would catch an important regression. Use the project's established public interfaces and test seams.
3. Run targeted checks during implementation and the relevant project checks before handing off. Preserve the actual results, including any checks that could not run.
4. Hand the resulting diff and its acceptance criteria back to the project workflow for [code-review](../code-review/workflow.md). A working-tree diff is sufficient for review. Commit when the task authorizes it.
