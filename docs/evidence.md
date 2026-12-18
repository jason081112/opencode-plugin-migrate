# 证据与核验方法摘要

- 核验报告：`/data/data/com.termux/files/usr/tmp/opencode/pm-verify/report.md`（隔离环境，opencode v2.4.4）
- 隔离方法：临时 HOME + `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_CACHE_HOME` 指向 `pm-verify/` 下临时目录，独立 serve 端口 49220/49221（127.0.0.1，v2.4.4 serve 无 `--standalone` flag）。主服务与 `~/.config/opencode` 全程只读未动。

## 证据文件（均在 pm-verify/ 下）

| 内容 | 文件 |
| --- | --- |
| v1 hooks 探针 + v2 hooks 实测日志 | `out/hooks.log`（probe A v1-style、probe2 v2 hooks）、`out/hooks3.log`（tooltest）、`out/hooks5.log`、`out/hooks6.log` |
| serve 日志 / 插件加载行 | `out/serve.log`；插件加载行见 `data/opencode/log/opencode.log`（`msg="loading plugin" id=.../proj/.opencode/plugin/probe1`） |
| openapi（162 paths，无 prompt_async） | `out/openapi.json` |
| assistant message `agent` 字段 | `out/messages.json`；DB 佐证：`data/opencode.db` session_message data JSON |
| slash 命令执行 | `out/cmdmsgs.json` |
| 探针插件源码 | `proj/.opencode/plugin/{probe1,probe2,tooltest,probe3}/index.js`、`home/.opencode/plugin/probe/index.js` |
| npm 插件包 commands 不自动加载 | `fakepkg/`（隔离 config `plugins:[fakepkg路径]` 实证） |

## SDK / 参考实例（包实际导出核对）

- `@opencode/plugin@2.6.1`（`~/.cache/opencode/npm/.../node_modules/@opencode/plugin`）：
  - `dist/index.js`：`export * as Plugin from "./plugin.js"`；
  - `dist/promise/plugin.js`：`export function define(plugin) { return plugin; }`（identity helper）；
  - `dist/promise/plugin.d.ts`：`Plugin { id, setup(ctx): Promise<Cleanup|void>|Cleanup|void }`，`Cleanup = () => Promise<void> | void`，`Context` 含全部 26 域。
  - → **`Plugin.define` 是 SDK 真实导出的可选 helper**；报告里「Plugin.define 不存在」仅指 opencode 二进制字符串搜索为 0，host 契约本身只要求默认导出普通对象 `{id, setup|effect}`。
- workbuddy2opencode `dist/v2.js`（可工作 v2 插件实例）：`import { Plugin } from "@opencode/plugin"` + `Plugin.define({ id, async setup(ctx) {...} })`，setup 返回 `() => undefined`（cleanup 函数）；工具注册 `ctx.tool.transform(tools => tools.add({... options: { codemode: false } ...}))`；`ctx.aisdk.hook("sdk"/"language")`、`ctx.provider/model/integration.transform`。
