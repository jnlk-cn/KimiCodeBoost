# KimiCodeBoost for Kimi Code

在 [Kimi Code](https://github.com/MoonshotAI/kimi-code) 中使用 KimiCodeBoost 的完整指南。

> 本插件基于 [Superpowers](https://github.com/obra/superpowers) 改进而来，专为 Kimi Code CLI 做深度适配。
>
> 官方 Kimi Code 插件文档：https://www.kimi.com/code/docs/kimi-code-cli/customization/plugins.html

## 安装

```text
/plugins install https://github.com/jnlk-cn/KimiCodeBoost.git
```

若要安装指定分支（例如测试未发布的 `dev` 改动）：

```text
/plugins install https://github.com/jnlk-cn/KimiCodeBoost.git/tree/dev
```

Kimi Code 的插件改动需要通过 `/reload` 或新会话生效。安装、更新、启用、禁用或重载插件后，请执行：

```text
/reload
```

或开启新会话：

```text
/new
```

## 工作原理

Kimi 插件清单位于 `.kimi-plugin/plugin.json`，它做三件事：

1. 让 Kimi Code 读取本仓库的 `skills/` 目录。
2. 通过 `sessionStart.skill` 在会话启动时加载 `using-kimicodeboost` 引导 skill。
3. 通过 `skillInstructions` 提供 Kimi 专属的工具映射。

Kimi Code 直接从本仓库读取 skills，不需要复制、软链接或 hook。

## 工具映射

KimiCodeBoost skills 用动作描述（而非某个运行时的具体工具名）。在 Kimi Code 中，它们映射为：

- "Ask the user" / "ask clarifying questions" -> `AskUserQuestion`
- "Create a todo" / "mark complete in todo list" -> `TodoList`
- "Dispatch a subagent" -> `Agent`
- "Invoke a skill" -> Kimi Code 的原生 `Skill` 工具
- "Read a file" / "write a file" / "edit a file" -> `Read`, `Write`, `Edit`
- "Run a shell command" -> `Bash`
- "Search file contents" -> `Grep`
- "Find files by path or pattern" -> `Glob`
- "Fetch a URL" -> `FetchURL`
- "Search the web" -> `WebSearch`

## 更新

```text
/plugins
```

选择 KimiCodeBoost 并更新。更新后执行 `/reload` 或 `/new` 开启新会话。

> 注意：本地安装后，插件会被拷贝到 `$KIMI_CODE_HOME/plugins/managed/<id>/`。直接编辑原始源目录不会生效，需重新安装或使用本地路径重新安装。

## 故障排查

### 插件没有加载

1. 运行 `/plugins info kimicodeboost` 查看诊断信息。
2. 确认插件已启用。
3. 安装或更新后执行 `/new` 开启新会话。

### 直装 GitHub 仓库时使用了旧版本

Kimi Code 对裸仓库 URL 可能安装最新的 GitHub release。要测试未发布改动，请显式指定分支：

```text
/plugins install https://github.com/jnlk-cn/KimiCodeBoost.git/tree/dev
```

### Skills 没有触发

1. 确认 `/plugins info kimicodeboost` 显示插件已启用。
2. 执行 `/new` 开启新会话。
3. 尝试验收提示：`我想做一个 React Todo List`。正常安装会先加载 `brainstorming` skill，然后再写代码。
