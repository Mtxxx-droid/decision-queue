# 决策队列 · Decision Queue

> 一个给 AI 助手用的 Agent Skill。v2 起升级为**决策参谋团**；v2.2 新增**经验泛化**（26 条经验按「原理＋场景族＋路径变体＋失效边界」四段式沉淀为随附《经验泛化表.md》，场景族 116 项：已验证 38、推演 78）与**复盘与自我纠正**核心机制（通话/工作时段结束立即复盘递送记录与决策者纠正，每晚定时只作兜底清扫，逐条核对时机/条目/质量/打扰四类错误，把纠正按四段式写进经验、据此优化规则并迭代版本；无错误记录「本时段无纠正」不硬凑）：AI 在后台并发侦察、参谋、调度，把待拍板事项与优化机会提前准备好，在决策者大脑刚空出来的时机一条一条递过去，决策权始终交回决策者。
> An Agent Skill for human–AI collaboration. Since v2 it runs a background **decision staff**: subagents continuously dig up pending decisions and optimization opportunities, prepare each into a one-sentence brief with a recommendation, and surface exactly one at the right moment — never a dumped list, never nagging.

## 这是什么

跟 AI 长期协作时，瓶颈往往不在执行，而在**决策带宽**：待拍板事项散落在各个对话里越积越多，一次面对一串问题哪个都定不好；AI 干活等待的空档里，人的大脑又闲着。

- **v1** 把待拍板事项收进一个队列文件，AI 一条一条问。
- **v2.2（经验泛化＋复盘自我纠正）** 在 v2 之上加：全部经验按四段式泛化沉淀（[经验泛化表.md](经验泛化表.md)，26 条 / 场景族 116 项），沉淀新经验默认泛化；通话结束即复盘递送与纠正、自我纠正并迭代规则（每晚定时兜底清扫）。
- **v2（决策参谋团）** 在此之上加一支后台子代理群：
  - **侦察层**并发扫描待办、项目状态、截止风险、优化机会（走弯路、重复造轮子、结构可更合理），持续发掘、无固定上限；
  - **参谋层**排序、过滤掉 AI 自己能定的执行事项，把每条准备成「一句话事项＋建议＋依据＋代价＋预演追问」，过质量四关；
  - **调度代理**持续对比候选池与当前项目/对话进度，决定何时递哪一条（纠偏最高优先、截止按期、优化顺势、待办填空）；
  - **递送层**把开口轮次安排在对的时刻：派活转身即时递为主力，决策快递子代理补长等待空档，结果回来只说相关，同时只许一条未答。

双脑分工是地基：**决策端是用户，执行端是 AI**。目标是平衡点——决策脑不空闲，也不被多个决策同时压垮，每条决策都高质量。平时参谋团只轻量备货、**不主动发消息打扰**；递送只发生在工作/通话时段内。递送时不给「定/不定/删」式选项菜单，直接把事项与建议递过去，决策权交回决策者。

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
├── SKILL.md               # skill 本体：参谋团机制全文
├── README.md              # 本文件
├── 使用说明.md             # 给人看的简明说明
├── 经验泛化表.md            # v2.2：26 条经验四段式泛化（原理/场景族/路径变体/失效边界）
├── templates/
│   └── 决策队列模板.md      # 队列文件模板（分型＋状态机＋递送日志）
└── LICENSE                # MIT
```

## 机制摘要

| 层 | 干什么 |
|---|---|
| 侦察 | 并发扫描待办/项目/截止/优化机会，持续发掘无上限 |
| 参谋 | 排序、过滤、一句话备货、质量四关 |
| 调度 | 候选池 vs 当前进度，决定何时递哪条（纠偏＞截止＞优化＞待办） |
| 递送 | 派活转身即时递、快递补长等待、结果只说相关、一条未答封顶 |
| 纪律 | 不给选项菜单、决策权交回、被打断先回应再补话、平时不打扰 |
| 复盘 | 通话结束即复盘递送与纠正（每晚兜底清扫），四类错误逐条核对，纠正入经验、改规则迭代版本 |
| 泛化 | 经验按原理/场景族/路径变体/失效边界四段式沉淀，新经验默认泛化 |

## English Summary

**Decision Queue v2.2** is an Agent Skill built on a two-brain model: the human is the decision brain, the AI is the execution brain, and the goal is the balance point where the decision brain is neither idle nor overloaded. A background staff of subagents scouts pending decisions and optimization opportunities (detours, reinvented wheels, structural improvements), prepares each item as a one-sentence brief with a recommendation, evidence, cost, and rehearsed follow-ups, and a scheduler compares the candidate pool against current project and conversation progress to pick what to surface next. Delivery is timed to moments when the decision brain just freed up — right after dispatching work, or via a delayed "decision courier" subagent during long waits — one item at a time, never appended to unrelated result reports, and never as a yes/hold/drop menu: the decision always returns to the decider. Off-hours the staff only prepares silently and never pushes notifications. v2.2 adds experience generalization (26 principles in four-part form — principle / scenario family / path variants / failure boundary — in [经验泛化表.md](经验泛化表.md), 116 scenarios: 38 verified, 78 extrapolated) and a review-and-self-correction loop triggered at the end of each call/work session (with a nightly sweep as backstop) that audits deliveries and the decider's corrections, files each correction as generalized experience, and iterates the rules. Full rules in [SKILL.md](SKILL.md).

## License

MIT © 2026 Mtxxx-droid


## v2.2 通用启动引导器

skill 文本不会自己启动。安装必须把触发接进宿主运行态：优先绑定 session/call/work-start 原生事件；没有原生事件时，把第一轮硬协议写进常驻指令；有调度器时再加低频轻量侦察预备候选池。每次时段开始生成 session manifest，缺失即补派，健康检查只认活跃任务与日志证据。未通过新时段自动启动验收，不算安装完成。
