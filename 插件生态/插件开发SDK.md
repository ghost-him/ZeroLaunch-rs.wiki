# 插件开发SDK

ZeroLaunch 为想自己写插件的用户提供了公开的 Rust 开发套件与一个可直接复制改动的示例工程（plugin-template）。写好一个插件后，它以一个独立小程序的形式运行在 ZeroLaunch 之外，用约定的对话方式向宿主报告自己能干什么、被调用时干什么——宿主绝不把代码跑在自己进程里。

## 使用

- 复制示例工程 `plugin-template/`，按需修改：`manifest.toml` 写插件身份与启动方式；`src/main.rs` 实现查询逻辑；需要多语言就在 `i18n/` 放语言包；想要自定义界面就在 `ui/` 放网页资源。
- 写完后运行 `python package.py`，自动编译并把 `manifest.toml`、可执行文件、`ui/`、`i18n/` 等打成一个 `.zip`（输出到 `dist/`，文件名形如 `插件id-版本.zip`）。加 `--no-build` 可跳过重新编译直接打包。
- 把这个 zip 交给用户，用户在「设置 → 插件管理 → 从文件安装」选择即可；也可以手动解压到数据目录的 `plugins/<插件id>/` 文件夹。
- 安装包里的 `manifest.toml` 必须位于 zip 根目录，包含 `[plugin]`（id、名称、版本、最低宿主版本等）、`[runtime]`（可执行文件路径、启动超时、自动重启与重启上限）、`[components]`（对外提供哪些能力）三段；`[ui]`（自定义面板/设置页入口）与 `[icon]`（显示图标）按需声明。

## 配置

- 插件 id 使用反向域名格式（如 `com.example.my-plugin`），全局唯一；名称、版本、作者都会展示在插件管理页。
- 一个插件可以同时提供多种能力（例如既是数据来源又能执行动作），每种能力对应一个「组件」，各自独立配置与开关。

## 已知限制

- 插件自身的界面基于网页技术编写；宿主未内置其他语言的开发套件，目前公开 SDK 为 Rust 版。

> 代码依据：crates/plugin-api/src/plugin/plugin_trait.rs:13(Plugin 契约)；crates/plugin-api/src/config/configurable.rs:12(可配置契约)；crates/plugin-protocol/src/manifest.rs:5-100(清单字段)；crates/plugin-sdk-rust/src/runtime.rs:61(应用结构)/232(入口)；plugin-template/src/main.rs:117(main)/package.py:110(打包清单)
