# OpenClaw应用场景

# 管理邮箱

## 方法一：

直接向openclaw发送相关需求

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/252b6653-a8c3-4ac1-964b-b7923d1dd762.png)

随后openclaw会对新创建的技能进行测试

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/21f9d559-923e-4b08-a2b2-bdb40e26ef5a.png)

并且在我的QQ邮箱成功收到相关邮件。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/82ec9944-9f52-47f9-91ba-18af57fbaf80.png)

该创建技能还能实现读取未读邮件

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/ad909dfd-34de-4b66-b33b-442a34db6e64.png)

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/2957e315-056c-464f-96f2-062ec3d8d4d0.png)

## 方法二：使用技能：smtp-send

以163.com邮箱为例，smtp-send需要邮箱账号和SMTP授权码。

SMTP授权码获取方法：

1.  登录[https://email.163.com/](https://email.163.com/)邮箱，在页面上侧点击设置
    
    ![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/39f9c390-1685-41f4-a7d2-ea3b386f537e.png)
    
    点击POP/SMTP/IMAP
    
    ![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/a0789c7f-96c8-4488-9786-fc1f3e8b1719.png)
    
2.  开启IMAP/SMTP服务，开启时会自动弹出SMTP授权码。
    

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/edc5e545-5ad2-4571-b90d-bac721558bbf.png)

在根据提示向openclaw提供SMTP授权码授权码后，openclaw即可通过stmp-send技能发送邮件

*   该技能只能实现发送邮件，而无法实现查看未读邮件。
    

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/a8dd30c0-34d1-4743-b34c-547881e212e9.png)

# 浏览器控制与搜索

## 概述

OpenClaw 的浏览器控制功能是其核心能力之一，允许 AI Agent 通过 Chrome DevTools Protocol (CDP) 控制真实的 Web 浏览器。这使得 Agent 能够执行网页导航、元素点击、表单填写、数据提取、截图等操作，将 AI 从被动聊天助手转变为能够主动操作 Web 的自动化执行者

## CLI命令参考

### 基础命令

```json
# 查看浏览器状态
openclaw browser status

# 启动浏览器
openclaw browser --browser-profile openclaw start

# 停止浏览器
openclaw browser --browser-profile openclaw stop

# 列出所有配置文件
openclaw browser profiles

# 创建新配置文件
openclaw browser create-profile --name work --color "#0066CC"

# 删除配置文件
openclaw browser delete-profile --name work

# 重置配置文件（杀死孤儿进程）
openclaw browser reset-profile --name openclaw
```

### 标签页管理

```json
# 列出所有标签页
openclaw browser --browser-profile chrome tabs

# 打开新标签页
openclaw browser --browser-profile chrome open https://example.com

# 聚焦到特定标签页
openclaw browser --browser-profile chrome focus <targetId>

# 关闭标签页
openclaw browser --browser-profile chrome close <targetId>
```

### 导航与交互

```json
# 导航到 URL
openclaw browser --browser-profile chrome navigate https://tech-edu-byte.blog

# 点击元素（使用 ref ID）
openclaw browser --browser-profile chrome click <ref>

# 输入文本
openclaw browser --browser-profile chrome type <ref> "hello world"

# 拖拽
openclaw browser --browser-profile chrome drag <ref-from> <ref-to>

# 选择下拉框
openclaw browser --browser-profile chrome select <ref> "option-value"

# 悬停
openclaw browser --browser-profile chrome hover <ref>

# 等待元素出现
openclaw browser --browser-profile chrome wait --selector "#element"

# 执行 JavaScript
openclaw browser --browser-profile chrome evaluate "document.title"
```

### 截图与快照

```json
# 获取页面快照（AI/ARIA 可访问性树）
openclaw browser --browser-profile chrome snapshot

# 交互式快照（在终端中显示）
openclaw browser --browser-profile chrome snapshot --interactive

# 整页截图
openclaw browser --browser-profile chrome screenshot --output full.png

# 特定元素截图
openclaw browser --browser-profile chrome screenshot --selector "#main-content" --output element.png

# 带标签的截图（用于 AI 分析）
openclaw browser --browser-profile chrome snapshot --labels --output labeled.png

# 导出 PDF
openclaw browser --browser-profile chrome pdf --output page.pdf
```

## 案例

在操作浏览器前，可以向其发送指令修改其soul.md文件内容，保证openclaw会在每一步操作前使用快照获取浏览器标签页信息，防止openclaw不会自动使用快照。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/0884a2fa-3d64-4ce3-a7bc-5ef9055e604d.png)

控制浏览器完成打开标签页，搜索，返回信息，打卡链接，填写信息

附件：《2026-02-06 13-34-59.mp4》（见原钉钉文档，未包含在本仓库）

另可使用技能OpenClaw Browser [《Openclaw Browser》](Openclaw Browser.md)

# Cron Jobs 定时任务

## 定义与作用：

Cron Jobs 是 OpenClaw Gateway 内置的调度器，用于在指定时间或周期性地触发 AI 代理执行任务 

## 使用：

### 方法一：

直接在对话中向openclaw发送创建定时任务请求，并发送任务内容，openclaw会根据提示创建定时任务，自动触发。

![28265001302_211112424514_Screenshot_20260209_092430_com_ss_android_lark.jpeg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/9b4cebb2-6be5-48e0-b729-b567c1d840b6.jpeg?x-oss-process=image/crop,x_0,y_118,w_1312,h_2730/auto-orient,1/ignore-error,1)

### 方法二：

使用CLI命令

```json
openclaw cron add \
  --name "Send reminder" \
  --at "2026-02-09T09:41:00Z" \
  --session main \
   --system-event "Check system status"
  --wake now \
  --delete-after-run
```

### 方法三：

在浏览器页面创建定时任务：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/40b7d91e-bc87-4c84-bb8e-e4d365514568.png)

在页面右侧，写入定时任务的必要信息，如描述，定时任务时间等

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/35976eb4-12aa-464d-a18b-1de6618d3d1b.png)

# 技能

openclaw可以通过技能扩展自身能力，可在clawhub.ai、skill.sh等社区寻找合适技能

以下是已测试技能，可详见[OpenClaw Skills详情](OpenClaw Skills详情.md)文档

其中关键技能已加粗显示：

## 开发与编程类

| 序号 | 技能 | 描述 | 文档/位置 |
| --- | --- | --- | --- |
| **1.1** | ## skill-creator | **根据用户需求创建符合openclaw skills的规则技能** | [《Skill Creator》](Skill Creator.md) |
| 1.2 | MCPorter | 一个管理和调用 MCP 服务器的工具，支持 HTTP 和 stdio 两种连接方式。 | [《MCPorter》](MCPorter.md) |
| 1.3 | Frontend Design | 用 React、Tailwind CSS 和 shadcn/ui 创建独特的生产级静态站点 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| **1.4** | **Super Design** | **一个专业的前端设计指南技能，用于创建漂亮的现代 UI 界面。** | [《SuperDesign》](SuperDesign.md) |
| 1.5 | UI/UX Pro Max | 设计UI、UX流程等，是UI/UX 设计与实施指导工具 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 1.6 | SQL Toolkit | 这是一个SQL数据库工具包，支持 SQLite、PostgreSQL 和 MySQL 三种数据库。 | [《SQL Toolkit》](SQL Toolkit.md) |

## OpenClaw 系统与安全

| 序号 | 技能 | 描述 | 文档 |
| --- | --- | --- | --- |
| 2.1 | ### Clawdbot Security Check | 一个自我安全审计技能，帮助 OpenClaw 检测自身配置中的安全漏洞。 | [《Clawdbot Security Check》](Clawdbot Security Check.md) |
| 2.2 | ## Auto Updater | 一个每日自动更新系统的技能，能够自动保持您的OpenClaw和所有已安装技能处于最新状态。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| **2.3** | ## Self Improving Agent | **这是一个自我进化的AI智能体，能够从所有技能使用经验中学习，实现持续自我改进。** | [《self-improving-agent》](self-improving-agent.md) |
| 2.4 | ## Prompt Log | 这是一个对话日志提取工具，用于从 AI 编程会话日志中提取对话记录。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |

## 通信与消息

| 序号 | 技能 | 描述 | 文档/位置 |
| --- | --- | --- | --- |
| 3.1 | ## smtp-send | 使用支持SMTP协议邮箱发送邮件 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 3.2 | ## ClawLink | 加密的 OpenClaw-to-OpenClaw 通讯工具 | [《ClawLink》](ClawLink.md) |
| **3.3** | **email** | **通过 IMAP 协议接收和管理邮件，通过 SMTP 协议发送邮件。** | [《email》](email.md) |

## 搜索与研究

| 序号 | 技能 | 描述 | 文档/位置 |
| --- | --- | --- | --- |
| 4.1 | ## find-skills | 当用户寻找可能存在的可安装技能时，或表达扩展能力兴趣时寻找并询问安装skill.sh、GitHub等地方相关技能。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 4.2 | ## Brave Search | 这个技能用于通过 Brave Search API 进行网络搜索和内容提取，无需打开浏览器。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 4.3 | ## Research | 使用 Tavily API 进行 AI 综合研究，自动收集来源、分析并生成带引用的回答。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 4.4 | ## EXA | 这是一个神经网络搜索技能，通过 Exa AI API 提供智能搜索功能。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 4.5 | ## Super WebSearch Realtime | 这是一个实时网络搜索技能，用于获取最新、最权威的网络信息。一个轻量级实时搜索工具，适合快速获取最新网络信息，但不是深度研究工具。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 4.6 | ## Clawddocs | 快速定位需求，多维度搜索文档，抓取官方文档解决问题 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 4.7 | DeepWiki MCP | 这是一个查询 GitHub 仓库文档的工具，通过 DeepWiki MCP 服务器获取仓库文档结构、Wiki 内容和 AI 问答。完全免费，无需认证，无需 API Key，仅支持公开仓库 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 4.8 | tech-news-diges | 自动聚合、评分和发布来自 RSS、Twitter/X、GitHub 发布和网络搜索等 109 多个来源的技术新闻——所有这些都通过自然语言进行管理。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |

### 查询网页技能区别：

| 技能 | 特点 |
| --- | --- |
| super-websearch-realtime | 优先实时网络数据，最新信息 |
| brave-search | Brave 搜索引擎集成，综合搜索能力最强 |
| research | 综合深度研究 + 多源整合 |
| exa | Exa AI 神经搜索 + 代码上下文 |

## AI工具与提示词

| 序号 | 技能 | 描述 | 文档/位置 |
| --- | --- | --- | --- |
| 5.1 | Conventional Commits | 这是一个格式化 Git 提交信息的技能，按照 Conventional Commits 规范来编写提交信息。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 5.2 | Prompt Engineering Expert | 这是一个高级提示工程技能，帮助优化 AI 提示词设计。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 5.3 | Humanizer | 这是一个AI写作润色工具，能够识别并移除AI生成文本的典型特征，让文字听起来更像人写的、更加自然。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 5.4 | Thinking Partner | 这是一个协作思考伙伴技能，专门帮助您通过提问来探索复杂问题。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 5.5 | Summarize | 这是一个快速摘要工具，能够对URL、文件和YouTube链接进行智能摘要 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |

## 实用工具

| 序号 | 技能 | 描述 | 文档/位置 |
| --- | --- | --- | --- |
| **6.1** | ## Excel | **这是一个全功能的 Excel 文件处理工具，支持读取、写入、编辑、格式化和导出。** | [《Excel 》](Excel .md) |
| **6.2** | ## Designing Surveys | **这个技能可以帮助您设计有效的调查问卷和收集表。** | [《Designing Surveys》](Designing Surveys.md) |
| **6.3** | ## phone-number-change | **调用脚本解决用户换号需求** | 《phone-number-change》（无本地文档） |
| 6.4 | ## nano-pdf | 一个使用自然语言指令编辑 PDF 的技能，通过 nano-pdf CLI 工具实现。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.5 | ## Ai Pdf Builder | 这是一个AI 驱动的 PDF 文档生成器，可以快速生成专业的法律文档、融资材料和报告。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.6 | ## weather | 查询某地天气 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.7 | ## Songsee | 这是一个音频可视化分析工具，可以从音频文件中生成频谱图和特征面板。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.8 | ## Study Habits | 构建有效的学习习惯 — 通过科学方法，不是死记硬背 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.9 | ## marketing-mode | 这是一个综合营销知识库技能，整合了 23 个营销领域的专业技能，涵盖策略、心理、内容、SEO、转化优化和付费增长等全方位营销知识。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.10 | ## ZIP Packager | 将文件和目录打包成ZIP压缩文件，支持指定压缩级别（0-9），支持密码保护 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.11 | Nano Banana Pro | 使用 Nano Banana Pro（Gemini 3 Pro 图片）生成/编辑图片 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 6.12 | remindme | 这是一个Telegram定时提醒工具 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| **6.13** | **openai-whisper** | **本地语音转文字 (Whisper CLI)，无需 API key** | [《Openai Whisper》](Openai Whisper.md) |
| **6.14** | **openclaw-browser** | **使用 OpenClaw 内置的隔离浏览器进行网页自动化操作。** | [《Openclaw Browser》](Openclaw Browser.md) |
| **6.15** | **phone-connection-rate** | **查询经销商电话接通率统计报表** | 《phone-connection-rate》（无本地文档） |
| **6.16** | **Edge TTS** | **将文字转换为高质量语音** | [《Edge TTS》](Edge TTS.md) |

## 平台与插件

| 序号 | 技能 | 描述 | 文档/位置 |
| --- | --- | --- | --- |
| 7.1 | ## Vercel Platform | 这是一个完整的 Vercel CLI 参考手册和文档访问工具。Vercel 是一个云端部署平台，专门用于托管现代网页应用。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 7.2 | ## Polymarket | Polymarket 是一个预测市场查询工具，可以查看各种事件的赔率、热门市场、价格变动等。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 7.3 | ## notion | 这是一个使用 Notion API 来创建、读取、更新和管理页面、数据库和块的技能。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 7.4 | ## Todoist | 这是一个使用 Todoist API 来管理任务和项目的 CLI 工具。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 7.5 | ## CalDAV Calendar | 这个技能用于同步和管理 CalDAV 日历（如 iCloud、Google、Fastmail、Nextcloud 等） | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 7.6 | ## ByteRover | 使用ByteRover上下文树管理项目知识，提供两种操作：查询（检索知识）和整理（存储知识），当用户需要理解项目内容时，该技能会使用query获取该内容要点，并整理给用户，当用户需要整理时，该技能会使用curate进行整理，整理之后，该团队所有用户再次查询类似内容时能直接得出上次整理的结果。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 7.7 | ## GitHub | GitHub技能是您的GitHub命令行助手，通过gh CLI实现Issue管理、PR审查、CI/CD监控和API查询，让GitHub操作完全在终端完成 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |

## 失败或未测试

| 序号 | 技能 | 描述 | 失败/未测试原因 | 文档/位置 |
| --- | --- | --- | --- | --- |
| 8.1 | clawdia-bridge | 与你的智能体进行近实时电话通话 | 1.  clawdia-bridge是openclaw旧版本的分支，clawdia-bridge与最新版openclaw不兼容。<br>    <br>2.  vapi语音助手只能提供免费的美国手机号，且不支持国际通话。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.2 | gog | 是一个Google Workspace命令行工具，让您能够通过命令行管理Google的各种办公应用。 | 需要访问Google Cloud ，使用Google Cloud 需要信用卡/借记卡。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.3 | agent-browser | AI智能体专用的浏览器自动化CLI工具 | 报错：Daemon failed to start (socket: ~\.agent-browser\default.sock) | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.4 | Coding Agent | 这是一个后台编程智能体工具，可以在后台进程中运行各种AI编程助手，进行程序化控制 | 需要Google Gemini或者OpenAI的API-key | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.5 | youtube-watcher | 用于获取 YouTube 视频的字幕/文字记录，支持总结内容、问答和提取信息 | 视频有反爬虫保护 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.6 | Memory Setup | 这个技能帮助配置 持久记忆 | 当修改完`~/.openclaw/openclaw.json`后无法正常启动openclaw。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.7 | Reddit | 这是一个浏览、搜索、发布和管理 Reddit 的工具。 | reddit的反机器人保护机制封禁IP | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.8 | Yt Dlp Downloader | 这是一个视频下载工具，支持从 YouTube、B站、Twitter 等数千个网站下载视频和音频。 | Bilibili、YouTube有严格的反爬虫机制。 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.9 | Faster Whisper | 使用 Faster Whisper 进行本地语音转文本 | 无法正常下载faster-whisper | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| 8.10 | Clawria | 使用 Grok Imagine (xAI Aurora) 编辑 Clawra 的参考图像，并通过 OpenClaw 将自拍发送到消息频道。 | 没有FAL\_API\_KEY | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |
| **8.11** | **ClawdTalk** | **ClawdTalk 使 OpenClaw 能够接听和拨打电话，将任何手机变成连接您 AI 助手的入口。** | **无法向国内手机发送短信或电话** | [《ClawdTalk》](ClawdTalk.md) |
| 8.12 | Browser Automation | 使用 Stagehand CLI 通过自然语言自动化浏览器交互。 | 文件不完整 | [《OpenClaw Skills详情》](OpenClaw Skills详情.md) |