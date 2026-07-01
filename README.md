# KimiCodeBoost

![CI](https://github.com/jnlk-cn/KimiCodeBoost/actions/workflows/ci.yml/badge.svg)

> 一个专为 [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code) 设计的插件包，提供中文优化的软件开发工作流技能库。
>
> 由 [jnlk-cn](https://github.com/jnlk-cn) 维护，采用 MIT 许可证。

本项目基于 [Superpowers](https://github.com/obra/superpowers) 仓库，是针对 Kimi Code CLI 进行深度适配与中文触发词优化的改进版本。

KimiCodeBoost 通过一组可组合的技能（skills）和初始引导指令，让 Kimi Code 在合适的时机自动采用正确的工作流：从需求澄清、设计评审、测试驱动开发，到子代理并行执行、代码评审与分支收尾。

## 兼容性

本插件**仅兼容 Kimi Code CLI**，不适用于其他 coding agent。

- 插件格式：`.kimi-plugin/plugin.json`
- 技能目录：`skills/`
- 引导技能：`using-kimicodeboost`
- 官方插件文档：https://www.kimi.com/code/docs/kimi-code-cli/customization/plugins.html

## 快速开始

在 Kimi Code 中安装本插件：

```text
/plugins install https://github.com/jnlk-cn/KimiCodeBoost.git
```

安装后执行 `/reload` 或 `/new` 开启新会话即可生效。

详细安装与使用说明：[docs/README.kimi.md](docs/README.kimi.md)

## 工作原理

从你启动 Kimi Code 会话的那一刻起，KimiCodeBoost 就开始工作了。当它发现你要构建某个功能时，它**不会**立刻跳进去写代码，而是先退一步，通过提问把模糊的想法打磨清楚。

设计确认后，agent 会制定足够清晰的实现计划——清晰到哪怕是一位热情但品味差、没有项目背景、还讨厌写测试的初级工程师也能照做。它强调真正的红/绿 TDD、YAGNI（你不会需要它）和 DRY。

接下来，只要你一声"开始"，它就会启动*子代理驱动开发*流程：为每个工程任务调度独立的子代理，检查并评审它们的工作，持续推进。你的 agent 一次自主工作几个小时而不偏离你们一起制定的计划，并不少见。

因为 skill 是自动触发的，你不需要做什么特别操作——你的 Kimi Code 自然而然就拥有了这些工作流。

## 触发逻辑

每个技能都是一份带 YAML frontmatter 的 Markdown 文件，位于 `skills/<skill-name>/SKILL.md`。触发机制分两步：

### 1. 引导注入（Bootstrap）

每次启动会话时，Kimi Code 会把 `skills/using-kimicodeboost/SKILL.md` 注入到模型上下文中。这段引导告诉 agent：**在执行任何任务之前，先检查是否有相关的 skill 适用**。

### 2. Skill 匹配

每个 `SKILL.md` 的 frontmatter 里都有 `name` 和 `description`：

```yaml
---
name: brainstorming
description: 用户想要构建某个功能、项目或组件，但需求还不清晰时触发 —— 通过提问澄清目标、探索替代方案并输出可评审的设计文档。
---
```

- `description` 必须以**触发条件**开头，用第三人称描述"什么时候触发这个 skill"。
- agent 会把用户的输入和所有 skill 的 `description` 一起评估，选择最匹配的一个或多个 skill。
- 匹配成功后，agent 会读取对应 `SKILL.md` 的正文，并按照里面的指令执行工作流。

### 中文触发词优化

本项目的 `description` 以及关键触发短语均使用自然、口语化的中文，例如：

| 场景 | 中文触发示例 |
|------|-------------|
| 头脑风暴 | "我想做一个 React Todo"、"我有个想法"、"帮我设计一下" |
| 测试驱动开发 | "先写测试"、"TDD"、"红绿重构" |
| 系统调试 | "出 bug 了"、"为什么报错"、"帮我定位问题" |
| 代码评审 | "评审一下这段代码"、"看看有没有问题" |
| 完成分支 | "做完了"、"可以合并了"、"收尾" |

这样你不需要刻意用英文关键词，正常用中文描述需求，agent 就会更准确地命中对应 skill。

## 安装与更新

### 安装

```text
/plugins install https://github.com/jnlk-cn/KimiCodeBoost.git
```

安装后执行 `/reload` 或 `/new` 开启新会话。

### 更新

```text
/plugins
```

选择 KimiCodeBoost 并更新。更新后执行 `/reload` 或 `/new` 开启新会话。

### 本地开发

Kimi Code 会把插件拷贝到 `$KIMI_CODE_HOME/plugins/managed/<id>/` 运行。直接编辑原始源目录不会生效，需重新安装或使用本地路径重新安装。

### 安装指定版本

```text
/plugins install https://github.com/jnlk-cn/KimiCodeBoost.git/releases/tag/v6.0.3
```

将 `v6.0.3` 替换为 [Releases](https://github.com/jnlk-cn/KimiCodeBoost/releases) 页面上的目标版本号。

### 版本与更新日志

- 当前版本：`6.0.3`
- 完整变更记录：[CHANGELOG.md](CHANGELOG.md)
- 每个 release 都会附带打包好的 `kimicodeboost-<version>.zip`

## 基础工作流

1. **brainstorming（头脑风暴）** - 在写代码前激活。通过提问把模糊想法打磨清楚，探索替代方案，把设计分块展示给你确认，并保存设计文档。

2. **using-git-worktrees（使用 Git worktree）** - 设计确认后激活。在新分支上创建隔离工作区，运行项目初始化，验证干净的测试基线。

3. **writing-plans（编写计划）** - 设计获批后激活。把工作拆成小块任务（每个 2-5 分钟），每个任务都包含精确文件路径、完整代码和验证步骤。

4. **subagent-driven-development（子代理驱动开发）** 或 **executing-plans（执行计划）** - 拿到计划后激活。每个任务调度一个全新子代理，进行两阶段评审（先规格符合性，再代码质量）；或按批次执行并设置人工检查点。

5. **test-driven-development（测试驱动开发）** - 实现过程中激活。强制执行 RED-GREEN-REFACTOR：先写失败的测试，看着它失败，再写最精简的代码让它通过，最后重构并提交。会删除测试之前写的代码。

6. **requesting-code-review（请求代码评审）** - 任务之间激活。对照计划评审，按严重程度报告问题。严重问题会阻止继续推进。

7. **finishing-a-development-branch（完成开发分支）** - 任务完成后激活。验证测试，给出选项（合并/提 PR/保留/丢弃），清理 worktree。

**agent 在执行任何任务前都会检查相关 skill。** 这是强制工作流，不是建议。

## 视觉助手

在 `brainstorming` 头脑风暴过程中，如果某个问题“看图比看文字更清楚”，KimiCodeBoost 会启动一个**纯本地的浏览器视觉助手**。

它会在你的浏览器里打开一个临时页面，展示 UI 原型、架构图、布局对比或流程图等可视化选项。你可以直接在页面上点击、选择，交互结果会回传到 Kimi Code，agent 据此继续和你迭代。

主要特点：

- **按需出现**：只有在讨论真正适合可视化的内容时才会询问你是否启动，不会每个任务都弹浏览器。
- **纯本地运行**：视觉助手是一个本地 HTTP/WebSocket 服务器，所有内容、点击事件和状态都只在你本机流转。
- **无远程遥测**：不会从任何外部服务器加载图片、logo 或脚本，页面只显示本地文本标识。
- **自动清理**：相关临时文件保存在项目根目录的 `.kimicodeboost/brainstorm/` 下，服务器 4 小时无活动后自动退出。

使用示例：当你说“帮我设计一个首页”时，agent 可能会先问清楚需求，然后在合适的时候说“我启动视觉助手展示三种布局，你选一下”。

## 内容一览

### 技能库

**测试**
- **test-driven-development** - 红/绿/重构循环（包含测试反模式参考）

**调试**
- **systematic-debugging** - 四阶段根因定位流程（包含根因追踪、纵深防御、条件等待等技术）
- **verification-before-completion** - 确保问题真的被修复

**协作**
- **brainstorming** - 苏格拉底式设计提炼
- **writing-plans** - 详细的实现计划
- **executing-plans** - 带检查点的批量执行
- **dispatching-parallel-agents** - 并发子代理工作流
- **requesting-code-review** - 评审前检查清单
- **receiving-code-review** - 响应反馈
- **using-git-worktrees** - 并行开发分支
- **finishing-a-development-branch** - 合并/PR 决策工作流
- **subagent-driven-development** - 快速迭代与两阶段评审（规格符合性，然后代码质量）

**元技能**
- **writing-skills** - 按照最佳实践创建新 skill（包含测试方法论）
- **using-kimicodeboost** - skills 系统简介与触发规则

## 理念

- **测试驱动开发** - 永远先写测试
- **系统化而非临时性** - 流程胜过猜测
- **降低复杂度** - 把简洁作为首要目标
- **证据胜于宣称** - 在宣布成功前先验证

## 参与贡献

欢迎提出 issue 和 PR。如果你想改动 skills，请先阅读 `skills/writing-skills/SKILL.md` 与 `CONTRIBUTING.md`。

1. Fork 本仓库
2. 切换到 `dev` 分支
3. 为你的改动创建分支
4. 遵循 `writing-skills` skill 创建和测试 skill
5. 提交 PR，填写 PR 模板

Skill 行为测试使用独立的 drill eval harness，克隆到 `evals/` 目录 —— 详见 `evals/README.md`。插件基础设施测试位于 `tests/`，通过对应的 `run-*.sh` 或 `npm test` 运行。

完整指南请见 `skills/writing-skills/SKILL.md` 与 `CONTRIBUTING.md`。

## 更新

在 Kimi Code 中运行 `/plugins` 查看并更新插件。更新后执行 `/reload` 或 `/new` 开启新会话。

## 许可证

MIT License - 详见 LICENSE 文件。

## 隐私说明

视觉助手是一个纯本地 HTTP/WebSocket 服务器，用于在你的浏览器中展示原型、图表和选项。它不会向任何第三方服务发送项目、提示词或交互数据。

## 社区

KimiCodeBoost 由 [jnlk-cn](https://github.com/jnlk-cn) 维护。

- **Issues**: https://github.com/jnlk-cn/KimiCodeBoost/issues
