# yeeyaa-solo-crm

面向 OPC（一人公司）/ Solo Sales / 小团队的联系人与人脉管理 Skill。  
在一个本地 Markdown wiki 中统一管理客户、朋友、合作伙伴、投资人、导师等关系网络，并保留轻量 CRM 能力。

## 这个 Skill 解决什么问题

- 用一份档案统一管理所有联系人（`contact`），避免同一个人出现多份记录
- 把销售跟进和人脉维护放在一个系统里，不分裂
- 用自然语言完成录入、更新、查询、复盘和关系网络反查
- 新增联系人时可自动做背景调研，提升下一次沟通质量

## 快速开始

1. 把本目录放到可被 Agent 读取的 Skill 路径。
2. 在对话中直接说：`存一下名片：张三 鲜冻 CEO 138...`
3. 首次触发时会自动初始化 `~/wiki_crm/`（`contacts/`、`interactions/`、`index.md`、`log.md`）。

## 核心命令

- `save`：存联系人（默认附带背景调研，可跳过）
- `log`：记互动（自动同步 `last_at` / `next_at` / `next_action`）
- `today`：今日全景（跟进 + 今日生日 + 本周生日）
- `view`：看档案（含关系网络和即时建议）
- `list`：多维筛选与分组（roles / lifecycle / 行业 / 城市 / 生日等）
- `touch`：久未联系名单（按 lifecycle 分层阈值）
- `connector`：反向找介绍人（按 expertise / industry / city）

## 数据模型（简版）

- 主实体：`contact`
- 角色字段：`roles: []`（如 `customer`、`friend`、`partner`、`investor`）
- 生命周期字段：`lifecycle`（`new` / `warm` / `active` / `close` / `dormant` / `archived`）
- 可选实体：`deal`（仅在明确说“建商机”时创建）

完整字段、枚举和值规则见 `schema.md`。

## 文件说明

- `SKILL.md`：主规则与流程（触发、命令、行为约定、迁移说明）
- `schema.md`：完整 schema、状态机、校验规则
- `examples.md`：端到端真实对话示例
- `audit.md`：`/crm_audit` 健康检查规则与输出模板

## 目录结构

```text
~/wiki_crm/
├── index.md
├── log.md
├── contacts/
├── interactions/
└── deals/          # 可选
```

## 从旧版 customer 模型迁移

如果你有旧版 `customers/customer_*.md`，请按 `SKILL.md` 里的“从旧版 customer 模型迁移”章节执行。  
建议迁移后立即运行一次 `/crm_audit`。

## 隐私提示

本 Skill 可能记录生日、家庭、兴趣等敏感信息。建议仅保存在本地私有仓库，不要推送到公开仓库。

