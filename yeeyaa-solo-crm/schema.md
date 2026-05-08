# Schema

yeeyaa-solo-crm 的数据契约。每次写入 `contacts/` / `interactions/` / `deals/` 下的文件前，必须按本文档校验。

---

## 文件命名

| 类型 | 路径 | 文件名 |
|---|---|---|
| 联系人 | `contacts/` | `contact_XXXXXX.md` |
| 互动 | `interactions/` | `interaction_YYYYMMDD_NNN.md` |
| 商机 | `deals/`（可选） | `deal_XXXXXX.md` |

---

## Contact

### Frontmatter

```yaml
---
type: contact
id: contact_000001

# —— 基本身份 ——
name: ""                    # 必填
company: ""
position: ""
phone: ""
wechat: ""
email: ""
city: ""
industry: ""

# —— 角色与生命周期 ——
roles: []                   # 数组，至少 1 个：customer / friend / partner / investor / mentor / colleague / supplier / media / family / other
lifecycle: new              # new | warm | active | close | dormant | archived
priority: medium            # low | medium | high

# —— 来源与人脉网络 ——
source: ""                  # 自由文本：见面 / 朋友介绍 / 活动 / 抖音 / 公众号 / ...
met_at: ""                  # 何时何地认识，自由文本，如 "2026-04-25 36 氪活动"
referred_by: ""             # 介绍人：contact_XXXXXX 或姓名（未存档时）
referrals: []               # 他介绍给我的：[contact_XXXXXX, ...]

# —— 关系维护 ——
birthday: ""                # YYYY-MM-DD；不知年份用 ----MM-DD（如 ----03-15）
expertise: []               # 专长/能提供：["前端", "投资", "供应链"]
interests: []               # 兴趣：["徒步", "红酒", "桌游"]
family: ""                  # 家庭一句话："已婚，2 个孩子，太太在 X 公司"
socials:                    # 社交账号（任意子字段可缺省）
  linkedin: ""
  xhs: ""
  zhihu: ""
  x: ""
  blog: ""
  wechat_official: ""

# —— 业务相关（仅 roles 含 customer 时填）——
amount: ""                  # 预期金额

# —— 通用 ——
tags: []
notes: ""                   # 综合备注：业务/性格/决策风格
last_at: ""                 # 上次互动时间，ISO8601
next_at: ""                 # 下次跟进/touch 时间
next_action: ""             # 下次动作描述
created_at: ""              # ISO8601，建议含时区
---

# 姓名 / 公司
正文自由 markdown。AI 背景段写在这里：## 🔍 AI 背景（YYYY-MM-DD 搜索 · 信任度: X）
```

### 必填字段

`type` / `id` / `name` / `roles`（至少 1 个）/ `lifecycle` / `priority` / `created_at`

### 校验规则

| 字段 | 规则 |
|---|---|
| `type` | 必须是 `contact` |
| `id` | 正则 `contact_\d{6}` |
| `name` | 非空 |
| `roles` | 非空数组，每项 ∈ `{customer, friend, partner, investor, mentor, colleague, supplier, media, family, other}` |
| `lifecycle` | ∈ `{new, warm, active, close, dormant, archived}` |
| `priority` | ∈ `{low, medium, high}` |
| `referred_by` | 若是 ID 形式，必须匹配 `contact_\d{6}` 且文件存在；若是姓名，允许 |
| `referrals` | 数组，每项匹配 `contact_\d{6}` 且文件存在 |
| `birthday` | 匹配 `\d{4}-\d{2}-\d{2}` 或 `----\d{2}-\d{2}` |
| `created_at` | ISO8601（含时区，默认 `+08:00`） |

---

## Lifecycle 状态机（建议，不强制）

```
                ┌─────────┐
                │   new   │  刚认识
                └────┬────┘
                     ↓
                ┌─────────┐
                │  warm   │  有过几次接触，关系升温
                └────┬────┘
                     ↓
                ┌─────────┐
                │ active  │  当前频繁互动
                └────┬────┘
                     ↓
                ┌─────────┐
                │  close  │  紧密人脉 / 核心客户
                └─────────┘

任一状态都可降级 ──→ ┌─────────┐ ──→ ┌──────────┐
                    │ dormant │     │ archived │
                    └─────────┘     └──────────┘
                    （超 N 天未联系 / 用户主动归档）
```

| 值 | 定义 | 何时设置 |
|---|---|---|
| `new` | 刚认识，1-2 次接触 | 默认值（save 时） |
| `warm` | 已有几次有效沟通 | 用户判断或 agent 建议 |
| `active` | 近期频繁互动 | 用户判断 |
| `close` | 紧密关系 / 核心人脉 | 用户主动设置 |
| `dormant` | 很久没联系，需要重新激活 | touch 命令检测建议 |
| `archived` | 不再来往（流失/离职/绝交） | 用户主动归档 |

非法转移（如 `archived → close`）只给警告不阻断；archived 是软删除，文件保留可随时恢复。

> 销售推进的具体阶段（lead/proposal/won/lost）写在 deal 文件的 `stage` 字段，不挤进 lifecycle。

---

## Roles 说明

| 值 | 含义 | 典型 |
|---|---|---|
| `customer` | 潜在/已成交客户 | 销售关系 |
| `friend` | 朋友 | 私人关系 |
| `partner` | 合作伙伴 / 战略联盟 | 业务合作 |
| `investor` | 投资人 / 出资方 | 资本关系 |
| `mentor` | 导师 / 顾问 | 学习关系 |
| `colleague` | 同事 / 前同事 | 职场关系 |
| `supplier` | 供应商 / 服务商 | 采购关系 |
| `media` | 媒体记者 / KOL | 传播关系 |
| `family` | 家人 / 亲戚 | 血缘关系 |
| `other` | 其他 | 兜底 |

一个 contact 可以有多个 roles，例如 `[customer, friend]` 表示既是客户也是朋友。

---

## Interaction

### Frontmatter

```yaml
---
type: interaction
id: interaction_20260508_001
contact_id: contact_000001          # 注意：原 customer_id 已重命名为 contact_id
kind: call                          # call | meet | wechat | email | other
summary: ""                         # 一句话总结
created_at: ""
---

# 主题
正文自由 markdown：聊了什么、客户态度、待办、感受。
```

### 校验规则

| 字段 | 规则 |
|---|---|
| `type` | `interaction` |
| `id` | `interaction_\d{8}_\d{3}` |
| `contact_id` | `contact_\d{6}`，引用文件必须存在 |
| `kind` | ∈ `{call, meet, wechat, email, other}` |
| `summary` | 非空 |
| `created_at` | ISO8601 |

---

## Deal（可选）

### Frontmatter

```yaml
---
type: deal
id: deal_000001
contact_id: contact_000001
name: ""
stage: lead                          # lead | qualifying | proposal | closing | won | lost
amount: ""
expected_close_at: ""                # YYYY-MM-DD
created_at: ""
---
```

### 校验规则

| 字段 | 规则 |
|---|---|
| `type` | `deal` |
| `id` | `deal_\d{6}` |
| `contact_id` | `contact_\d{6}`，引用必须存在 |
| `name` | 非空 |
| `stage` | ∈ `{lead, qualifying, proposal, closing, won, lost}` |
| `created_at` | ISO8601 |

---

## 索引文件模板

### `index.md`

```markdown
# CRM Index
> Last updated: YYYY-MM-DD | Contacts: N

## Contacts
- [[contact_000001]] | 张三 | 鲜冻 | [customer, friend] | warm | medium

## Interactions
- [[interaction_20260508_001]] | contact_000001 | call | Demo 反馈

## Deals
- [[deal_000001]] | contact_000001 | 渠道合作 | proposal
```

### `log.md`

```markdown
# CRM Log
> Format: `## [YYYY-MM-DD] action | subject`

## [2026-05-08] create | contact_000001
- 张三 | 鲜冻 | roles: [customer] | source: 36氪活动
```
