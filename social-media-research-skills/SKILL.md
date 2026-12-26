# 社媒研究技能

来源仓库为 https://github.com/ScrapeCreators/social-media-research-skills ，作者为 ScrapeCreators，核实日期为 2026-12-26。这是学习整理版，非原仓库全文，只收录经核实的有用内容。

原仓库是一套给 AI agent 用的社媒研究技能合集，共 13 个子技能，底层数据来自 ScrapeCreators 的公开社媒数据 API。它帮自媒体和营销人员挖爆款帖子，拆解竞品账号，挖掘评论区的用户原话，拆解广告库，并把结果变成可直接用的简报、选题和素材。

原仓库采用 MIT 协议，2026 年 6 月 6 日创建，2026 年 12 月 26 日当天仍在更新。GitHub 星数在核实当日为 10150，Fork 数为 412。

## 什么时候用

- 用户想找某个账号或某个赛道的爆款帖子，并想知道爆款为什么火时使用本技能。
- 用户想对比几个竞品账号，看对方发什么内容、什么形式和什么话题有效时使用本技能。
- 用户想从爆款视频或帖子的评论区挖用户痛点、疑问、购买意向和原话时使用本技能。
- 用户想拆解 Meta、Google 或 LinkedIn 广告库里的在投广告，提炼话术、卖点和行动号召时使用本技能。
- 用户想发现某个细分领域的热门话题、标签、声音和短视频形式时使用本技能。
- 用户想找达人或 KOL 合作名单、评估账号受众匹配度或验证产品需求时使用本技能。
- 用户只想查自己名下账号的表现时不要用本技能，改用系统技能做自有账号分析。

## 先确认数据层和费用

- 先确认用户是否已有 ScrapeCreators API key，没有 key 时本技能无法取数。
- 把 key 放在环境变量 `SCRAPECREATORS_API_KEY` 里，调用时用 `x-api-key` 请求头传给 `https://api.scrapecreators.com`。
- 先用免费额度小规模试一次，确认返回的数据和字段符合预期，再扩大拉取范围。
- 大多数接口每次请求消耗 1 个 credit，少数接口更贵，例如 TikTok 受众画像接口每次 26 个 credit，调用前先提醒用户。
- 费用为一次性购买的 credit 包，没有按月订阅。第三方评测在 2026 年 12 月给出的口径为免费 100 个 credit，Freelance 包 47 美元含 25000 个 credit，Business 包 497 美元含 500000 个 credit。价格未经官网直接核实，购买前先到官网确认最新价格。
- 先查一次 `/v1/credit/balance`，确认余额够用再批量调用。
- 调用前先读目标接口的单接口 OpenAPI 文档，地址形如 `https://docs.scrapecreators.com/{接口路径}/openapi.json`，按文档里的参数调用，不要凭记忆编参数。

## 挖爆款与拆解竞品

- 先让用户给明确的账号 handle、帖子链接或竞品名单，含糊的名字先搜索确认是哪个账号再动手。
- 拉取账号最近一段时间的帖子时用平台对应的内容接口，例如 TikTok 用 `/v3/tiktok/profile/videos`，Instagram 帖子用 `/v2/instagram/user/posts`，YouTube Shorts 用 `/v1/youtube/channel/shorts`。
- 判断爆款时用账号自己的中位数表现做基线，不要只按绝对播放量排序，也不要直接拿头部大号和小号的播放量对比。
- 对每条爆款记录来源链接、发布时间、形式、文案和互动数据，并提炼可复用的钩子、结构和选题模式。
- 拆解竞品时按同一时间窗口拉取各家内容，再对比发布频率、内容支柱、爆款率和互动表现，最后指出内容缺口和可测试的方向。
- 需要深挖单条内容时再调用详情或转录接口补数据，例如取视频文案、钩子、论点和金句，不要一开始就全量拉取。
- 账号 handle 传参时去掉 `@` 符号，标签去掉 `#` 符号，Reddit 的 subreddit 名称区分大小写。
- 分页接口返回的游标要原样传回取下一页，不同平台的游标字段名不同，按接口文档处理。

## 挖评论与做趋势研究

- 挖评论时先取目标帖子的评论接口，例如 TikTok 用 `/v1/tiktok/video/comments`，Instagram 用 `/v2/instagram/post/comments`，YouTube 用 `/v1/youtube/video/comments`。
- 把评论按主题归类为提问、异议、痛点、购买意向和产品建议，保留用户原话，不要只给笼统的情绪判断。
- 做趋势研究时用搜索类接口，例如 TikTok 关键词搜索 `/v1/tiktok/search/keyword`、标签搜索 `/v1/tiktok/search/hashtag`、热门视频 `/v1/tiktok/videos/popular`、热门声音 `/v1/tiktok/songs/popular`。
- 每个趋势结论都要配证据链接和数据，区分已经验证的热度和只有个别案例的猜测。
- 做社媒聆听时覆盖多个来源再下结论，单个平台的声量不能代表整体舆情。
- 受众评估只能用公开资料和平台给出的受众信号，不要承诺精确的人群画像，对结论标注可信度。

## 拆解广告库

- 拆解广告时用广告库接口，例如 Meta 广告搜索 `/v1/facebook/adLibrary/search/ads`、按公司查广告 `/v1/facebook/adLibrary/company/ads`、Google 广告 `/v1/google/company/ads`、LinkedIn 广告搜索 `/v1/linkedin/ads/search`。
- 对每条广告记录投放主体、文案钩子、卖点、优惠、行动号召和落地页主张，并给出值得测试的改动方向。
- 只分析公开广告库里能查到的在投广告，不要声称能拿到非公开的投放数据。

## 产出与交付

- 每次研究都以业务产物收尾，例如爆款清单、竞品简报、用户原话报告、广告拆解表或达人名单，不要只返回原始 JSON。
- 产出里附上每条关键结论的来源链接，方便用户点开核对。
- 给选题建议时写明它来自哪条爆款或哪类评论，写清可复用的模式和需要本地化改动的地方。
- 达人名单按匹配度打分，附上账号链接、内容方向和联系切入点，方便用户直接使用。
- 内容复用时把转录拆成可直接用的素材，例如 LinkedIn 帖子、X 串文、短视频脚本或newsletter 提纲，并注明原文出处。

## 覆盖平台与限制

- 覆盖的平台包括 TikTok、Instagram、YouTube、Reddit、X、LinkedIn、Facebook、Threads、Bluesky、Pinterest、Rumble、Snapchat、Twitch、Kick、Truth Social、TikTok Shop、Google 搜索和 link-in-bio 服务。
- 不覆盖任何国内平台，没有抖音、小红书、微信、微博和 B 站，做国内选题时不要用本技能取数。
- 只取公开数据，拿不到登录后可见或私密账号的内容，也不要承诺这类数据。
- 转录接口只支持 2 分钟以内的视频，超过时长的视频取不到转录。
- X 接口返回约 100 条最热门推文，不是按时间倒序的最新推文。
- Threads 只能看到最近 20 到 30 条帖子，Facebook 每页只返回 3 条帖子，LinkedIn 公司帖子最多翻 7 页。
- Truth Social 只有知名公众人物的数据能公开查到，Instagram 播放量只统计站内播放，不含跨平台数据。
- 数据来自第三方抓取服务，平台接口随时可能变化，某个接口突然失效时先查官方文档和更新日志，再换备用接口或改用公开网页核对。

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading the user's own Instagram account, posts and insights when the task concerns an account the user manages.
- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for reading the user's own Facebook Pages and posts when the task concerns an account the user manages.
- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for ad accounts, campaigns and spend the user already runs when the task concerns their own ads rather than competitor research.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [ScrapeCreators](https://scrapecreators.com/) for getting an API key, checking credit balance and pricing, and reading the platform list.
- [ScrapeCreators API docs](https://docs.scrapecreators.com/) for per-endpoint OpenAPI specs and parameter details before calling an endpoint.
- [Social Media Research Skills on GitHub](https://github.com/ScrapeCreators/social-media-research-skills) for the original skill files, README and updates.

## Alternatives for better results

- 只做自有账号分析时改用系统技能查官方数据，结果比第三方抓取更准，也不用花 credit。
- 没有预算买 API key 时先用免费的 100 个 credit 跑一个最小案例，确认方法有效再决定是否付费。
- 做国内平台选题时改用针对抖音、小红书或 B 站的方法和工具，不要硬套本技能的海外平台接口。
- 竞品只有一两家时先人工看对方最近 20 条内容再决定要不要拉接口数据，小样本人工看更快。
- 结论涉及投放决策时把广告库拆解和自有广告数据对照着看，只看竞品广告容易高估某个话术的效果。
