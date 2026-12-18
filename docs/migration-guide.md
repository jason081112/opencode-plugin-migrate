# opencode v1 → v2 插件迁移指南

> 验证环境：opencode **v2.4.4**，@opencode/plugin **2.6.1**。本文档已完成隔离环境运行时核验；证据见 [docs/evidence.md](docs/evidence.md)。仍未实测的少数条目单独标注「未实测」。

## 为什么变

v2 把 v1 中传给插件 setup 的平铺对象（`client`、`directory`、`worktree` 等）重构为按功能划分的 **26 个 domain**（`ctx.agent`、`ctx.session`、`ctx.tool` 等），hooks 体系整体换名。关键差异：

- **入口契约**：默认导出必须是普通对象 `{ id, setup }` 或 `{ id, effect }`；默认导出函数会被拒绝（`SchemaError(Expected object at ["default"])`）。
- **setup 返回值**：仅被当作 dispose/cleanup 函数。v1 风格的 hooks 对象（`event`、`chat.message`、`tool: {...}` 等）**被直接丢弃**——加载"成功"但什么都没发生（实测确认）。
- v1 风格 `async ({ client, directory, worktree }) => ...` 中所有字段都是 `undefined`。
- 旧的 SDK 包名 `@opencode-ai/plugin` 类型过时会误导（见「包名混淆」）。

## 入口写法

### Before（v1）

```js
export const MyPlugin = async ({ client, directory, worktree }) => {
  return {
    event: async ({ event }) => { /* ... */ },
    tool: { my_tool: { /* ... */ } }, // v2 中被静默忽略
  }
}
```

### After（v2）

```js
import { Plugin } from "@opencode/plugin" // 不是 @opencode-ai/plugin

export default Plugin.define({
  id: "my-plugin",
  async setup(ctx) {
    // ctx.*.hook / ctx.*.transform 注册钩子、工具、命令……
    return () => { /* 可选 cleanup */ } // 返回值必须是清理函数（或 undefined）
  },
})
```

说明：

- host（opencode 二进制）契约只要求默认导出**普通对象** `{ id, setup | effect }`；`Plugin.define` 是 SDK `@opencode/plugin` 实际导出的可选 helper（identity 函数，`dist/promise/plugin.js`），用它可获得类型提示。二进制内不含 `Plugin.define` 字符串，属正常现象。
- `Plugin` 接口（d.ts）：`{ id: string; setup(ctx) => Promise<Cleanup|void> | Cleanup | void }`。

## ctx 26 个 domain 映射表（v2.4.4）

`ctx` 包含：`agent, aisdk, command, credential, event, experimental{terminal,generate,artifact,automation,push}, integration, mcp, model, generate(deprecated→experimental.generate), permission, plugin, provider, reference, rpc, session, shell, skill, storage, tool, vcs, websearch, worktree, app, location, options`。

v1 平铺字段 → v2 对应：

| v1 | v2 |
| --- | --- |
| `directory` | `ctx.location` |
| `worktree` | `ctx.worktree` |
| `client`（整体） | 拆到各 domain：`ctx.session` / `ctx.provider` / `ctx.model` / `ctx.rpc` / `ctx.event` / ... |

## 工具注册

### Before（v1）

```js
return { tool: { my_tool: { description, parameters, execute } } }
```

实测：v2 下该返回值被忽略，`legacy_probe` 工具未注册（模型确认无此工具）。

### After（v2，实测可用）

```js
ctx.tool.transform(tools =>
  tools.add({
    name: "my_tool",
    description: "...",
    input: { /* JSON schema */ },
    options: { codemode: false }, // codemode:false → 模型直接调用；实测 execute.before payload 中 "codemode":false
    execute: async (input, ctx) => {
      return { content: [{ type: "text", text: "..." }] } // ✅ 正常
      // 注意：返回 { output } 而无 output schema 会报
      // "Tool result declared output without an output schema"
    },
  })
)
```

实测：注册成功，模型成功调用，返回 `{content:[{type:"text",text:"PONG_PROBE_OK"}]}` 正常回传（hooks3.log）。

## 命令注册

```js
ctx.command.transform(cmds =>
  cmds.add({ name: "my-command", description: "...", execute: async ({ sessionID, prompt, delivery }) => { ... } })
)
```

另外注意（实测）：命令也会从项目 `.opencode/commands/*.md`（或 `.opencode/command/`）加载，经 `GET /api/command` 可见、`POST /api/session/{id}/command` 可执行。但 **npm 插件包自带的 `.opencode/commands` 不会自动加载**（隔离 fakepkg 实证 + 静态：包入口解析只找 `server|tui|rpc|gui-experimental` 导出）——需要 postinstall 复制或手动放到项目/全局命令目录。

## hooks 迁移速查

详见 [docs/hooks-matrix.md](docs/hooks-matrix.md)（含实测 payload）。核心对照：

| v1 | v2 |
| --- | --- |
| `event` | `ctx.event.subscribe({types}, cb)`（替代品存在；回调触发未实测） |
| `chat.message` | `ctx.session.hook("prompt")` |
| `permission.ask` | `ctx.permission.hook("evaluate")` |
| `tool.execute.after` | `ctx.tool.hook("execute.after")`（另有 `execute.before`） |
| `experimental.chat.system.transform` | `ctx.session.hook("context")` |
| `experimental.session.compacting` | `ctx.session.hook("compaction")`（注册成功；触发未实测） |
| `experimental.idle` | `ctx.session.hook("experimental.idle")` |

其他可用 hook：`session.hook("generate"/"fork"/"title"/"retry"/"http.request"/"http.response"/"model.request"/"experimental.model.resolve"/"experimental.ws.*")`、`ctx.shell.hook("create.before")`、`ctx.aisdk.hook(...)`、各 `*.transform`、`ctx.experimental.push.hook`。

## 包名混淆（重要）

- **正确**：`import { Plugin } from "@opencode/plugin"`（2.6.1，types 入口 `dist/promise/index.d.ts`）。
- **错误 / 过时**：`@opencode-ai/plugin` —— 1.19.6 的 v2 类型已过时，只有 9 个域且没有 `tool`，类型提示会把人带沟里。本地插件目录 import 它还可能报 `Cannot find package '@opencode-ai/plugin'`（本地/缓存解析差异）。

## 常见报错与解决

| 报错 | 原因 | 解决 |
| --- | --- | --- |
| `Plugin must export a default definition with an id and an effect or setup function. (SchemaError(Expected object at ["default"]))` | 默认导出是函数而非对象 | 默认导出普通对象 `{ id, setup }`（或 `{ id, effect }`） |
| `TypeError [ERR_INVALID_ARG_TYPE]: The "paths[0]" property must be of type string, got undefined` | v1 风格解构 `{ client, directory, worktree }`，v2 下全 undefined | 改用 v2 domain：`ctx.location` 等 |
| `Cannot find package '@opencode-ai/plugin'` | 旧包名 / 解析差异 | 换 `@opencode/plugin` |
| `Tool result declared output without an output schema` | execute 返回 `{ output }` 但未声明 output schema | 返回 `{ content: [...] }` 或补 schema |

## 案例：@withakay/opencode-autopilot v0.4.3 兼容性结论（实测）

| 依赖项 | v2.4.4 状态 |
| --- | --- |
| `info.agent`（assistant message） | ✅ **兼容**：API 与 DB 均含 `agent` 字段（如 `"build"`） |
| `client.session.promptAsync`（平铺参数） | ❌ **不兼容**：v2.4.4 服务端无 `/prompt_async` 端点（openapi 162 paths 无 async），平铺调用 404。改用同步端点 `POST /api/session/{sessionID}/prompt`（body `{text(必填), agent?, files?, ...}`，query `location[directory]`）或 SDK 标准形状（path/body/query）。平铺字段在 `/prompt` 上会被 `additionalProperties:false` 丢弃 |
| v1 hooks（`event` 等） | ❌ **不兼容**：需迁移到 `ctx.*.hook` / `ctx.event.subscribe` |
| legacy `tool` map 返回 | ❌ **不兼容**：被忽略，需 `ctx.tool.transform(...).add(...)` |
| 命令（`.opencode/commands`） | ⚠️ 需手动放到项目/全局命令目录，npm 包内不会自动加载 |
| 状态目录 `~/.local/share/opencode/opencode-autopilot` | 未核验（与本迁移无关） |

## 插件发现路径（实测）

- **项目 `.opencode/plugin/<name>/index.js`：100% 生效**（隔离实测，日志 `msg="loading plugin"`；目录内取 index.js，也支持单 .ts/.js 文件）。
- `$HOME/.opencode/plugin/`：静态上同属发现目录族（`plugin|plugins` 均在列表），但隔离 HOME 实测**未被发现/未报错**——行为受 config 加载链影响。建议优先项目 `.opencode/plugin/`。
- 主配置 `~/.config/opencode/plugins` 也会加载——但**不要在那里实验**（会触发全 `location` 热重载风暴）。

## 隔离测试建议

1. 临时 `HOME`，`XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_CACHE_HOME` 全部指向临时目录，serve 用独立端口 + `--hostname 127.0.0.1`（v2.4.4 无 `--standalone` flag）。
2. **禁止**在运行中的主 opencode 实例下修改实时配置或 `~/.config/opencode/plugins`。
3. 实验后清理自己启动的残留进程与临时目录。
4. 参考可工作的 v2 插件：workbuddy2opencode `dist/v2.js`（`Plugin.define` + `ctx.*.transform` / `ctx.aisdk.hook`），本地 workbuddy-bootstrap / provider-balance。
