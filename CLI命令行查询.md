# 命令行工具 zl

ZeroLaunch 附带一个命令行小工具 `zl`（zerolaunch-cli）。它让你在**不打开搜索窗口**的情况下，用终端向正在运行的 ZeroLaunch 查东西：当前会话在干什么、装了哪些插件、某个插件的信息和日志、各配置项的当前值等。它是**只读**的：只查询、不修改、不会真的去启动程序或改设置。

## 使用

前提：ZeroLaunch 主程序正在运行（zl 要连上它），且没有在 设置 → 通用 → 本机 CLI 服务 里关掉这个接口。打开终端执行：

```
zl                  # 不带任何命令＝问一句"在不在"，在线会回复正在运行
```

常用子命令：

| 你想做什么 | 命令 |
| --- | --- |
| 查某个关键词会搜出什么 | `zl query 微信` |
| 看当前搜索会话处于什么模式 | `zl session` |
| 列出已安装的第三方插件 | `zl plugins list` |
| 查看某个插件的详细信息 | `zl plugins info <插件ID>` |
| 查看某个插件最近日志 | `zl plugins logs <插件ID>`（主程序最多只回传最近 50 行；`--tail N` 只在这个范围内再截取，N 大于 50 也拿不到更多） |
| 列出所有配置项 | `zl config list` |
| 查看某配置项的填写说明 | `zl config schema <配置项ID>` |
| 查看某配置项的当前值 | `zl config get <配置项ID>` |

其中 `<插件ID>`、`<配置项ID>` 可以用上一条命令列出的清单里的 ID。

### 输出格式

- 默认输出**人可读**的表格/文本（自动对齐中英文宽度，日志里的控制字符会被转义成可见文字，防止终端错乱）。
- 想看原始数据（比如脚本处理）就加全局选项 `-j` 或 `--json`：`zl -j plugins list`，输出带缩进的 JSON（`-j` 写在子命令前面）。

### 连接不上？

主程序没在运行时会提示"无法连接到 ZeroLaunch 主程序…请先启动 ZeroLaunch"。先启动主程序再重试即可。zl 只会连本机、不会经过代理。若主程序明显在运行仍连不上，多半是 设置 → 通用 → 本机 CLI 服务 被关掉了：勾选回来即可，不用重启。

## 注意事项

- 通过 zl 发起的关键词查询走与搜索窗口相同的路由（触发词、形态检测器同样生效），但属于只读路径：不改变你在搜索窗口里的会话，也不会真的执行任何程序或动作。
- 主程序对 `zl plugins logs` 最多只回传最近 50 行，`--tail` 大于 50 时也拿不到更多；日志文件本身保留得更多。
- zl 查的是它启动那一刻主程序的状态；主程序重启后连接信息会自动更新，直接重跑即可。
- 接口只监听 `127.0.0.1`（端口随机），token 写在数据目录的 `cli-token.json`。设置 → 通用 →「本机 CLI 服务」可整体关掉，立刻生效、无需重启（token 文件保留）。

> 代码依据：`zerolaunch-cli/src/main.rs:21-60`（子命令定义）、`:98-132`（命令分发的接口映射）、`:133-165`（人可读输出与 `--tail` 截取）；`zerolaunch-cli/src/client.rs:6-24`（连接失败提示与判定）、`:44-70`（读取 cli-token.json 连接信息、仅本机 no_proxy）；`zerolaunch-cli/src/output.rs`（格式对齐与转义）；`src-tauri/src/cli_server/server.rs:30`（Bearer 鉴权）、`:51`（启停开关）、`:71`（127.0.0.1:0 监听、token 落盘与路由注册）；`src-tauri/src/bootstrap.rs:281`（启动阶段按设置启停）、`:336`（读取开关）；`src-tauri/src/cli_server/routes/`（query / plugins / config / session 各端点）；`src-tauri/src/commands/plugin.rs:217`（日志回传上限 50 行）；`src-tauri/src/plugin_framework/session_dispatcher.rs:1248`（CLI 只读查询入口）；`src-tauri/src/core/cli_token.rs:54-64`（连接信息落盘）
