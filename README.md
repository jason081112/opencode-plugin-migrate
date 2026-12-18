# opencode-plugin-migrate

opencode v1 → v2 插件迁移指南仓库。收录本机（opencode v2.4.4，@opencode/plugin@2.6.1）实测/调查得出的迁移事实、常见报错与踩坑，帮助旧版（v1 风格）插件迁移到 v2 的 domain 化 Plugin API。

## 适用范围 / 验证版本

- opencode: **v2.4.4**
- 插件 SDK 包: **@opencode/plugin@2.6.1**（注意：不是 `@opencode-ai/plugin`，见 docs/migration-guide.md 的包名混淆章节）
- 参考 *可工作* 的 v2 插件实例：workbuddy2opencode 的 `dist/v2.js`；本地 workbuddy-bootstrap / provider-balance。
- 所有标注 **「待核验 / 未确认」** 的条目尚未经过运行时实测，勿当作已验证事实引用。

## 目录导航

| 文件 | 内容 |
| --- | --- |
| [docs/migration-guide.md](docs/migration-guide.md) | 完整迁移指南：入口写法 before/after、ctx 26 个 domain 映射表、工具/命令注册、包名混淆、常见报错、autopilot 案例、隔离测试方法 |
| [docs/hooks-matrix.md](docs/hooks-matrix.md) | v1 hook 列表 × v2.4.4 支持状态矩阵（状态待实测更新） |
| [docs/pitfalls.md](docs/pitfalls.md) | 踩坑清单：default 导出、包名、ctx 字段 undefined、tool map 静默忽略、codemode、live reload 风险等 |

## 贡献 / 纠错

- 欢迎提交 issue / PR 纠正或补充。凡属「待核验」条目被实测后，请同时更新状态与证据列（具体在哪个版本、什么环境下验证）。
- 文档以简体中文为主，保留必要英文术语（API 名、报错原文）以便检索。

## License

MIT，见 [LICENSE](LICENSE)。
