# 决策指南和检查清单

本文档提供 cc-evil-mode 的**决策指南和检查清单**。

> **定位说明**：本文档专注于决策支持，工具细节见 `task-mechanism.md`

---

## 1. Task 派发前检查清单

**在调用 Task 之前，确认以下全部通过**：

| # | 检查项 |
|---|--------|
| 1 | prompt 包含背景、任务、完成标准 |
| 2 | 包含具体且可定位的文件路径 |
| 3 | 指定了 ASSET_DIR 完整路径 |
| 4 | 指定了 task-name（kebab-case） |
| 5 | 包含「⚠️ 输出规范」区块 |
| 6 | 无懒惰委托表达 |
| 7 | 如需要，包含"可以再派发子 Task"授权 |

**全部确认后才能派发！**

---

## 2. Synthesis 检查清单

**主 agent 收到所有 Task 结果后，在进入下一轮前必须完成 Synthesis**。

### 什么是 Synthesis？

```
Synthesis = 理解 + 提炼 + 转化

❌ 传话筒：把子 agent 的报告直接转发或引用
✅ Synthesis：理解报告内容，提取关键信息，形成明确的下一步指令
```

### Synthesis 检查项

1. ✅ 我是否**理解**了每个子 agent 报告的核心发现？
2. ✅ 我能否用**具体路径、内容**描述下一步任务？
3. ✅ 如果新子 agent 完全没有之前上下文，它能否完成任务？
4. ✅ 我的 prompt 是否包含**所有必要信息**（而不是引用"之前的发现"）？

**如有一项是 ❌，说明你在做懒惰委托，需要重写 prompt。**

---

## 3. Round 追加决策树

```
收到这一批 Task 的全部结果

Q1: 是否有 ❌ 失败 或 ⚠️ 阻塞？
│
├─ Yes → 是否可通过新 Task 解决？
│        ├─ Yes → 开启新 Round，派发修复/解锁 Task
│        └─ No  → 记录障碍，跳过此项继续
│
└─ No  → Q2: 是否发现了需要深入的子话题？
          │
          ├─ Yes → 开启新 Round，派发深入 Task
          │
          └─ No  → Q3: 是否已连续 3 轮无新发现？
                    │
                    ├─ Yes → 强制终止，输出已有结论
                    └─ No  → 当前轮结果是否已足够完整？
                              ├─ Yes → 输出最终结论
                              └─ No  → 开启新 Round
```

---

## 4. 懒惰委托识别表

| 禁止表达 | 原因 | 正确做法 |
|---------|------|---------|
| "基于你的发现修复 bug" | 子 agent 不知道"你的发现"是什么 | 把发现内容写进 prompt |
| "继续处理那个问题" | 子 agent 没有上下文 | 重述问题和期望 |
| "参考上面的分析" | 子 agent 看不到"上面" | 把分析结论写进 prompt |
| "按照之前的方式处理" | 子 agent 不知道"之前的方式" | 把方式描述清楚 |

---

## 5. 子子 agent 派发规范

当子 agent 发现任务可以进一步拆分时，可以再派发 Task。

**子 agent 在 prompt 中获得授权后**：

1. 使用同一个 `<ASSET_DIR>`（从主 agent 的 prompt 中获取）
2. 子子 agent 的资产写入 `<ASSET_DIR>/sub/<task-name>.md`
3. 子子 agent 的 return value 格式相同
4. 子 agent 在自己的资产文件中记录派发了哪些子子 agent

---

## 6. 跨阶段衔接清单

当从上一阶段的调研结果继续推进 cc-evil-mode 任务时：

- [ ] 确认上一阶段资产文件路径（询问用户或从对话中获取）
- [ ] 用 `read_file` 读取关键资产文件
- [ ] 在并行分析输出中写明"基于上一阶段调研结论"
- [ ] ASSET_DIR 使用新的时间戳（不与上一阶段路径冲突）
- [ ] Round 1 的 Task prompt 中内联上一阶段的关键发现

---

## Teams vs subagent batch fallback decision matrix

| Signal | Choose | Reason |
|--------|--------|--------|
| 需要持续追问、改派、阻塞反馈 | Teams-first | named teammate 可被唤醒并保留上下文 |
| 需要 teammate-to-teammate DM 或共享 TaskList | Teams-first | batch subagent 不能互相通信 |
| 需要 rolling synthesis | Teams-first | lead 可收到单个 teammate 结果后继续追问 |
| 任务完全独立且只需一次性摘要 | subagent batch fallback | 扇出/扇入成本更低 |
| 已有 active team 且不能安全复用或关闭 | subagent batch fallback | 一个 lead 同时只能管理一个 team |
| 用户明确不用 Teams 或成本敏感 | subagent batch fallback | 尊重用户边界和成本 |
| 当前环境 Teams 不可用 | subagent batch fallback | 不阻塞任务执行 |

---

## Teams-first status reporting template

blocked / failed / partial / needs-human 不能伪装成 completed。汇报必须包含：

```text
task_id: <任务 ID>
status: blocked | failed | partial | needs-human
reason: <为什么不能完成>
evidence: <日志、文件、验证结果或观察摘要>
next_action: <建议 lead 追问、改派、重试、fallback 或请求用户裁决>
asset_path: <相关资产路径；没有则写 none>
```

---

## ack, timeout and 熔断 rules

- 关键依赖消息必须要求 `ack task_id`。
- 未收到 ack 时，不得把依赖视为满足。
- teammate 长时间无响应时，lead 先 SendMessage 追问一次，再决定改派、fallback 或 human escalation。
- 同一问题连续 3 轮无新信息时触发熔断。
- 同一实现连续 3 轮修复仍验证失败时触发熔断。
- 熔断后停止扩散，报告当前证据、剩余风险和需要用户裁决的点。

---

## human escalation triggers

以下情况必须 human escalation：

- 授权边界不清。
- verifier 与 implementer 结论冲突。
- 是否 commit、merge、push、删除文件、清理 worktree 不确定。
- 自动验证无法判断是否通过。
- timeout 或熔断后仍存在关键风险。
- teammate 请求的操作超出原始授权范围。
