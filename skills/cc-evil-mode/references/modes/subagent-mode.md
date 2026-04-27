# Sub-agent 模式

## 模式概述

**触发词**：「sub-agent」、「并行」、「分解」、「拆分」

**一句话描述**：扇出扇入，分拆并行汇总——主 agent 分解任务后批量派发 Task，等全部返回后汇总。

**核心特征**：
- ✅ **扇出**：主 agent 将任务拆解为多个独立子任务
- ✅ **真并发**：多个 Task 同一轮派发，并发执行
- ✅ **扇入**：主 agent 收集所有 Task 结果并 Synthesis
- ✅ **上下文隔离**：每个子 agent 独立运行，靠 prompt 自包含

---

## Teams-first boundary

Sub-agent mode is the batch fallback. Prefer Teams-first when the task needs named teammates, SendMessage follow-up, shared TaskList state, peer DM, rolling synthesis, blocker feedback, or long-lived collaboration.

Use subagent batch fallback when Teams is unavailable, an active team cannot be safely reused or closed, tasks are fully independent, the user explicitly disables Teams, or cost sensitivity matters more than ongoing coordination.

## 流程规范

### Phase 1: 并行分析

```
🧠 Sub-agent 并行分析
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
任务: [用户的任务]
ASSET_DIR: <tmp-root>/evil-mode/<session_id>/  （占位写法，Claude Code 默认使用 `.claude/tmp/`）

并行维度:
1. [维度1] → Task A
2. [维度2] → Task B
3. [维度3] → Task C
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Phase 2: 批量 Task 派发

立即派发所有 Task（不要串行等待）：

```
Task(prompt_A)   ← 同一轮
Task(prompt_B)   ← 同一轮
Task(prompt_C)   ← 同一轮，三者并发
```

每个 prompt 使用 `task-mechanism.md` 第 2 节的标准模板。

### Phase 3: Synthesis

收到全部 Task 结果后：

```
📊 Sub-agent Synthesis
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Task A: ✅ [摘要]
Task B: ✅ [摘要]
Task C: ⚠️ [摘要]

综合发现:
- [跨维度的关联发现]
- [矛盾或需要深入的点]

决策: 开启 Round 2 / 输出最终结论
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
