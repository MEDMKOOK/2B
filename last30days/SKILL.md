# 近30天全网动态调研

来源仓库为 https://github.com/mvanhorn/last30days-skill，核实日期为 2026-12-26。这是学习整理版，非原仓库全文。原仓库的完整运行规范以仓库内 `skills/last30days/SKILL.md` 为准，本文件只保留经核实后对使用者有用的方法。

核实结果为作者 Matt Van Horn（GitHub 账号 mvanhorn），仓库创建于 2026-01-23，许可证为 MIT。2026-12-26 当日 GitHub 页面显示 87,633 星，7,795 复刻，当前版本为 v5.1.2（2026-12-21 发布）。任务给出的约 77.8K 星是 11 月底的旧值，12 月 26 日已涨到约 87.6K。

## 这是什么

- 这是一个给 AI agent 用的调研技能，核心动作是把一个话题同时拿到 Reddit、X、YouTube、TikTok、Hacker News、Polymarket 和全网去查，再按真实互动量打分，最后由 agent 合成一份带来源的简报。

- 它的口号是搜人而不是搜编辑，意思是按点赞、评论、播放量和预测市场真金白银的赔率来判断什么重要，而不是按搜索引擎的编辑排序。

- 话题可以是人、公司、产品、技术或对比，例如会面前查一个人、查一家公司在招什么岗位和新申请了什么专利、对比几个工具、发现某个领域正在冒头的话题。

## 什么时候用

- 用户想知道某个话题近 30 天真实发生了什么，而且只看新闻通稿不够，需要看社区讨论、创作者观点和市场赔率时用它。

- 对马帅最直接的用法是活动与营销选题前的舆情摸底、竞品与品牌口碑调研、见合作方或嘉宾前的背调、买设备或工具前的产品口碑核查。

- 用户只问一个正在冒头的新趋势而没有给具体话题时，用它的发现模式，让它先扫一圈再列出 5 到 10 个值得跟进的话题。

- 用户要的是实时股价、库存、票价或账号内状态时不要用它，这些要去对应的实时渠道核实。

## 怎么安装

- 在 Claude Code 里安装是官方推荐方式，先加市场再安装，命令是先执行 `/plugin marketplace add mvanhorn/last30days-skill` 再执行 `/plugin install last30days`，市场会自动更新。

- 在 Codex、Cursor、Copilot、Gemini CLI 等 50 多种支持 Agent Skills 的工具里安装，命令是 `npx skills add mvanhorn/last30days-skill -g`，去掉 `-g` 则只装到当前项目。

- 在 OpenClaw 里安装，命令是 `clawhub install last30days-official`。

- 在 claude.ai 网页版里安装，先从仓库最新发布页下载 `last30days.skill` 文件，再在设置里上传，并先打开代码执行与文件创建能力。

- 在 Claude Desktop 里安装，从最新发布页下载对应平台的 `.mcpb` 文件，拖到设置里的扩展页，需要本机有 Python 3.12 或更高版本。

- 手动安装是先执行 `git clone https://github.com/mvanhorn/last30days-skill.git`，再把其中的 `skills/last30days` 目录链接到 agent 的技能目录。

- 不要同时用两种方式装在同一台机器上，Claude Code 不会去重，`/last30days` 会出现两个入口。

## 怎么用

- 装好后在支持的 agent 里直接发 `/last30days 加话题`，例如 `/last30days AI 视频工具` 或 `/last30days 某公司名`。

- 查人时直接给人名，技能会自己去找对方的 X 账号、GitHub 账号、常出现的 subreddit 和 YouTube 频道，再汇总近 30 天的动态。

- 查公司时直接给公司名，公司调研会自动读招聘页和美国专利申请，提示招聘或专利里泄露的未发布动向。

- 对比时直接写 `/last30days A vs B`，例如 `/last30days OpenClaw vs Hermes`，会得到并排对比和一句话结论。

- 只想看招聘信号时加 `--hiring-signals`，想看正在冒头的话题时直接问，例如 `/last30days AI agent 领域最近在爆什么`。

- 需要机器可读结果时用 `--emit=json`，需要保存为 HTML 简报时按仓库内 `save-html-brief.md` 的流程走，不要自己拼保存路径。

- 每次调研默认把简报存为 Markdown，默认位置在 `~/Documents/Last30Days`，可用 `--save-dir` 指定位置或用 `--output` 指定单个文件。

- 长期追踪一个话题时加 `--store` 存入本地 SQLite，再用自带的 `watchlist.py` 做定时复查和 `briefing.py` 做日报或周报。

- 第一次运行会弹出设置向导，30 秒左右，用于开通更多数据源。向导会问是否读取浏览器 Cookie，拒绝也可以继续用免登录的数据源，不要默认替用户同意。

## 数据源与费用

- 零配置就能用的有 Reddit、Hacker News、Polymarket、GitHub、公司专利申请和招聘页，这些免费且不用密钥。

- 免费但要装工具的有 arXiv、Techmeme 和 Yahoo Finance，走首次运行自动安装的小工具，YouTube 要装 `yt-dlp`。

- X 需要自己的密钥或登录态，官方 X API 的免费档一般只能查最近一周，没有全存档权限就查不到更早的帖子，浏览器 Cookie 登录是免费的替代路线。

- TikTok、Instagram、Threads、Pinterest 和 YouTube 评论默认走 ScrapeCreators，有 10,000 次免费调用，之后按量付费，没有密钥时 TikTok 和 Instagram 会降级用 `yt-dlp`，结果更少且没有评论。

- LinkedIn 和亚马逊评论默认走 treg，需要先用 GitHub 登录 treg，LinkedIn 一次查询约 0.001 到 0.004 美元，亚马逊一次搜索约 0.0135 美元，每拉一条评论约 0.00015 美元，10 美元大约够 2,500 次人物查询。

- 中文数据源是可选项，需要主动开启，掘金、V2EX、Bilibili、抖音、微博和知乎不用密钥，小红书需要本机跑一个已登录的 x-mcp 或 xiaohongshu-mcp 服务。

- 推理重排默认会用 shell 里已有的 OpenAI、xAI、OpenRouter 或 Google 密钥对候选片段打分，没有密钥时只在本地打分，不会外发内容。

## 一份好简报长什么样

- 开头是引擎输出的第一行徽章，原样保留，不在上面加字。

- 正文先写 `What I learned:` 再分段讲结论，每段用加粗的短标题开头，每条关键结论都贴上能点开的来源链接。

- 最好的社区原话最多保留六条，每条单独成行并注明出处，翻译过的要说明是翻译。

- Polymarket 的赔率要写在相关故事下面，写清赔率和这 30 天内的变动，最多写三条，不写成交额。

- 结尾原样保留引擎输出的统计脚注，再加一句邀请用户追问，不要自己编脚注或补一个来源清单。

- 某个来源这次没出结果时要区分是确实没内容还是限流、登录失败或超时，后几种不能写成这个平台上什么都没有。

## 主要限制

- 互动量是关注度信号，不是事实，点赞多不等于说法正确，简报是关注度地图，不是结论裁决。

- 每个平台都是围墙花园，实际能查到多少取决于密钥、登录态、话题和是否主动开启对应来源，同一话题换一天查结果会变。

- X 的免费 API 只能看最近一周左右，没有全存档权限就补不上更早的帖子，浏览器 Cookie 方式依赖用户明确同意。

- treg 和 ScrapeCreators 的付费调用会花用户自己的额度，第一次运行要把费用说清楚再让用户决定是否开通。

- 技能会把简报存到本机并建本地索引，公开发布研究库是明确 opt-in，默认不发布，不要替用户点发布。

- 运行 5 次以上且跨 2 天后，引擎可能提示给仓库点星，点星只在用户明确同意后执行。

- 本技能文件没有在 Muse 里实测过完整引擎运行，Muse 不是该仓库官方列出的宿主，核实范围只到仓库文件和 GitHub 页面数据。在 Muse 里最稳妥的用法是按本文件的方法做调研流程参考，或在支持的宿主里安装原技能后使用。

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for 核实仓库星数、复刻数、发布版本和最新提交。

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [last30days-skill 仓库](https://github.com/mvanhorn/last30days-skill) for 安装方法、数据源清单、配置说明和最新发布。

- [Agent Skills](https://agentskills.io) for 查看哪些 agent 工具支持这类技能的安装方式。

## Alternatives for better results

- 只想要一次快速的中文舆情摸底时，直接用 `browser.search` 加 `social.search` 组合查，比装一整套技能更快。

- 话题涉及时事且需要可引用的新闻来源时，用 Perplexity 的深度研究做交叉核对，再把社区信号和新闻来源分开写。

- 话题是国内平台为主时，优先开掘金、V2EX、知乎、微博和 Bilibili 这些中文源，而不是只看英文社区。

- 用户只要结论不要长简报时，先给三条结论加来源链接，再问要不要展开完整版。
