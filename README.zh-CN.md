# pika-skills

[English](README.md) | 简体中文

<a href="https://skills.sh/Pikachu1024/pika-skills"><img alt="skills.sh" src="https://skills.sh/b/Pikachu1024/pika-skills?style=for-the-badge" height="28"></a>
<img alt="10 个 skill" src="https://img.shields.io/badge/skills-10-0a0a0a?style=for-the-badge" height="28">
<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0a0a0a?style=for-the-badge" height="28"></a>

面向日常软件开发的 10 个专用 agent skill，改编自 [Matt Pocock 的 skills](https://github.com/mattpocock/skills)。不带 issue tracker、没有 router、不强制工作流：每个 skill 都能单独使用，写项目文档的 skill 共享同一套目录约定。

```text
skills/
├── setup/                         # 初始化或改造仓库
├── spec/                          # 想法 → PRD + ADR
├── wayfinder/                     # 大工作 → 决策票地图
├── implement/                     # PRD 或地图 → 测试先行的代码
├── code-review/                   # 双轴代码审查
├── diagnosing-bugs/               # 疑难 bug / 性能回归的诊断循环
├── improve-codebase-architecture/ # 架构深化报告，再逐项 grill
├── pr/                            # 带证据的 PR 描述
├── research/                      # 一手资料调研或问卷
└── handoff/                       # 把会话压缩成交接文档
```

## 安装

从 skills.sh 安装：

```bash
npx skills add Pikachu1024/pika-skills
```

或把需要的 skill 复制到 agent 的 skills 目录：

- **项目级：** `.qoder/skills/<skill-name>/`
- **用户级：** `~/.qoder/skills/<skill-name>/`

目录遵循标准 `SKILL.md` 布局，任何能读取 `skills/<name>/SKILL.md` 的 agent 都可以使用。

按名称调用（`/spec`、`/implement` 等），或由模型根据 description 自动选择。`setup`、`spec`、`wayfinder`、`implement`、`improve-codebase-architecture`、`pr`、`handoff` 需要用户主动调用；`code-review`、`diagnosing-bugs`、`research` 可由模型自动调用。

## 技能如何配合

顺序不强制，典型路径如下：

1. **`setup`**：每个仓库跑一次。探测技术栈，只问文件系统答不了的问题，写入顶层带行为守则的 `AGENTS.md`，并创建 `docs/prd/`、`docs/adr/`、`docs/wayfinder/` 和 `docs/ARCHITECTURE.md`。对已有项目只新增或合并文档。
2. **`spec`**：想法成熟时使用。先 grill 未决问题，再写 PRD 到 `docs/prd/NNNN-<slug>.md`；每个难以逆转的选择写一条 ADR 到 `docs/adr/NNNN-<slug>.md`。
3. **`wayfinder`**：一个会话装不下时使用。在 `docs/wayfinder/<map>/` 下画地图，每次只解决一张决策票。
4. **`implement`**：读 PRD 或地图，确认测试接缝，测试先行开发，用 `code-review` 复查后提交。
5. **`pr`**：用摘要图、证据和合并风险写 PR 描述。

出问题时用 `diagnosing-bugs`；代码库本身成为问题时用 `improve-codebase-architecture`；需要事实或给专家准备问题时用 `research`；长会话结束前用 `handoff`。

## 共享的目录约定

- `AGENTS.md` — agent 导航 + 行为守则。
- `docs/prd/NNNN-<slug>.md` — 产品需求。
- `docs/adr/NNNN-<slug>.md` — 架构决策。
- `docs/wayfinder/<map>/MAP.md` — 地图及编号决策票。
- `GLOSSARY.md` — 领域术语表，按需创建。
- `docs/ARCHITECTURE.md` — 模块边界、依赖方向、测试接缝。

## 许可证

MIT。上游归属见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。
