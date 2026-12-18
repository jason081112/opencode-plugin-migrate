# 踩坑清单（opencode v2 插件迁移）

> 验证环境：opencode v2.4.4，@opencode/plugin 2.6.1。除单独标注「未实测」外均已隔离环境实测；证据见 docs/evidence.md。

## 1. 默认导出必须是普通对象（不是函数）

- host 契约：默认导出 `{ id, setup }` 或 `{ id, effect }`。
- 默认导出函数（即使挂 `.id`）→ 拒绝加载：`SchemaError(Expected object at ["default"])`（实测）。
- **`Plugin.define` 确实存在**：是 `@opencode/plugin@2.6.1` 导出的可选 identity helper（`dist/promise/plugin.js`：`export function define(plugin){ return plugin }`），提供类型提示；opencode 二进制内无该字符串属正常（host 只看对象形状）。report 中「Plugin.define 不存在」仅指二进制字符串搜索。

## 2. setup 返回值 = cleanup 函数，v1 hooks 被丢弃

- 实测：`export default {id, setup: async ctx => hooksObject}` 中 setup 被调用，但返回的 `event / chat.message / tool.execute.after / ...` **全部未触发**；返回值仅当 dispose（`typeof r === "function"` 才会被调用）。
- 正解：v2 钩子迁移表见 docs/hooks-matrix.md。

## 3. 包名用错：`@opencode-ai/plugin`

- 该包 1.19.6 的 "v2 类型" 已过时：只有 9 个域、没有 `tool`。
- 正解：`import { Plugin } from "@opencode/plugin"`。
- 本地插件目录 import 旧包名可能报 `Cannot find package '@opencode-ai/plugin'`（本地/缓存解析差异）。

## 4. v1 风格 setup 解构全 undefined

- `async ({ client, directory, worktree }) => ...` 在 v2 下全 undefined。
- 典型报错：`TypeError [ERR_INVALID_ARG_TYPE]: The "paths[0]" property must be of type string, got undefined`。
- 正解：`ctx.location`、`ctx.worktree`、各功能域。

## 5. v1 tool 返回值被静默忽略（已实证）

- setup 返回 `{ tool: {...} }` → 加载成功、零报错、工具未注册（模型确认无该工具，日志 0 次调用）。
- 正解：`ctx.tool.transform(tools => tools.add({ name, description, input, options: { codemode: false }, execute }))`（实测注册成功且模型成功调用）。

## 6. codemode（实测）

- `options: { codemode: false }` 让模型直接调用；实测 `tool.execute.before` payload 显示 `"codemode":false`，execute 返回 `{content:[{type:"text",...}]}` 正常回传。
- **返回值注意**：execute 返回 `{ output }` 而无 output schema → 报 `Tool result declared output without an output schema`；返回 `{content:[...]}` 正常。

## 7. promptAsync 平铺参数不兼容（实测）

- v2.4.4 服务端无 `/prompt_async`（openapi 162 paths 无 async）→ autopilot 风格平铺调用 404。
- 同步端点：`POST /api/session/{sessionID}/prompt`，body=`{text(必填), agent?, files?, ...}`，query `location[directory]`；SDK 标准形状 path/body/query。
- 平铺字段在 `/prompt` 上会被 `additionalProperties:false` 丢弃（请求"碰巧"成功仅因 text 有效）。

## 8. npm 插件包自带 `.opencode/commands` 不自动加载（实测）

- 项目 `.opencode/commands|command/*.md` 会加载（GET /api/command 可见、POST /api/session/{id}/command 可执行）。
- npm 包内的 `.opencode/commands` 不会（隔离 fakepkg 实证 + 静态：包入口解析只找 `server|tui|rpc|gui-experimental` 导出）。需 postinstall 复制或手动放置。

## 9. 插件发现路径：项目已实测，HOME 路径慎用

- 项目 `.opencode/plugin/<name>/index.js`：100% 生效（实测）。
- `$HOME/.opencode/plugin/`：静态属发现目录族（`plugin|plugins` 都在列表），但隔离 HOME 实测**未被发现**——受 config 加载链影响。优先项目路径。

## 10. live reload 风暴

- 在运行中的主实例下修改实时配置或 `~/.config/opencode/plugins` 会触发全 `location` 热重载风暴。
- 实验一律隔离：临时 HOME + XDG 目录 + 独立端口（serve 无 `--standalone`，用 `--hostname 127.0.0.1`）。

## 11. 大文件读取

- 禁止 `fs.readFileSync` 一次性整读 >50MB 大文件（如 opencode 二进制）；用流式/offset/grep -a 限量。

## 12. 环境纪律

- 不改 `~/.config/opencode/opencode.json`、不动 `~/.config/opencode/plugins/` 与 `plugins.bak/`；实验后清理残留进程与临时目录。
