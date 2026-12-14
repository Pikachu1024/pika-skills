# pika-skills

[English](README.md) | 简体中文

[![skills.sh](https://skills.sh/b/Pikachu1024/pika-skills)](https://skills.sh/Pikachu1024/pika-skills)

面向日常软件开发的 9 个专用 agent skill，改编自 [Matt Pocock 的 skills](https://github.com/mattpocock/skills)。不带 issue tracker、没有 router、不强制工作流：每个 skill 都能单独使用。只有两个 skill 会写仓库文件：`setup` 产出 `AGENTS.md`，`spec` 产出 PRD 和 ADR；其余都在对话里完成，临时产物放在系统临时目录。

```text
skills/
├── setup/                         # 初始化或改造仓库
├── spec/                          # 想法 → PRD + ADR
├── wayfinder/                     # 大工作 → 决策票地图
├── implement/                     # PRD 或地图 → 测试先行的代码
├── code-review/                   # 双轴代码审查
├── diagnosing-bugs/               # 疑难 bug / 性能回归的诊断循环
├── improve-codebase-architecture/ # 架构深化报告，再逐项 grill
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

按名称调用（`/spec`、`/implement` 等），或由模型根据 description 自动选择。`setup`、`spec`、`wayfinder`、`implement`、`improve-codebase-architecture`、`handoff` 需要用户主动调用；`code-review`、`diagnosing-bugs`、`research` 可由模型自动调用。

## 技能如何配合

顺序不强制，典型路径如下：

1. **`setup`**：每个仓库跑一次。探测技术栈，只问文件系统答不了的问题，写入顶层带行为守则的 `AGENTS.md`。它只写这一个文件。
2. **`spec`**：想法成熟时使用。先 grill 未决问题，再写 PRD 到 `docs/prd/NNNN-<slug>.md`；每个难以逆转的选择写一条 ADR 到 `docs/adr/NNNN-<slug>.md`。
3. **`wayfinder`**：一个会话装不下时使用。在系统临时目录里画地图，每次只解决一张决策票。
4. **`implement`**：读 PRD 或地图，确认测试接缝，测试先行开发，用 `code-review` 复查后提交。

出问题时用 `diagnosing-bugs`；代码库本身成为问题时用 `improve-codebase-architecture`；需要事实或给专家准备问题时用 `research`；长会话结束前用 `handoff`。

## 共享的目录约定

- `AGENTS.md` — agent 导航 + 行为守则（由 `setup` 写入）。
- `docs/prd/NNNN-<slug>.md` — 产品需求（由 `spec` 写入）。
- `docs/adr/NNNN-<slug>.md` — 架构决策（由 `spec` 写入）。

除此之外不产生仓库文件。wayfinder 地图、交接文档和架构报告放在系统临时目录；调研结论留在对话里。

## 许可证

MIT。上游归属见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。
