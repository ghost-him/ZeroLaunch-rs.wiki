# Everything文件搜索

Everything 文件搜索让你像用 Everything 一样**全盘按名字秒搜文件和文件夹**：呼出插件后输入关键字，回车直接打开文件（或打开所在文件夹）。

它当前**不是**程序内置功能，而是独立安装的第三方插件「Everything 搜索」（进程内调用 Everything SDK，后台服务需已安装 Everything）。

## 使用

### 1. 前提

- Windows **x86_64（64 位）** 系统——Everything 官方 SDK 只提供 64 位 DLL，插件不支持 arm64。
- 已安装 [Everything](https://www.voidtools.com/) 桌面软件并保持其服务运行（SDK 查询依赖 Everything 的索引数据库）。

### 2. 安装插件

1. 打开 设置 → 插件 →「从本地文件安装」，选择插件包 `com.ghost-him.everything-*.zip`（或拖入插件目录）。
2. 安装后在插件列表确认「Everything 搜索」已启用。

### 3. 唤出并搜索

- 在搜索窗口内按 **`Ctrl+E`**（插件的面板热键）：窗口切换成 Everything 面板，输入框提示输入搜索内容。
- 也可以先输入 **`ev`** 或 **`every`** 选中「Everything 搜索」候选项后进入。
- 输入查询（支持 Everything 查询语法），结果列表实时出现文件/文件夹，显示大小、修改时间、扩展名等信息。
- 按 **Enter** 打开选中的文件；结果上还有「打开所在文件夹」动作。
- 按 **`Ctrl+U`** 或点结果里的「路径匹配」动作，切换为**匹配完整路径**而非仅文件名（等价 Everything 的 Ctrl+U），再次按可关掉。
- 按 **Esc** 返回普通搜索。

### 4. 调整选项

插件行「配置」（或 设置 → 搜索管道 → 数据源 → Everything）里有四项：

- **排序阈值**：查询达到多少字才开始排序（默认 4。太短的查询结果极多，跳过排序更快）。
- **排序方式**：26 种，如名称/路径/大小/修改时间升降序（默认名称升序）。
- **结果数量上限**：单次最多返回几条（默认 10）。
- **路径匹配**：默认关；打开后始终按完整路径匹配（等价于一直按着 Ctrl+U）。

## 已知限制

- 只支持 x86_64；非 x64 构建下插件返回空结果（编译期即移除了 SDK 绑定）。
- Everything 索引由 Everything 软件自己维护：新文件立刻能搜到依赖它的实时索引；SDK 查询是进程内全局状态，插件已做串行化处理，正常使用不受影响。
- 短查询（低于排序阈值）不会排序，顺序以 Everything 原始返回为准。

> 代码依据：插件本体 `C:/Users/ghost/ZeroLaunch-plugin-everything/src/main.rs`：插件元数据（触发词 ev/every、hotkey Ctrl+E、Panel 形态）169-186、Everything 查询执行与 SDK 单实例串行化 200-296、四项配置 schema 350-454、query 响应 501-577、交互契约 579-598、动作 open/open_folder/toggle_path_match 600-620；x86_64 门控：Cargo.toml target 依赖注释 + main.rs 300-306（非 x64 返回空）。宿主侧：面板热键仅窗口内生效 `src-ui/composables/useKeyboardRouter.ts:76-101`（bridgeWakePlugin 76-101），唤醒链路 `src-tauri/src/commands/bridge.rs:503-512` → `session_dispatcher.rs:1394-1473`（wake_plugin 启用/形态校验 1394-1420）；SDK DLL 与插件 exe 同目录（zip 根内 Everything64.dll，见 dist 包）。
