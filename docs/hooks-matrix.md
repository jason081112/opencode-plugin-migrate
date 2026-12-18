# v1 hooks × v2.4.4 支持状态矩阵

> 本表初版状态全部标注 **待核验**。稍后用隔离环境实测结果更新状态列与证据列。
> 验证环境：opencode v2.4.4，@opencode/plugin 2.6.1。

## v1 hook 列表

| v1 hook | 用途（简述） | v2.4.4 支持状态 | 迁移方式（初步） | 证据 |
| --- | --- | --- | --- | --- |
| `event` | 订阅全部事件流 | 待核验 | `ctx.event`（订阅 API 形式待核验） | — |
| `chat.message` | 消息生命周期 | 待核验 | 待核验 | — |
| `permission.ask` | 权限请求拦截 | 待核验 | `ctx.permission`（API 待核验） | — |
| `tool.execute.after` | 工具执行后回调 | 待核验 | 待核验（可能与 `ctx.tool` transform 相关） | — |
| `experimental.chat.system.transform` | 系统 prompt 变换 | 待核验 | `ctx.experimental` 下的对应项待核验 | — |
| `experimental.session.compacting` | 会话压缩钩子 | 待核验 | 待核验 | — |
| `experimental.idle` | 空闲回调 | 待核验 | 待核验 | — |

## 更新流程

1. 在隔离环境（临时 HOME + XDG 目录 + 独立端口）逐个 hook 实测。
2. 每项实测后：更新「v2.4.4 支持状态」（支持 / 不支持 / 行为不同），并在「证据」列写明：日期、最小复现要点、观察到的行为。
3. 若发现 v2 新增/重命名 hook，新增行并注明来源。
