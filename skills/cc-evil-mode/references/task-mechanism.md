# Task 机制速查

本文档是 cc-evil-mode 的**工具参考手册**，封装了 Claude Code Task tool 的核心知识。

> **定位说明**：本文档专注于工具使用细节，原则性内容请参阅主文件 `SKILL.md`

---

## ⚠️ 重要提醒

**不要盲猜 Task 机制！** 如果对某个工具或参数不确定，请：
1. 查阅本文档
2. 查阅 Claude Code 官方文档

---

## 1. Task tool - 派发子 agent

### 工具签名

```
工具: Task
用途: 创建一个独立子 agent 执行任务。在当前工作流中按“本轮发出、等待结果后统一做 synthesis”的方式组织使用；具体运行细节以官方文档为准
```

### 关键特性

| 特性 | 说明 |
|------|------|
| **批次收敛** | 在本工作流中，把同一轮派发的 Task 视为一个批次，待结果收齐后再统一进入 synthesis |
| **真并发** | 多个 Task 调用在同一轮中并发执行 |
| **上下文隔离** | 子 agent 不继承主 agent 的对话历史，靠 prompt 自包含 |
| **返回值** | 子 agent 的最后输出作为 Task 的 return value |

### 与传统线程式派发的差异

| 维度 | 传统线程式派发 | CC Task |
|------|----------------|---------| 
| 执行模型 | 异步，主会话继续运行 | 同步，主 agent 等待 |
| 通信方向 | 子→主主动推送 | 主收集子的返回值 |
| context_mode | reference / fork / empty | 总是 isolated（靠 prompt 自包含） |
| 结果收集时机 | 收到 post_thread_message 即处理 | 这批全部完成后统一处理 |

### 正确用法：批量并发

```
// ✅ 正确：同一轮中调用多个 Task，它们并发执行
Task("子任务 A 的 prompt")
Task("子任务 B 的 prompt")
Task("子任务 C 的 prompt")
// 主 agent 等全部完成后，统一读结果

// ❌ 错误：串行等待（浪费时间）
result_a = Task("A")   // 等 A 完成
result_b = Task("B")   // 再等 B 完成
```

---

## 2. 子 agent prompt 标准模板

每个 Task 的 prompt 必须**自包含**，子 agent 看不到主 agent 的对话历史。

```markdown
你是 cc-evil-mode 派发的子 agent。

## 背景
[为什么需要这个任务，1-2句话，让子 agent 理解上下文]

## 任务
[具体要做什么，包含：
- 文件路径（明确且可定位）
- 行号（如有）
- 具体目标
- 不要做什么（约束）]

## 完成标准
[什么情况下算完成，可验证的标准]

## ⚠️ 输出规范（必须遵守）

### 1. 结果写入资产文件
路径：<ASSET_DIR>/<task-name>.md

格式：
# <任务名> - 结果

**状态**：✅完成 / ❌失败 / ⚠️阻塞

**摘要**：[一句话，<50字]

## 详细发现
[具体内容]

### 2. 最后一行必须是标准化 return value
你的最后输出（return value）必须严格遵守以下格式：

<emoji> <状态> | <任务名>
摘要：<一句话，<50字>
资产：<ASSET_DIR>/<task-name>.md

状态 emoji：✅完成 | ❌失败 | ⚠️阻塞

### 3. 如果你需要派发子子 agent
直接使用 Task tool，在 prompt 中内联本规范（⚠️ 输出规范部分）。
子子 agent 的资产写入同一 ASSET_DIR 下的子目录。
```

## Agent Teams teammate prompt template

Teams-first teammate prompt 必须自包含，不能写“基于上面的发现继续处理”。teammate 必须知道身份、任务、验收标准、授权边界、依赖、汇报路径和资产路径。

```text
你是 <team_name> team 的 <name> teammate。

team_name: <team 名称>
name: <teammate 名称>
role: <researcher | implementer | verifier | reviewer | coordinator-support>
task_id: <TaskList 中的任务 ID>
inputs:
- <明确输入 1>
- <明确输入 2>

acceptance_criteria:
- <完成条件 1>
- <完成条件 2>

authorization_boundary:
- 允许: <允许的读取、修改或验证范围>
- 禁止: <禁止的提交、合并、push、删除、越界修改等>

dependencies:
- <依赖任务或 ack 要求；没有则写 none>

report_to:
- 关键发现、阻塞、验证结果和完成状态必须 SendMessage 给 team-lead。
- peer DM 只能辅助讨论；关键结论必须同步给 team-lead、TaskList 或资产文件。

when_to_update_tasklist:
- 开始时将任务设为 in_progress 或确认 owner。
- blocked/failed/partial/needs-human 时汇报 reason、evidence、next_action。
- 完成时仅在满足 acceptance_criteria 后标记 completed。

asset_path: <.claude/tmp/evil-mode/<timestamp>/<task-name>.md 或明确资产路径>

result_format:
✅ 完成 | <task_id> | <任务名>
摘要：<一句话，少于 50 字>
状态：completed | blocked | failed | partial | needs-human
资产：<完整路径>
```

### Teams 资产目录规范

Teams-first 资产目录建议按用途拆分：`tasks/`、`findings/`、`results/`、`verification/`、`logs/`；team-lead 只按 synthesis 需要读取资产，不把所有资产一次性塞进上下文。

---

## 3. 资产文件路径规范

### 路径格式

```
<ASSET_DIR>/<task-name>.md

其中 <ASSET_DIR> = <tmp-root>/evil-mode/<session_id>/
```

- `tmp-root`：对 Claude Code 默认使用 `.claude/tmp/`；若后续扩展到其它 CLI，再按对应平台的项目临时目录做映射
- `session_id`：格式 `YYYYMMDD-HHMMSS`，主 agent 在 Round 1 开始时生成，传入所有子 agent 的 prompt
- `task-name`：kebab-case，如 `security-review`、`stage-1-outline`

### 示例

```
.claude/tmp/evil-mode/20260422-143000/security-review.md
.claude/tmp/evil-mode/20260422-143000/performance-review.md
.claude/tmp/evil-mode/20260422-143000/logic-review.md
```

### 主 agent 如何传递 ASSET_DIR

在每个子 agent 的 prompt 中明确写出完整路径：

```
ASSET_DIR = <project-root>/.claude/tmp/evil-mode/20260422-143000/
```

---

## 4. 多轮批次循环

cc-evil-mode 用“多轮批次循环”来处理批量 fan-out / fan-in 的推进过程。

### 循环结构

```
Round 1:
  主 agent 分析任务 → 识别并行维度 → 批量 Task(A, B, C)
  等全部返回 → 按需 read_file 读资产 → Synthesis
  → 需要追加？→ Round 2
  → 完成？→ 输出最终结论

Round 2:
  基于 Round 1 的发现 → 识别新的并行维度 → 批量 Task(D, E)
  ...
```

### 何时开启新 Round

| 条件 | 是否开启新 Round |
|------|----------------|
| 发现了需要深入的子话题 | ✅ 开启 |
| 某个子 agent 返回 ⚠️ 阻塞 | ✅ 开启（派发解决阻塞的 Task） |
| 某个子 agent 返回 ❌ 失败 | ✅ 开启（派发修复/重试的 Task） |
| 所有结果已足够完整 | ❌ 进入最终 Synthesis |
| 连续 3 轮无新发现 | ❌ 强制终止，输出已有结论 |

**详细决策指南见 `references/decision-guides.md`**

---

## 5. 禁止的反模式

| 反模式 | 检测信号 | 修正 |
|--------|----------|------|
| 假并行 | 调用了多个 read_file/search 但没有 Task | 这些应由子 agent 执行 |
| 串行等待 | 一个 Task 完成后再发下一个 Task | 同轮能并发的一起发 |
| 懒惰委托 | prompt 里写"基于你的发现继续处理" | 把发现内容写进 prompt |
| 上下文污染 | 把子 agent 的完整报告读进主 agent 上下文 | 只读摘要，详情留在资产文件 |
