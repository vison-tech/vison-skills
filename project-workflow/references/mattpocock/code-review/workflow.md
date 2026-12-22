# Code Review

Review the relevant diff against the project's documented standards and the originating requirements. When delegation is available and in scope, give each axis to a separate reviewer with the same baseline and diff. Otherwise run both passes in the current session.

## Pin the comparison

Use the supplied baseline or the one implied by the task, such as the target branch of a PR or the working tree recorded before implementation. Ask for a baseline when the intended comparison is materially ambiguous. For a committed branch diff, use `git diff <fixed-point>...HEAD`. For work in progress, include relevant staged, unstaged, and new files. Keep pre-existing unrelated changes outside the review.

## Standards

Read the repository instructions and any applicable coding standards. Use the following code smells as review prompts where they affect correctness or maintainability. Apply the repository's conventions and skip checks already enforced by tooling.

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

When the change introduces or reshapes a module interface, also check it against [codebase-design](../codebase-design/workflow.md): depth, seam placement, and testability through the interface.

## Spec

Use the task, ticket, or spec the user supplied, including acceptance criteria agreed in the conversation. Look up linked issues or matching local specs when needed. Check for missing, incorrect, and out-of-scope behavior. If a spec is unavailable, review the behavior you can verify and state the limit on coverage.

## Findings

Verify findings against the current code. Report actionable findings with file locations and the affected behavior or written requirement. In a review-only request, report findings. When reviewing your own implementation, address findings in scope and rerun the affected checks.
