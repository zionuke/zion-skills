# 圆桌模式

## 模式概述

**触发词**：「圆桌」、「主持人」、「协调」、「多角度」

**一句话描述**：主 agent 作为主持人，默认召集 named expert teammates 进行持续协作、追问和 rolling synthesis，而不是一次性批量收稿。

---

## Teams-first boundary

Roundtable mode defaults to Teams-first with named expert teammates. The lead assigns each expert a TaskList item, wakes experts with SendMessage for follow-up, and performs rolling synthesis from synchronized findings.

Use batch fallback only when each expert perspective is independent and no live follow-up or peer discussion is needed.

## Teams-first flow

1. **主持人开场**：lead 明确议题、决策目标、约束、需要覆盖的视角，以及每个专家的命名角色。
2. **创建 TaskList item**：为每位 named expert teammates 创建 TaskList 条目，写明专家领域、输入材料、需要产出的观点、资产路径和验收标准。
3. **SendMessage 唤醒专家**：lead 用 SendMessage 分别唤醒专家；专家可以向 lead 提问，也可以点名其他专家进行补充或挑战。
4. **持续追问**：当出现事实缺口、观点冲突或建议过泛时，lead 通过 SendMessage follow-up 追问具体专家，而不是重新批量派发全部专家 Task。
5. **同步发现**：专家必须把关键发现、证据、分歧、风险和更新后的建议同步到 TaskList 或 team-lead；peer DM 讨论的关键结论也要回写。
6. **rolling synthesis**：lead 在专家意见到达过程中滚动综合共识、分歧和待澄清问题，必要时调整后续追问方向。
7. **综合总结**：lead 输出多角度结论，标明共识点、分歧点、各专家建议权重、未决问题和最终建议。

示例开场：

```text
🎙️ 圆桌会议
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
议题: [用户的议题]
专家席位:
- [name] / [领域] → TaskList #[id]
- [name] / [领域] → TaskList #[id]
- [name] / [领域] → TaskList #[id]
协作方式: SendMessage follow-up + rolling synthesis
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Batch fallback flow

仅当 Teams 不适合或不可用，且每个专家视角彼此独立、无需追问或同伴讨论时，才使用旧批次流程。

1. lead 批量派发专家 Task，每个 Task prompt 包含专家角色、议题描述和输出规范。
2. lead 收到所有专家意见后识别共识点和分歧点。
3. 如确需追加追问，在 fallback 中可对某位专家再派发新 Task，但该方式不应作为默认圆桌协作语义。
4. lead 自行综合所有专家意见形成结论。
