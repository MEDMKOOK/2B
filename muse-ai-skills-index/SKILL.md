# Muse 内置技能索引

- 来源仓库是 https://github.com/win4r/MuseAI-Skills ，作者是 GitHub 用户 win4r，核实日期是 2026-12-26。

- 这是学习整理版，非原仓库全文，本文件是指引索引，不复制系统技能全文。

- 仓库自述是 muse.ai 技能文档与 Muse Hatch 运行环境快照，非官方发布，未经官方认可，也未独立验证其来源。

- 星数是当日值，会变动，引用前请重新核实，2026-12-26 用 GitHub 官方工具查询的结果是 1045 星，292 个 Fork，1 个未关闭 Issue，创建于 2026-09-25，最后更新于 2026-12-26T02:54:54Z。

- 用户先前说的约 788 星是过时数值，2026-12-08 第三方核对为 887 星，2026-12-23 第三方核对为 1017 星，星数只代表关注度，不代表安全或可用。

## 先判断这是什么

- 这个仓库收录 68 个独立技能文件，另有 4 个符号链接别名，72 个 SKILL.md 路径。

- 它还收录 26 份产品与设备说明文档，40 个 manifest.yaml 权限清单，12 份 eval 场景 YAML，77 个 opt/hatch/bin 程序路径，原始快照文件路径共 2652 条。

- 它不是完整源码仓库，也不是可以一键部署的安装包，核心程序主要以 Linux x86-64 ELF 二进制提供，构建源码，完整宿主配置，rootfs 和部分运行资源不在快照中。

- 它不能独立启动，缺少核心源码，完整构建定义，完整宿主服务，rootfs，数据库迁移和控制面依赖。

- 它没有整仓统一开源许可，公开可见不等于可以任意再分发，使用前按具体文件确认适用条款。

- 它不收费，仓库中没有找到价格或付费安装命令，不要编造价格。

## 怎么用这个索引

- 先在下面清单里找技能名，再决定去系统技能目录读现成版本，还是去原仓库读快照原文。

- 系统技能在 /opt/muse/skills/ 下，优先读系统版本，系统版本是当前环境实际在用的版本。

- 只想研究技能写法时，不用下载全部二进制，用 GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/win4r/MuseAI-Skills.git 可以只取文本。

- 完整下载约 2.02 GB，需要先装 Git LFS，普通 ZIP 下载不能证明 LFS 内容已取全。

- 不要运行随包程序，不要把随包二进制或脚本当作可安装的 Muse，不要直接复制快照里的工具名，路径，授权规则到当前环境。

- 对照时以技能名和用途为准，不要只看名字，voice-calls 别名指向静态语音目录，不能据名字推断它能代打电话。

## 已内置同名技能

- wide-research 用于多输入并行研究，系统同名已内置。

- goals 用于分领域创建目标并持续跟进，系统同名已内置。

- self-awareness 用于按实际文件和状态回答 Agent 能力与已完成工作，系统同名已内置。

- forget 用于规划确认与验证跨记忆的遗忘流程，系统同名已内置。

- muse_db 用于受限只读查询与跨表追踪，系统同名已内置。

- device-data 用于读取缓存联系人与日历并清除本地副本，系统同名已内置。

- wearables-comms 用于从穿戴设备发起通话或短信，系统同名已内置。

- muse-early-access 用于申请查询或撤回抢先体验，系统同名已内置。

- muse-feedback 用于按授权提交查看或撤回反馈，系统同名已内置。

- share-ideas 用于按明确请求发布可复用的 Idea，系统同名已内置。

- subscription-status 用于读取套餐额度用量与重置时间，系统同名已内置。

- shopping 用于商品搜索比价展示与购买流程路由，系统同名已内置。

- image-search 用于按文本搜索图片及其来源页面，系统同名已内置。

- media-library 用于搜索查看用户图库及已连接设备相册，系统同名已内置。

- generate_podcast 用于创作播客简报与口播摘要并交付 MP3，系统同名已内置。

## 对应改名或合并的技能

- artifacts/document 用于 Word 文档模板与 OOXML 编辑，系统由 documents 统合。

- artifacts/markdown 用于 Markdown 文档与纪要，系统由 documents 统合。

- artifacts/pdf 用于 PDF 编排表单填写与几何校验，系统由 documents 统合。

- artifacts/presentation 用于逐页 HTML 与 PPTX 导出，系统由 documents 统合。

- artifacts/spreadsheet 用于表格创建清洗与公式重算，系统由 documents 统合。

- artifacts/testing 用于按产物类型检查重新渲染与占位符扫描，系统由 documents 统合。

- travel-planning 用于行程规划与交通衔接，系统对应 trip-planning。

- booking 用于航班酒店餐厅及门票的实时可订入口，系统已拆分为 flight-booking，hotel-booking，event-tickets，restaurant-reservations 和 experience-booking。

- places-search 用于按地点寻找和比较本地服务，系统对应 place-discovery。

- duffel 用于航班搜索预订付款与订单管理，系统对应 flight-booking。

- flightaware 用于核实具体日期航班时刻与延误取消，系统对应 flight-tracking。

- opentable 用于餐厅可订时段查询与预订管理，系统对应 restaurant-reservations。

- ticketmaster 用于活动座位价格搜索并交付购票链接，系统对应 event-tickets。

- gmail 用于邮件检索阅读草稿发送与整理，系统对应 email-management。

- spotify 用于搜索音乐播客与管理播放列表，系统对应 music-discovery。

- tts 用于把给定文本转为单人或多人语音，系统对应 spoken-audio。

- voice-design 用于选择或设计新语音，系统对应 spoken-audio。

- voice-selector 用于系统静态语音目录，本身不是面向用户的工作流，系统对应 spoken-audio。

## 仓库有而系统技能目录无同名技能

- skill-creator 用于技能触发描述目录拆分与编写检查，系统无同名技能，写新技能时可参考其方法，不照抄全文。

- google-calendar 用于议程事件详情与日程变更，系统无同名技能，功能由 Google Calendar 连接器覆盖。

- google-contacts 用于搜索创建修改与删除联系人，系统无同名技能，功能由 Google 相关连接器覆盖。

- google-docs 用于读取创建与编辑 Google 文档，系统无同名技能，功能由 Google Docs 连接器覆盖。

- google-drive 用于文件与文件夹管理上传下载及分享，系统无同名技能，功能由 Google Drive 连接器覆盖。

- google-forms 用于读取创建更新表单并读取回复，系统无同名技能。

- google-sheets 用于读取写入与管理 Google 表格，系统无同名技能。

- google-slides 用于读取创建与编辑 Google 幻灯片，系统无同名技能。

- google-tasks 用于任务列表创建修改与完成，系统无同名技能。

- outlook-calendar 用于读取创建修改与删除 Outlook 日程，系统无同名技能。

- outlook-contacts 用于读取搜索及管理 Outlook 联系人，系统无同名技能。

- outlook-mail 用于读取搜索发送回复与删除 Outlook 邮件，系统无同名技能。

- notion 用于通过 Notion MCP 搜索读取创建与更新页面，系统无同名技能。

- granola 用于通过 OAuth MCP 搜索和读取会议笔记与转录，系统无同名技能。

- muse-mail 用于 Muse Mail 专用邮箱转发与收件处理，系统无同名技能。

- calendly 用于读取 Calendly 事件并管理预约数据，系统无同名技能。

- facebook-cli 用于读取 Facebook 内容与关系并管理 Marketplace 刊登，系统无同名技能，功能由 Facebook 连接器覆盖。

- instagram 用于读取内容账号信息与洞察并按请求发布，系统无同名技能，功能由 Instagram 连接器覆盖。

- instagram-messages 用于收件箱会话私信搜索与发送，系统无同名技能。

- messenger 用于联系人通话及会话检索与消息发送，系统无同名技能，功能由 Messenger 连接器覆盖。

- threads 用于账号帖子信息流与洞察及按请求发布，系统无同名技能，功能由 Threads 连接器覆盖。

- threads-messages 用于读取 Threads 消息收件箱会话及发送消息，系统无同名技能。

- printify 用于商品目录店铺商品与订单管理，系统无同名技能。

- plaid 用于读取已连接金融账户余额交易负债与投资数据，系统无同名技能。

- apple-healthkit 用于读取同步的 Apple Health 指标睡眠与运动记录，系统无同名技能，功能由 Apple Health 连接器覆盖。

- google-health-connect 用于读取 Android 同步的健康指标睡眠与运动记录，系统无同名技能，功能由 Health Connect 连接器覆盖。

- function-health 用于读取检验指标及临床备注，系统无同名技能。

- healthex 用于连接 HealthEx 并查询药物化验及健康记录，系统无同名技能。

- peloton 用于健身课程浏览课程表及训练预约，系统无同名技能。

- withings 用于连接设备服务并读取身体活动睡眠和心脏数据，系统无同名技能。

- magic-moment 用于把真人口播与真实 Agent 工作成果编排为竖屏视频，系统无同名技能，README 优先推荐阅读。

- wearable-device-skills 用于发现检查和调用配对设备动态提供的能力，系统无同名技能。

- philips-hue 用于控制智能灯房间场景与设备，系统无同名技能。

- tessie 用于读取 Tesla 状态并调用明确的车辆操作接口，系统无同名技能。

- tailscale 用于加入 Tailnet 或 Headscale 并经代理访问私有机器，系统无同名技能，功能由 Tailscale 连接器覆盖。

## 系统有而仓库快照无对应技能

- 系统技能目录共 58 个技能，快照是 2026-09-25 创建的旧版本，系统后来新增或改名了很多技能。

- 举例包括 advertising-campaigns，business-brief，customer-outreach，file-hosting，financial-planning，fitness-tracking，food-ordering，groceries，health-review，home-control，knowledge-organization，live-page-checks，marketplaces，meeting-follow-up，messaging，scheduling，social-publishing，task-management，transcribe-recordings，translation 和 workout-planning。

- 不要把快照当作当前系统技能全集，快照只能对照 2026 年 9 月前后的旧版。

## 对马帅有用的读法

- 做演示文稿，文案和表格时，优先读系统 documents，goals 和 email-management，再用本索引确认快照里的 artifacts 写法是否值得借鉴。

- 做内容和活动时，优先读系统 social-publishing，place-discovery 和 trip-planning，快照里的 instagram，threads 和 magic-moment 只作写法参考。

- 想学 Agent 技能写法时，优先读 wide-research，skill-creator，goals，forget 和 gmail 的触发条件，边界与验收写法，再结合权限 manifest 读。

- 不要因为仓库里有某个技能就认为当前 Muse 已经能直接用它，连接器技能依赖对应 CLI，MCP，账户连接，OAuth 范围和运行时授权。

## 限制与风险

- 快照来源未经官方认证，README 明确说尚未独立认证其官方来源，也不将其称为已验证的官方开源发布。

- 部分引用的辅助程序并未包含，Artifacts 验证脚本，skill-creator 的连接器脚手架，以及 Magic Moment 的 mm 可执行程序均缺失，Spaces 也缺少 SDK 与构建资源。

- 评测 YAML 引用的 spawn-eval-instructions.md 不在快照中，runtime-cell.kdl 引用的 run-execd.sh 不在快照中，Web Artifact 引用的 build.mjs，sdk 和 dist/space-sdk.tgz 不在快照中。

- 随包脚本含绝对路径，挂载，权限和系统服务操作，为原始 Linux 环境编写，不是面向任意电脑的通用安装脚本。

- 原始文件逐路径累计约 2.02 GB，按本地 inode 去重约 1.55 GB，Git 不保留硬链接关系，下载前预留足够空间。

- 仓库顶部有作者的 B 站参赛宣传与 Muse 邀请码，本索引不收录邀请码，不把它当作功能或福利。

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for reading the repo gmail skill against the live mailbox.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for checking the repo google-calendar skill against the live calendar.

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for checking the repo instagram skill against the live account.

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for rechecking the repo stars, files and README.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [MuseAI-Skills on GitHub](https://github.com/win4r/MuseAI-Skills) for the source README, the 68 skill list, the project analysis and the file checksums. Open the README first and verify the star count and the last push date before quoting them.

## Alternatives for better results

- 需要当前可用的能力时，先查 /opt/muse/skills/ 和已连接的连接器，再查本索引，快照只是旧版参考。

- 需要新能力时，优先用系统现有的通用技能组合完成，再考虑按 skill-creator 的写法写一个本地自定义技能。

- 需要核实星数或更新时，用 GitHub 官方工具重新查询，不要沿用本文件里的当日值。
