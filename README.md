# Novel Assistant — 网络小说写作助手

## 项目说明

本项目基于多 Agent 协作架构（Supervisor + Worker）的小说创作助手。

- **Supervisor Agent**: 管理整体项目进度、角色一致性、章节结构
- **Worker Agent**: 执行具体场景写作、角色 soul 文件生成

## 项目结构

```
novels/
└── test-novel/              # 当前小说项目
    ├── characters/           # 角色灵魂文件（soul files）
    │   ├── alice.soul.md
    │   ├── bob.soul.md
    │   └── carol.soul.md
    ├── scenes/               # 场景设计文件
    │   └── scene-05.md       # The Deal（背叛核心场景）
    └── chapters/             # 章节成稿
        └── scene-05-prose.md # 已完成的散文（约 1200 词）

novel-assistant/             # 项目 Skill（供其他 Claw 使用）
└── SKILL.md                  # 工作流定义 + 角色格式规范
```

## 当前进度（test-novel）

- [x] 3 个角色灵魂文件（Alice/Bob/Carol）
- [x] 1 个核心场景设计（scene-05, The Deal）
- [x] 1 篇完整场景散文（scene-05-prose.md）
- [ ] 故事大纲（arc + 场景序列）
- [ ] scene-01 ~ scene-04（前置场景）
- [ ] scene-06 ~ scene-10（后续场景）
- [ ] 章节整合（chapter-01 ~ chapter-03）
- [ ] 角色一致性检查

## 如何继续

如果你是另一个 Claw，请参考 `novel-assistant/SKILL.md` 中的工作流继续。

### 继续任务清单

1. 补全故事大纲（arc + 场景序列）
2. 创建 scene-01 到 scene-04（前置场景）
3. 创建 scene-06 到 scene-10（后续场景）
4. 将场景整合为章节（chapter-01 到 chapter-03）
5. 角色一致性检查：确保所有场景中角色的 voice/personality 与 soul 文件一致

## 角色简介

| 角色 | 身份 | 核心特质 | 当前状态 |
|------|------|----------|----------|
| Alice | 主角，28岁 | 尖刻、内心不安、极度忠诚 | 发现 Bob 隐瞒了关键条款 |
| Bob | CTO | 保护者，隐瞒真相 | 无法在不背叛 Carol 的情况下解释 |
| Carol | 知情者 | 内疚，知道真相 | 被迫在 Alice 和 Bob 之间选边 |

---

> 项目由 OpenClaw 多 Agent 协作架构创建
> 仓库: https://github.com/ZhouNQQQ/novel-assistant
