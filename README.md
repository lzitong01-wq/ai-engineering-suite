# AI 工程协作套件（ai-engineering-suite）

> 作者：勿忘心安（GitHub: [lzitong01-wq](https://github.com/lzitong01-wq)）

把三个技能打包成一套「AI 怎么干活」的规矩，装一次就能按语义联动：

| 用户说的话 | 调用的子技能 | 参考文件 |
| --- | --- | --- |
| 改一下 / 修复 / 优化 / 同步 / 提交 / 推送 / 做完了吗 | 交付闭环 | `references/delivery-loop.md` |
| 是不是我想错了 / 给我几个选择 / 靠不靠谱 / 想长远点 / 复盘一下 / 去 AI 味 | 指挥话术（18 条） | `references/command-kit.md` |
| 按规则来 / 老规矩 / 先确认再动手 / 最小改动 / 验收标准 | 工程基线 | `references/engineering-baseline.md` |

默认联动顺序：先用**工程基线**校准目标，再用**指挥话术**按用户意图调整，最后用**交付闭环**完成验证、自检、同步与推送汇报。三个子技能也可单独调用。

## 怎么用

安装到你的 Agent Skills 目录，**目录名必须是 `ai-engineering-suite`**：

| 平台 | 路径 |
| --- | --- |
| WorkBuddy | `~/.workbuddy/skills/ai-engineering-suite/` |
| Claude Code | `~/.claude/skills/ai-engineering-suite/` |
| Codex | `~/.agents/skills/ai-engineering-suite/` |

```bash
git clone https://github.com/lzitong01-wq/ai-engineering-suite.git
cp -r ai-engineering-suite ~/.workbuddy/skills/
```

安装后**重开会话**让技能描述生效。之后照常说话即可，例如「改一下这个项目并按老规矩交付」。

## 文件

- `SKILL.md` — 总纲与联动规则
- `references/` — 三个子技能全文（离线可用）
- `README.md` — 本说明
- `LICENSE` — MIT 开源声明

三个子技能的独立仓库：[auto-sync-push](https://github.com/lzitong01-wq/auto-sync-push)、[agent-prompt-kit](https://github.com/lzitong01-wq/agent-prompt-kit)、[ai-collab-rules](https://github.com/lzitong01-wq/ai-collab-rules)。

## 开源声明

MIT，见 [LICENSE](LICENSE)。Copyright (c) 2026 勿忘心安 (lzitong01-wq)。可自由使用、修改与商用，请保留作者署名与许可声明。
