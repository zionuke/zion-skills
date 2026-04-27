# 验证模式

## 模式概述

**触发词**：「验证」、「校验」、「检查」、「测试」

**一句话描述**：默认由 implementer teammate 产出结果，再由不同 verifier teammate 或 lead 独立验证；验证失败后通过 SendMessage 修正或 human escalation 闭环。

---

## Teams-first boundary

Verification mode uses Teams-first when implementer and verifier should be separated. The implementer produces the result and asset path; a different verifier, teammate, or team-lead performs independent verification. The implementer cannot be the only verifier.

Use batch fallback for one-shot read-only review or bounded generate→verify→fix rounds where waiting for each batch is acceptable.

## Teams-first flow

> 路径约定：此模式下的资产目录使用 `<tmp-root>/evil-mode/<session_id>/` 占位写法；Claude Code 默认使用 `.claude/tmp/` 作为 `tmp-root`。

1. **分离职责**：lead 为 implementer teammate 和不同的 verifier teammate/lead 创建 TaskList 条目，明确验收标准、资产路径、验证命令或检查清单。
2. **implementer 产出**：lead 通过 SendMessage 唤醒 implementer；implementer 完成实现或生成内容后，同步结果摘要、asset path、已运行检查和已知风险到 TaskList。
3. **independent verifier**：lead 唤醒不同 verifier teammate 或由 lead 自行验证；verifier 必须读取 implementer 的 asset path，并按明确标准独立检查，不能只复述 implementer 结论。
4. **同步验证结果**：verifier 将通过/失败、证据、复现步骤、失败项和建议修正同步到 team-lead 或 TaskList。
5. **verification failed 修正回路**：如果 verification failed，lead 用 SendMessage 把具体失败项发给 implementer 修正；修正后 verifier 重新验证，并更新 TaskList/asset 状态。
6. **human escalation**：如果连续修正仍失败、验收标准冲突、权限不足或需要产品判断，lead 停止自动循环并升级给 human escalation，报告当前最佳结果、失败证据和需要人类决策的问题。
7. **完成条件**：验证通过，或 lead 明确报告未通过状态与 human escalation；implementer 不能作为唯一 verifier。

示例状态：

```text
✅/❌ 验证结果
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
implementer: [name] / TaskList #[id]
verifier: [name or lead] / TaskList #[id]
asset path: <ASSET_DIR>/result.md
结果: [passed | verification failed | needs-human]
证据: [命令、检查项、复现信息]
下一步: [完成 | SendMessage 修正 | human escalation]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Batch fallback flow

仅当 Teams 不适合或不可用，且验证是 one-shot read-only review，或可接受等待每批返回的 bounded generate→verify→fix rounds 时，才使用旧批次流程。

1. lead 派发生成 Task，要求输出内容和资产路径。
2. lead 收到生成结果后，派发验证 Task，并在 prompt 中内联生成内容或资产摘要。
3. 验证 Task 输出通过/不通过和具体问题列表。
4. 如不通过，lead 可派发修正 Task，内联原始内容和问题列表；修正后回到验证 Task。
5. 连续修正 3 次仍不通过时，lead 输出当前最佳结果、已知问题列表和需要人工判断的事项。

适用场景：翻译质量校验、代码逻辑正确性验证、文档完整性检查、生成内容的格式合规性验证。
