# 插件开发SDK

ZeroLaunch 为想自己写插件的用户提供了公开的 Rust 开发套件与一个可直接复制改动的示例工程（plugin-template）。写好一个插件后，它以一个独立小程序的形式运行在 ZeroLaunch 之外：**插件提供哪些组件、被调用时干什么**由这个进程用约定的对话方式告诉宿主；而**插件自身的元数据**（名称、版本、描述、作者、形态、触发词、优先级、热键、图标）只在 `manifest.toml` 里写一次，宿主解析清单后自行构造，插件代码既不声明也不上报——宿主绝不把代码跑在自己进程里。

## 使用

- 复制示例工程（模板已拆为独立仓库 `ZeroLaunch-plugin-template`，不再随主仓库分发），按需修改：`manifest.toml` 的 `[plugin]` 段写插件身份与形态、触发词、优先级、可选热键（**这是插件元数据的唯一声明处**），`[runtime]` 写启动方式；`src/main.rs` 是启动骨架，`src/plugin.rs` 实现组件行为（结构体只需持有 `ComponentCore` 与自身状态，不必读清单、不必声明元数据）；需要多语言就在 `i18n/` 放语言包；想要自定义界面就在 `ui/` 放网页资源。
- 写完后运行 `python package.py`，自动编译并把 `manifest.toml`、可执行文件（放入 `bin/`）、`ui/`、`i18n/` 等打成一个 `.zip`（输出到 `dist/`，文件名形如 `zerolaunch-plugin-<插件短id>-v<版本号>.zip`）。加 `--no-build` 可跳过重新编译直接打包。
- 把这个 zip 交给用户，用户在「设置 → 插件管理」点「从本地文件安装」选择即可；也可以手动解压到数据目录的 `plugins/<插件id>/` 文件夹。
- 安装包里的 `manifest.toml` 必须位于 zip 根目录；只有 `[plugin]` 段是必需的，`[runtime]`、`[components]` 缺省时按空段处理（实际插件通常两段都会写）：
  - `[plugin]` —— 插件元数据，必填 `id`（反向域名）、`name`、`version`、`description`、`author`、`mode`（`inline`/`panel`）、`triggerKeywords`、`supportedOs`、`priority`，可选 `hotkey`、`triggerDescription`、`homepage`、`license`；缺任一必填项即解析失败、插件加载失败。
  - `[runtime]` —— 可执行文件路径、启动超时、自动重启与重启上限。
  - `[components]` —— 对外提供哪些能力（`provides`）。
  - `[ui]`（自定义面板/设置页入口）与 `[icon]`（显示图标）按需声明。
- **协议版本**：当前宿主与 SDK 使用插件协议 **2.0**。启动握手只比较版本号的**大版本**，大版本不同即拒绝加载（1.x 时代的插件需用新版 SDK 重新编译）；同一大版本内只允许新增可选字段/方法，因此小版本差异双向兼容。宿主不再校验「最低宿主版本」之类的字段。
- **宿主能力**：插件通过宿主句柄使用模型调用、剪贴板、图标、窗口、路径、资源与缓存、启动与开机自启、命令执行、主题、定时器，以及按键 / 安装 / 焦点订阅等能力；订阅类能力由宿主以**推送事件**下发，插件按订阅 ID 路由，卸载或崩溃前由宿主清理订阅与定时器。

## 配置

- 插件 id 使用反向域名格式（如 `com.example.my-plugin`），全局唯一；名称、版本、作者都会展示在插件管理页。
- 一个插件可以同时提供多种能力（例如既是数据来源又能执行动作），每种能力对应一个「组件」，各自独立配置与开关。
- `[plugin]` 段是插件元数据的**唯一声明处**，宿主解析清单后直接构造元数据（图标取 `[icon]` 段），插件进程不上报这些信息（协议里没有对应接口）：
  - `mode` —— 插件形态：`inline` 行内插件，由插件的 `match_query` 判定命中后在搜索窗口内嵌入结果（默认按触发词）；`panel` 独立插件，由候选项或热键唤出并接管搜索窗口。
  - `triggerKeywords` —— 语义随形态而变：行内是路由触发词（输入「触发词 + 空格」命中）；独立插件下是默认候选项的匹配关键字（输入该词出现候选）。
  - `supportedOs` —— 声明插件支持的系统（如 `["windows"]`）；宿主不按它做加载期拦截，需要时由插件自身在运行期判断。
  - `priority` —— 该插件默认候选项的排序优先级。
  - `hotkey` —— 可选的唤醒快捷键（如 `Ctrl+E`），仅 `panel` 形态注册；它在搜索窗口内匹配按键，不是系统级全局热键（搜索栏未唤出时按它无效）。
  - `triggerDescription` —— 可选：给**没有触发词**、由 `match_query` 自行判定的行内插件（如路径 / 网址形态检测）写一句命中条件说明（如「输入形如网址时自动命中」）；只在插件详情与安装确认页展示，不参与路由。
- 行内插件的匹配入口是插件代码里的 `Plugin::match_query(&self, raw_query: &str, declared_trigger_keywords: &[String]) -> bool`（协议 `plugin/match_query`，**不是清单字段**）：
  - **默认实现就是框架的关键词判定**：声明的触发词中任一项等于输入首词、且其后还有内容时返回 `true`（宿主与插件共用同一份判定函数）；因此不覆盖它的插件行为与旧版关键词路由完全一致，老插件零改动。
  - 需要自定义判定的插件覆盖本方法即可（如内置的路径 / 网址检测），返回 `true` 表示接管，框架的关键词规则不再参与。
  - 宿主仅对**含空格**的输入发起判定（关键词规则与检测器的提交规则都要求空格）；命中者按 `priority` 数值小者优先、同优先级按 `plugin_id` 字典序选出唯一赢家——同名触发词可以并存，不再被拒绝注册。赢家若同时满足框架关键词规则，查询词取「触发词之后的剩余」（模型 `keywords`，前端可本地镜像）；否则取原始输入（模型 `custom`，前端粘性）。
  - 实现必须快速、**不涉及 IO 或网络**（每次按键都会执行，慢判定直接表现为输入延迟）。协议请求参数为 `{ rawQuery, triggerKeywords }`（宿主把该插件声明的触发词随请求下发，让默认实现就地判定），响应为布尔值；`plugin/match_query` 是新增的可选方法——旧 SDK 未实现时宿主收到 `METHOD_NOT_FOUND`，用同一份关键词判定兜底（已发布插件不受影响），其他错误或超时按不命中处理；协议 major 不变（仅新增可选字段/方法不提升 major）。
- 插件代码只声明**组件级**信息：组件 id、名称、描述、类型、优先级统一放在 `ComponentCore` 里（`Configurable::core()` 返回它），不需要读清单、不需要声明插件元数据；插件级元数据只在宿主侧持有，`Plugin` trait 上也不提供元数据方法。

## 已知限制

- 插件自身的界面基于网页技术编写；宿主未内置其他语言的开发套件，目前公开 SDK 为 Rust 版。

> 代码依据：crates/plugin-api/src/plugin/plugin_trait.rs(Plugin 契约：init / query / match_query / execute_action，无元数据方法)；crates/plugin-api/src/config/component_core.rs(ComponentCore，组件级身份信息)；crates/plugin-protocol/src/manifest.rs:26-69([plugin] 必填/可选字段，含 triggerDescription)；crates/plugin-protocol/src/lib.rs:23(PROTOCOL_VERSION = "2.0")；crates/plugin-protocol/src/messages.rs:17-35(InitializeParams/InitializeResult 只含 protocolVersion)；crates/plugin-host/src/process.rs:229-235(只比较 major 的握手闸门)；crates/plugin-protocol/src/methods.rs(plugin/match_query 方法名与旧 SDK 未实现时的关键词兜底)；crates/plugin-api/src/plugin/types.rs:685-709(PluginMetadata 由宿主构造)；crates/plugin-sdk-rust/src/runtime.rs:485(插件上报自身协议版本)；ZeroLaunch-plugin-template 仓库(示例工程 manifest.toml / src/plugin.rs / package.py)
