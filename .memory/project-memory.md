# Project Memory

Updated: 2026-12-22

## Current state
- Codex and Claude Code enter the repository workflow through [AGENTS.md](../AGENTS.md) and [CLAUDE.md](../CLAUDE.md). The [workflow](../project-workflow/SKILL.md) selects a phase from the task, artifacts, and verified state.
- New repositories are bootstrapped by `project-memory` ([bootstrap guide](../project-memory/references/bootstrap.md)): it generates a marked entry block in `AGENTS.md`, a `CLAUDE.md` that imports it, and `.memory/`. Skills are never copied into target repositories.
- The local Matt Pocock guides are based on upstream commit `6634aff3416b6cd9cc6ac825ab68349096ff35eb`. See the [usage and upstream notes](../README.md).

## Architecture and conventions
- This repository stores reusable skills in named directories containing SKILL.md and optional agents metadata.
- Project index: [Project Index](project-index.md).

## Decisions
- Keep project status in memory and implementation lookup in the index. In parallel work, each worker reports verified findings and the integrator writes the shared files after combined verification.
- Skills are installed by skillshare; target repositories reference them by name through the generated `AGENTS.md` entry block instead of bundling copies — 2026-12-22.
- Use the repository's existing tracker. When one is absent and artifacts are needed, use `.scratch/<feature>/` for the spec and tickets.

- Codex reads user skills from `~/.agents/skills`, which skillshare's `universal` target manages, so Codex needs no separate `codex` target (doctor flags a duplicate route). `~/.codex/skills` holds only Codex's `.system` skills; cc-switch no longer manages skills — 2026-12-22.

## Commands and verification
- The bundled `quick_validate.py` passed for both skills with cached PyYAML on the module search path. Relative workflow links and the diagnosis template's Bash syntax passed checks.
- `codex debug prompt-input` confirmed the repository entry is included in Codex context. The Claude import path resolves.

## Blockers and risks
- Local skills are managed by skillshare: its source `~/.config/skillshare/skills` is a clone of this repository's GitHub remote, so commit and push here, then `skillshare pull` to update the source and every target. The repository workflow loads its bundled guides by relative path.

## Next steps
- Observe phase selection and handoffs in subsequent engineering tasks.
