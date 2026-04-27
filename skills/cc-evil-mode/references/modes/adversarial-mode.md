# 对抗模式（Adversarial Mode）

## 模式概述

**触发词**：「对抗」、「辩论」、「攻防」、「质疑」、「魔鬼代言人」

**一句话描述**：主 agent 作为辩论主持与综合者，默认使用 Teams-first 让 named debater teammates 通过多轮 SendMessage 相互挑战，并持续同步关键分歧。

---

## Teams-first boundary

Adversarial mode defaults to Teams-first when debate benefits from named teammates challenging each other over multiple turns. Each teammate must sync key objections and concessions to team-lead or TaskList; peer DM alone is insufficient.

Use batch fallback only for bounded round-based critique where each side can produce a standalone report before synthesis.

## Teams-first flow

> 路径约定：此模式下的 `ASSET_DIR` 使用 `<tmp-root>/evil-mode/<session_id>/` 占位写法；Claude Code 默认使用 `.claude/tmp/` 作为 `tmp-root`。

1. **建队与命名角色**：lead 创建或复用 team，为正方、反方、事实核查、综合记录等 named debater teammates 创建 TaskList 条目，明确每人的立场、证据边界、资产路径和验收标准。
2. **Round 0 开场**：lead 先给出初始议题、可选立场和评判标准，并通过 SendMessage 唤醒相关 debater；开场论证写入 `<ASSET_DIR>/round-0-opening.md`。
3. **多轮 SendMessage challenge**：debater 之间可用 SendMessage 点名挑战、要求补证、指出漏洞或提出 concession；被挑战方应回应具体论点，而不是泛泛重述立场。
4. **同步约束**：每轮关键 objections、concessions、未解决问题和引用资产必须同步给 team-lead 或写入 TaskList；peer DM 只作为协作通道，不能替代 lead 可见的状态。
5. **rolling synthesis**：lead 不等待所有讨论彻底结束才开始总结，而是在每轮后滚动更新共识、分歧、证据强度和下一轮追问方向。
6. **终止条件**：达到预设轮数、主要 objections 已被回应、继续讨论无新增证据，或 lead 判定需要 human escalation。
7. **最终综合**：lead 汇总各 debater 的可见结论，输出正反核心论点、主要分歧、让步点、未决风险和综合判断。

示例输出：

```text
🎭 对抗辩论 最终综合
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
议题: [用户的议题]
参与者: [named debater teammates]
共进行 N 轮 Teams-first challenge

正方核心论点: [提炼]
反方核心论点: [提炼]
关键 objections: [列举]
关键 concessions: [列举]
未决风险: [列举]
综合判断: [结论]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Batch fallback flow

仅当 Teams 不适合或不可用，且辩论可以被切成独立回合报告时，才使用旧 subagent batch fallback。

1. lead 先写 Round 0 开场资产。
2. 每轮辩论 = 一个批次：派发对立方 Task，prompt 内联上一轮论点、反驳要求和输出格式。
3. fallback 中 lead 等当前批次 Task 返回后，再提取结果并派发下一轮 Task；不要把该等待规则推广到 Teams-first flow。
4. 达到 4 轮或无新增价值后，lead 自行综合正反观点、分歧点和结论。
