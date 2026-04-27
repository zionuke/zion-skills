# 评审团模式

## 模式概述

**触发词**：「评审」、「裁决」、「比选」、「竞赛」

**一句话描述**：主 agent 默认组织 reviewer teammates 进行可追问、可挑战、可修订的评审，最后由 lead 做最终裁决。

---

## Teams-first boundary

Jury mode should use Teams-first when reviewers need to ask clarifying questions, challenge each other, or revise judgments after new evidence. Reviewer verdicts must be synchronized to team-lead or TaskList before the lead makes the final decision.

Use batch fallback when candidates and scoring criteria are fixed and one-pass verdicts are sufficient.

## Teams-first flow

1. **确定候选与标准**：lead 整理用户提供或生成的候选方案，明确评分维度、硬性约束、否决项和最终裁决口径。
2. **分配 reviewer teammates**：为每个 reviewer teammate 创建 TaskList 条目，写明评审维度、需要查看的候选资产、评分格式和必须同步的 verdict。
3. **独立初评**：lead 通过 SendMessage 唤醒 reviewer；reviewer 独立给出初始 verdict、理由、风险和需要澄清的问题。
4. **追问与挑战**：lead 或 reviewer 可用 SendMessage 追问候选方案细节、挑战其他 reviewer 的评分依据，或要求在新证据下修订 verdict。
5. **同步 verdicts**：所有初评、修订、关键异议和最终 verdicts 必须同步给 team-lead 或写入 TaskList；未同步的 peer DM 不能作为裁决依据。
6. **lead final decision**：lead 汇总各 reviewer 的可见 verdicts、分歧和证据强度，自行作出最终选择；若证据不足，输出需要 human escalation 的具体问题。

示例裁决：

```text
⚖️ 裁决
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
候选方案: [A/B/C]
reviewer verdicts:
- [reviewer-name]: [verdict + score + key reason]
- [reviewer-name]: [verdict + score + key reason]
主要分歧: [列举]
最终选择: [方案X]
理由: [lead final decision]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Batch fallback flow

仅当 Teams 不适合或不可用，且候选方案与评分标准固定、一次性 verdict 足够时，才使用旧批量评审。

1. 如需生成方案，lead 可并发派发 `Task(生成方案 A/B/...)`，或直接使用用户提供方案。
2. lead 批量派发评审员 Task；每个 prompt 内联所有方案完整内容和评分标准。
3. lead 等所有评审 Task 返回后汇总分数、理由和风险。
4. lead 自行裁决，不再默认追加动态追问或同伴挑战。
