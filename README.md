# Personal Agent Toolkit

本机常用 Agent Skills 的归档。每份 Skill 保留 `SKILL.md`、资源、脚本和 Agent 元数据。完整的仓库目录和上游来源见 [Skill 清单](INVENTORY.md)。

| 模式 | 仓库内的文件 | 常用安装位置 |
| --- | --- | --- |
| Codex | [`codex/.agents/skills`](codex/.agents/skills)、[`codex/.codex/skills`](codex/.codex/skills) | `~/.agents/skills/` 或项目的 `.agents/skills/` |
| Claude Code | [Claude Code 清单](INVENTORY.md#claude-code)、[`claude-code/collections`](claude-code/collections) | `~/.claude/skills/` 或项目的 `.claude/skills/` |
| 其他 Agent | [`other-agents/`](other-agents) 和清单中对应的 Agent 小节 | 沿用下表中各 Agent 的本机目录 |

Codex 和 Claude Code 的安装路径见 [OpenAI 文档](https://developers.openai.com/api/reference/cli)和 [Claude Code 文档](https://code.claude.com/docs/en/skills)。

| 其他 Agent | 本机目录 |
| --- | --- |
| OpenClaw | `~/.openclaw/skills/` |
| TRAE | 使用中的 `.trae/skills/` |
| TRAE CN | `~/.trae-cn/skills/` |
| CodeBuddy | `~/.codebuddy/skills/` 或项目的 `.codebuddy/skills/` |

## 恢复 Skill

1. 在 [Skill 清单](INVENTORY.md) 中找到对应 Agent 和 Skill。
2. 将链接所指的整个 Skill 目录复制到该 Agent 的安装目录。共享条目的链接指向统一存放的位置，新机器可直接复制目录。同名条目有多个版本时，先选所需版本。
3. 重开 Agent 会话。若 Skill 依赖插件、MCP 服务或命令行工具，按该 Skill 的说明安装对应依赖。

`collections/` 存放数学建模套件、设计 Skill 源码和本地下载包。数学建模的 Skill 有项目级依赖，配套文档及模板见 [MathModeling-skills 上游仓库](https://github.com/zhnnky329/MathModeling-skills)。

仓库包含可公开归档的 Skill 文件。应用内置文件、发行缓存和含本机路径的全盘清单保留在本机，个人会话、运行历史及认证文件也保留在本机。
