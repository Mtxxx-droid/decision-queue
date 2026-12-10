# 决策队列 · Decision Queue

> 一个给 AI 助手用的 Agent Skill：把待拍板事项收进一个队列文件，AI 一条一条地问，用户只回「定／不定／删」。
> An Agent Skill that keeps all pending decisions in one queue file. The AI surfaces them one at a time; the user answers with a single word: yes / hold / drop.

## 这是什么

跟 AI 长期协作时，待拍板事项会散落在各个对话和任务里，越积越多；而人的**决策带宽有限**——一次面对一串待决问题，往往哪个都定不下来。

决策队列的做法很简单：

1. 所有待拍板事项收进**一个 Markdown 队列文件**，一条一项；
2. AI 在合适的时机一条一条地问：语音通话开场先问一句「现在有空过一下决策队列吗？」，干活等结果的空档顺带提一条；
3. 用户每次只回一个字：**定**（照办）／**不定**（搁置，不催）／**删**（移出队列）；
4. 一次约 5 条封顶，同一通电话说过没空就不再问。

完整规则见 [SKILL.md](SKILL.md)，简明上手见 [使用说明.md](使用说明.md)，队列文件模板在 [templates/决策队列模板.md](templates/决策队列模板.md)。

## 安装

本仓库是一个标准的 Agent Skill（仓库根目录即 skill 目录，含 `SKILL.md`）。任选一种方式安装到你的 AI 助手：

```bash
# GitHub CLI
gh skill install Mtxxx-droid/decision-queue

# 或 skills CLI
npx skills add Mtxxx-droid/decision-queue
```

也可以直接把本仓库克隆到你助手读取 skill 的目录，效果一样。

## 文件结构

```
.
├── SKILL.md               # skill 本体：核心规则全文
├── README.md              # 本文件
├── 使用说明.md             # 给人看的简明说明
├── templates/
│   └── 决策队列模板.md      # 空白队列文件模板
└── LICENSE                # MIT
```

## 规则摘要

| # | 规则 |
|---|------|
| 1 | 一个队列文件集中存放，一条一项，聊完标状态＋日期 |
| 2 | 通话开场先问「有空过队列吗」，急事优先，不强行前置 |
| 3 | 一次只推进一项，一次约 5 条封顶，禁止整包倾倒 |
| 4 | 回答只有三种：定／不定／删 |
| 5 | 间隙提问只顺带于汇报时；相关决定即时问，无关的只在空档提 |
| 6 | 同一通电话说过一次没空，本通电话不再问 |
| 7 | 用户忙时话要简单，不堆细节 |

## English Summary

**Decision Queue** is an Agent Skill for human–AI collaboration. Pending decisions pile up across chats and tasks, while human decision bandwidth is scarce. This skill keeps every pending decision in a single Markdown queue file. The AI asks about them **one at a time** — at the start of a voice call (only if the user has time), or slipped into idle gaps while background work runs. Each item gets a one-word answer: **yes** (do it), **hold** (park it, no nagging), or **drop** (remove it). Max ~5 items per round; if the user says they're busy, the AI won't ask again in that call. Full rules in [SKILL.md](SKILL.md).

## License

MIT © 2026 Mtxxx-droid
