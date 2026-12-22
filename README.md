# MySkill

这套合集把 Matt Pocock 的开发阶段接到 `project-memory` 上。在这个仓库打开 Codex 或 Claude Code 的新会话，直接说你要完成什么。项目入口会让 agent 读取共享记忆，根据目标和已有产物选择阶段，并在阶段完成后继续判断。

| 你可以直接说 | Agent 从哪里开始 |
| --- | --- |
| 「帮我把订单导出的行为想清楚」 | `grill-with-docs` 查代码和领域文档，只问影响行为的未决问题。 |
| 「把已谈妥的方案写成规格，再拆成可验收工单」 | `to-spec` → `to-tickets`，复用已经有的规格和工单。 |
| 「实现 #42，跑相关测试并审查这次改动」 | 读取工单 → `implement` → 需要时用 `tdd` → `code-review` → 写回项目记忆。 |
| 「修一下导出时偶发的空文件」 | `diagnosing-bugs` 建立复现信号，修复并验证回归。 |
| 「只审查这个分支」 | `code-review` 对照项目规范与原始需求，输出发现。 |

用 [项目入口](AGENTS.md) 和 [Claude Code 入口](CLAUDE.md) 接入。[阶段选择](project-workflow/SKILL.md) 根据当前任务、规格、工单、diff 和验证结果选技能。[项目记忆](project-memory/SKILL.md) 维护 `.memory/project-memory.md` 和 `.memory/project-index.md`。记忆只留在本机，不进 Git。并行时各 agent 在自己的 worktree 里改代码，从集成目录读取同一份记忆，集成者在整体验证后统一写回。

skill 本身由 skillshare 统一安装到各个 agent，不复制进项目。新项目只要在 git 仓库里打开 agent，说「初始化这个项目」，或者直接开始一个开发任务，`project-memory` 会按 [仓库初始化](project-memory/references/bootstrap.md) 自动生成入口文件和记忆：

- `AGENTS.md`：写入带 `project-workflow:start` / `project-workflow:end` 标记的通用入口段，让 agent 使用已安装的 `project-workflow` 和 `project-memory`。已有 `AGENTS.md` 时只在末尾追加这一段，不动原内容。
- `CLAUDE.md`：只含 `@AGENTS.md`，让 Claude Code 读到同一份规则。已有 `CLAUDE.md` 时只在首行补上这一行。
- `.memory/project-memory.md` 和 `.memory/project-index.md`：没有时立即创建，空项目的索引标为未覆盖。已经有时按当前仓库更新：核对已有条目，修正或删掉过时的事实和路径，补上还没收录的模块，更新覆盖范围和日期，仍然有效的决定和笔记保留。记忆路径会写进本地的 `.git/info/exclude`，不改动任何受版本管理的文件；如果记忆已经被 Git 跟踪，会用 `git rm -r --cached` 取消跟踪，文件留在磁盘上。

初始化可以重复执行：入口文件已经齐全时不再改动，记忆和索引每次都会按当前仓库更新。它不会提交、推送或修改 `.gitignore`。`AGENTS.md` 和 `CLAUDE.md` 应该提交，记忆文件永远不提交。Claude Code 自带的 `/init` 是另一回事，它只生成 Claude 专用的 `CLAUDE.md`，这里不要用它。工作流在 agent 会话内运行。跨会话接手时，提供工单号或规格路径。

工单沿用项目已有设置。没有设置时，多阶段任务用 `.scratch/<feature>/spec.md` 和 `.scratch/<feature>/issues/` 保存本地规格和工单。对外发布以及 Git 提交按任务授权执行。

本地阶段指南改编自 [Matt Pocock 的 skills](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb)，固定提交为 `6634aff3416b6cd9cc6ac825ab68349096ff35eb`。阶段选择参考上游的 `ask-matt`，各阶段去掉了对特定平台的技能调用依赖。上游 [MIT 许可证](project-workflow/references/mattpocock/LICENSE) 随合集保留。
