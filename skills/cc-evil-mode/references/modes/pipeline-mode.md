# 流水线模式

## 模式概述

**触发词**：「流水线」、「链式」、「串行」、「精炼」

**一句话描述**：主 agent 默认通过 persistent stage owners、TaskList stage state 和 `ack task_id` 交接来推进阶段，而不是只做一次性 Task 串联。

**核心特点**：Claude Code Teams-first 不是一次性把所有阶段丢给匿名 Task；lead 保持阶段状态与授权边界，stage owner 通过 SendMessage 和 TaskList 明确交接、阻塞与验收。

---

## Teams-first boundary

Pipeline mode uses Teams-first when stages need persistent owners, ack handoff, or blocker feedback. TaskList records each stage state; stage handoff requires `ack task_id` before the downstream stage is treated as unblocked.

Use batch fallback only when each stage can run as a deterministic one-shot Task and the lead only needs to pass outputs between rounds.

## Teams-first flow

1. **定义流水线**：lead 明确阶段数、每阶段输入、输出、验收标准、资产路径、阻塞条件和 downstream dependency。
2. **指定 persistent stage owners**：为每个阶段分配 named teammate 作为持续负责人；同一负责人可以跨多轮修订同一阶段，而不是每次重新派发匿名 Task。
3. **记录 TaskList stage state**：每个阶段在 TaskList 中维护状态，例如 pending、in_progress、blocked、ready-for-handoff、accepted、failed；TaskList 是阶段状态的 source of truth。
4. **启动阶段**：lead 用 SendMessage 唤醒当前 stage owner，消息中包含 task_id、输入资产、验收标准和需要回写的输出路径。
5. **`ack task_id` handoff**：上游 stage owner 完成后，将输出资产、摘要、风险和 `ack task_id` 交给 lead 或下游 owner；下游 owner 必须确认 `ack task_id` 后才视为接收输入并解除阻塞。
6. **SendMessage blocker feedback**：如阶段 owner 发现输入缺失、验收标准冲突、权限不足或质量不达标，必须通过 SendMessage 向 lead 反馈 blocker，并更新 TaskList stage state。
7. **滚动推进与验证**：lead 根据 TaskList stage state 推进下一阶段、触发修订或 human escalation；不要依赖不可见的 peer DM 判断阶段已完成。

示例定义：

```text
🔗 流水线定义
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
阶段数: N
阶段1: [owner] / [描述] → 输出: [格式] → TaskList #[id]
阶段2: [owner] / 输入: 阶段1 ack task_id → 输出: [格式] → TaskList #[id]
...
阶段N: [owner] / 输入: 阶段N-1 ack task_id → 最终输出
状态源: TaskList stage state
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Batch fallback flow

仅当 Teams 不适合或不可用，且每个阶段都是确定性 one-shot Task 时，才使用旧批次管线。

1. lead 定义阶段和输出格式。
2. 派发 `Task(阶段K prompt，内联阶段K-1的输出内容)`。
3. 收到结果后，lead 读取资产文件并提取下一阶段需要的内容。
4. 派发下一阶段 Task；每个 prompt 必须内联上一阶段输出，不能只写“参考上一阶段结果”。
5. lead 重复直到最终阶段完成。

适用场景：文档生成（大纲 → 草稿 → 精炼 → 校对）、代码重构（分析 → 设计 → 实现 → 验证）、内容翻译（翻译 → 校对 → 本地化）。
