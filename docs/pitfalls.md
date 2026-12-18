# 踩坑清单（opencode v2 插件迁移）

> 验证环境：opencode v2.4.4，@opencode/plugin 2.6.1。未实测项标注「待核验」。

## 1. 没有 default 导出 / 缺 id 或 setup

- 现象：`Plugin must export a default definition with an id and an effect or setup function. (SchemaError(Missing key at ["default"]))`
- 正解：`export default Plugin.define({ id: "...", setup(ctx) { ... } })`。命名导出（`export const X = ...`）不行。

## 2. 包名用错：`@opencode-ai/plugin`

- 该包 1.19.6 的 "v2 类型" 已过时：只有 9 个域、没有 `tool`，类型提示会把人带沟里。
- 正解：`import { Plugin } from "@opencode/plugin"`。
- 本地插件目录 import 可能报 `Cannot find package '@opencode-ai/plugin'`（本地/缓存解析差异）——即使包真的装了也会因解析路径不同而失败，优先确认包名本身正确。

## 3. v1 风格 setup 解构全 undefined

- `async ({ client, directory, worktree }) => ...` 在 v2 下这些字段**全是 undefined**。
- 典型报错：`TypeError [ERR_INVALID_ARG_TYPE]: The "paths[0]" property must be of type string, got undefined`（往往由 undefined 的 directory 传进路径函数引发）。
- 正解：用 v2 domain 映射（`ctx.location`、`ctx.worktree`、各功能域）。

## 4. v1 tool 返回值被静默忽略

- v1 返回 `{ tool: { name: {...} } }`：v2 下插件**加载成功、零报错、但工具没注册**。
- 排查手段：别信"没报错就是成功"，直接问模型工具列表或用工具枚举确认。
- 正解：`ctx.tool.transform(tools => tools.add({ name, description, input, options: { codemode: false }, execute }))`。

## 5. codemode

- 工具注册时必须 `options: { codemode: false }`，模型才能直接调用该工具；漏掉会导致调用方式不符合预期（具体行为差异待核验）。

## 6. live reload 风暴

- 在运行中的主 opencode 实例下修改实时配置或 `~/.config/opencode/plugins`，会触发全 `location` 热重载风暴（大量重载/事件）。
- 正解：实验一律用隔离环境（临时 HOME + XDG_CONFIG_HOME/XDG_DATA_HOME/XDG_CACHE_HOME + 独立端口）。

## 7. 插件发现路径是单数 `plugin`

- `$HOME/.opencode/plugin/<name>/index.js`——注意是单数 **plugin**（本机隔离实测）。写成 `plugins` 不会被该路径发现（主配置 `~/.config/opencode/plugins` 是另一回事，且不要动它）。

## 8. 大文件读取

- 禁止 `fs.readFileSync` 一次性整读 >50MB 大文件（如 opencode 二进制）。用流式读取、限定 offset/长度，或 `grep -a` 限量搜索。
- 会话内对应纪律：不要用 read 工具整读大二进制。

## 9. autopilot 类旧插件的行为依赖

- `@withakay/opencode-autopilot` v0.4.3 依赖 `client.session.promptAsync` 平铺参数、assistant message `info.agent`、状态目录 `~/.local/share/opencode/opencode-autopilot`——这些运行时行为**待核验**，迁移时不能照抄 v1 代码，逐项确认 v2 对应物后再改。

## 10. 主实例保护（环境纪律）

- 不改 `~/.config/opencode/opencode.json`、不动 `~/.config/opencode/plugins/` 与 `~/.config/opencode/plugins.bak/`。
- 实验后清理自己启动的残留进程与临时目录。
