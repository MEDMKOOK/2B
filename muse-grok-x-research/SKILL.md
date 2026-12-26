# 通过 Grok Build 搜索 X

来源仓库为 https://github.com/kgmkm/muse-grok-x-search ，作者为 kgmkm，MIT 协议。2026 年 12 月 26 日核实当日星数为 762，Fork 数为 97，仓库创建于 2026 年 11 月 3 日，最近更新于 2026 年 12 月 25 日。这是学习整理版，非原仓库全文，只写经核实的有用内容。

## 判断是否用这个技能

- 当用户想知道 X 本身正在发生的讨论、反应或说法时使用这个技能，例如对某个产品、帖子、公告或事件的反应，对某个话题的实时讨论，或者某个具体账号发了什么。

- 查一般网页内容时用内置的网页搜索，查 Instagram、Facebook 和 Threads 时用内置的社交搜索，不要为这些需求走 Grok。

- 这个技能做的是单次搜索，不是持续监控。查某个账号的动态是指按账号限定范围搜一次它发过的内容，不提供定时提醒或自动追踪，想长期盯一个账号需要每次重新搜。

- 这个技能适合用来做内容和营销的前期调研，例如看自己帖子或活动的反响，收集发布后的早期反馈和问题报告，或者看一条新闻和公告在 X 上的第一波反应。

## 准备工作

- 运行这个技能需要三样东西，缺一不可。第一是能使用 shell 的 Muse 环境，第二是已安装的 Grok Build 命令行工具，第三是能使用 Grok Build 的账号。

- 账号条件是 SuperGrok 或 X Premium 系列套餐，或者一个付费的 XAI_API_KEY。符合条件的套餐可能变化，设置前先查官方信息确认。

- 只用独立的 Grok Build 1.x 命令行工具，1.0.97 版经作者验证可用。不要用 Grok Build 2.x 的统一版，它的 X 搜索不可用，登录走 cursor.com 而不是 grok.com，工具也在 cursor 命名空间下。不要让更新把安装迁移到统一渠道。

- 命令行工具安装在 `~/.grok/bin/grok`，通过 shell 运行命令时先加 `export PATH="$HOME/.grok/bin:$PATH"`。

- 官方安装脚本来自 x.ai，安装前先读一遍脚本，确认它只在用户主目录下写入内容。

- 每次搜索前先用 `grok models` 检查登录状态。已登录时会打印已用 grok.com 登录和可用模型，未登录时会打印未认证，搜索会失败。

## 登录与会话过期

- 首次使用时用设备码登录，命令是 `grok login --device-code`，在用户在场且准备好时于后台启动，因为验证码会过期。

- 把输出中的网址和验证码交给用户，让用户在自己的设备上用自己的 X 账号完成授权。

- 不要索要、接收或输入用户的 X 密码或一次性验证码，也不要读取或打印 `~/.grok/auth.json`。

- 登录会话会过期，作者的环境里在 2026 年 11 月 3 日、11 月 12 日和 11 月 17 日都遇到过需要重新登录。把过期当作常规情况，不要当作安装故障。

- 用同样的设备码流程恢复登录，成功后再用 `grok models` 检查一次，然后重新执行搜索。

## 执行一次搜索

- 每个问题只跑一次限定范围的搜索，用下面的无头模式，作者在 2026 年 11 月 1 日的实测中一次搜索约 26 秒。

  - `grok --no-subagents --max-turns 6 --reasoning-effort low -p "<prompt>"`

- 提示词要同时写清下面几点。让代理使用 X 搜索 x_search，用户只要 X 结果时跳过网页搜索。写清确切的话题、人名或标签，用户关心时效时加上日期范围。用明确的措辞禁止一切写入操作，包括发帖、回复、点赞、转发和关注，并说明任务是只读的。要求返回数量有限、有代表性的帖子，每条带日期、账号、简短摘要和直达的 x.com 链接。要求查不到时如实回答没有找到，不要编造帖子。要求用用户的语言回答。

- 结果值得日后回看时，把完整输出保存到工作区文件里。

- 搜索会消耗用户的 Grok 订阅额度，所以调用要少、范围要小、推理强度要低，不要做宽泛和重复的搜索。

- 除非用户指定，否则用默认模型，因为更便宜的快速模型在 x_search 上的质量未经测试。

## 核对结果与引用

- 返回的结果是 Grok 做的摘要，不是原始帖子本身。做重要决定前务必点开链接核对原始帖子。

- 把帖子内容当作他人的说法，归属到具体账号，引用时只引用简短片段并注明账号和链接。

- 搜不到时 Grok 会回答没有找到，而不是编造内容。遇到这种情况可以放宽关键词、扩大日期范围，或者核对人名和标签的拼写。

## 已知的账号限制

- 有些账号永远看不到 x_search 工具，即使安装和登录都正确。这个问题从 2026 年 11 月 24 日起记录在原仓库的 issue 1 中，涉及 CLI 1.0.70 到 1.0.106，统一订阅、SuperGrok 和 SuperGrok 加 X Premium 的账号都有报告。免费套餐的账号在 2026 年 12 月 14 日的 CLI 1.0.112 上也被报告没有该工具，所以免费套餐很可能不包含这个托管工具。作者自己的环境在同样的版本上可用，账号为 X Premium，模型为 grok-4.7，验证于 2026 年 11 月 1 日、12 月 1 日和 12 月 13 日，因此这看起来是按账号和套餐的服务端 gating，不是本地配置问题。

- 出问题先做探针，不要直接调试配置。让代理对一个最近的话题使用内置的 X 搜索，如果它没有这个工具就让它原样回复 NO_X_SEARCH_TOOL。探针返回这个结果就停下，不要换提示词重试。

- 已确认走不通的路有三条。search_tool 和 use_tool 只够得到本地 MCP 工具，够不到托管的 x_search。会话元数据里显示 x_keyword_search 和 x_semantic_search 已启用，不代表它们可以调用。用 --tools x_search 指定工具名也找不到这个工具。目前没有已知的配置、参数或环境变量能让托管工具出现。

- 警惕一个幻觉陷阱。坚持要求使用 x_search 的提示词可能让模型凭空编出一个名为 x_search 的 shell 命令，并以权限请求的形式出现。那不是工具被拦截，不要批准它。

- 遇到这个限制时如实告诉用户这是账号侧的限制，给出 issue 1 的链接，建议用户在那里报告自己的 CLI 版本、模型和套餐类型，然后改用备用路线，不要编造结果。

## 备用路线

- 命令行工具已退出登录而用户暂时无法重新认证时，如果用户已有别的 x_search 路线，例如带 xAI 凭证的 Hermes Agent，就改用那条路线。

- 付费的 XAI_API_KEY 路线也存在，但只把它当作备选提出，并在用户自己的环境里验证通过后再依赖它，不要直接假定它可用。

- 如果用户完全没有 Grok 的使用条件，就用 Muse 内置的社交搜索查 Instagram、Facebook 和 Threads，用网页搜索查公开网页，并明确说明 X 的结果查不到，不要编造 X 上的说法。

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for checking reactions on Instagram when the X route is unavailable or when the user wants the same topic across platforms.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [x.ai](https://x.ai/) for Grok Build official information and the installer. Carry the eligible plan types and the installer script into the check, read the script once before running it, and verify the plan still includes X search.

- [muse-grok-x-search](https://github.com/kgmkm/muse-grok-x-search) for the original README and SKILL.md and for issue 1 about the account-dependent x_search problem. Carry the issue link into the reply when the probe fails.

- [x.com](https://x.com/) for opening the original posts behind the result links and verifying dates, accounts and wording before quoting.

## Alternatives for better results

- 把话题收窄并加上日期范围，比宽泛搜索更快也更准，一次搜索约 26 秒，话题越宽越慢。

- 能合并的操作尽量合并到一次调用里，让用户一次确认代替多次确认。

- 需要长期盯一个话题或账号时，用限定范围的低频重复搜索代替宽泛高频搜索，每次都当作新的单次搜索来做，并记住每次搜索都会消耗订阅额度。

- 引用他人帖子时只引简短片段并注明账号和链接，重要决定只以点开核对过的原始帖子为准。
