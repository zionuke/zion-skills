# Skill 生成规范

当用户请求包含「创建 skill」、「生成 skill」、「做个 skill」等关键词时，进入 Skill 生成模式。

---

## 核心理念

生成的 skill 不是静态执行脚本，而是**继承了 cc-evil-mode 的并行编排理念**：

- 继承激进并行理念：默认寻找 Task 派发机会
- 动态编排能力：根据输入动态决定并行策略
- 分形结构：子 agent 可以再派发 Task

---

## 关键要求：生成的 Skill 必须包含强制执行指令

生成的 skill **必须**在开头包含 `## ⚠️ 强制执行指令` 区块：

```markdown
## ⚠️ 强制执行指令

**收到此 skill 后，你必须立即执行以下动作：**

### Step 1: [准备工作]
[具体动作]

### Step 2: 立即批量派发 Task

**必须同一轮调用多个 Task**，派发以下子 agent（并发执行）：

| Task 名 | 职责 |
|---------|------|
| `xxx-1` | [子任务1] |
| `xxx-2` | [子任务2] |

每个 Task 的 prompt 遵循 cc-evil-mode 的子 agent prompt 模板。

### Step 3: 等待结果 & Synthesis
[综合逻辑]
```

**为什么需要强制执行指令？**

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| Agent 只"理解"但不"执行" | Skill 只描述流程 | 用"你必须..."命令式语气 |
| 没有派发 Task | 缺少明确指令 | 列出具体 Task 清单 |
| 执行不完整 | 没有 step-by-step | 用 Step 1/2/3 强制顺序 |

---

## 生成的 Skill 中的资产路径

生成的 skill 应使用与 cc-evil-mode 相同的资产路径规范，但 session_id 独立生成：

```
<tmp-root>/evil-mode/<YYYYMMDD-HHMMSS>/<task-name>.md
```

其中 Claude Code 默认使用 `.claude/tmp/` 作为 `tmp-root`；若后续扩展到其它 CLI，再映射到各自平台的项目临时目录。
