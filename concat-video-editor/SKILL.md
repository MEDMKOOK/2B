# Concat 视频编辑器

来源仓库为 https://github.com/jub0t/Concat ，作者为 jub0t，核实日期为 2026-12-26。这是学习整理版，非原仓库全文。

Concat 是一款免费开源的跨平台视频编辑器，定位是剪映 CapCut 的开源替代品，用 Rust 编写，全部功能都在本地运行。截至 2026-12-26 核实当日，仓库有 29741 颗星，3627 个复刻，创建于 2026-08-25，许可证为 AGPL-3.0-or-later，当前版本为 0.2.14，项目自述处于 beta 阶段。

## 判断它是否适合这次剪辑任务

- 先确认用户的素材和成片用途是否落在 Concat 覆盖的范围里，也就是短视频、教程、播客切片、表情包这类常规剪辑。
- 再确认用户是否接受 beta 软件，也就是功能可用但仍有粗糙之处，遇到问题要去仓库提 issue。
- 提醒用户 Concat 没有水印，不需要账号和订阅，素材不上传，适合不想把 footage 交给云端剪辑工具的场景。
- 如果用户要做的是电影级调色、复杂合成或者团队多人在线协作，告诉用户 Concat 不是合适的选择，改用更成熟的专业工具。

## 在电脑上安装并开始剪辑

- 让用户从官网 concatapp.com 或者 GitHub Releases 下载对应系统的安装包，只用这两个官方渠道，收费或者带广告的副本不是官方出品。
- 按系统对照安装包，Windows 是 x86_64 的 setup 或者 msi，macOS 支持 Intel 和 Apple silicon，Linux 提供 deb、rpm、AppImage 和 Arch 包，另有社区维护的 Flatpak，Android 提供手机和平板版本。
- 提醒用户 Windows 和 macOS 的构建目前没有代码签名，首次打开会被系统拦截，Windows 在 SmartScreen 提示里点更多信息再点仍要运行，macOS 可用 `xattr -dr com.apple.quarantine /Applications/Concat.app` 去除隔离属性。
- 提醒用户 Windows ARM 构建已暂停，ARM 电脑不要按 x86_64 的包去装。
- 装好后让用户在设置里一次性下载自动字幕、语音和抠像用的 AI 模型，下载完即可离线使用。
- 告诉用户核心功能包括自动字幕、声音分离、文本转语音加声音克隆、背景移除和绿幕、多轨道多时间线剪辑、关键帧、100 多种特效滤镜转场和 25 种音效，导出最高支持 4K 60 的 H.264、HEVC 和 AV1，支持 10-bit 色彩。
- 提醒用户声音克隆只在桌面端提供，画质增强和防抖最高只到 2K，具体系统要求和模型体积以官网为准，本技能没有核实这部分数字。

## 让 AI agent 直接操控剪辑

- 先确认一件事，AI 操控 Concat 是真实功能，不是宣传说法，仓库自带 MCP 服务器和 JSON-RPC API，MCP 接入方式见仓库的 docs/MCP.md。
- 让 MCP 客户端指向 Concat 可执行文件并加一个参数 `--mcp`，例如 Claude Code 用 `claude mcp add concat -- /Applications/Concat.app/Contents/MacOS/concat --mcp`。
- 按系统对照可执行文件路径，macOS 是 `/Applications/Concat.app/Contents/MacOS/concat`，Windows 个人安装是 `%LOCALAPPDATA%\Programs\Concat\concat.exe`，全部用户安装或者 msi 是 `C:\Program Files\Concat\concat.exe`，Linux 的 deb、rpm 和 Arch 包是 `/usr/bin/concat`，AppImage 就是 AppImage 文件本身。
- Claude Desktop 和其他客户端在配置文件里写 mcpServers，把 command 设为上面对应的路径，args 设为 `["--mcp"]`，Windows 路径在 JSON 里要把反斜杠写两遍。
- 告诉用户 MCP 有两种工作模式，`--mcp window` 是通过已打开的 Concat 窗口工作，需要先在设置里打开自动化里的脚本和应用开关，`--mcp headless` 是无窗口独立运行引擎，默认是 `--mcp auto`，由服务端自己判断。
- 提醒用户两种模式都不会直接改动窗口里正打开的工程，agent 编辑的是自己的工程，实时协同编辑仍在计划中，见仓库 issue 337，没有上线。
- 提醒用户 agent 的写入默认只限用户主目录下，headless 模式想写别的目录要设 `CONCAT_MCP_ROOTS` 环境变量。
- 让 agent 按这个顺序干活，先用 `project_create` 或者 `project_open` 建工程或者打开工程，再用 `media_import` 导入素材，用 `clip_add`、`clips_split`、`clip_trim`、`clips_move`、`clips_remove` 做剪切，用 `title_add`、`captions_add`、`keyframe_set`、`effect_layer_add` 加字幕标题和特效，用 `export_start`、`export_wait` 导出，最后一定调用 `project_save`，因为编辑在保存前只留在内存里。
- 让 agent 需要看画面时用 `preview_frame` 取合成帧，需要确认时间线时用 `timeline_read`，不要让它猜时间线内容。
- 提醒用户时间单位是秒，关键帧位置用片段内的比例表示，取值 0 到 1，尺寸和偏移用画面比例表示。
- 如果 agent 不走 MCP，也可以走 JSON-RPC，同一套 API 通过设置里的自动化以 socket 上的 JSON-RPC 行协议提供，开发文档在 concatapp.com/docs。
- 不要把仓库自带的 `.claude/skills/run-concat` 当成剪辑技能，它是给开发者改完代码后编译运行验证用的，Cargo 工作区在 `src/` 目录下，和剪辑本身无关。

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for checking the latest release, star count and open issues of the Concat repository.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Concat 官网](https://concatapp.com/) for downloading the right build, reading system requirements and developer docs. Carry the user's operating system and CPU architecture into the visit and verify the download matches them.
- [Concat GitHub Releases](https://github.com/jub0t/Concat/releases) for picking a specific build for every platform with installers, packages and checksums. Verify the version number and checksum before installing.
- [Concat MCP 文档](https://github.com/jub0t/Concat/blob/main/docs/MCP.md) for the full MCP tool list and setup details. Verify the tool names against this page when the version changes.

## Alternatives for better results

- 如果用户已经在用剪映并且只做手机端快速剪辑，留在剪映更顺手，Concat 的价值在于本地、无水印和可被 agent 操控。
- 如果用户要的是成熟稳定的专业流程，先试 DaVinci Resolve 这类已有长期验证的免费专业剪辑工具，等 Concat 走出 beta 再换回来。
- 如果用户只是要把一段长视频自动切成短视频，先确认 Concat 的自动字幕加手动剪辑流程是否够用，不要默认它自带一键成片。
- 如果用户想把 Concat 集成进自己的产品，先读仓库的 LICENSING.md，AGPL-3.0-or-later 对闭源商用有限制，年收入 10 万美元以下另有免费许可，以上需要商业许可。
