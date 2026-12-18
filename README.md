# opencode-plugin-migrate

opencode v1 → v2 插件迁移指南仓库。基于本机（opencode v2.4.4，@opencode/plugin 2.6.1）**隔离环境运行时核验**的事实、实测 payload 与踩坑记录，帮助旧版（v1 风格）插件迁移到 v2 的 domain 化 Plugin API。

## 状态

- ✅ 已完成运行时核验（隔离 HOME + XDG 目录 + 独立端口，主实例未动）：hooks、工具注册、promptAsync、info.agent、commands 加载、插件发现路径均实测。
- 证据与核验方法见 [docs/evidence.md](docs/evidence.md)。
- 少数未实测项在文中明确标注（如 `ctx.event.subscribe` 回调触发、`session.hook("compaction")` 触发、autopilot 状态目录）。

## 适用范围 / 验证版本

- opencode: **v2.4.4**；插件 SDK 包: **@opencode/plugin@2.6.1**（不是 `@opencode-ai/plugin`，见迁移指南包名混淆章节）。
- 参考 *可工作* v2 插件实例：workbuddy2opencode `dist/v2.js`（`Plugin.define({ id, async setup(ctx) })`）；本地 workbuddy-bootstrap / provider-balance。

## 目录导航

| 文件 | 内容 |
| --- | --- |
| [docs/migration-guide.md](docs/migration-guide.md) | 完整迁移指南：入口 before/after、ctx 26 域映射、工具/命令注册（实测）、hooks 速查、包名混淆、常见报错、autopilot 案例结论、插件发现路径、隔离测试方法 |
| [docs/hooks-matrix.md](docs/hooks-matrix.md) | v1 hooks × v2.4.4 实测矩阵（含 payload 与证据） |
| [docs/pitfalls.md](docs/pitfalls.md) | 踩坑清单（12 项，实测为主） |
| [docs/evidence.md](docs/evidence.md) | 核验方法摘要与证据文件路径索引 |

## 贡献 / 纠错

- 欢迎提交 issue / PR 纠正或补充。凡属「未实测」条目被实测后，请同步更新状态与证据列（注明版本与环境）。
- 文档以简体中文为主，保留必要英文术语（API 名、报错原文）以便检索。

## License

MIT，见 [LICENSE](LICENSE)。
