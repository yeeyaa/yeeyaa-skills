# Audit — 健康检查

用户说「检查 wiki / 跑一下 audit / `/crm_audit`」时执行。由 LLM 直接 grep + 读文件完成，**不依赖任何脚本**。

---

## 检查项

| # | 项 | 怎么查 |
|---|---|---|
| 1 | 必填字段 | 读所有 contact / interaction / deal 的 frontmatter，对照 [`schema.md`](schema.md) 的必填清单 |
| 2 | 枚举值 | `lifecycle` ∈ new/warm/active/close/dormant/archived；`priority` ∈ low/medium/high；`roles` 每项 ∈ 10 值枚举；`kind` ∈ call/meet/wechat/email/other；`stage` ∈ lead/qualifying/proposal/closing/won/lost |
| 3 | 引用完整性 | `interaction.contact_id` / `deal.contact_id` / `contact.referred_by` / `contact.referrals[*]` 引用的 contact 文件是否存在 |
| 4 | ID 格式 | `contact_\d{6}` / `interaction_\d{8}_\d{3}` / `deal_\d{6}` |
| 5 | Index 同步 | `index.md` 是否覆盖所有 contact / interaction / deal 文件 |
| 6 | 转介绍链双向一致性 | 若 A.referred_by = B，则 B.referrals 应包含 A；不一致给警告 |
| 7 | 旧版残留 | 是否还存在 `type: customer` / `customer_id:` / `[[customer_` 字样（迁移未完成） |

---

## 输出模板

```markdown
## CRM Wiki 健康报告 — 2026-05-08

### 概览
- Contacts: 86 | Interactions: 312 | Deals: 4

### 检查结果

✅ 1. 必填字段: 全通过
✅ 2. 枚举值: 全通过
❌ 3. 引用完整性: 1 个问题
   - [[interaction_20260508_003]] 引用了不存在的 contact_000099
✅ 4. ID 格式: 全通过
⚠️ 5. Index 同步: 1 处缺漏
   - contacts/contact_000086.md 未出现在 index.md
⚠️ 6. 转介绍链: 1 处不一致
   - [[contact_000017]].referred_by = [[contact_000004]]，但 [[contact_000004]].referrals 未包含 contact_000017
✅ 7. 旧版残留: 全通过（迁移已完成）

---
总计: 4/7 ✅ | 1 ❌ | 2 ⚠️

### 修复建议
1. interaction_20260508_003：核对 contact_id 是否打错（接近的 ID 有 contact_000019），或删除孤立互动
2. index.md：在「## Contacts」段补一行 `- [[contact_000086]] | ...`
3. [[contact_000004]].referrals 数组追加 contact_000017
```

---

## 处理建议

| 严重度 | 类型 | 默认动作 |
|---|---|---|
| ❌ 错误 | 引用不存在 / 必填缺失 / 枚举错误 / ID 格式错误 / 旧版残留 | 列出每条 + 给修复建议；用户确认后再修 |
| ⚠️ 警告 | Index 不同步 / 转介绍链不一致 | 询问用户是否一键修复（让 agent 直接补） |
| ✅ 通过 | — | 不输出明细 |

不要自动修复，所有变更必须等用户确认。

---

## 触发"旧版残留"检查的常见原因

1. 迁移命令执行了一半（只 mv 了文件没替换内容）
2. 新建文件时复制了旧模板（type: customer 没改）
3. 引用 `[[customer_XXXXXX]]` 双链未替换

发现旧版残留时，agent 应主动提示用户「跑一遍 SKILL.md 末尾的迁移命令，或让我帮你逐个文件改」。
