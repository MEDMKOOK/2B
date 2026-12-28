# 2B 学习整理的 9 个 GitHub Skill 总清单

核实日期：2026-12-26（第 9 项 VoiceStudio 核实于 2026-12-29）。星数均为当日核实值，会变动，引用前请重新核实。用户最初给出的星数多数已过时，以本清单为准。

另：muse-xkit 已于 2026-12-27 装进本地自定义技能目录（`~/workspace/custom-skills/muse-xkit/`），但尚未补进本清单，下次更新时一并补。

每个技能都已保存为本地自定义技能（SKILL.md + skill.yaml），文件开头均注明来源仓库、核实日期和“这是学习整理版，非原仓库全文”。本地保存不等于在目标工具里安装了原技能，第一次使用前按各技能文件里的方法确认。

## 1. Scrapling —— 网页数据采集

- 真实仓库：https://github.com/D4Vinci/Scrapling
- 作者：Karim Shoair（仓库归属 D4Vinci），BSD-3-Clause，版本 0.5.4
- 星数：110,577（用户给的约 107.2K 是较早数字）
- 一句话用途：Python 网页采集框架，单页调研、公开页面提取、价格监控。
- 已保存：是，`~/workspace/custom-skills/scrapling/SKILL.md`
- 对马帅最实用的场景：1）不写代码用命令行抓一页活动、票价、竞品页面做调研；2）定期抓价格/档位页面做快照对比，盯降价和调价。
- 限制：0.x Beta，API 可能变；Python 3.10+，抓取需另装 fetchers 并安装浏览器；只采有权限的公开内容，遵守 robots.txt 和目标站条款。

## 2. Last30Days —— 近 30 天全网动态调研

- 真实仓库：https://github.com/mvanhorn/last30days-skill
- 作者：Matt Van Horn（mvanhorn），MIT，版本 v5.1.2
- 星数：87,633（用户给的约 77.8K 是 11 月底旧值）
- 一句话用途：把一个话题同时拿到 30 多个来源并行检索，按真实互动量打分，合成带来源的近 30 天简报。
- 已保存：是，`~/workspace/custom-skills/last30days/SKILL.md`
- 对马帅最实用的场景：1）活动、营销选题前的舆情摸底和竞品口碑调研；2）见合作方、嘉宾前的背调，买设备或工具前的口碑核查。
- 限制：未在 Muse 里实测完整运行（Muse 不在官方列出的宿主内）；X 免费 API 一般只能查最近一周；中文源（掘金、V2EX、知乎、微博、Bilibili、抖音、小红书）均为可选项，需主动开启；部分来源需自带密钥或登录态，个别按量付费。

## 3. Muse Skills 国内生活技能库 —— 国内生活话术库

- 真实仓库：https://github.com/jasonbitsmith/muse-skills
- 作者：jasonbitsmith，单人维护；无开源许可文件
- 星数：1,700（用户给的约 881 是 2026-12-01 榜单上的旧数字）
- 一句话用途：300 条中文对话话术清单（可用做法 284 条），覆盖保价、盯票、账单分类等场景。
- 已保存：是，`~/workspace/custom-skills/muse-skills-domestic-life/SKILL.md`
- 对马帅最实用的场景：1）工作提醒类：Gmail 管家、Google 日历、会前简报、Boss 直聘 JD 拆解、企查查查公司底细；2）购物省钱类：京东保价、比价、降价雷达、大麦抢票预备表、猫眼选座参谋。
- 限制：不是软件、插件或可安装的技能，只是一份 README 话术清单，最后更新 2026-10-20，已停更；多数国内应用没有直连接口，只能走截图、导出账单或订单邮件；登录、付款、验证码、刷脸、下单必须本人动手。原库教的导出浏览器 Cookie 发给 Muse 的做法有泄露风险，整理版已明确禁止，改为只提醒和算差价，价保申请本人自己点。

## 4. Concat —— 开源本地剪映，AI 可操控剪辑

- 真实仓库：https://github.com/jub0t/Concat
- 作者：jub0t，AGPL-3.0-or-later，版本 v0.2.14，Beta 阶段
- 星数：29,741（用户给的约 23.4K 已过时）
- 一句话用途：免费开源跨平台视频编辑器，全部本地运行，无水印、无账号、无订阅，内置 MCP 服务器可被 AI 操控。
- 已保存：是，`~/workspace/custom-skills/concat-video-editor/SKILL.md`
- 对马帅最实用的场景：1）短视频、教程、播客切片这类常规剪辑，自动字幕、声音分离、文本转语音；2）让 AI 通过 MCP 建工程、导入素材、剪切、加字幕、导出，适合以后在新电脑上搭 AI 剪辑流程。
- 限制：Beta，仍有粗糙之处，未做真实安装和剪辑实测；Agent 不能改动窗口里正打开的工程，实时协同编辑未上线；Windows 和 macOS 构建目前未签名，首次打开需手动放行；Windows ARM 构建已暂停；闭源商用有限制。

## 5. Social Media Research Skills —— 社媒研究工具

- 真实仓库：https://github.com/ScrapeCreators/social-media-research-skills
- 作者：ScrapeCreators（组织账号），MIT
- 星数：10,150（用户给的约 8.4K 已过时）
- 一句话用途：13 个子技能合集，挖爆款、拆解竞品账号、挖掘评论区原话、拆解广告库。
- 已保存：是，`~/workspace/custom-skills/social-media-research-skills/SKILL.md`
- 对马帅最实用的场景：1）做海外选题时找同赛道爆款帖子并分析为什么火；2）拆解竞品账号和广告库，提炼话术和卖点。
- 限制：必须有付费 API key（SCRAPECREATORS_API_KEY）才能用，大多数接口 1 credit/次；不覆盖任何国内平台（无抖音、小红书、微信、微博、B 站），只适合海外平台研究；转录限 2 分钟内视频，X 只返回约 100 条最热门推文。

## 6. Muse Grok X Research —— X 平台搜索

- 真实仓库：https://github.com/kgmkm/muse-grok-x-search
- 作者：kgmkm，MIT
- 星数：762（用户给的约 505 已过时）
- 一句话用途：让 Muse 通过 Grok Build 的内置 x_search 只读搜索 X 公开帖子，返回带日期、账号、摘要和链接的结果。
- 已保存：是，`~/workspace/custom-skills/muse-grok-x-research/SKILL.md`
- 对马帅最实用的场景：1）查自己帖子或活动在 X 上的第一波反响和早期反馈；2）追热点、看竞品和行业话题在 X 上的实时讨论。
- 限制：需要 SuperGrok 或 X Premium 系列套餐，或付费 XAI_API_KEY，还需安装 Grok Build CLI 1.x（不要用 2.x 统一版，其 X 搜索不可用）；“监控账号动态”只是单次限定范围搜索，不是持续监控；部分账号永远看不到 x_search 工具（原仓库 issue #1），首次使用前必须先跑探针；会话会过期，需重新登录。

## 7. 女娲 Skill —— 复刻高手思维做专属智囊团

- 真实仓库：https://github.com/alchaincyf/nuwa-skill
- 作者：花叔（Huashu，alchaincyf），独立开发者，MIT，版本 2.0.3
- 星数：41,255（用户给的约 39.4K 已过时）
- 一句话用途：输入一个人名，自动调研、提炼、验证，产出一个人物视角技能，蒸馏的是表达 DNA、心智模型、决策启发式、反模式和诚实边界。
- 已保存：是，`~/workspace/custom-skills/nuwa-skill/SKILL.md`
- 对马帅最实用的场景：1）内容创作前用 MrBeast 的视角过一遍选题和标题；2）做产品、活动决策时用张一鸣、乔布斯、纳瓦尔的视角做取舍和复盘。
- 限制：完整蒸馏一次可能花数十美元模型费用，需先选档（快速/标准/深度）；需要联网、能开子代理的环境和 Python 3；产物是调研时间的快照，公开表达不等于真实想法；第三方评测用原仓库自带机检脚本跑 15 个成品，10 个报“必须修”，成品质量参差，使用前应先看 FIDELITY.md；本地未实测安装与蒸馏全流程。

## 8. Muse Ai Skill 内置技能全集 —— Muse 技能文档索引

- 真实仓库：https://github.com/win4r/MuseAI-Skills
- 作者：win4r，非官方发布，未经官方认可
- 星数：1,045（用户给的约 788 已过时）
- 一句话用途：muse.ai 技能文档与 Muse / Hatch 运行环境快照的索引对照，不是安装包。
- 已保存：是，`~/workspace/custom-skills/muse-ai-skills-index/SKILL.md`（只做索引对照，不复制系统技能全文）
- 对马帅最实用的场景：1）想知道某个能力系统里有没有、对应哪个系统技能时查对照表；2）了解连接器类技能依赖的 CLI/MCP 和账户连接要求，避免把快照当成功能。
- 限制：快照创建于 2026-09-25，是旧版，系统后来新增/改名了很多技能；收录 68 个独立技能文件，其中 15 个与系统同名、18 个对应改名或合并、35 个系统技能目录无同名（不少功能由连接器覆盖，不等于功能缺失）；完整下载约 2.02 GB，需 Git LFS；复制 Markdown 不会自动获得能力。

## 9. VoiceStudio —— 开源本地语音工作室

- 真实仓库：https://github.com/debpalash/VoiceStudio
- 作者：Palash Debnath（debpalash），AGPL-3.0，最新稳定版 v0.6.3（2026-12-24 发布）
- 星数：136,989（2026-12-29 核实；9 月初约 1.3 万，12 月中约 12.8 万，增长极快，第三方归因于 Trending 连锁反应，未证实造假）
- 一句话用途：开源、完全本地的 ElevenLabs 替代品，语音克隆、声音设计、视频配音、听写转录、有声书制作，号称 646 种语言。
- 已保存：是，`~/workspace/custom-skills/voicestudio/SKILL.md`
- 对马帅最实用的场景：1）电脑到了之后在 Mac 上做本地语音合成、配音、转录和有声书；2）iPhone 预览版先试基础功能；3）通过本地 API（localhost:3900）与 MCP 让 Agent 调用。
- 限制与红线：只克隆本人或已获许可的声音，马帅定版不克隆真人、只分析音色模仿说话方式，绝不能破；默认 OmniVoice 权重 CC-BY-NC，仓库 63 个模型的许可清单里目前没有任何一个被审核确认为可商用，商用前逐个确认；v0.6.2（2026-12-22）才修复 ONNX Runtime 默认向微软上报设备信息的隐私问题，旧版不要用；Pro $99/年或 $199 终身，买的是应用代码商业许可，不含模型许可；2026-12-07 仓库曾因作者账号被封短暂消失，12-08 恢复；macOS 要求 13.3+ Apple Silicon，Intel Mac 只能跑界面。

## 仓库“2B”创建失败

- 用户要求新建公开仓库“2B”，用于存放这些技能。
- 父代理用 GitHub MCP 尝试创建失败：POST https://api.github.com/user/repos 返回 403 Resource not accessible by integration。按任务要求未重复尝试创建，也未用浏览器去创建。
- 下一步建议：马帅在 GitHub 网站手动新建公开仓库“2B”（或在 GitHub App 安装页给 Muse 授权该仓库后重试）；建好后把 `~/workspace/custom-skills/` 下的 8 个技能文件夹推上去即可。推之前需马帅确认仓库已建好。
