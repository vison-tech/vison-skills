# Project Index

Updated: 2026-12-22
Coverage: Repository entries, shared memory, and the workflow bundle inspected. Skillshare internals remain unmapped.

## Module map
| Area | Responsibility | Entry paths / key symbols | Related tests / configuration |
| --- | --- | --- | --- |
| Project memory | Cross-session context, code lookup, and verified writeback | project-memory/SKILL.md, project-memory/references/bootstrap.md | project-memory/agents/agent.yaml |
| Project workflow | Select and advance engineering phases from repository evidence | AGENTS.md, CLAUDE.md, project-workflow/SKILL.md | project-workflow/agents/openai.yaml |
| Stage guides | Matt Pocock's adapted engineering guides and supporting references | project-workflow/references/mattpocock/ | README.md, project-workflow/references/mattpocock/LICENSE |
| Skillshare | Upstream skillshare CLI guidance, installed from runkids/skillshare | skillshare/SKILL.md, skillshare/references/ | .metadata.json (upstream commit and file hashes) |

## Task and bug lookup
| Feature / symptom / search terms | Implementation paths / symbols | Related flow / tests | Findings / verification |
| --- | --- | --- | --- |
| Memory initialization, lookup, and handoff | project-memory/SKILL.md | Memory location, index initialization, and update rules | Read before choosing a phase and update verified facts after work. The integrator owns shared writeback during parallel work. |
| New project initialization, entry files, AGENTS.md / CLAUDE.md generation | project-memory/SKILL.md (Bootstrap a repository), project-memory/references/bootstrap.md | Entry block markers `project-workflow:start` / `project-workflow:end` | Repeatable; entry files are appended to without rewriting, and existing memory and index are refreshed in place rather than skipped. Added 2026-12-22. |
| Phase selection, ready ticket, bug, review, and resume | project-workflow/SKILL.md | AGENTS.md, CLAUDE.md, linked stage guides | Resolve local guides without a plugin dependency. Codex prompt input and guide links checked on 2026-12-22. |
