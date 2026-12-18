# opencode v1 → v2 插件迁移指南

> 验证环境：opencode **v2.4.4**，@opencode/plugin **2.6.1**。未经运行时实测的条目均标注「待核验 / 未确认」，请勿当作已验证事实引用。

## 为什么变

v2 把 v1 中传给插件 setup 的平铺对象（`client`、`directory`、`worktree` 等）重构为按功能划分的 **26 个 domain**（`ctx.agent`、`ctx.session`、`ctx.tool` 等）。工具注册从「返回 hooks / `{ tool: {...} }`」改为命令式 transform API。因此：

- v1 风格的 `async ({ client, directory, worktree }) => hooks` 在 v2 中所有字段都是 `undefined`；
- v1 的返回值 `{ tool: {...} }` 会被 **静默忽略**——插件加载"成功"但工具根本没注册，没有任何报错，这是最阴险的失败模式；
- 旧的 SDK 包名会误导（见「包名混淆」）。

## 入口写法

### Before（v1）

```js
export const MyPlugin = async ({ client, directory, worktree, $ }) => {
  return {
    event: async ({ event }) => { /* ... */ },
    tool: { my_tool: { /* ... */ } }, // v2 中被静默忽略
  }
}
```

### After（v2）

```js
import { Plugin } from "@opencode/plugin" // 注意：不是 @opencode-ai/plugin

export default Plugin.define({
  id: "my-plugin",
  setup(ctx) {
    // 注册工具、命令、订阅事件等
  },
  // 或使用 effect 入口（待核验：effect 形式签名）
})
```

**必须**：`export default` 一个带 `id` 和 `setup`（或 effect）函数的定义。否则加载时报：

```
Plugin must export a default definition with an id and an effect or setup function.
(SchemaError(Missing key at ["default"]))
```

## ctx 26 个 domain 映射表（v2.4.4）

v2 的 `ctx` 包含以下 domain：

`agent, aisdk, command, credential, event, experimental{terminal,generate,artifact,automation,push}, integration, mcp, model, generate, permission, plugin, provider, reference, rpc, session, shell, skill, storage, tool, vcs, websearch, worktree, app, location, options`

v1 平铺字段 → v2 对应：

| v1 | v2 |
| --- | --- |
| `directory` | `ctx.location` |
| `worktree` | `ctx.worktree` |
| `client`（整体） | 拆到各 domain：`ctx.session` / `ctx.provider` / `ctx.model` / `ctx.rpc` / `ctx.event` / ... |
| `client.session.promptAsync(...)` 平铺参数 | 待核验：v2 对应 `ctx.session` 上的 API 形式 |

v1 中**没有**这些平铺字段：v2 是纯 domain 化，没有平铺的 `client/directory/worktree`。

## 工具注册

### Before（v1）

```js
return { tool: { my_tool: { description, parameters, execute } } }
```

### After（v2）

```js
ctx.tool.transform(tools =>
  tools.add({
    name: "my_tool",
    description: "...",
    input: { /* JSON schema */ },
    options: { codemode: false },
    execute: async (args, ctx) => { /* ... */ },
  })
)
```

要点：

- **`options.codemode: false`** 才让模型直接调用该工具（不经过 code-mode 包装）。
- execute 的具体参数签名：待运行时核验。
- v1 风格返回 `{ tool: {...} }` 在 v2 下加载成功但**不注册任何工具，无任何报错**。

## 命令注册

```js
ctx.command.transform(cmds =>
  cmds.add({
    name: "my-command",
    description: "...",
    execute: async ({ sessionID, prompt, delivery }) => { /* ... */ },
  })
)
```

`execute` 接收 `{ sessionID, prompt, delivery }`。（delivery 字段的具体取值：待核验。）

## 包名混淆（重要）

- **正确**：`import { Plugin } from "@opencode/plugin"`
- **错误 / 过时**：`@opencode-ai/plugin` —— 1.19.6 的 v2 类型已过时，只有 9 个域且没有 `tool`，会误导你的类型提示。
- 本地插件目录中 `import "@opencode-ai/plugin"` 可能报 `Cannot find package '@opencode-ai/plugin'`（本地/缓存解析差异）。改用 `@opencode/plugin` 并确保可解析。

## 常见报错与解决

| 报错 | 原因 | 解决 |
| --- | --- | --- |
| `Plugin must export a default definition with an id and an effect or setup function. (SchemaError(Missing key at ["default"]))` | 没有 default 导出，或缺 `id` / `setup` | 用 `export default Plugin.define({ id, setup })` |
| `TypeError [ERR_INVALID_ARG_TYPE]: The "paths[0]" property must be of type string, got undefined` | v1 风格 setup 解构 `{ client, directory, worktree }`，v2 下全为 `undefined` | 改用 v2 domain：`ctx.location` 等 |
| `Cannot find package '@opencode-ai/plugin'` | 旧包名，本地插件目录解析失败 | 换 `@opencode/plugin` |

## 案例：@withakay/opencode-autopilot v0.4.3

现状（**运行时行为待核验**）：

- v1 风格 `async ({ client, directory, worktree }) => hooks`；
- 事件驱动，用 `client.session.promptAsync` 平铺参数；
- 依赖 assistant message 的 `info.agent`；
- 状态存 `~/.local/share/opencode/opencode-autopilot`。

迁移思路：改为 `Plugin.define({ id, setup(ctx) })`，事件订阅走 `ctx.event`，prompt 调用改 `ctx.session` 对应 API（形式待核验），状态目录不变。

## 插件发现路径

- `$HOME/.opencode/plugin/<name>/index.js`（注意是**单数 plugin**，本机隔离实测）。
- 主配置 `~/.config/opencode/plugins` 也会加载——但**不要在那里实验**，见下。

## 隔离测试建议

1. 临时 `HOME`，`XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_CACHE_HOME` 全部指向临时目录，使用独立端口。
2. **禁止**在运行中的主 opencode 实例下修改实时配置或 `~/.config/opencode/plugins`——会触发全 `location` 热重载风暴。
3. 实验后清理自己启动的残留进程与临时目录。
4. 参考 *可工作* 的 v2 插件实例：workbuddy2opencode 的 `dist/v2.js`（promise 版），以及本地 workbuddy-bootstrap / provider-balance。
