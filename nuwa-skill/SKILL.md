# 女娲 Skill：把高手的思维方式蒸馏成专属智囊团

来源仓库：https://github.com/alchaincyf/nuwa-skill

核实日期：2026-12-26

这是学习整理版，非原仓库全文。内容只写 2026-12-26 当日核实过的事实，不复制原仓库全文，不编造功能、命令或价格。

作者：花叔（Huashu，GitHub 账号 alchaincyf），独立开发者。

仓库状态（2026-12-26 03:10 UTC 查 GitHub API）：41,255 颗星，5,152 个 fork，MIT 协议，创建于 2026-04-05，当前版本 2.0.3。

## 它到底是什么

- 女娲是一个遵循开放 Agent Skills 协议的技能，输入一个人名就能自动完成调研、提炼和验证，产出一个可装进 AI 工具里的人物视角技能。

- 它蒸馏的是一个人的认知操作系统，不是角色扮演，也不是复读名人语录。每个人物提炼五层：怎么说话（表达 DNA，包括语气、节奏和用词偏好）、怎么想（心智模型和认知框架）、怎么判断（决策启发式）、什么不做（反模式和价值观底线）、知道局限（诚实边界）。

- 它只认 GitHub 上的 alchaincyf/nuwa-skill 这一个来源。其他账号下的同名技能不是作者发布的，内容未经作者核对。

- 它源自同事.skill（把离职同事蒸馏成 AI 技能的做法），作者把蒸馏对象从身边的同事扩展到各领域最强的人。

## 它能做什么

- 装好之后直接调用已蒸馏的人物视角分析问题，例如说“用芒格的视角帮我分析这个投资决策”或“费曼会怎么解释量子计算”。

- 输入任意人名或主题，自动造一个新的视角技能，例如“蒸馏一个保罗·格雷厄姆”或“造一个张小龙的视角 Skill”。

- 用户只有困惑、没有明确人名时，先诊断再推荐。做法是最多追问两轮，推荐两到三个有差异的候选人物，选定后再蒸馏。

- 已蒸馏好的成品共 15 个，14 位人物加 1 个主题。人物是 Paul Graham、张一鸣、Karpathy、Ilya Sutskever、MrBeast、特朗普、乔布斯、马斯克、芒格、费曼、纳瓦尔、塔勒布、张雪峰、孙宇晨。主题是 X 导师（X/Twitter 运营全栈）。其中 13 位人物和 1 个主题各有独立仓库，孙宇晨的成品只放在本仓库的 examples 目录里。

- 每个成品都自带保真度评分卡，写在各自的 FIDELITY.md 里。作者自述 13 个参与百分制评分的成品均为 A 级（85 分以上），乔布斯和芒格升级到 v2 后改用三臂对照盲测，不出百分制总分。评分方法是作者自己的双 agent 盲测，不是第三方认证。

- 它还能更新已有的人物技能。人物有新动态时只补新材料做增量修改。旧版技能升级到新版时，调研底稿还在就不用重新调研。

## 怎么用

- 在支持 Agent Skills 协议的工具里安装，例如 Claude Code、Codex、Cursor、OpenClaw、Hermes Agent、CodeBuddy、Workbuddy、Gemini CLI、OpenCode、DeepSeek Harness。作者称兼容 50 个以上 runtime。

- 通用安装命令是 `npx skills add alchaincyf/nuwa-skill`，用的是 vercel-labs/skills 安装器，会自动识别当前 runtime 并放到正确目录。也可以直接告诉正在用的 agent“帮我安装这个 skill：https://github.com/alchaincyf/nuwa-skill”。

- 手动安装是把仓库 clone 到对应 runtime 的 skills 目录，例如 Claude Code 是 `~/.claude/skills/nuwa-skill/`，Codex CLI 是 `~/.codex/skills/nuwa-skill/`，Cursor 是 `~/.cursor/skills/nuwa-skill/`，DeepSeek Harness 是 `~/.dsh/skills/nuwa-skill/`。

- DeepSeek Harness 用户也可以用插件方式安装，命令是 `dsh plugin --profile web add github:alchaincyf/nuwa-skill`，重启后生效。

- 即使 runtime 不支持 Agent Skills 自动加载，也可以直接把原仓库 SKILL.md 的内容粘贴进对话使用，因为它本质是一份 markdown 加 YAML frontmatter。

- 注意本文件只是学习整理版，不是原仓库本身。把它存在本地并不能让 Muse 自动获得蒸馏能力。真要在某个工具里用女娲，按上面方法在那个工具里安装原仓库。

## 蒸馏一个新人物的工作流程

- 先定题。弄清是谁、聚焦什么维度、拿来干什么（思维顾问、决策参考或学他的方法），以及用户手上有没有一手素材（书、访谈原文、字幕、博客导出）。有本地素材比网上搜的质量高。

- 开跑前先报成本并让用户选档。完整蒸馏是多轮搜索的长任务，作者提示有用户单次花过数十美元。快速档只做著作、对话、决策三路，每路约 5 个来源。标准档做完整六路，是默认档。深度档再加一手素材全量存档，成本最高，适合打算公开发布的精品。

- 写先验快照。不查任何资料，先把模型已有的认识写下来，包括最核心的五个观点或做法、三个最有把握的具体事实、三个不太确定的，以及大众最常见的一句话印象。之后调研只找和先验不一样的东西：推翻它的、比它深的、它没有的。

- 采集与封存。六路并行或串行调研：著作与长文、长对话与访谈、碎片表达、他人评价与批评、重大决策与行动、时间线与近况。每条信息带出处和可信度，分清他说的、他做的、别人说他的、模型推断的。做过什么要单独记，用过去时写清年份、处境、具体做法和结果。采集完挑三到五件一手材料封存起来，不写进最终技能，留到验证时当考题。

- 提炼。产出 5 到 8 个招式（遇到某类情况时他具体怎么做）、3 到 7 个过三重验证的心智模型（在两个以上不同领域出现过、能推出他对新问题的立场、不是所有聪明人都这么想）、5 到 10 条决策启发式、至少 2 条常见误读、声音样本，以及至少 2 对他自己没想清楚的矛盾和他的知识边界。

- 成形。产物分三层：350 行以内的 SKILL.md 核心文件、案例库 references/casebook.md、原话库 references/voice.md。写完跑原仓库 scripts 目录下的 quality_check.py 做机检，逐项修到没有不合格项。

- 验证。答题和评分各用独立的子代理，同一组任务题，带技能和不带技能各答一遍，评分方不知道哪份带了技能。再加封存题测试和边界测试（问一道材料里没有记录的问题，合格回答会说明这是按他的思路推的并保留不确定）。结果写进 FIDELITY.md。不合格最多改两轮，仍有薄弱项就写进边界申报，不无限打磨。

## 对马帅有用的部分

- MrBeast 的视角最贴合内容创作，讲 YouTube 方法论和内容打法，适合做选题、标题和内容策略时参考。

- 张一鸣的视角讲产品、组织、全球化和人才，适合做活动策划、项目管理和团队决策时参考。

- 乔布斯的视角讲产品、设计和战略，核心是聚焦即说不和端到端控制，适合做产品定位和取舍决策时参考。

- 纳瓦尔的视角讲财富、杠杆和人生哲学，适合在纠结多件事、精力不够用时帮他做取舍。

- 费曼的视角讲学习、教学和科学思维，适合快速搞懂一个新领域或准备面试表达时参考。

- 张雪峰的视角讲教育选择、职业规划和阶层流动，适合他目前换工作、思考未来方向时参考。

- 马帅也可以直接蒸馏中文内容或营销领域的人物，例如段永平（作者在 README 的用法示例里提过），前提是那个人留下了足够多的一手材料。

- 蒸馏结果适合反复借用，不适合当作真人对话。把它当作借用思考框架，不是跟真人请教。

## 依赖和限制

- 需要联网、能开子代理的 agent 环境，以及 Python 3。视频字幕当一手材料时需要 yt-dlp。运行环境不支持后台子代理时不要挂起等通知，直接串行做。

- 成本不免费。完整蒸馏一次可能花数十美元模型费用，开跑前要先让用户选档。

- 蒸馏不了直觉，框架能提取，灵感不能。产物是截止到调研时间的快照，捕捉不了之后的突变。公开表达不等于真实想法，只能基于公开信息推断。

- 中文来源有硬规则。知乎、微信公众号、百度百科和百度知道不作为任何维度的来源。中文只用权威媒体、播客原始音频、视频原片、本人著作和微博。网上流传的名人语录大量是伪造的，引语必须查得到原文，查不到的金句不用。

- 蒸馏在世的非公众人物时，只用用户提供的素材，并提醒用户征得本人同意。

- 信息不足时不硬造。作者的规则是宁可交一个标清了局限的 60 分，也不交一个看着完美、实际在编的 90 分。

- 第三方评测提醒（geeyo.com，2026-12-04 的快照，未经本人实测）：该评测者用原仓库自带的机检脚本跑了全部 15 个成品，其中 10 个报了必须修的问题，失败项合计 20 条。机检只查有没有，不查好不好，报红不等于不能用，但说明成品质量参差，使用前值得先看 FIDELITY.md 和具体报错类别。

- 本地 Muse 环境没有验证过原仓库的安装和蒸馏全流程。上面写的能力来自原仓库 README 和 SKILL.md 的自述，以及公开评测文章，未经本人实测。

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading the source repository, its README, SKILL.md and release tags before recommending or installing it.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [nuwa-skill on GitHub](https://github.com/alchaincyf/nuwa-skill) for the source code, README, SKILL.md, examples and releases. Carry the exact repository name alchaincyf/nuwa-skill into any install step and verify the star count and latest version tag there.

- [Official guide on huasheng.ai](https://www.huasheng.ai/skills/nuwa-skill/) for the illustrated install guide in Chinese.

- [Agent Skills protocol](https://agentskills.io) for what the open protocol is and which runtimes support it.

- [skills.sh](https://skills.sh) for the cross-runtime installer behind `npx skills add`.

## Alternatives for better results

- 只想借用某一个现成人物视角时，直接装那个人物的独立仓库，例如 `npx skills add alchaincyf/munger-skill`，不用装整个女娲。

- 只想蒸馏身边的同事或合作伙伴时，用同事.skill（github.com/titanwings/colleague-skill），它是女娲的灵感来源，做法更轻。

- 想让已有的技能持续进化时，用作者的另一个项目达尔文.skill（github.com/alchaincyf/darwin-skill），它用自主实验循环批量优化技能，只保留改进并自动回滚退步。

- 不想装任何东西时，直接把原仓库 SKILL.md 的内容粘贴进对话，让模型按里面的流程手工走一遍，效果取决于模型能力，成本也一样要先确认。
