# Repository Bootstrap

Generate the entry files and shared memory that let every agent in a
repository follow the same workflow. The skills themselves stay in the user's
skill manager (for example skillshare); never copy skill directories into the
repository.

## When to run

- The user asks to initialize, set up, or onboard the project.
- A relevant engineering task starts in a version-controlled repository and the
  entry block below is missing from `AGENTS.md`, or `.memory/` is missing.

Skip it for one-off questions, outside version control unless the user asked,
and in a repository whose existing instructions forbid generated agent files.
Do not create the entry files in the skill source repository itself when it
already links the skills by relative path.

## Steps

The bootstrap can be run repeatedly. Entry files are created or patched only
where the block or import is missing; memory and index files are always
refreshed against the current repository.

1. **`AGENTS.md`** (shared by Codex and most agents)
   - Missing: create it with the entry block.
   - Present without the `project-workflow:start` marker: append the entry
     block at the end. Keep the existing content unchanged.
   - Present with the markers: replace only the text between them when it is
     older than the block below.
2. **`CLAUDE.md`** (Claude Code reads only this file)
   - Missing: create it containing the single line `@AGENTS.md`.
   - Present without an `@AGENTS.md` line: add `@AGENTS.md` as the first line.
     Keep the existing content unchanged.
3. **Memory and index**
   - Missing: create `.memory/project-memory.md` and
     `.memory/project-index.md` immediately using the structures in the skill.
     For a new or empty repository, record the stated goal and stack in
     "Current state", and mark every area of the index as unmapped. Do not
     invent modules.
   - Present: update them in place instead of skipping. Verify existing entries
     against the working tree, configuration, and recent history; correct or
     remove stale facts and paths; add modules and entry points that are not yet
     mapped; adjust the `Coverage` line; and set `Updated` to today. Keep
     still-valid decisions, findings, and user-written notes, and follow the
     update rules in the skill rather than rewriting the files wholesale.
   - Add the memory-to-index link when it is missing.
   - Keep memory out of Git as described in the skill: add the memory paths to
     `.git/info/exclude` when they are not ignored yet, and untrack them with
     `git rm -r --cached` when they are already tracked.
4. **Report** which files were created or changed, and whether memory had to be
   untracked. Do not commit, push, or edit `.gitignore` unless the user asks.
   `AGENTS.md` and `CLAUDE.md` are meant to be committed; memory never is.

## Entry block

Copy this verbatim, including the markers:

```markdown
<!-- project-workflow:start -->
## Agent workflow

For feature development, technical planning, bug fixes, and code review, use the installed `project-workflow` skill before choosing a phase, and the installed `project-memory` skill to load and update shared context. These skills are managed outside this repository; do not copy them in. Start from the user's requested outcome and the work already completed, and follow the workflow into each applicable phase without asking the user to name a skill.

At the start of a session, read `.memory/project-memory.md` and consult `.memory/project-index.md` before planning or changing code. When resuming a task or working from a handoff, use the same workflow and memory in the current checkout. If the skills are not installed, follow this file and the memory files directly.
<!-- project-workflow:end -->
```
