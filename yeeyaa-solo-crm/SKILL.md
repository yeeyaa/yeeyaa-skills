---
name: yeeyaa-solo-crm
description: "面向 OPC（一人公司）/ Solo Sales / 小团队的极简关系底座。基于 Markdown wiki 统一管理客户、朋友、合作伙伴、投资人、导师、同事、供应商、媒体、家人等所有联系人；支持联系人录入、互动记录、跟进列表、档案查询、客户列表、久未联系名单、人脉关系图、反向找介绍人。当用户提到客户、联系人、名片、人脉、跟进、互动、CRM、关系管理、转介绍、生日提醒、找人介绍、刷新背景等场景，或描述了商务/社交接触（见面、通话、微信、邮件、收到名片）时，应自动加载本 Skill。"
disable-model-invocation: false
metadata:
  hermes:
    tags: [crm, contacts, network, sales, follow-up, opc, solo, relationship]
    category: productivity
    related_skills: []
---

# yeeyaa-solo-crm — 关系底座

OPC 的关系网络底座。所有人——客户、朋友、合作伙伴、投资人、导师、同事、供应商、媒体、家人——都是 `contact`，用 `roles` 数组表达多重角色（一个人可以同时是客户和朋友）。

**设计原则**：
- 一人一档（绝不重复）
- 能即时算的不存
- 关系强度（lifecycle）和销售阶段（deal.stage）解耦
- 默认值够好就不让用户配置

---

## 命令一览

| 命令 | 用户表达示例 | 行为 |
|---|---|---|
| **save** | 存名片、加联系人、刚和 XX 见了 / 加了微信 | 解析 → 自动调研 → 草稿 → 确认 → 写 contact |
| **log** | 记一下、刚和 XX 通话/聊微信、和 XX 见面了 | 识别 contact → 草稿 → 确认 → 写 interaction + 同步 contact |
| **today** | 今日待跟进、今天要做什么、/crm_today | 今日跟进 + 今日生日 + 本周生日预告 |
| **view** | 看 XX 档案、查 XX、XX 是谁 | 档案 + AI 背景 + 最近互动 + 关系图 + 即时建议 |
| **list** | 联系人列表、按角色看、按行业分、本月生日、status: warm | 字段过滤 + 维度分组 |
| **touch** | 久未联系、谁需要联系一下了 | 按 lifecycle 分层阈值的久未联系名单 |
| **connector** | 我认识谁能介绍 XX、谁懂 YY、找个人帮我连到 ZZ | 反查 expertise / industry / city，给 connector 建议 |

附加：[`AI 背景调研`](#ai-背景调研)（save 时默认触发）；[`deal` 流程](#可选商机deal-流程)（仅当用户明确说"建商机"）；[`audit`](audit.md) 健康检查。

---

## 文件结构

```
~/wiki_crm/
├── index.md            # 内容目录（写入时同步追加）
├── log.md              # 操作日志
├── contacts/
│   └── contact_000001.md
├── interactions/
│   └── interaction_20260508_001.md
└── deals/              # 仅在主动建商机时存在
    └── deal_000001.md
```

文件命名 / Schema / 校验规则详见 [`schema.md`](schema.md)。

---

## 首次使用

判断 wiki 是否存在：检查 `~/wiki_crm/contacts/` 是否存在。

不存在时执行：

```bash
mkdir -p ~/wiki_crm/contacts ~/wiki_crm/interactions
```

并写入两个空模板（格式见 [`schema.md`](schema.md) 末尾）：`~/wiki_crm/index.md`、`~/wiki_crm/log.md`。

完成后回一句：`✅ 已初始化 ~/wiki_crm/`，然后继续用户原本的请求。

> 想换路径？用软链接 `ln -s /your/path ~/wiki_crm`。Skill 不支持运行时配置。

---

## 通用约定

### 1. Draft-Confirm-Write（先草稿，后确认，再写）

`save` / `log` 一律先生成草稿展示给用户，**不写入磁盘**，等用户回复 "确认 / yes / OK" 才写。绝不偷偷写。

### 2. Wikilink 风格

所有 contact / interaction / deal 引用统一用双链：`[[contact_000001]]`、`[[interaction_20260508_001]]`、`[[deal_000001]]`。

### 3. 写入后必须更新 index.md 和 log.md

**index.md** 追加一行（按类型归到对应小节），**log.md** 追加一条 `## [YYYY-MM-DD] action | subject`。

### 4. 不存派生数据

`last_at` / `next_at` / `next_action` 写在 contact 上是因为查询频繁。其他派生数据（如某 contact 的所有互动列表、最近 summary）不要存字段，view 时即时 grep `contact_id: contact_XXXXXX` 计算即可。

### 5. lifecycle 和 deal.stage 是两个轴

| 轴 | 字段 | 含义 |
|---|---|---|
| 关系活跃度 | `contact.lifecycle` | new / warm / active / close / dormant / archived，所有 contact 通用 |
| 销售阶段 | `deal.stage` | lead / qualifying / proposal / closing / won / lost，仅在创建 deal 时用 |

---

## 1. save（存联系人）

**触发**：见命令表。

### 流程

1. 解析输入抽取字段（name 必填，其他能填则填）。
2. 自动推断 `roles`（依据触发词）：
   - "客户、潜在客户、商务、采购" → `[customer]`
   - "朋友、好哥们、聚会" → `[friend]`
   - "合作、合作伙伴、联盟" → `[partner]`
   - "投资人、VC、天使、出资" → `[investor]`
   - "导师、教练、顾问" → `[mentor]`
   - "前同事、同事" → `[colleague]`
   - "媒体、记者、播主" → `[media]`
   - 多重角色 → 数组多值
   - 无法判断 → `[other]`，等用户确认时修正
3. 在 `contacts/` 中模糊匹配 `name` / `company` / `phone` / `wechat` / `email`。
4. 命中已有 contact → 切换为「更新」模式（标记新字段、新 role）。
5. 命中且用户描述了一次接触 → 主动澄清"这是更新档案 + 同时记一次互动吗？"。
6. **AI 背景调研**（默认开启，详见 [AI 背景调研](#ai-背景调研)）：
   - 新建 + `company` 非空 + 是真实公司名 → 自动搜索；roles 含 customer/partner/investor 时优先调研
   - 用户说"不要搜" → 跳过
   - 无搜索工具 → 跳过 + 一行说明
7. 生成草稿卡片，等确认。
8. 确认后：写 `contacts/contact_XXXXXX.md`（含正文 `## 🔍 AI 背景` 段，如有）+ 追加 index.md + log.md。

### 草稿骨架

```markdown
## 联系人草稿

**操作**: 🆕 新增 / ♻️ 更新

| 字段 | 值 |
|---|---|
| 姓名 | ... |
| 公司 / 职位 | ... |
| 联系方式 | 电话 / 微信 / 邮箱 |
| 城市 / 行业 | ... |
| roles | [customer, friend] |
| lifecycle | new |
| priority | medium |
| 来源 / 怎么认识 | ... |
| socials | linkedin: ... / xhs: ... |
| 备注 | ... |

---
### 🔍 AI 背景调研（自动搜索 · 信任度: X）
[业务 / 关键信息 / 关于本人（如公众人物）/ 可能切入点]

---
确认 → 写入档案；如某段不准说"删掉 X 那段"或"不要 AI 背景"
```

完整对话示例见 [`examples.md`](examples.md) 1.1。

---

## 2. log（记互动）

**触发**：见命令表。

### 流程

1. 在 `contacts/` 模糊匹配联系人名。
2. 没匹配到 → 提示"是否先存这个联系人？"，让用户切到 save。
3. 解析 `kind`（关键词表见下）和 `summary`。
4. 生成草稿（含建议的 `next_at` / `next_action`），等确认。
5. 确认后：
   - 写 `interactions/interaction_YYYYMMDD_NNN.md`
   - 同步更新 contact 的 `last_at` / `next_at` / `next_action`
   - 必要时建议 `lifecycle` 升级（如 new + 第 3 次互动 → 建议升 warm）
   - 追加 index.md + log.md

### kind 关键词

| 关键词 | kind |
|---|---|
| 电话、通话、打电话 | `call` |
| 见面、咖啡、线下、拜访、聚会 | `meet` |
| 微信、消息、语音、回复 | `wechat` |
| 邮件 | `email` |
| 其他 | `other` |

---

## 3. today（今日全景）

**触发**：见命令表。

### 内容

```markdown
## 今日全景 — 2026-05-08（周五）

### 🔴 过期跟进（N 条）
1. [[contact_000003]] | 王芳 | 蓝湾科技 | [customer] | 上次: 12 天前 | 待办: 发报价

### 🟡 今日跟进（N 条）
1. [[contact_000017]] | 张三 | 鲜冻 | [customer, friend] | 待办: 电话确认报价

### 🟢 高优冷接触（N 条）
1. [[contact_000005]] | 孙莉 | AA智能 | [customer] | priority: high | 上次: 47 天前

### 🎂 今日生日（N 条）
1. [[contact_000022]] | 李雪 | 雪冻坊 | [partner] | 建议发条祝福微信

### 📅 本周生日预告（N 条）
1. 周日 5/10 — [[contact_000031]] | 周强（[friend]）

---
共 N 条。输入编号快速记录（如 "记录 1"）。
```

### 检索规则

| 分类 | 条件 | 排序 |
|---|---|---|
| 过期 | `next_at` < 今天，`lifecycle` 不是 archived | 最早过期优先 |
| 今日 | `next_at` = 今天 | priority 降序 |
| 高优冷 | `priority` = high，`last_at` 早于 30 天前，`lifecycle` 不是 archived | 最久未联系优先 |
| 今日生日 | `birthday` 的月日 = 今日 | — |
| 本周生日 | `birthday` 的月日 ∈ 未来 7 天 | 日期升序 |

> 生日字段为 `----MM-DD` 时也会匹配（不知年份不影响）。

---

## 4. view（看联系人）

**触发**：见命令表。

读 contact 文件（含正文里的 `## 🔍 AI 背景` 段）+ 即时 grep 互动 + 即时计算关系图，输出：

```markdown
## [[contact_000017]] 张三 / 鲜冻

- 职位: CEO | 城市: 上海徐汇 | 行业: 冻干食品
- 电话: 13800001111 | 微信: zhangsan_freeze | 邮箱: -
- roles: [customer, friend] | lifecycle: warm | priority: medium
- 来源: 36 氪活动（2026-04-25 36 氪活动）
- 生日: 1985-03-15（41 岁，本月已过）
- 专长: [食品供应链, 冻干工艺]
- 兴趣: [越野跑, 红酒]
- 家庭: 已婚，1 个 5 岁女儿
- 社交: linkedin · xhs（@张三冻干）

**备注**: CEO，做水果冻干，对渠道合作感兴趣。

### 🔍 AI 背景（2026-05-08 搜索 · 信任度: 中）
冻干食品初创公司，主打水果/海鲜冻干，to C 电商渠道。
- 2024 天使轮 1500 万
- 近期上线便利店渠道试点

### 最近互动 (3 条)
- 2026-05-08 call: Demo 反馈 + 定价讨论 → [[interaction_20260508_002]]
- 2026-05-01 wechat: 发送 demo 链接 → [[interaction_20260501_004]]
- 2026-04-25 meet: 36 氪活动初次见面 → [[interaction_20260425_001]]

### 下次跟进
- 2026-05-12 | 电话确认报价

### 关联商机
- [[deal_000001]] | 渠道合作 | proposal | 500000 | 6/30

### 🕸️ 关系网络
- 介绍人: [[contact_000004]] 王经理（36 氪连接）
- 他介绍给我: [[contact_000019]] 北极、[[contact_000023]] 极北

### 💡 即时建议（不写入档案）
1. 报价分两档（标准 / 渠道折扣），让客户在比价中倾向你
2. 5/12 电话前先发条微信预热，避免冷启动
3. 张三孩子刚 5 岁，下次见面带个小礼物会很加分（family 字段）
```

> AI 背景段是从正文读出来的，不会重新调研；想刷新说"刷新 XX 的背景"。
> 即时建议每次 view 重新生成，不写入档案。

---

## 5. list（联系人列表 / 搜索）

**触发**：见命令表。

支持的输入：

```
# 字段过滤
roles: customer
lifecycle: warm
priority: high
industry: 冻干食品
city: 北京
tags: B2B

# 时间窗口
超过 30 天没联系
本周新增
next_at < 2026-05-15
本月生日
本周生日

# 组合
roles: customer AND lifecycle: warm
roles: investor OR partner

# 维度分组
按角色看
按 lifecycle 看
按行业分
按城市分
```

### 输出（默认表格）

```markdown
## 联系人列表 — N 条 (筛选: roles: customer AND lifecycle: warm)

| 联系人 | 公司 | roles | lifecycle | priority | 下次 |
|---|---|---|---|---|---|
| [[contact_000017]] | 鲜冻 | [customer, friend] | warm | medium | 5/12 |
```

### 维度分组示例

```
用户：按角色看
```

```markdown
## 联系人列表（按 roles）— 共 86 条

### customer (23)
- [[contact_000017]] | 鲜冻 / 张三 | warm | high | 5/12
- ...

### friend (28)
- [[contact_000031]] | / 周强 | active | medium | -
- ...

### investor (5)
- ...

### partner (12)
- ...

### mentor (3)
### colleague (12)
### supplier (4)
### media (2)
### family (5)
### other (8)
```

---

## 6. touch（久未联系名单）

**触发**：见命令表。

按 `lifecycle` 分层使用不同的阈值——关系越紧密，可容忍的间隔越长（避免硬塞太多任务）；关系越松散反而越容易彻底失联，要更早提醒。

| lifecycle | 久未联系阈值 | 解释 |
|---|---|---|
| `close` | 60 天 | 紧密关系容忍稍长间隔 |
| `active` | 30 天 | 应保持频繁互动 |
| `warm` | 90 天 | 季度级 touch |
| `new` | 21 天 | 新认识必须及时升温否则失联 |
| `dormant` | 触发即列出 | 已经睡了，提醒激活 |
| `archived` | 不列入 | 已归档不打扰 |

### 输出

```markdown
## 久未联系 — 检查日 2026-05-08

### 🔥 close 关系（>60 天）— N 条
1. [[contact_000007]] | 老李 / 鼎峰 | [investor, friend] | 上次: 78 天前 | 建议: 发条问候微信

### 🟢 active 关系（>30 天）— N 条
1. [[contact_000004]] | 王经理 / 36 氪 | [referrer, partner] | 上次: 45 天前

### 🟡 warm 关系（>90 天）— N 条
...

### 🔵 new 关系（>21 天，需要激活否则失联）— N 条
...

### 💤 dormant — N 条
...

---
共 N 条。建议每天处理 3-5 条，不要把"维护人脉"做成压力源。
```

---

## 7. connector（找介绍人 / 反查人脉）

**触发**：见命令表。用户表达："我想联系 XX 公司 / XX 行业的人，看看我认识谁能介绍"、"谁懂 YY 领域"、"我想约见 ZZ，找个 connector"。

### 反查逻辑

| 输入信号 | 匹配 | 优先级 |
|---|---|---|
| 行业 / 领域 | `industry` 字段 + `expertise` 字段 + `tags` | expertise 优先 |
| 公司 | 与该公司 `industry` 相同 + 同 `city` + 含相关 expertise 的 contact | industry 匹配优先 |
| 城市 / 地理 | `city` 字段 | — |
| 具体专长（"懂数据库 / 懂消费品供应链"） | `expertise` 字段精确匹配 | 关系越近越靠前（close > active > warm） |

### 输出

```markdown
## 反查人脉 — "想找懂消费品供应链的"

### 直接候选（expertise 含相关词）
1. [[contact_000017]] 张三 / 鲜冻 [customer, friend] | close | expertise: [食品供应链, 冻干工艺]
   建议: 已是 close 关系，可直接微信问

2. [[contact_000043]] 林总 / 永辉某 BU [other] | warm | expertise: [零售供应链]
   建议: warm 关系，先聊几句铺垫再请教

### 间接候选（行业 + 城市匹配，可能能介绍）
3. [[contact_000031]] 周强 / 投资人 [investor, friend] | active
   建议: 周强投过几个食品公司，可能认识相关人；可以请他介绍

---
注：close > active > warm > new 关系强度排序；建议从 close 开始问。
```

---

## AI 背景调研

新建/查看联系人时围绕 OPC 真正关心的 3 件事做轻量调研，避免百科罗列。

### 调研要回答的 3 个问题

| 问题 | 输出形式 | 用途 |
|---|---|---|
| 这家公司是做什么的？ | 1-2 句业务概述 | 判断是否值得花时间 |
| 关键信息 | 规模 / 融资 / 近期动态，2-3 条 | 起话头、找借口跟进 |
| 可能的合作切入点 | 1-2 条假设 | 准备下次沟通的钩子 |

如果是公众人物（CEO / 创始人 / KOL）且有公开内容，附加「关于 XXX（公开信息）」2-3 条。普通员工不调研个人。

### 触发时机

| 时机 | 行为 |
|---|---|
| save 创建新 contact 且 `company` 非空且看似真实公司，roles 含 `customer/partner/investor/mentor/media` | 自动调研，结果展示在草稿底部 |
| 用户主动："调研一下 XX / 看 XX 最近什么动态" | 主动调研（已存在 contact 也可触发） |
| 用户："刷新 XX 的背景" | 重搜，覆盖 `## 🔍 AI 背景` 段，时间戳更新 |
| 用户："不要搜 / 直接存" | 跳过 |

### 写入位置：contact 文件正文（不动 frontmatter）

写入 contact 文件时，调研结果作为正文 H2 段落 `## 🔍 AI 背景（YYYY-MM-DD 搜索 · 信任度: X）`。**不增加 frontmatter 字段**。

完整文件样例见 [`examples.md`](examples.md) 1.1。

### 信任度（2 档）

- **搜到了** → `信任度: 中` 或 `信任度: 高`（取决于来源是否权威）
- **搜不到** → 明说"未搜到 XX 的公开信息（不编造）"，**不 fallback 到 LLM 训练数据猜**

### 降级（不阻塞主流程）

| 场景 | 行为 |
|---|---|
| Agent 无可用网页搜索工具 | 跳过 + 草稿底部一行 `> 当前环境无网页搜索工具，跳过 AI 背景` |
| 搜索失败 / 限速 | 跳过 + 提示 |
| 搜到的明显是同名公司 | 不写入 + 提示 |
| 公司名含糊（"张三的公司"） | 不调研 |

---

## 可选：商机（deal）流程

> **默认不创建独立 deal 文件。** 销售推进直接用 `contact.lifecycle` 和 `contact.amount` 表达。

仅当用户明确说"给 XX 建商机"或"这个客户有多个项目要分开追"时，才创建独立 deal。Schema 见 [`schema.md`](schema.md) 的 Deal 部分。

### 何时升级到 deal

| 场景 | 建议 |
|---|---|
| 一个客户多个并行项目 | ✅ 拆 deal |
| 续约 / 二次销售 | ✅ 新建 deal |
| 单一项目还在沟通 | ❌ 用 contact.lifecycle / amount 即可 |

### 触发流程

用户说"给鲜冻建商机：渠道合作，预期 50 万，6 月底关单"：

1. 如果 `~/wiki_crm/deals/` 不存在 → `mkdir`。
2. 生成草稿，等确认。
3. 确认后写文件 + 追加 index.md + log.md。

---

## 健康检查

用户说「检查 wiki / `/crm_audit`」时执行。检查项和输出模板见 [`audit.md`](audit.md)。

---

## 从旧版 customer 模型迁移

如果 wiki 已有旧版 `customers/customer_XXXXXX.md` 文件，需要一次性迁移到 `contacts/contact_XXXXXX.md`：

### 迁移步骤（用户在 `~/wiki_crm/` 下执行一次）

```bash
# 1. 重命名目录
mv customers contacts

# 2. 重命名文件
cd contacts && for f in customer_*.md; do mv "$f" "${f/customer_/contact_}"; done && cd ..

# 3. 替换文件内容（type / id / customer_id 引用）
# macOS：sed -i ''；Linux：sed -i
find contacts interactions deals -name '*.md' 2>/dev/null \
  | xargs sed -i '' \
    -e 's/^type: customer$/type: contact/' \
    -e 's/^id: customer_/id: contact_/' \
    -e 's/^customer_id: customer_/contact_id: contact_/' \
    -e 's/\[\[customer_/[[contact_/g'
```

### 字段映射（agent 读取旧文件后自动改写）

| 旧字段 | 新字段 | 处理 |
|---|---|---|
| `type: customer` | `type: contact` | 替换 |
| `id: customer_NNNNNN` | `id: contact_NNNNNN` | 替换 |
| `status: potential` | `lifecycle: new` + `roles: [customer]` | 映射 |
| `status: active` | `lifecycle: active` + `roles: [customer]` | 映射 |
| `status: customer` | `lifecycle: close` + `roles: [customer]` | 映射 |
| `status: lost` | `lifecycle: archived` + `roles: [customer]` | 映射 |
| `status: inactive` | `lifecycle: dormant` + `roles: [customer]` | 映射 |
| 旧版 `next_at` 命名 | 不变 | — |
| 旧版没有的字段 | 缺省，保持空 | — |

迁移完成后跑一次 `/crm_audit` 检查引用完整性。

---

## 参考

- [`schema.md`](schema.md) — 完整字段定义、枚举值、校验规则、lifecycle 状态机
- [`examples.md`](examples.md) — 7 个核心命令的真实对话示例
- [`audit.md`](audit.md) — 健康检查项 + 输出模板
