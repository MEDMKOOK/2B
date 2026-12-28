# VoiceStudio —— 本地语音工作室

来源仓库为 https://github.com/debpalash/VoiceStudio ，作者为 Palash Debnath（debpalash），核实日期为 2026-12-29。这是学习整理版，非原仓库全文。

VoiceStudio 是开源、完全本地的 ElevenLabs 替代品：语音克隆、声音设计、视频配音、听写转录、有声书制作，号称支持 646 种语言。截至 2026-12-29 核实当日，仓库有 136,989 颗星，15,371 个复刻，创建于 2026-04-09，许可证为 AGPL-3.0，最新稳定版为 v0.6.3（2026-12-24 发布），main 分支当时在做 v0.6.4-beta.4。原名 OmniVoice-Studio，2026 年 8 月改名。

## 这是什么、能干什么、不能干什么

能干：用一段干净的参考录音克隆声音并合成语音；用文字描述设计一个新声音；给视频翻译配音（保留原声/配音/背景音分轨）；听写与转录（Whisper 等本地模型）；长文朗读、有声书批量生成；本地生成歌曲/器乐（ACE Music，需接受其模型条款）；通过本地 API 和 MCP 让 Agent 调用。

不能干：没有电脑时不能跑桌面端完整功能；iPhone 预览版能做基础的语音、克隆、听写和配音，但 Agent 的 MCP/本地 API 接入、批量有声书、大模型推理都要电脑端后端；不能保证每个引擎、每种语言的效果都一样好，中文克隆与转录质量本次未实测；不能把别人的声音拿来克隆（见下文红线）。

## 架构：真能打，不是套壳

已核实：现在是 Electron 桌面壳 + Python 后端（FastAPI，uv 管理 Python 环境，Bun 管前端开发），Tauri 旧壳已移除，0.5.3 起迁移到 Electron。默认引擎是 k2-fsa/OmniVoice，模型管理器里还有几十个可选引擎（CosyVoice、Qwen3-TTS、ChatTTS、Sherpa-ONNX、Kokoro 等，需按需下载）。2026-12-28 当天仍在高频提交，当天最新提交为 3adcc273（修公司证书下的断点续传下载）。判断：代码量与更新频率都是真实项目，不是套壳，但版本迭代极快、0.6.x 仍在快速修 bug，装完要按当前版本号复核。

## 红线：声音克隆许可（绝不能破）

- 只克隆本人或已取得声音所有者明确许可的声音。仓库 README、LICENSE-NOTICE 和免责声明都写明：禁止未经授权的语音克隆、冒充、诈骗等用途。
- 马帅的定版规则是不克隆真人、只分析音色模仿说话方式。这一点高于一切：不要用 VoiceStudio 克隆马帅本人、马思唯、KnowKnow 或任何真人的声音；做 2B 的声音只走“分析音色、模仿说话方式”的老路，不走克隆。
- 生成的音频默认带不可见水印（AudioSeal），不要教人绕过。

## 模型许可：商用前逐个确认

- 应用本身 AGPL-3.0，商业使用要遵守 AGPL 条款；买 Pro 只是买应用代码的商业许可，不是模型许可。
- 默认 OmniVoice 模型权重是 CC-BY-NC（非商业）。仓库的模型许可清单（`docs/licensing/model-inventory.md`，63 个模型）明确写着：目前没有任何一个模型被审核确认为可商用；OmniVoice、OmniVoice-GGUF、NLLB、Llama-OuteTTS 四项记为非商业，其余多为“未审核完”。结论：个人练手、非商业用没问题；要拿去做十竹斋的客户项目、收费配音，先在应用内模型管理器里逐个查该模型的许可，查不到就当不能商用。
- Pro 是闭源付费版，$99/用户/年（首发价，原价 $199），终身 $199 一次性（原价 $499），1 个用户、最多 3 台设备，7 天试用、7 天全额退款。买 Pro 不等于模型可商用。Cloud 云端版当时还没上线，只接受 early access 申请。

## 安全与隐私：已核实的两件事

1. ONNX 遥测修复属实。0.5.1 至 0.6.1 和 0.6.2-beta.1 在 macOS/Linux 上捆绑的 ONNX Runtime 默认向微软上报：永久设备 ID、机型、CPU、内存、系统版本和加载的模型文件名。v0.6.2（2026-12-22）已修复，改为设置 `ORT_DISABLE_TELEMETRY=1`，仓库里有对应的隐私文档（`docs/electron-privacy.md`）和回归测试（`tests/test_no_onnxruntime_telemetry.py`）。官方称检查过的事件里没发现音频、文本或声音名。手机版不受影响。结论：装就装 v0.6.2 或更新版，旧版不要用；已装旧版的用户数据里可能留下一个 `Microsoft/DeveloperTools/.onnxruntime` 文件夹，可以删（其他应用也可能共用它）。
2. 自身分析（analytics）默认关闭，首次启动时才问要不要开；自动错误报告也是单独的明确同意，默认关闭。本地后端默认只监听 127.0.0.1:3900，不对外暴露；局域网共享和 Tailscale 远程访问要另外开。

## 仓库丢失与星数：如实记录

- 2026-12-07 作者 GitHub 账号被封，原仓库 404，110 多个公开仓库同时消失；作者当天建了官方镜像 VoiceStudio-Labs/VoiceStudio；12-08 账号恢复，原仓库连同星数、提交记录一起回来，开发也迁回原仓库。镜像仓库至今还在，约 600 星。
- 星数增长很快：2026 年 9 月初约 1.3 万星，12 月中约 12.8 万星。第三方分析（Stringers）认为与 GitHub Trending 连锁反应和一篇被大量复制的模板帖子有关。这是第三方观察，不是“刷星”的实锤，不要对外宣称星数造假，也不要把星数当成质量的唯一证据。

## 兼容性：马帅现在能不能用

- iPhone：能用，但只是预览版。iOS/iPadOS 17+，App Store 可下（App Store ID 6825961700），也可从 Releases 下未签名 IPA 自己签名侧载（免费 Apple ID 签名 7 天过期）。手机版语音、克隆、听写、配音都在本机跑，模型下载后可离线；但手机版不能接 Agent 的 MCP/本地 API，批量、重型模型、电脑端工作流都要等电脑。
- Mac（等 2027 年 2 月买 14 寸 MacBook Pro 后）：能用，且是重点平台。要求 macOS 13.3+、Apple Silicon，Metal（MPS）加速自动开启，约 10 GB 空闲磁盘（应用+Python 环境+模型）。Intel Mac 只能跑界面，本地后端装不上（PyTorch 不再提供 Intel Mac 新版 wheel），不要给 Intel 机装。
- 没电脑的现在：只能先用 iPhone 预览版试基础功能，或先读本文档了解；桌面端安装、模型下载、MCP 接入一律等电脑到了再做。

## 安装方式（等电脑到了再装，现在不要装）

官方安装命令（只记录，不执行）：

macOS（Apple Silicon，推荐 Homebrew）：

```sh
brew tap debpalash/tap
brew trust --cask debpalash/tap/voicestudio
brew install --cask debpalash/tap/voicestudio
```

或从 Releases 下 `VoiceStudio-<版本>-mac-arm64.dmg`，拖进 /Applications；或一键脚本 `curl -fsSL https://voicestudio.sh/install | sh`（先读脚本再跑，不要盲跑）。

从源码安装的前提：`git clone https://github.com/debpalash/VoiceStudio.git`，然后 `bun run dev`（会自动装 JS 依赖和 Python 环境；只装 Python 环境用 `bun run setup:api`）。需要 Bun、Python、uv，首次启动应用自己装 Python、FFmpeg 和模型，不用另装工具链。

Windows：PowerShell 一键 `irm https://voicestudio.sh/install.ps1 | iex`，或从 Releases 下 EXE，也可在微软商店下。Linux：AUR、Snap、DEB、AppImage、Nix 均有。Docker：`ghcr.io/debpalash/voicestudio:stable`，先设一个随机 `OMNIVOICE_API_KEY`，把 3900 端口只绑 127.0.0.1。

## MCP / 本地 API 怎么接给 Agent 用

官方技能：仓库里有 `skills/voicestudio/SKILL.md`（音频工作）和 `skills/voicestudio-maintainer/SKILL.md`（仓库维护），可用 `npx skills add debpalash/VoiceStudio` 安装。本文件就是前者的学习整理版。

- 后端默认地址 `http://localhost:3900`，先 `GET /health`，再 `GET /openapi.json` 看当前版本的接口，不要凭记忆编接口和参数。
- 语音合成（OpenAI 兼容）：`POST /v1/audio/speech`，`{"model": "tts-1", "voice": "<已发现的 profile ID>", "input": "文本", "response_format": "wav"}`；`tts-1`/`tts-1-hd` 只是别名，不是质量保证；OpenAI 声音名只是兼容别名。
- 转录：`POST /v1/audio/transcriptions`，multipart 传文件，`model=whisper-1`，`response_format` 可用 `json`/`text`/`verbose_json`（带时间戳）/`srt`/`vtt`。
- MCP：后端在 `http://localhost:3900/mcp` 挂载 MCP 服务，工具有 `generate_speech`、`generate_music`、`clone_voice`、`describe_voice`、`design_voice`、`transcribe`、`list_voices`、`list_engines`、`check_health`、`start_dub_prep`、`list_jobs`/`get_job_status` 等。先在运行时发现工具，不要假设工具列表不变；`clone_voice` 只能用于已获授权的声音。
- 认证：本地配置可能允许无认证调用；受保护的部署要按配置传凭证，401/403 是认证失败，不要关掉认证；不要把 token、密钥打印出来。

## 已知坑点（核实过的才写）

- macOS 签名问题：Issue #5037（2026-12-26 未关闭），v0.6.3 的 Apple Silicon DMG 在 macOS 26.5.1、M4 上 `codesign --verify` 报签名无效，Gatekeeper 也报错。装 Mac 版前先到 Releases 页核对当前版本的签名状态，校验 `SHA256SUMS.txt`。
- 源码安装坑：Issue #4947，从源码解压安装时可能报 `SOURCE_ENV_INCOMPLETE`（缺 fastapi 等），按提示跑 `bun run setup:api` 再重试；不要把源码解压到含中文/空格的路径。
- Android 配音：Issue #5073（2026-12-28 未关闭），Android 版开始配音失败，原因未定。
- 音效工具在 Mac 上当时不可用，v0.6.4-beta 开始补；有用户在 Issue #5071 要求加 Qwen3-TTS、ChatTTS 模型，尚未实现。
- Hugging Face 令牌：默认安装不用令牌，但说话人分离模型（pyannote/speaker-diarization-3.1）是受限模型、较大的 TTS 模型下载更快，都需要 HF 账号和令牌，放在应用内 Settings → Credentials，或设环境变量 `HF_TOKEN`。令牌不要发给别人、不要写进公开文件。
- AMD 显卡：Windows ROCm 还是实验性，只支持部分 RDNA 2 RX 6000（gfx1030/1031/1032），RX 6500 XT（gfx1034）除外；GGUF 引擎可用 Vulkan 跑 AMD/Intel/NVIDIA 显卡。
- 显存/内存：CPU 能跑，只是慢；个别可选引擎（如 ZONOS3-Small）要求 64 GB 内存的 Apple Silicon Mac，装模型前先看模型管理器里的要求。
- 模型下载要走 Hugging Face 等海外源，国内直连可能慢或失败；应用首次启动会问要不要下载模型，不要在没确认的情况下批量下载。
- 翻译默认走在线服务商，会打破“本地优先”，翻译留在应用内按用户选定的服务商做，不要让 Agent 默认调在线翻译。

## 与现有技能是否重复

- 与 Concat（视频剪辑）只有窄幅重叠：Concat 能剪视频、加字幕、声音分离；VoiceStudio 能生成语音、克隆声音、给视频配音、转录。配音这一步两者能接上（VoiceStudio 配好音，Concat 精剪成片），不构成重复。
- 与其他本地技能（Scrapling、Last30Days、国内生活技能库、Social Media Research、Grok X Research、女娲、Muse Ai Skills 索引、muse-xkit）均不重复：此前没有任何一个技能覆盖语音合成、声音克隆、听写转录和有声书。
- muse-video-prompt-skill（视频生成提示词，如已装）也不重复：它是写视频提示词的，VoiceStudio 是做声音的。

## 使用前检查清单

1. 确认电脑到了、装的是 v0.6.2 或更新版；2. 确认只克隆已获授权的声音，马帅本人及任何真人的声音一律不克隆；3. 商用前逐个查模型许可；4. 先 `GET /health` 确认后端在跑，再调接口；5. 模型下载前先问马帅，不要静默下载。
