# MySkill

这套合集把 Matt Pocock 的开发阶段接到 `project-memory` 上。在这个仓库打开 Codex 或 Claude Code 的新会话，直接说你要完成什么。项目入口会让 agent 读取共享记忆，根据目标和已有产物选择阶段，并在阶段完成后继续判断。

| 你可以直接说 | Agent 从哪里开始 |
| --- | --- |
| 「帮我把订单导出的行为想清楚」 | `grill-with-docs` 查代码和领域文档，只问影响行为的未决问题。 |
| 「把已谈妥的方案写成规格，再拆成可验收工单」 | `to-spec` → `to-tickets`，复用已经有的规格和工单。 |
| 「实现 #42，跑相关测试并审查这次改动」 | 读取工单 → `implement` → 需要时用 `tdd` → `code-review` → 写回项目记忆。 |
| 「修一下导出时偶发的空文件」 | `diagnosing-bugs` 建立复现信号，修复并验证回归。 |
| 「只审查这个分支」 | `code-review` 对照项目规范与原始需求，输出发现。 |

用 [项目入口](AGENTS.md) 和 [Claude Code 入口](CLAUDE.md) 接入。[阶段选择](project-workflow/SKILL.md) 根据当前任务、规格、工单、diff 和验证结果选技能。[项目记忆](project-memory/SKILL.md) 维护 `.memory/project-memory.md` 和 `.memory/project-index.md`。并行时各 agent 在自己的 worktree 读取同一基线，集成者在整体验证后统一写回。

迁到别的仓库时，把 `project-workflow/` 和 `project-memory/` 复制到仓库根目录，再把本仓库 `AGENTS.md` 的工作流段落合入目标仓库的项目指令。Claude Code 可在目标仓库的 `CLAUDE.md` 引用 `@AGENTS.md`。工作流在 agent 会话内运行。跨会话接手时，提供工单号或规格路径。

工单沿用项目已有设置。没有设置时，多阶段任务用 `.scratch/<feature>/spec.md` 和 `.scratch/<feature>/issues/` 保存本地规格和工单。对外发布以及 Git 提交按任务授权执行。

本地阶段指南改编自 [Matt Pocock 的 skills](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb)，固定提交为 `6634aff3416b6cd9cc6ac825ab68349096ff35eb`。阶段选择参考上游的 `ask-matt`，各阶段去掉了对特定平台的技能调用依赖。上游 [MIT 许可证](project-workflow/references/mattpocock/LICENSE) 随合集保留。
