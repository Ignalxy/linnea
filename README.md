# Linnea

Linnea 是一套轻量、不绑格式的工程规范指引 Skill，用来让跨模块方案设计、行为与契约测试、架构与代码审查，以及现状文档、决策记录和临时方案的维护收尾共用同一套判断。

它不强制任何仓库改目录或套固定模板，优先沿用目标项目已有的文档结构、测试体系和 Issue/MR 流程；普通局部小改也不需要启用。

## 目录结构

```text
skills/
└── linnea/
    ├── SKILL.md                     # 总纲：三条前提、四条共通判断、四个场景的用法
    └── references/
        ├── change-brief.md          # 跨模块方案与架构简报思路（按需读取）
        └── doc-lifecycle.md         # 现状文档、决策记录与临时方案的分流收尾思路（按需读取）
```

## 安装与使用

通过 `skills` CLI 直接安装：

```bash
npx skills add Ignalxy/linnea
```

也可以将本仓库克隆到本地后，把 `skills/linnea` 软链或复制到 Agent 的全局或项目技能目录（例如 `~/.agents/skills/linnea`）：

```bash
git clone https://github.com/Ignalxy/linnea.git
ln -s "$(pwd)/linnea/skills/linnea" ~/.agents/skills/linnea
```

## 设计取向

- **只给思考维度，不加流程负担**：把方案、测试、审查和文档收尾收束到“代码实情、唯一归属、对外行为与失败处理、有进有出”四条判断上。
- **按风险定轻重**：局部小修直接做完验证，只有跨模块联动、改数据归属或安全约束等重要变更才展开完整简报。
- **兼顾外部协作工具**：不重造 Git 或 Issue 系统，单 PR 过程留在 MR/Issue，仓库现状文档原地更新，临时方案落地即删。
