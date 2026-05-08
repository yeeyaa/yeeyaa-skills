# Examples

7 个核心命令的真实对话示例 + AI 背景调研 + deal + 首次使用 + 迁移示例。Agent 拿不准时回到这里看一遍。

---

## 1. save

### 1.1 自然语言（默认带 AI 背景调研，多角色）

```
用户：今天在 36 氪活动上认识了张三，他是冻干食品公司「鲜冻」的 CEO，电话 13800001111，加了微信 zhangsan_freeze。聊了渠道合作，他人很有意思，越野跑爱好者，他还提到太太怀二胎了。
```

Agent 流程：
1. 解析字段（含 family / interests）
2. 在 `contacts/` 模糊匹配 → 未命中
3. roles 推断：聊渠道合作 + 是 CEO → `[customer]`；"人很有意思 / 越野跑爱好者" 暗示有私人话题 → 暂不加 friend，等关系升温
4. AI 背景调研（company 非空 + roles 含 customer）

```markdown
## 联系人草稿

**操作**: 🆕 新增

| 字段 | 值 |
|---|---|
| 姓名 | 张三 |
| 公司 / 职位 | 鲜冻 / CEO |
| 联系方式 | 电话: 13800001111 / 微信: zhangsan_freeze |
| 行业 | 冻干食品 |
| roles | [customer] |
| lifecycle | new |
| priority | medium |
| 来源 / 怎么认识 | 36氪活动 / 2026-04-25 36 氪活动 |
| interests | [越野跑] |
| family | 太太怀二胎中 |
| 标签 | [冻干食品, 渠道合作] |

**备注**: CEO，做水果冻干，对渠道合作感兴趣。

---

### 🔍 AI 背景调研（自动搜索 · 信任度: 中）

**业务**：冻干食品初创公司，主打水果/海鲜冻干，面向 to C 电商渠道。

**关键信息**
- 2024 年完成天使轮（约 1500 万）
- 团队约 30 人，工厂位于山东
- 近期上线便利店渠道试点

**关于张三（公开信息）**
- 鲜冻创始人，曾任某食品集团供应链负责人
- 知乎/小红书有少量行业分享，关注消费品创新

**可能切入点**
- 渠道分销 / 数字化运营 / 供应链协同

> 来源：公开网络搜索（3 条引用）。

---
确认 → 写入档案；如某段不准说"删掉融资那段"或"不要 AI 背景"
```

用户："确认" → 写入 `contacts/contact_000017.md`、追加 `index.md`、`log.md`。

### 1.2 多角色 + 介绍人

```
用户：王经理（36 氪 BD）介绍我认识的张三，他帮我对接了好几个客户。
```

Agent 在 contacts 找到 [[contact_000004]] 王经理，张三未存档：

```markdown
## 联系人草稿

**操作**: 🆕 新增

| 字段 | 值 |
|---|---|
| 姓名 | 张三 |
| roles | [customer]                    ← 推断 |
| referred_by | [[contact_000004]] 王经理   ← 自动建立转介绍链 |
| ...

> 同时建议给 [[contact_000004]] 王经理 的 referrals 字段加上 contact_000017。是否一并处理？(yes / no)
```

用户："yes" → 同时更新 [[contact_000004]] 的 referrals 数组。

### 1.3 跳过 AI 背景

```
用户：存一下王五，鼎峰资本投资经理，139-2233-4455，roles: investor。不要搜直接存。
```

Agent 识别"不要搜" → 跳过调研：

```markdown
## 联系人草稿

**操作**: 🆕 新增

| 字段 | 值 |
|---|---|
| 姓名 | 王五 |
| 公司 / 职位 | 鼎峰资本 / 投资经理 |
| 电话 | 139-2233-4455 |
| roles | [investor] |
| lifecycle | new |

> 已按你要求跳过 AI 背景调研。

---
确认请回复 "确认"。
```

### 1.4 命中已有 + 角色升级

```
用户：上次张三还介绍了他朋友给我，我们三个一起吃了顿饭，挺投缘的。
```

Agent 在 contacts 找到 [[contact_000017]] 张三：

```markdown
## 联系人草稿

**操作**: ♻️ 更新 → [[contact_000017]] 张三

| 字段 | 旧值 | 新值 |
|---|---|---|
| roles | [customer] | [customer, friend]     ← "挺投缘" 暗示升级 |
| lifecycle | new | warm                      ← 已第 3 次接触 |

> 你说还认识了他的朋友，是否要先存一下那位朋友？回复 "存一下 ..." 进入新一轮 save。
> 这次三人饭局是否要记一次互动？(yes / no)
```

---

## 2. log

### 2.1 描述电话

```
用户：刚和张三通了电话 30 分钟，聊了 demo 的反馈。他对功能 A 比较满意，但担心定价。约定下周二再通话确认报价。
```

Agent 回复：

```markdown
## 互动草稿

**联系人**: [[contact_000017]] 张三 / 鲜冻
**类型**: call
**总结**: Demo 反馈 + 定价顾虑，约定 5/12 电话确认报价

**正文将写入**:
> 通话 30 分钟。客户对功能 A 满意；对定价存在顾虑（认为偏高，可能在比价）。
> 待办：下周二（5/12）电话确认报价。

**同步更新 contact**:
- last_at: 2026-05-08T15:30:00+08:00
- next_at: 2026-05-12
- next_action: 电话确认报价
- 💡 lifecycle 升级建议：当前 warm，本次为第 5 次互动且对方主动约下次通话，建议升级到 `active`，是否一并更新？

---
确认请回复 "确认"，回复 "确认 升级 active" 一并升级。
```

### 2.2 客户匹配失败

```
用户：跟「李明」约了下周咖啡。
```

Agent 在 contacts 找不到「李明」：

```
没找到名为「李明」的联系人。
- 回复 "存一下 李明 ..."  → 切到 save 流程
- 或先告诉我他的公司/电话，我帮你存
```

---

## 3. today

```
用户：今日待跟进
```

```markdown
## 今日全景 — 2026-05-08（周五）

### 🔴 过期跟进（2 条）
1. [[contact_000003]] | 王芳 | 蓝湾科技 | [customer] | 上次: 12 天前 | 待办: 发报价（过期 5 天）
2. [[contact_000011]] | 周强 | 远景智能 | [customer] | 上次: 8 天前 | 待办: 电话确认（过期 2 天）

### 🟡 今日跟进（1 条）
1. [[contact_000017]] | 张三 | 鲜冻 | [customer, friend] | 待办: 电话确认报价

### 🟢 高优冷接触（1 条）
1. [[contact_000005]] | 孙莉 | AA智能 | [customer] | priority: high | 上次: 47 天前

### 🎂 今日生日（1 条）
1. [[contact_000022]] | 李雪 | 雪冻坊 | [partner] | 建议: 发条祝福微信，可提她去年发的产品庆祝瞬间

### 📅 本周生日预告（2 条）
- 周日 5/10 — [[contact_000031]] | 周强（[friend]）
- 下周一 5/11 — [[contact_000007]] | 老李（[investor, friend]）

---
共 7 条。输入编号快速记录（如 "记录 1"）。
```

如有引用问题：

```
⚠️ 检测到 1 条互动引用了不存在的联系人（执行 /crm_audit 查看详情）
```

---

## 4. view（含关系图 + 即时建议）

```
用户：看一下张三
```

输出（参考 SKILL.md 4.view 章节的完整模板）。要点：

- 顶部档案（含 roles / lifecycle / 联系方式 / 行业 / 城市 / 生日剩余天数 / expertise / interests / family / socials）
- AI 背景段（从正文读取，不重新调研）
- 最近互动（按时间倒序，至多 5 条）
- 下次跟进
- 关联商机（如有）
- 🕸️ 关系网络（介绍人 / 他介绍给我的人）
- 💡 即时建议（不写入）

---

## 5. list

### 5.1 字段过滤

```
用户：roles: customer AND lifecycle: warm
```

```markdown
## 联系人列表 — 4 条

| 联系人 | 公司 | roles | lifecycle | priority | 下次 |
|---|---|---|---|---|---|
| [[contact_000017]] | 鲜冻 | [customer, friend] | warm | medium | 5/12 |
| [[contact_000005]] | AA智能 | [customer] | warm | high | 5/15 |
...
```

### 5.2 自然语言时间窗口

```
用户：本月生日有谁？
```

```markdown
## 联系人列表（本月生日）— 6 条

| 日期 | 联系人 | roles | 关系 |
|---|---|---|---|
| 5/8 (今天) | [[contact_000022]] 李雪 / 雪冻坊 | [partner] | 上次: 12 天前 |
| 5/10 | [[contact_000031]] 周强 | [friend] | 上次: 30 天前 |
| 5/11 | [[contact_000007]] 老李 / 鼎峰 | [investor, friend] | 上次: 78 天前 ⚠️ 久未联系 |
...
```

### 5.3 维度分组

```
用户：按角色看
```

参考 SKILL.md 5.list 章节的输出模板。

---

## 6. touch（久未联系）

```
用户：谁需要联系一下了？
```

```markdown
## 久未联系 — 检查日 2026-05-08

### 🔥 close 关系（>60 天）— 2 条
1. [[contact_000007]] | 老李 / 鼎峰 | [investor, friend] | 上次: 78 天前 | 5/11 是他生日，可以提前一天发个语音
2. [[contact_000050]] | 王老师 / 北大 | [mentor] | 上次: 90 天前 | 建议: 发条微信汇报近况，约下次喝茶

### 🟢 active 关系（>30 天）— 3 条
1. [[contact_000004]] | 王经理 / 36 氪 | [partner] | 上次: 45 天前 | 他介绍过你 3 个客户，建议感谢一下并同步进展

### 🟡 warm 关系（>90 天）— 5 条
...

### 🔵 new 关系（>21 天，需要激活否则失联）— 2 条
1. [[contact_000056]] | 林总 / 永辉 | [other] | 上次: 28 天前（还在 new 阶段没升温）

### 💤 dormant — 3 条
（睡眠中，按需激活）

---
共 15 条。建议每天处理 3-5 条，不要把"维护人脉"做成压力源。
```

---

## 7. connector（找介绍人 / 反查人脉）

### 7.1 行业 / 专长反查

```
用户：我想找懂消费品供应链的人聊聊
```

```markdown
## 反查人脉 — "想找懂消费品供应链的"

### 直接候选（expertise 含相关词）
1. [[contact_000017]] 张三 / 鲜冻 [customer, friend] | close
   expertise: [食品供应链, 冻干工艺]
   建议: 已是 close 关系，可直接微信问

2. [[contact_000043]] 林总 / 永辉某 BU [other] | warm
   expertise: [零售供应链]
   建议: warm 关系，先聊几句铺垫再请教

### 间接候选（行业 + 城市匹配，可能能介绍）
3. [[contact_000031]] 周强 / 投资人 [investor, friend] | active
   投过几个食品公司，可能认识相关人；可以请他介绍

---
建议从 close 开始问。
```

### 7.2 想接触某家公司

```
用户：我想接触一下永辉，看我认识谁能介绍
```

```markdown
## 反查人脉 — "想接触永辉"

### 直接命中（contact 在永辉）
1. [[contact_000043]] 林总 / 永辉某 BU [other] | warm
   建议: 直接联系

### 行业候选（同 industry: 零售/连锁）
2. [[contact_000061]] 赵总 / 大润发 [customer] | warm
   建议: 同行可能熟，问他能否引荐

### 投资人候选（投过零售类公司，可能有人脉）
3. [[contact_000031]] 周强 / 投资人 [investor, friend] | active
   建议: 周强口袋里通常有连锁零售人脉
```

---

## 可选：deal 创建

```
用户：给鲜冻建一个商机：渠道合作项目，预期 50 万，6 月底关单
```

Agent 检测到 `~/wiki_crm/deals/` 不存在 → 先 mkdir，然后：

```markdown
## 商机草稿

**联系人**: [[contact_000017]] 张三 / 鲜冻
**商机名**: 渠道合作项目
**stage**: lead
**amount**: 500000
**expected_close_at**: 2026-06-30

**正文将写入**:
> 客户主动提出做渠道分销，关注产品稳定性和定价灵活性。
> 关键人：张三（决策）、采购总监李明（执行）。

---
确认请回复 "确认"。
```

确认后写 `deals/deal_000001.md` + 追加 index.md + log.md。

---

## 首次使用（端到端）

```
用户：存一下名片：张三 鲜冻 CEO 138...
```

Agent 检测到 `~/wiki_crm/contacts/` 不存在：

```
看起来这是第一次使用 yeeyaa-solo-crm，我先初始化一下。
```

执行：

```bash
mkdir -p ~/wiki_crm/contacts ~/wiki_crm/interactions
```

写入 `index.md` 和 `log.md` 模板，然后回：

```
✅ 已初始化 ~/wiki_crm/

继续刚才的请求 → save: 张三 / 鲜冻 / CEO / 138...
```

接着进入 save 草稿流程。

---

## 旧版迁移（一次性）

```
用户：我有一批旧的 customers/customer_*.md 文件，怎么迁移到新的 contacts 模型？
```

Agent 引导：

```markdown
旧版 → 新版迁移分两步：

**Step 1（用户在 ~/wiki_crm/ 下手动执行）**：

\`\`\`bash
mv customers contacts
cd contacts && for f in customer_*.md; do mv "$f" "${f/customer_/contact_}"; done && cd ..
find contacts interactions deals -name '*.md' 2>/dev/null \\
  | xargs sed -i '' \\
    -e 's/^type: customer$/type: contact/' \\
    -e 's/^id: customer_/id: contact_/' \\
    -e 's/^customer_id: customer_/contact_id: contact_/' \\
    -e 's/\\[\\[customer_/[[contact_/g'
\`\`\`

> macOS 用 `sed -i ''`，Linux 去掉那对引号。

**Step 2（让我帮你做字段映射）**：

回复 "开始迁移字段"，我会逐个文件读取，把旧 status/priority/etc. 映射到新 lifecycle/roles：

- status: potential → lifecycle: new + roles: [customer]
- status: customer → lifecycle: close + roles: [customer]
- status: lost → lifecycle: archived + roles: [customer]
- 其他映射规则见 SKILL.md「从旧版 customer 模型迁移」

**Step 3**: 跑 /crm_audit 检查引用完整性。
```
