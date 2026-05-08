# yeeyaa-skills

这是我公开维护的一组实用 Agent Skills，主要面向 OPC（一人公司）、独立创业者和小团队的日常运营场景。

## 仓库目标

- 把高频、可复用的工作流沉淀成可直接调用的 Skill
- 用尽量少的配置，快速落地到真实业务
- 持续迭代：先可用，再完善

## 当前 Skills

### `yeeyaa-solo-crm`

联系人与人脉管理 + 轻量 CRM 的统一 Skill。

能力包括：

- 联系人录入与更新（含 AI 背景调研）
- 互动记录与跟进管理
- 今日全景（跟进 + 生日）
- 久未联系提醒
- 关系网络与 connector 反查（找介绍人）
- 可选商机（deal）流程

入口文档：[`yeeyaa-solo-crm/README.md`](./yeeyaa-solo-crm/README.md)

---

后续会继续新增更多面向创业和业务增长场景的 Skills。

## 如何使用

1. 克隆本仓库到本地。
2. 将需要的 Skill 目录放到你的 Skill 搜索路径中（或按你的 Agent 平台规范配置）。
3. 在对话中用自然语言触发对应场景。

> 不同 Agent 平台的 Skill 加载机制略有差异，请以你所用平台文档为准。

## 仓库结构

```text
yeeyaa-skills/
├── README.md
└── yeeyaa-solo-crm/
    ├── README.md
    ├── SKILL.md
    ├── schema.md
    ├── examples.md
    └── audit.md
```

## 版本与更新策略

- 以可用性优先，不追求一次性完美
- 重大结构变更会在对应 Skill 的 README 中注明迁移方式
- 欢迎基于 issue/PR 提出改进建议

## 联系方式

可在以下平台搜索 **“益牙是AI教练”** 联系到我：

- 微信公众号
- 微信视频号
- 抖音
- B站

## License

本仓库采用 **MIT License**。
