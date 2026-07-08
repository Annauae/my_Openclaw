# OpenClaw Skills介绍

# 概述

**OpenClaw Skills**（技能）是 OpenClaw 框架的核心扩展机制，允许用户通过模块化方式为 AI 代理添加新功能、集成外部服务、扩展领域知识或自动化工作流。Skills 遵循 **AgentSkills 开放标准**（由 Anthropic 制定，现已被 Claude Code、Cursor、GitHub Copilot 等工具采用），具有良好的跨平台兼容性。

## 1.1 核心特性

*   **声明式配置**：使用 YAML + Markdown 格式，无需复杂编程即可创建功能
    
*   **即时生效**：支持热重载（Hot-reload），修改后无需重启 Gateway
    
*   **三层优先级**：Workspace Skills > User Skills > Bundled Skills
    
*   **自包含架构**：每个 Skill 是独立文件夹，包含所有必要文件
    
*   **跨平台兼容**：基于开放标准，可在支持 AgentSkills 的任何平台运行
    

# Skill 文件结构

每个 Skill 是一个独立的文件夹，必须包含以下结构：

my-skill/

├── SKILL.md              # 必需：技能定义和元数据

├── scripts/              # 可选：可执行脚本

│   ├── run.ts            # 主执行脚本（TypeScript）

│   └── helper.py         # 辅助脚本

├── references/           # 可选：参考文档

│   └── api.md            # API 参考文档

└── assets/               # 可选：模板、配置文件等资源

    └── template.json

## SKILL.md 文件格式

SKILL.md 是 Skill 的核心文件，采用 YAML Frontmatter + Markdown 格式：

```markdown
---
name: my-custom-skill
description: 自定义技能示例 - 获取天气信息
version: 1.0.0
author: your-name
license: MIT
metadata:
  openclaw:
    emoji: "🌤️"
    requires:
      bins: ["python3", "curl"]           # 必需的二进制依赖
      env: ["WEATHER_API_KEY"]            # 必需的环境变量
      config: ["api_endpoint"]            # 必需的配置项
    install:
      brew: "some-package"                # Homebrew 安装方式
      npm: "package-name"                 # npm 安装方式
      go: "github.com/user/repo"          # Go 安装方式
      uv: "requirements.txt"              # Python uv 安装方式
    os: ["darwin", "linux"]               # 支持的操作系统
    allowed-tools: ["Bash", "Read", "Write"]  # 允许使用的工具
---

# 天气查询技能

## 描述
本技能用于查询指定城市的实时天气信息，支持多语言输出。

## 使用场景
- 用户询问"今天天气怎么样"
- 需要获取特定城市的天气预报
- 计划户外活动前查询气象条件

## 工具
- `get_weather`: 调用天气 API 获取数据
- `parse_location`: 解析用户输入的地理位置

## 使用示例
- "北京今天天气如何？" → 调用 get_weather(location="北京")
- "明天上海会下雨吗？" → 查询并返回降雨概率

## 实现细节
- 使用 OpenWeatherMap API 作为数据源
- 缓存结果 30 分钟以减少 API 调用
- 自动处理中英文城市名转换
```

#  配置系统详解

## 全局配置

所有 Skills 相关配置位于 ~/.openclaw/openclaw.json 的 skills 节点下

```json
{
  "skills": {
    "allowBundled": ["gemini", "peekaboo"],  // 白名单：仅允许这些内置技能
    "load": {
      "extraDirs": [
        "~/Projects/agent-scripts/skills",
        "~/Projects/oss/some-skill-pack/skills"
      ],
      "watch": true,                    // 启用文件监视（热重载）
      "watchDebounceMs": 250            // 防抖延迟（毫秒）
    },
    "install": {
      "preferBrew": true,               // 优先使用 Homebrew 安装
      "nodeManager": "npm"              // Node.js 包管理器选择
    },
    "entries": {
      "nano-banana-pro": {
        "enabled": true,
        "apiKey": "GEMINI_KEY_HERE",
        "env": {
          "GEMINI_API_KEY": "GEMINI_KEY_HERE"
        }
      },
      "peekaboo": { "enabled": true },
      "sag": { "enabled": false }       // 显式禁用
    }
  }
}
```

## 配置字段说明

| **字段** | **类型** | **描述** | **默认** |
| --- | --- | --- | --- |
| allowBundled | array | 内置技能白名单（仅列出的技能可用） | null（全部允许） |
| load.extraDirs | array | 额外的技能扫描目录 | \[\] |
| load.watch | boolean | 是否监视技能文件夹变化 | true |
| load.watchDebounceMs | number | 文件变化防抖时间（毫秒） | 250 |
| install.preferBrew | boolean | 优先使用 Homebrew 安装依赖 | true |
| install.nodeManager | string | Node.js 包管理器（npm/pnpm/yarn/bun） | npm |
| entries.<skillKey> | object | 单个技能的配置覆盖 |  |

##  技能级配置

每个 Skill 可以通过 `entries` 进行单独配置：

*   enabled: 布尔值，显式启用或禁用技能
    
*   apiKey: 快捷配置 API 密钥（自动映射到环境变量）
    
*   env: 注入环境变量（仅当尚未设置时生效）
    

# Skills 加载与优先级

## 三层优先级系统

OpenClaw 使用三层优先级机制加载 Skills，高优先级会覆盖低优先级的同名技能 ：

1.  **Workspace Skills**（最高优先级）
    
    *   路径：`<workspace>/skills/`
        
    *   用于开发和测试，可覆盖其他版本
        

1.  **User/Managed Skills**（中等优先级）
    
    *   路径：`~/.openclaw/skills/`
        
    *   用户通过 ClawHub 安装或手动放置的技能
        
2.  **Bundled Skills**（最低优先级）
    
    *   随 OpenClaw 核心一起分发的内置技能
        
    *   可通过 `allowBundled` 白名单控制可用性
        

## 加载流程

1.  **扫描阶段**：Gateway 启动时扫描所有配置目录
    
2.  **解析阶段**：解析每个 `SKILL.md` 的 YAML Frontmatter
    
3.  **过滤阶段**：
    
    *   检查操作系统兼容性（`os` 字段）
        
    *   检查二进制依赖（`requires.bins`）
        
    *   检查环境变量（`requires.env`）
        
    *   检查配置项（`requires.config`）
        
4.  **合并阶段**：按优先级合并，高优先级覆盖低优先级
    
5.  **注入阶段**：将符合条件的 Skills 注入 Agent 的系统提示（System Prompt）
    

## 热重载机制

当 `load.watch` 启用时（默认开启）：

*   文件系统监视器监控所有技能目录
    
*   文件变化触发防抖更新（默认 250ms）
    
*   Gateway 自动刷新 Skills 快照，无需重启
    
*   新增、修改、删除技能即时生效
    

# 依赖管理

## 依赖类型

Skills 可以声明以下依赖类型 ：

### 5.1.1 二进制依赖（bins）

```json
metadata:
  openclaw:
    requires:
      bins: ["node", "python3", "sqlite3", "gh"]
```

*   声明运行所需的系统命令
    
*   Gateway 会检查这些二进制文件是否在 PATH 中
    
*   缺失时技能显示为"不可用"状态
    

### 5.1.2 环境变量（env）

```json
metadata:
  openclaw:
    requires:
      env: ["OPENAI_API_KEY", "DATABASE_URL"]
```

*   声明必需的敏感配置
    
*   可通过 `entries.<skill>.apiKey` 快捷配置
    
*   也可通过 `entries.<skill>.env` 显式设置
    

### 5.1.3 配置文件（config）

```json
metadata:
  openclaw:
    requires:
      config: ["webhook_url", "default_timezone"]
```

*   声明需要的配置项键名
    
*   实际值存储在 `openclaw.json` 的对应 skill 配置中
    

## 自动安装（install）

Skills 可以定义多种安装方式，Gateway 会自动选择最优方案：

```json
metadata:
  openclaw:
    install:
      brew: "ffmpeg"                    # macOS/Linux Homebrew
      npm: "@anthropic-ai/sdk"         # Node.js 包
      go: "github.com/cli/cli/v2/cmd/gh"  # Go 包
      uv: "requirements.txt"           # Python uv
      script: "./install.sh"           # 自定义安装脚本
```

# 工具与能力声明

## 允许的工具（allowed-tools）

Skills 可以限制自身可调用的工具类型，实现最小权限原则 

```json
---
name: secure-gmail
description: 安全地读取和管理 Gmail（禁止发送/删除）
metadata:
  openclaw:
    allowed-tools: ["Read", "Bash(curl:*)"]  # 仅允许读取和特定 curl 命令
---
```

常见工具类型：

*   `Read` / `Write` / `Edit`：文件系统操作
    
*   `Bash`： shell 命令执行（可限制特定命令，如 `Bash(git:*)`）
    
*   `Browser`：浏览器自动化
    
*   `Ask`：向用户询问确认
    

## 能力注入

符合条件的 Skills 会被转换为 XML 格式注入 Agent 的系统提示：

```json
<skills>
  <skill name="weather-query" emoji="🌤️">
    <description>查询指定城市的实时天气</description>
    <tools>
      <tool name="get_weather" params="location:string, unit?:celsius|fahrenheit"/>
    </tools>
    <instructions>当用户询问天气时，使用 get_weather 工具...</instructions>
  </skill>
</skills>
```

#  安装与管理

##  通过 CLI 安装

```json
# 搜索技能
openclaw skill search "calendar"

# 安装技能
openclaw skill install google-calendar

# 查看已安装技能
openclaw skill list

# 更新所有技能
openclaw skill update --all

# 启用/禁用技能
openclaw skill enable my-skill
openclaw skill disable my-skill
```

## 手动安装

直接将 Skill 文件夹复制到对应目录：

```json
# 用户级技能目录
~/.openclaw/skills/

~/.openclaw/workspace/skills/
```

## Clawhub安装

clawhub（[https://clawhub.ai](https://clawhub.ai/)）是openclaw的官方技能社区，提供了700+个技能

```json
#下载clawhub：
npm i -g clawhub

#使用clawhub下载技能：
clawhub install <skill-slug>
```

## 使用skill-creator技能创建

直接向openclaw描述技能作用、效果、目标等，openclaw会自动创建技能

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/yBRq1ZPP5ezE4Odv/img/7300be5f-59d2-49f3-b856-8b583fd18a9e.png)

# 总结

OpenClaw Skills 系统通过简洁的 Markdown + YAML 格式，实现了强大的 AI 代理扩展能力。其核心价值在于：

1.  **低门槛**：无需复杂编程即可创建功能丰富的 Skills
    
2.  **高灵活**：支持脚本、自动化、API 集成等多种扩展方式
    
3.  **标准化**：基于开放标准，具有良好的生态兼容性
    
4.  **即时生效**：热重载机制支持快速迭代开发
    

然而，其"权力即访问"的设计理念也带来了显著的安全挑战，用户应当遵循最小权限原则，仔细审查第三方 Skills，并在生产环境中实施适当的安全隔离措施。

通过合理利用 Skills 系统，OpenClaw 可以从一个简单的聊天机器人转变为真正的个人数字助手，自动化处理从文件管理、浏览器操作到复杂工作流的各类任务。