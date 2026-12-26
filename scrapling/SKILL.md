# Scrapling 网页数据采集

来源仓库 https://github.com/D4Vinci/Scrapling ，核实日期 2026-12-26，这是学习整理版，非原仓库全文。

Scrapling 是一个 Python 网页采集框架，把快速 HTTP 请求、隐身浏览器、页面解析和并发爬取装进一个库。作者为 Karim Shoair，仓库归属 D4Vinci，许可证为 BSD-3-Clause，创建于 2024-10-13。2026-12-26 经 GitHub 搜索核实，星数为 110577，Fork 数为 11676，仓库当时版本为 0.5.4。任务给出的约 107.2K 是较早的数字，以本次核实为准。

它适合单页调研、公开页面内容提取、竞品价格监控、活动和演出信息收集，以及把整站转成 Markdown 供检索使用。对马帅这类做内容、活动和营销的用户，最顺手的入口是不写代码的命令行，先取一页验证，再决定是否写 Python 做批量。

## 判断是否适合这个任务

- 先确认目标是公开页面还是需要登录后才能看到的内容，需要登录、付费墙后或者明确禁止采集的内容不要直接采，先找官方渠道或者取得授权。

- 先用命令行取一页验证，页面能正常返回文字或者 Markdown 再扩大范围，页面空白、只有验证框或者返回报错就先停下来判断原因。

- 静态页面优先用 HTTP 请求，页面内容由 JavaScript 生成或者有反机器人验证时再用浏览器方式，浏览器方式更慢也更重。

- 把目标写清楚再动手，包括网址、要取的字段、输出格式和更新频率，例如价格、时间、地点、票价档位或者文章标题和链接。

- 大规模和高频采集先评估风险，包括对方 robots.txt、服务条款、访问频率限制和法律合规，频率宁可保守，不要一上来就并发拉满。

## 用命令行快速取一页

- 先确认环境有 Python 3.10 或者更高版本，Scrapling 要求 Python 3.10 以上。

- 只装解析器时运行 `pip install scrapling`，这个安装不包含抓取器和浏览器依赖，导入抓取器会报错。

- 需要抓取网页时运行 `pip install "scrapling[fetchers]"`，再运行 `scrapling install` 安装浏览器及系统依赖，浏览器方式才可用。

- 需要 MCP、交互 Shell 或者全部功能时再按需安装，官方给出的可选安装包括 `pip install "scrapling[ai]"`、`pip install "scrapling[shell]"`、`pip install "scrapling[rag]"` 和 `pip install "scrapling[all]"`。

- 取普通页面并保存为 Markdown 时运行 `scrapling extract get "https://example.com" page.md --ai-targeted`，输出文件后缀决定格式，md 为 Markdown，txt 为纯文本，html 为 HTML。

- 只取页面局部内容时加上 CSS 选择器，例如 `scrapling extract get "https://example.com" page.md --css-selector "article" --ai-targeted`。

- 取 JavaScript 页面或者受保护页面时改用浏览器方式，例如 `scrapling extract fetch "https://example.com" page.md --ai-targeted`，遇到 Cloudflare 验证时再加 `--solve-cloudflare`。

- 命令行取到的内容先读回确认，确认字段齐全再清理临时文件，不要把整页原始 HTML 直接当作结论发给用户。

## 用 Python 取一页并解析

- 用快速 HTTP 请求取静态页面时使用 `Fetcher`，示例为从 `scrapling.fetchers` 导入 `Fetcher`，调用 `Fetcher.get`，再用 `page.css` 提取字段。

- 需要保持登录态或者多次请求复用同一会话时使用 `FetcherSession`，并用上下文管理器包裹请求过程。

- 需要渲染 JavaScript 或者过反机器人验证时使用 `StealthyFetcher` 或者 `StealthySession`，按需传入 `headless=True` 和 `solve_cloudflare=True`。

- 解析时优先用 CSS 选择器和 XPath，两者都支持 Scrapy 风格的伪元素，例如用 `.quote .text::text` 取文本，用 `::attr(href)` 取链接。

- 页面结构变化后不要立刻重写全部选择器，先试官方文档提到的自适应定位和相似元素查找，确认新结构稳定后再固定选择器。

- 只需要解析已有 HTML 时可以直接用 `Selector`，从 `scrapling.parser` 导入 `Selector` 后传入 HTML 字符串即可。

- 需要干净的 LLM 可读文本时调用 `page.markdown()`，整站转 Markdown 时查官方文档中的 `ContentSpider`。

## 做价格监控和批量爬取

- 先做最小可用的单页版本，字段、价格单位、币种和抓取时间都确认无误后再扩展到多页。

- 写爬虫时使用 `Spider`，在类里写 `name`、`start_urls` 和异步 `parse` 方法，在 `parse` 里用选择器提取字段并用 `yield` 返回每条结果。

- 需要翻页时在 `parse` 里找到下一页链接并用 `response.follow` 跟进，不要把分页地址硬编码成固定循环。

- 导出结果时用内置导出方法，例如 `result.items.to_json("quotes.json")`，按需改用 JSONL、CSV 或者 XML。

- 控制频率时设置并发数和下载延迟，或者启用自动限速，让爬虫根据目标站响应速度自动调整，目标站开始限流时自动退让。

- 需要遵守 robots.txt 时在爬虫类里设置 `robots_txt_obey = True`，官方文档说明该选项会遵守 Disallow、Crawl-delay 和 Request-rate。

- 长时间爬取时传入 `crawldir` 保存待处理请求和已见网址，按 Ctrl加C 可以优雅停止，下次用同一个目录可以继续。

- 调试解析逻辑时可用开发模式缓存响应到磁盘，第一次运行缓存响应，后续运行直接回放，避免反复请求目标站，正式使用前关掉该模式。

- 做价格监控时每次保存快照并记录抓取时间，把本次价格和上次快照逐字段对比，只汇报真正变化的字段和变化幅度，不要只报当前价格。

- 监控任务本身不要写进这个技能，定时执行用 `cron.add` 另行安排，技能只管一次采集怎么做对。

## 遵守规则和避坑

- 只采集有权限访问的内容，遵守 robots.txt 和目标站服务条款，不要绕过付费墙或者未授权的登录状态。

- 不要采集个人敏感数据，官方技能的守则明确要求不采集个人敏感数据。

- 命令行采集时加上 `--ai-targeted`，官方技能要求用命令行采集时必须加该参数，作用是选取正文并过滤常见隐藏元素，也能减少提示注入风险。

- 浏览器采集默认会向内网地址发起请求的检查，官方技能提到可用环境变量 `SCRAPLING_INTERNAL_REQUESTS=0` 在导入或者启动前屏蔽非公开 IP，MCP 默认开启这类检查。

- 反机器人能力不等于保证成功，Cloudflare 等验证可能随目标站策略变化，失败时先换更轻的请求方式或者降低频率，不要反复强行重试。

- 版本仍为 0.x，API 可能变化，写代码前以仓库当前文档为准，不要凭旧教程拼接口。

- 浏览器抓取依赖较重，官方评测提到完整抓取器安装会拉入 Playwright 等依赖并下载浏览器，磁盘和安装时间都要预留。

- 仓库 README 明确写明本库仅供教育和研究使用，使用者需要遵守本地和国际数据采集与隐私法律。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Scrapling GitHub 仓库](https://github.com/D4Vinci/Scrapling) for 仓库主页、README、版本、问题反馈和官方 Agent Skill 下载链接。

- [Scrapling 官方文档](https://scrapling.readthedocs.io/en/latest/) for 抓取器选择、解析、爬虫、代理、CLI、MCP 和 RAG 的完整说明，写代码前先查这里。

- [Scrapling PyPI 页面](https://pypi.org/project/scrapling/) for 安装包信息和可选依赖说明，安装前核对版本号和 Python 版本要求。

## Alternatives for better results

- 目标站有官方 API 或者开放数据接口时优先用官方接口，结构稳定且合规，采集只是备选。

- 只要取一两页公开文章或者新闻时优先用命令行，避免为一次性需求写爬虫。

- 已有 Scrapy 项目时可以只借用 Scrapling 的解析能力，官方提供装饰器把 Scrapling 解析接到已有 Scrapy 响应上，不必重写整个项目。

- 目标是浏览器自动化测试或者复杂交互而不是批量采集时，优先考虑 Playwright 或者 Selenium 这类更专注浏览器自动化的工具。

- 目标是无代码的托管采集服务时，考虑 Firecrawl 这类服务化方案，省去自己维护浏览器和反爬的成本，但要另外核对价格和合规条款。
