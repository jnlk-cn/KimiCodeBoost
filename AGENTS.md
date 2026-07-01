<!-- AGENTS.md — KimiCodeBoost（中文触发词优化版） -->

> 本文件面向初次接触本仓库的 AI coding agent。它汇总了项目结构、运行模型、约定、测试与贡献规则。当本文件与更具体的指令冲突时（如用户的直接请求），以具体指令为准。
>
> 本仓库由 [jnlk-cn](https://github.com/jnlk-cn) 维护。核心 skill 文件使用中文，并对 `description` 等触发元数据做了中文优化，使中文提示更容易激活对应工作流。

## 项目概览

KimiCodeBoost 是一套面向 Kimi Code 的软件开发方法论与可组合技能库。它通过 Markdown + YAML frontmatter 格式的 "skill" 文件，引导 agent 在正确时机自动执行头脑风暴、TDD、系统调试、代码评审、分支收尾等工作流。

本仓库源于 [Superpowers](https://github.com/obra/superpowers)，是专为 Kimi Code CLI 重新设计、裁剪和本地化的改进版本。

本仓库**仅兼容 Kimi Code**，不再维护其他 agent runtime 的插件清单或 hook。

当前版本：`6.0.3`（通过 `.version-bump.json` 与 `scripts/bump-version.sh` 同步）。

## 仓库结构

| 路径 | 用途 |
|------|------|
| `skills/` | **唯一真实来源。** 每个 skill 一个目录，目录内包含 `SKILL.md`（带 YAML frontmatter：必填 `name`、`description`）。 |
| `skills/using-kimicodeboost/references/` | Kimi Code 专属的工具映射参考文档 `kimi-tools.md`。Skill 正文只描述*动作*，不引用具体工具名。 |
| `.kimi-plugin/` | Kimi Code 插件清单。 |
| `tests/` | 插件/基础设施测试。 |
| `scripts/` | 仓库维护脚本：`bump-version.sh`、`lint-shell.sh`。 |
| `docs/` | 面向用户的文档与设计计划（`docs/plans/`、`docs/kimicodeboost/specs/`）。 |
| `package.json` | NPM 包元数据（`name: kimicodeboost`）、ES module 标记。 |
| `.version-bump.json` | 声明所有必须保持版本一致的文件及其字段路径。 |
| `evals/` | 被 `.gitignore` 忽略，运行时从独立 eval 仓库克隆而来，用于慢速 LLM 行为评估。 |

## 技术栈与运行时架构

- **核心内容：** Markdown + YAML frontmatter。Skill 本身无构建步骤。
- **Kimi Code 集成：** `.kimi-plugin/plugin.json` 声明插件元数据、`skills` 路径、`sessionStart.skill` 引导注入以及 `skillInstructions` 工具映射。
- **Hook 脚本：** 本仓库不再使用 shell hook 进行引导注入。
- **测试：** Bash、Node.js。无顶层统一 test runner；每个测试目录有自己的 `run-*.sh` 或 `npm test`。

### 运行时工作原理

1. **引导注入（Bootstrap）：** 每次 Kimi Code 会话开始时，通过 `sessionStart.skill` 将 `skills/using-kimicodeboost/SKILL.md` 的内容注入模型上下文。这段引导告诉 agent：**在执行任何任务之前，先检查是否有相关的 KimiCodeBoost skill 适用**。
2. **Skill 自动触发：** 引导告诉 agent 在行动前先检查是否有相关 skill。Skill 通过 Kimi Code 原生的 `Skill` 工具加载。
3. **动作词汇：** Skill 正文从不出现具体工具名，而是使用"派遣子代理"、"创建待办"、"读取文件"等动作描述。工具映射参考文档 `kimi-tools.md` 负责把这些动作翻译为 Kimi Code 原生工具。

## 关键配置文件

- `package.json` — 包元数据、ES module 类型。
- `.kimi-plugin/plugin.json` — Kimi Code 插件清单，声明 `skills`、`sessionStart.skill` 与内联 `skillInstructions`。
- `skills/using-kimicodeboost/references/kimi-tools.md` — Kimi Code 工具映射参考。
- `.version-bump.json` — 声明所有参与版本同步的文件与字段。
- `.pre-commit-config.yaml` — 仅在 `evals/` 存在时对其运行 `ruff` 检查。
- `.gitignore` — 忽略 `.worktrees/`、`.private-journal/`、`.kimicodeboost/`、`node_modules/`、被单独克隆的 `evals/` 等。

## 构建与测试命令

**无顶层构建。** 各测试套件从自身目录运行。

推荐在提交前运行的快速测试：

```bash
# Kimi 插件清单测试
bash tests/kimi/run-tests.sh

# Shell lint 脚本自测
bash tests/shell-lint/test-lint-shell.sh

# 版本同步检查（需要 jq）
bash scripts/bump-version.sh --check

# 对变更的 shell 脚本运行 lint（需要 shellcheck；shfmt 可选）
bash scripts/lint-shell.sh
```

Brainstorm 服务器测试：

```bash
cd tests/brainstorm-server
npm install   # 如未安装
npm test
```

Skill *行为*评估使用独立的 [eval harness](https://github.com/prime-radiant-inc/superpowers-evals/) 仓库，克隆到 `evals/`：

```bash
cd evals
uv sync --extra dev
export ANTHROPIC_API_KEY=sk-...
uv run drill run triggering-test-driven-development
```

这些 eval 驱动真实 LLM 会话，运行缓慢，目前未纳入 CI。

## 代码风格与约定

- **Skill 是塑造型代码，不是散文。** 对 `skills/*/SKILL.md` 的修改应像代码修改一样谨慎。
- **动作词汇，而非工具名。** 绝不在 skill 正文中放入 Kimi Code 专属工具名（如 `TodoWrite`、`apply_patch`、`Agent`）。使用 `kimi-tools.md` 中定义的动作短语。
- **SKILL.md frontmatter：**
  - 必填：`name`（小写、连字符、无空格/特殊字符）和 `description`。
  - 整个 frontmatter ≤ 1024 字符。
  - `description` 必须以触发条件开头，用第三人称，**不得总结 skill 工作流**（详见 `skills/writing-skills/SKILL.md` 的 "Skill 发现优化"）。
- **中文优化：** 描述与 skill 正文使用中文，并对中文提示触发进行调优。
- **核心无第三方依赖。** PR 中添加依赖会被拒绝。
- **版本同步：** 若新增带版本字段的文件，更新 `.version-bump.json` 后运行 `scripts/bump-version.sh`。
- **Skill 文件组织：**
  - 自包含 skill：`SKILL.md` 包含全部内容。
  - 需要可复用工具：可附带脚本/模板。
  - 大量参考资料（100 行以上）：拆分到单独文件。

## 测试策略

- **`tests/`** — 快速插件/基础设施测试：manifest 接线、brainstorm-server JS、shell lint。
- **`evals/`** — 慢速 LLM 驱动行为评估，验证 agent 在真实会话中是否遵循 skill 指令。
- **Skill 变更需要评估。** 若修改 skill，遵循 `skills/writing-skills/SKILL.md`：编写对抗性子代理施压场景，建立基线失败，再验证 skill 修复了它。

## 发布、版本与部署

- **版本同步：** `scripts/bump-version.sh <new-version>` 更新 `.version-bump.json` 中声明的所有文件。`--check` 检测版本漂移，`--audit` 扫描遗漏的版本字符串。需要 `jq`。
- **Shell lint：** `scripts/lint-shell.sh [--all] [--format] [files...]` 对 shell 文件运行 `shellcheck`（可选 `shfmt`）。
- **GitHub Actions：** `.github/workflows/ci.yml` 在 push/PR 时运行 manifest、shell lint 和版本同步检查；`.github/workflows/release.yml` 在推送 `v*.*.*` 标签时自动创建 release 并附带 `kimicodeboost-<version>.zip`。

## 安全与隐私

- **本地引导：** Kimi Code 通过 `.kimi-plugin/plugin.json` 的 `sessionStart.skill` 加载 `using-kimicodeboost` 引导。注入过程不联系外部服务。
- **无远程遥测：** KimiCodeBoost 已移除 brainstorming 视觉助手的远程遥测。视觉助手不再从外部服务器加载 logo 或图片，仅显示本地文本标识（`KimiCodeBoost v{version}`）。不需要任何遥测禁用环境变量。
- **视觉助手仍是纯本地 HTTP/WebSocket 服务器**，仅用于在浏览器中展示原型、图表与选项；除本地浏览器标签页外，不向任何第三方服务发送项目、提示词或交互数据。
- **不要编辑用户文件：** 真实集成通过 Kimi Code 自身的安装机制交付引导与 skill。切勿作为移植或修复的一部分手动编辑用户全局配置。

## 贡献与 Pull Request

- **先读 `CONTRIBUTING.md`。** 它包含严格的贡献者规则，是 PR 要求的权威来源。
- **阅读 `.github/PULL_REQUEST_TEMPLATE.md`** 并填写每个部分。
- **目标分支为 `dev`，** 不是 `main`。
- **在 PR 中披露 agent 环境**（模型、harness、版本、已安装插件）。
- **一个 PR 只解决一个问题。** 打包或推测性 PR 会被关闭。
- **Skill 变更需要 eval 证据。** 不要在没有 before/after eval 结果的情况下修改精心调优的内容（Red Flags 表、合理化理由表、"human partner" 措辞）。
- **新 skill 必须通用。** 特定领域、特定工具或特定项目的 skill 应作为独立插件存在。

## Kimi Code 快速参考

| 项目 | 说明 |
|------|------|
| 插件文档 | https://www.kimi.com/code/docs/kimi-code-cli/customization/plugins.html |
| 安装 | `/plugins install https://github.com/jnlk-cn/KimiCodeBoost.git` |
| 激活 | `/reload` 或 `/new` |
| 插件清单 | `.kimi-plugin/plugin.json` |
| Skill 发现 | Kimi Code 原生 `Skill` 工具 |
| 工具映射 | `skills/using-kimicodeboost/references/kimi-tools.md` |
