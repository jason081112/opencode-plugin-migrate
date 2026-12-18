# v1 hooks × v2.4.4 实测支持矩阵

> 已完成运行时核验（隔离环境，opencode v2.4.4）。证据见 `docs/evidence.md` 与核验报告 `/data/data/com.termux/files/usr/tmp/opencode/pm-verify/report.md`（hooks 日志 `out/hooks.log`、`out/hooks3.log` 等）。

## 入口结论（实测）

- 默认导出必须是**普通对象** `{ id, setup }` 或 `{ id, effect }`。
- 默认导出函数（即使挂 `.id`）会被拒绝：`SchemaError(Expected object at ["default"])`。
- setup 返回值仅被当作 **dispose/cleanup 函数**；v1 风格 hooks 对象被直接丢弃。实测 `export default {id, setup: async ctx => hooksObject}`：setup 被调用，但返回的 `event / chat.message / tool.execute.after / ...` 全部未触发（hooks.log grep 为 0）。

## 逐项对照表

| v1 hook | v2.4.4 状态 | v2 替代 | 实测结果 | 证据 |
| --- | --- | --- | --- | --- |
| `event` | 原名不存在 | `ctx.event.subscribe({types:[...]}, cb)` | 替代品存在；本测试未观察到回调触发（subscribe 只收新事件，不回放历史）——**回调触发未实测** | report.md §1 |
| `chat.message` | 原名不存在（二进制 0 处） | `ctx.session.hook("prompt")` | ✅ 实测触发，payload=`{sessionID, messageID, prompt:{text,files}, delivery}` | hooks.log |
| `permission.ask` | 原名不存在 | `ctx.permission.hook("evaluate")` | ✅ 实测触发，payload=`{sessionID, agent, action, resources, source, effect}` | hooks.log |
| `tool.execute.after` | 原名不存在；改名挂载 | `ctx.tool.hook("execute.after")`（另有 `execute.before`） | ✅ 实测触发，payload 含 `tool/info/codemode/sessionID/agent/messageID/input/status/result` | hooks.log |
| `experimental.chat.system.transform` | 原名不存在 | `ctx.session.hook("context")` | ✅ 实测触发，payload keys: `sessionID, model, system, messages, options, agent, tools`（可改写 system） | hooks.log |
| `experimental.session.compacting` | 原名不存在 | `ctx.session.hook("compaction")` | 注册成功无报错；本次会话无压缩，**未实测触发** | hooks.log |
| `experimental.idle` | 原名存在（挂 session） | `ctx.session.hook("experimental.idle")` | ✅ 实测触发，payload=`{sessionID, background}` | hooks.log |

## v2.4.4 可用 hook 面（静态枚举 + 部分实测）

- `ctx.tool.hook("execute.before" | "execute.after")` — 实测均触发
- `ctx.session.hook(...)` 可用名：`prompt` / `context` / `compaction` / `generate` / `fork` / `title` / `retry` / `http.request` / `http.response` / `model.request` / `experimental.idle` / `experimental.model.resolve` / `experimental.ws.*`
- `ctx.permission.hook("evaluate")` — 实测触发
- `ctx.shell.hook("create.before")`、`ctx.aisdk.hook(...)`（如 `"sdk"`、`"language"`）
- `ctx.mcp.transform`、`ctx.model.transform` / `ctx.provider.transform` / `ctx.agent.transform` / `ctx.command.transform` / `ctx.tool.transform`、`ctx.integration.transform`
- `ctx.experimental.push.hook`
- `ctx.event.subscribe({types}, cb)`
