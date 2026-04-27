---
name: cc-evil-mode
description: "Use when the user wants Claude Code to orchestrate research, review, decomposition, debate, verification, dynamic Agent Teams collaboration, or multi-step execution. Prefer Agent Teams for 主子通话、动态协作、持续探索、实时追问、子间协作; fallback to subagent batches for independent fan-out/fan-in. Triggers on: agent teams、主子通话、动态协作、持续探索、实时追问、sub-agent、并行、分解、拆分、对抗、辩论、圆桌、评审、裁决、流水线、链式、验证、校验、检查。 Do NOT use for simple single-thread tasks that do not benefit from orchestration."
version: 1.0.0
platform: claude-code
---

# cc-evil-mode（CC 版邪恶模式）

**CC 原生协作编排器** - Agent Teams 优先，subagent 批次兜底。

> 让 Agent 在 Claude Code 中也能感知、创造、并行、自组织。

---

## Agent Teams-first orchestration

cc-evil-mode 默认优先使用 Agent Teams 表达持续主子通话；只有 Teams 不可用、已有 active team 冲突、任务天然独立、成本敏感或用户明确不使用 Teams 时，才 fallback 到 subagent batch loop。

### When to use Teams-first

使用 Teams-first mode 的信号：

- 用户提到 agent teams、主子通话、动态协作、持续探索、实时追问、协同研究或子间协作。
- 任务需要中途追问某个 teammate，而不是等待整批 subagent 全部结束。
- teammate 可能主动回报、提问、请求下一步或报告阻塞。
- researcher、reviewer、verifier、implementer 等角色需要持续协作。

### Teams-first protocol

1. 先做安全预检、closure mode 选择和协作维度分析。
2. 若适合 Teams，调用 `TeamCreate` 创建 team；一个 lead 同时只能管理一个 team；team-lead（主 agent）已有 active team 时不得盲目创建第二个 team。
3. 使用 `TaskCreate` / `TaskList` / `TaskUpdate` 建立共享任务状态，记录 owner、status、blockedBy/blocks 和关键阻塞。
4. 使用 `Agent` 启动 named teammates（子 agent），并设置 `team_name`、`name`；需要持续等待输入的 teammate 可 background 运行。
5. team-lead 使用 `SendMessage` 定向唤醒 teammate、追问、补上下文、改派或请求复核。
6. teammate 可以用 `SendMessage` 向 team-lead 回报、提问、请求下一步。
7. teammate 可以向另一个 teammate 发送 DM；但 teammate-to-teammate DM 不是全局广播，team-lead 只能保证看到摘要，不能自动看到完整 DM 内容。
8. 关键结论或关键发现必须同步给 team-lead 或 TaskList，不能只留在 peer DM。
9. team-lead 基于自动投递的 teammate 消息做 rolling synthesis，不必等待所有 teammate 同时完成。
10. 协作完成后，按所选 closure mode 执行落盘、验证、commit、merge、worktree cleanup 和最终报告。

### TaskList source of truth

Teams-first 下，TaskList source of truth 是协作状态事实源。以下事件必须通过 `TaskCreate`、`TaskUpdate`、`TaskList`、发给 team-lead 的 `SendMessage`，或资产文件体现：

- teammate 开始处理任务；
- teammate 遇到 blocker；
- teammate 完成任务；
- owner 改派；
- peer DM 产生关键结论；
- verification 通过或失败；
- 需要 human escalation。

team-lead 的最终 synthesis 只能采纳已同步给 team-lead、TaskList 或资产文件的关键结论。

### Teams-first boundaries

- Teams-first 是可唤醒、多轮、命名 teammate 协作模型，不是、也不承诺真正流式通信或底层 streaming primitive。
- teammate-to-teammate DM 不是全局广播；team-lead 只能保证看到摘要，不能自动看到完整 DM 内容；DM 投递可能异步，不要假设 peer DM 立即可见。
- 一个 lead 同时只能管理一个 team；已有 team 时应复用、结束旧 team，或 fallback 到 subagent batch。
- 不因为进入 Teams-first mode 就扩大修改、落盘、commit、merge、worktree cleanup 或 push 授权。

### Critical message ack

关键依赖消息必须要求接收方回复 `ack task_id` 或等价确认。未收到 ack 时，team-lead 不得把该依赖视为已满足。适用场景包括阻塞解除、阶段产物交接、verifier 接收待验证对象、implementer 接收修正反馈、lead 要求 teammate 停止或改派。

### Peer DM synchronization hard gate

peer DM 只能用于辅助讨论。任何关键结论、分歧、依赖变化、风险发现或验证结果，必须同步给 team-lead、TaskList 或资产文件。idle notification 中的 peer DM 摘要不能作为唯一证据。

### Subagent batch fallback

当 Teams 不可用、已有 active team 冲突、任务完全独立、成本敏感或用户明确不用 Teams 时，使用现有 subagent batch loop：Round 1 → 批次完成 → Synthesis → Round N。fallback 后仍要求子 agent 返回摘要和资产路径。

---

## Canonical full-closure workflow

cc-evil-mode 的闭环范围必须先由任务意图决定；修改、落盘、提交、合并、worktree cleanup 和 push 都必须按用户授权边界执行。

### Standard full closure mode

适用范围：用户明确授权修改文件或落盘正式产出，但未明确授权提交/合并时，进入修改落盘式 Standard full closure。只读评审、只读调研、用户明确“不修改/只报告”的任务不得进入修改落盘闭环；用户要求不提交或禁止提交时，只禁止 VCS 操作，不得被误判为只读模式。

授权修改/落盘闭环必须覆盖以下步骤：

1. 预检当前仓库状态与 worktree 适用性；大多数授权修改、文档优化、设计产出任务优先创建开发 worktree。
2. 派发前定义验收标准，然后使用 cc-evil-mode 并行拆分任务。
3. 要求子 agent 返回摘要和资产路径，主 agent 只按需读取资产。
4. 主 agent 汇总 synthesis，判断是否需要追加轮次；需要时继续批量派发。
5. 写入正式研究/优化产出，并回写入口文档或索引。
6. 进入 verification-mode 或等效验证；implementation 后必须执行 independent verification。实现者不能作为唯一 verifier；验证应由不同 teammate、team-lead 或新 verifier 完成。发现问题时修复并再次验证。
7. 运行最终检查，常见包括 git diff --check、关键文档结构/索引/入口回写/deep-dive/术语证据检查、git status --short --branch。
8. 最终报告改动、验证结果、未提交状态、worktree 状态，并明确说明默认不 push；push 必须有用户明确授权。

#### Boundaries

- 若用户只授权修改/落盘但未明确授权 commit/提交、merge/合并/合回，则不得 commit/merge，不得合回 main。
- 不把 worktree cleanup 作为必做项；仅在安全、流程允许且用户授权时，才可清理已无保留价值的 worktree。

### Commit-only closure

适用范围：用户明确要求 commit/提交，且未明确要求 merge/合并/合回/main 时，进入仅提交闭环。commit 授权只覆盖提交授权范围内改动，不自动授权合回 main、删除分支或清理 worktree。

Commit-only closure 在完成 Standard full closure mode 的修改、落盘、验证基础上，额外覆盖以下步骤：

1. 复核 git status 与 git diff，确认仅纳入授权范围内的改动。
2. 生成 commit message 并提交；默认不 push，push 必须有用户明确授权。
3. 不得 merge/合并/合回 main，不得清理 worktree，不得删除承载未合并提交的开发分支。
4. 最终报告 commit、验证结果、未合并状态、worktree 状态和 push 状态。

### VCS commit/merge closure

适用范围：只有用户明确授权 merge/合并/合回/main，或明确要求提交后合回 main 时，才进入 VCS 合并闭环。允许修改、允许落盘、要求生成正式产出、只要求 commit/提交本身，都不等于允许 merge/main 合回或 worktree cleanup。

VCS 合并闭环在完成 Standard full closure mode 的修改、落盘、验证，以及必要的 commit 后，额外覆盖以下步骤：

1. 复核 git status 与 git diff，确认仅纳入授权范围内的改动。
2. 生成 commit message 并提交（如尚未提交）；默认不 push，push 必须有用户明确授权。
3. 合回 main，并确认 worktree 分支已被 main 包含。
4. 确认正式文档和技术过程文档已合回或明确不需保留。
5. 删除开发 worktree 前，确认无未保留资产；随后清理 worktree。
6. 最终报告 commit、merge/main 合回、验证结果、文档保留、worktree 清理状态和 push 状态。

### Lightweight no-worktree mode

适用范围：用户授权修改或落盘，但依赖重、worktree 初始化明显过慢、用户指定 no-worktree / 不创建 worktree，或项目已知需要轻量模式。

- 不创建 worktree，直接在当前工作区完成授权范围内的修改、验证和报告。
- 仍需保留验收标准、并行分析、批次派发、synthesis、验证和最终状态报告。
- 仅当用户同时授权提交/合并时，才执行 commit/merge；否则报告未提交状态，默认不 push。

### Read-only research/report closure

适用范围：只读评审、只读调研、用户明确“不修改”“禁止修改”“只读”或“只报告”，以及当前权限不允许落盘的任务。用户明确“不提交”或“禁止提交”只禁止 VCS commit/merge/push；如果同时授权修改或落盘，应进入 Standard full closure mode 或 Lightweight no-worktree mode。

- 只读取和分析现有内容，输出研究、评审或报告结论。
- 不修改文件、不落盘新产出、不创建提交、不合并 main。
- 不要求 commit/提交、merge/合并/合回 main、删除或清理 worktree。
- 如用户后续授权修改或落盘，再重新选择 Standard full closure 或 Lightweight no-worktree mode。

### Independent verification

implementation 后必须执行 independent verification。实现者不能作为唯一 verifier；验证应由不同 teammate、team-lead 或新 verifier 完成。若无法独立验证，最终报告必须明确说明未独立验证和剩余风险。

### Worktree policy

- 创建或删除 worktree 必须同时满足用户授权、项目指令和当前 Claude Code harness/tool 规则。若 skill 建议 worktree 但当前 harness 不允许直接创建，应使用 Lightweight no-worktree mode 或向用户确认，不得强行执行。
- Standard full closure mode 中，大多数授权修改、文档优化、设计产出任务优先使用 worktree，以隔离过程文档和中间改动；但未授权提交/合并时，worktree cleanup 不是必做项。
- VCS commit/merge closure 中，完成 commit、合回 main、确认 worktree 分支已被 main 包含、确认技术过程文档保留后，再清理 worktree。
- Lightweight no-worktree mode 仅用于依赖重、worktree 初始化明显过慢、用户指定不使用 worktree，或项目已知需要轻量模式的场景；该模式未创建 worktree，因此不要求 cleanup/清理。
- Read-only research/report closure 不创建新 worktree，也不要求已有 worktree cleanup。

### Technical document preservation

worktree 中生成的 specs、plans、Trellis SPEC、superpowers plans、设计文档、验证文档、复盘文档、后续执行计划等技术过程文档，删除开发 worktree 前，必须确认技术过程文档已进入授权目标位置，或明确记录不需保留；只有用户授权 merge/main/合回时，才要求确认这些文档已进入 main。

### Completion criteria

完成前按所选模式确认：

- 修改落盘闭环 / Standard full closure mode（用户授权修改或落盘，但未明确授权提交/合并）：正式产出落盘、入口文档已回写、技术过程文档已保留或明确放弃、验证通过、未执行 commit/merge、未合回 main、未提交状态已报告、worktree 状态已报告、默认不 push。
- Commit-only closure / 仅提交闭环（用户明确要求 commit/提交，但未明确授权 merge/main/合回）：Standard 修改落盘闭环已完成，commit 已生成、仅提交授权范围内改动、未合回 main、未清理 worktree、未合并状态已报告、worktree 状态已报告、默认不 push。
- VCS commit/merge closure / 提交合并闭环（用户明确授权 merge/main/合回，或明确要求提交后合回 main）：Standard 修改落盘闭环已完成，commit 已生成、改动已合回 main、worktree 分支已被 main 包含、技术过程文档已保留或明确放弃、worktree 已安全清理、最终状态已报告、默认不 push。
- Lightweight no-worktree mode：授权修改已完成、验证通过、未创建 worktree；只有用户授权提交/合并时才确认 commit/merge，否则报告未提交状态；默认不 push。
- Read-only research/report closure：结论已报告，未修改文件，未提交，未合并，未要求 worktree cleanup，默认不 push。

---

## ⚠️ 检测到编排模式关键词时

**如果任务匹配某个编排模式的触发词**：

```
🎭 检测到编排模式关键词，进入 [模式名]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️ 必须先阅读对应模式的文档：
   references/modes/<mode-name>.md（占位写法，执行时替换为具体文件名）

然后再开始执行。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Step 1：立即分析任务的并行维度

**安全预检和模式选择可先于并行/协作分析**：先确认是否只读、是否允许修改/落盘、是否允许提交/合并、是否适合 worktree、是否适合 Agent Teams，以及是否默认不 push。**但进入任务拆分、TeamCreate、subagent 派发或任何实际执行前，必须先输出并行/协作分析（并行分析）；任务拆分、TeamCreate 和派发不得先于并行分析。**

先输出：

```
🧠 并行/协作分析
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
任务: [用户的任务]

编排层选择:
- 首选: Agent Teams / subagent batch / 不派发
- 理由: [为什么需要持续主子通话，或为什么 fallback]

并行/协作维度识别:
1. [维度1]: [为什么可以独立执行或需要持续协作]
2. [维度2]: [为什么可以独立执行或需要持续协作]
3. [维度3]: [为什么可以独立执行或需要持续协作]

Round / Team 派发计划:
- Teammate or Task A: [具体任务]
- Teammate or Task B: [具体任务]
- Teammate or Task C: [具体任务]

ASSET_DIR: <tmp-root>/evil-mode/<YYYYMMDD-HHMMSS>/  （Claude Code 默认使用 `.claude/tmp/`）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**如果你认为无法并行，必须输出**：
```
⚠️ cc-evil-mode：未派发 Task
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
技术障碍: [为什么无法派发]
如果解除限制: [什么条件下可以派发]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Step 2：按编排层启动协作

**不要主 agent 串行探索**：不要把本可下放给 teammate 或子 agent 的探索都提前在主 agent 中串行完成；但启动方式必须服从编排层选择，Teams-first 下先建 team/task，subagent batch fallback 下才批量派发 Task。

### Teams-first：先建立共享协作层

- Teams-first：先调用 `TeamCreate` 创建 team，再用 `TaskCreate` / `TaskUpdate` 创建共享任务、记录 owner、依赖、验收标准和阻塞状态。
- 使用 named teammates（设置 `team_name`、`name`、role 和 task_id），让 researcher、reviewer、verifier、implementer 等角色围绕 TaskList 协作。
- 必要时用 `SendMessage` 唤醒、追问、补上下文、改派或请求复核；关键依赖仍需 `ack task_id`。
- teammate 的任务描述必须自包含，并明确资产路径、回报格式、何时更新 TaskList、何时升级 blocked/failed/partial/needs-human。

```
// ❌ 不推荐：主 agent 先把本可协作下放的探索做完，再创建 team 或派发
read_file(...) → search(...) → "好的我分析完了" → TeamCreate / Task

// ✅ Teams-first：已知需要持续协作时，先建立 team/task，再让 named teammates 探索
TeamCreate → TaskCreate/TaskUpdate(owner=researcher/reviewer/...) → SendMessage(teammate)
// 让 teammates 各自执行 read_file / search，并通过 TaskList / SendMessage 回报
```

### subagent batch fallback：只有 Teams 不适合或不可用时批量派发

- subagent batch fallback：只有 Teams 不适合、不可用、已有 active team 冲突、任务天然独立、成本敏感或用户明确不使用 Teams 时，才批量派发 Task。
- fallback 中每个 Task 的 prompt 必须自包含，且要求返回摘要和资产路径。
- **详细模板见 `references/task-mechanism.md` 第 2 节**。

```
// ✅ fallback：独立维度可并发 fan-out/fan-in 时，同一轮派发
Task(A)  Task(B)  Task(C)   ← 同一轮，并发执行
// 让子 agent 各自执行 read_file / search
```

---

## Step 3：按编排层收集与推进

### Teams-first：处理自动投递消息和 TaskList 状态

Teams-first 不必等所有 teammate 同时完成。team-lead 应持续处理自动投递的 teammate 消息、TaskList 状态和关键资产，进行 rolling synthesis，并按需继续推进：

1. 读取 teammate 自动投递的摘要、问题、阻塞和 `ack task_id`。
2. 使用 `TaskList` / `TaskUpdate` 确认 owner、blocked/failed/partial/needs-human、依赖解除和验收状态。
3. 对关键阻塞或不完整结果，使用 `SendMessage` 追问、补上下文、改派或请求复核。
4. 仅按需读取资产路径；不要把所有资产文件内容都读进上下文。
5. 对已同步给 team-lead、TaskList 或资产文件的关键发现做 rolling synthesis；peer DM 摘要不能作为唯一证据。

### subagent batch fallback：等待本批 Task 返回

subagent batch fallback 中，等待本批 Task 返回后再 fan-in：

1. 读取每个 Task 的 return value（摘要 + 资产路径）
2. **仅对需要深入了解的**子任务调用 `read_file` 读取资产文件
3. 不要把所有资产文件内容都读进上下文

---

## Step 4：Synthesis & 决策下一轮

```
📊 Round N Synthesis
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
已完成: [Task A ✅ / Task B ✅ / Task C ⚠️]

关键发现:
- [发现1]
- [发现2]
- [发现3]

决策:
→ 需要追加调查: [哪些维度] → Round N+1
→ 或：所有目标已达成 → 输出最终结论
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Teams-first 可在 rolling synthesis 中继续 `SendMessage` 追问、补上下文、改派或请求复核；subagent batch fallback 仍按 Round N synthesis 后决定是否进入下一轮。**

**Round 追加决策规则见 `references/decision-guides.md` 第 3 节**。

---

## 🚨 反模式检测

| 反模式 | 检测信号 | 修正方案 |
|--------|----------|----------|
| 假并行 | 调用了多个 read_file/search 但没有 Task | 停！这些应该由子 agent 执行 |
| 串行思维 | "我先看 A，然后看 B，最后看 C" | 停！A/B/C 应该并行 |
| 拖延派发 | "让我先了解一下情况再决定怎么并行" | 停！先派发，子 agent 去了解 |
| 上下文污染 | 把子 agent 完整报告读进主 agent 上下文 | 只读摘要，详情留资产文件 |
| 懒惰委托 | prompt 写"基于你的发现继续处理" | 把发现内容写进 prompt |

---

## 📦 资产规范

**路径**：`<tmp-root>/evil-mode/<YYYYMMDD-HHMMSS>/<task-name>.md`（占位写法，Claude Code 默认使用 `.claude/tmp/`）

**子 agent return value 格式**（统一）：
```
✅ 完成 | <任务名>
摘要：<一句话，<50字>
资产：<完整路径>
```

**详细规范见 `references/task-mechanism.md` 第 3 节**。

---

## 🔄 多轮批次循环

当无法使用 Agent Teams 时，cc-evil-mode 用**多轮批次**作为 fallback：

```
Round 1 → 批次完成 → Synthesis → Round 2 → ... → 最终结论
```

Agent Teams 可表达“收到 A 后继续追问 A 或改派 B”的 rolling synthesis；subagent batch fallback 则必须等这批全完成再处理。

**详细循环规范见 `references/task-mechanism.md` 第 4 节**。

---

## 🎭 内置编排模式

| 模式 | 触发词 | 一句话描述 | 详细文档 |
|------|--------|-----------|---------|
| **Agent Teams** | "agent teams"、"主子通话"、"动态协作"、"持续探索"、"实时追问"、"子间协作" | 可唤醒、多轮、命名 teammate 协作 | 本文 Agent Teams-first orchestration |
| **Sub-agent** | "sub-agent"、"并行"、"分解"、"拆分" | 扇出扇入，分拆并行汇总 | `references/modes/subagent-mode.md` |
| **对抗** | "对抗"、"辩论"、"攻防"、"质疑"、"魔鬼代言人" | named debater teammates 多轮 challenge，team-lead rolling synthesis | `references/modes/adversarial-mode.md` |
| **圆桌** | "圆桌"、"主持人"、"协调"、"多角度" | named expert teammates 持续追问、同步发现、rolling synthesis | `references/modes/roundtable-mode.md` |
| **评审团** | "评审"、"裁决"、"比选"、"竞赛" | reviewer teammates 可追问/挑战/修订，team-lead 最终裁决 | `references/modes/jury-mode.md` |
| **流水线** | "流水线"、"链式"、"串行"、"精炼" | persistent stage owners + TaskList stage state + `ack task_id` handoff | `references/modes/pipeline-mode.md` |
| **验证** | "验证"、"校验"、"检查"、"测试" | implementer/verifier 分离，independent verification 与修正闭环 | `references/modes/verification-mode.md` |

---

## 🎯 两种使用模式

### 模式 A：直接执行（Execute）
```
加载 `cc-evil-mode` 后直接下达任务
→ 立即进入并行思维循环
```

### 模式 B：生成 Skill（Generate）
```
"用 cc-evil-mode 生成一个能并行审查代码的 skill"
→ 生成的 skill 本身具备 Task 派发能力
→ 生成规范见 references/skill-generation.md
```

---

## 📚 参考资料

- `references/source-materials.md` - 官方文档、外部协调器资料与设计结论来源
- `references/task-mechanism.md` - Task tool 参数、资产格式、subagent 与 Agent Teams teammate prompt 模板
- `references/decision-guides.md` - 决策指南和检查清单
- `references/skill-generation.md` - Skill 生成规范
- `references/examples.md` - 完整示例
- `references/modes/subagent-mode.md` - Sub-agent 模式
- `references/modes/adversarial-mode.md` - 对抗模式
- `references/modes/roundtable-mode.md` - 圆桌模式
- `references/modes/jury-mode.md` - 评审团模式
- `references/modes/pipeline-mode.md` - 流水线模式
- `references/modes/verification-mode.md` - 验证模式
