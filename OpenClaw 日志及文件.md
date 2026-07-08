# OpenClaw 日志及文件

# 概述

OpenClaw 采用**分层持久化架构**设计，通过多种文件格式和存储机制确保对话连续性、可审计性和故障恢复能力。与许多依赖不透明向量数据库的 AI Agent 不同，OpenClaw 使用**纯文本文件（Markdown + JSONL）**作为核心存储，使数据完全透明、可编辑、可版本控制。

## 核心设计哲学

| 特性 | 说明 |
| --- | --- |
| **本地优先** | 所有状态默认存储在本地 `~/.openclaw` 目录，非云端 |
| **文本透明** | 使用 Markdown 和 JSONL 格式，人类可读可编辑 |
| **树状历史** | 会话历史通过 `id/parentId` 形成树结构，支持分支和回溯 |
| **压缩前落盘** | 关键信息在上下文压缩前强制写入磁盘，防止"数字失忆" |

# 文件系统架构

## 目录结构总览

```json
~/.openclaw/                                    # 状态目录（$OPENCLAW_STATE_DIR）
├── openclaw.json                               # 主配置文件（JSON5格式）
├── credentials/                                # 凭证存储
│   ├── oauth.json                              # OAuth 配置（旧版）
│   └── <provider>/                             # 各平台凭证
├── agents/                                     # 多代理状态目录
│   └── <agentId>/                            # 单个代理目录（默认 main）
│       ├── agent/                              # 代理配置
│       │   ├── auth-profiles.json              # 认证配置文件
│       │   └── auth.json                       # 运行时认证缓存
│       └── sessions/                           # 会话存储（核心）
│           ├── sessions.json                   # 会话索引（元数据）
│           └── <session-id>.jsonl             # 会话转录文件（对话历史）
├── media/                                      # 媒体文件缓存
├── logs/                                       # 服务日志（macOS）
├── workspace/                                  # 默认工作区
│   ├── AGENTS.md                               # 代理行为指令
│   ├── SOUL.md                                 # 人格定义
│   ├── USER.md                                 # 用户信息
│   ├── IDENTITY.md                             # 身份定义
│   ├── MEMORY.md                               # 长期记忆（仅主会话）
│   ├── TOOLS.md                                # 工具文档
│   └── memory/                                 # 每日笔记目录
│       └── YYYY-MM-DD.md                       # 每日活动日志
└── <profile>/                                  # 配置文件隔离（可选）
```

## 环境变量覆盖

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `OPENCLAW_STATE_DIR` | `~/.openclaw` | 状态根目录 |
| `OPENCLAW_CONFIG_PATH` | `~/.openclaw/openclaw.json` | 配置文件路径 |
| `OPENCLAW_PROFILE` | \- | 配置文件隔离后缀 |

# 主配置文件（openclaw.json）详解

## 文件概述

*   **位置**：`~/.openclaw/openclaw.json`（可通过 `OPENCLAW_CONFIG_PATH` 环境变量覆盖）
    
*   **格式**：JSON5（支持注释、尾随逗号）
    
*   **配置优先级**：环境变量 > 配置文件 > 默认值
    

## 顶层配置节点总览

```json
{
  // 元数据
  "meta": { ... },
  
  // 网关服务配置（核心）
  "gateway": { ... },
  
  // 多代理配置
  "agents": { ... },
  
  // 自定义模型提供商
  "models": { ... },
  
  // 技能管理
  "skills": { ... },
  
  // 浏览器控制
  "browser": { ... },
  
  // 频道配置（IM平台）
  "channels": { ... },
  
  // 诊断与可观测性
  "diagnostics": { ... },
  
  // 日志配置
  "logging": { ... },
  
  // 安全策略
  "security": { ... },
  
  // 钩子（Webhook）
  "hooks": { ... }
}
```

##  详细配置节点

### meta（元数据）

记录配置文件的版本和最后修改信息。

```json
{
  "meta": {
    "lastTouchedVersion": "2026.2.4",      // 最后修改的 OpenClaw 版本
    "lastTouchedAt": "2026-02-06T05:56:22Z" // ISO8601 时间戳
  }
}
```

**注意**：此节点由 OpenClaw 自动维护，手动修改可能导致版本警告。

### gateway（网关服务配置）

**核心配置节点**，控制 Gateway 服务的网络、认证和 Web 界面 

```json
{
  "gateway": {
    // 基础服务配置
    "mode": "local",                    // "local" | "remote" | 未设置（不自动启动）
    "port": 18789,                      // HTTP + WebSocket 复用端口
    "bind": "loopback",                 // "loopback" | "lan" | "tailnet" | "custom"
    
    // Web 界面配置
    "controlUi": {
      "enabled": true,                  // 是否启用 Control UI
      "basePath": "/",                  // URL 前缀，如 "/openclaw"
      "root": "dist/control-ui",        // 静态资源根目录
      "allowInsecureAuth": false,       // 是否允许 HTTP 下的 token 认证
      "dangerouslyDisableDeviceAuth": false  // 仅用于紧急修复
    },
    
    // 认证配置
    "auth": {
      "mode": "token",                  // "token" | "password" | "none"（已废弃）
      "token": "your-secret-token",     // 访问令牌（2026版强制要求）
      "allowTailscale": true            // Tailscale 身份头是否满足认证
    },
    
    // 远程 CLI 认证（独立令牌）
    "remote": {
      "token": "remote-cli-token"       // 用于远程 CLI 调用
    },
    
    // Tailscale 集成
    "tailscale": {
      "mode": "off",                    // "off" | "serve" | "funnel"
      "hostname": "openclaw"            // Tailscale 主机名
    },
    
    // 可信代理（反向代理场景）
    "trustedProxies": ["10.0.0.1"],     // 可信反向代理 IP 列表
    
    // 日志脱敏
    "logging": {
      "redactSensitive": true           // 自动隐藏日志中的敏感信息
    }
  }
}
```

#### bind 模式详解

| 值 | 监听地址 | 使用场景 | 安全要求 |
| --- | --- | --- | --- |
| `"loopback"` | `127.0.0.1` | 本地开发（默认） | 无需额外认证 |
| `"lan"` | `0.0.0.0`（所有接口） | 局域网访问 | 必须配置 `auth.token` |
| `"tailnet"` | Tailscale IP (100.64.x.x) | Tailscale 网络 | 建议配置认证 |
| `"custom"` | 自定义 IP | 特定网络接口 | 必须配置认证 |

**重要安全提示** ：

*   2026 版本已移除 `"auth: none"` 选项，非 loopback 绑定强制要求认证
    
*   永远不要将 `0.0.0.0` 暴露在公网而无认证
    
*   生产环境建议使用 Tailscale Serve 而非直接暴露端口
    

#### Tailscale 模式

| 模式 | 说明 | 访问地址 |
| --- | --- | --- |
| `"off"` | 禁用 Tailscale 集成 | \- |
| `"serve"` | 通过 Tailscale Serve 代理（推荐） | `https://<magicdns>/` |
| `"funnel"` | 通过 Tailscale Funnel 公开访问 | `https://<hostname>.ts.net/` |

### agents

配置多个 AI 代理，每个代理有独立的会话、工作区和模型 。

```json
{
  "agents": {
    // 默认代理配置（所有代理继承）
    "defaults": {
      // 模型选择
      "model": {
        "primary": "anthropic/claude-3-5-sonnet-20241022",  // 主模型
        "secondary": "openai/gpt-4o",                       // 备用模型
        "thinkingLevel": "normal",                          // "none" | "normal" | "full"
        "verboseLevel": "normal"                            // "quiet" | "normal" | "verbose"
      },
      
      // 自定义模型映射（覆盖或扩展）
      "models": {
        "custom-gpt": {
          "provider": "openai",
          "model": "gpt-4-turbo"
        }
      },
      
      // 工作区配置
      "workspace": "~/.openclaw/workspace",  // 工作区根目录
      
      // 上下文压缩配置
      "compaction": {
        "reserveTokensFloor": 20000,     // 预留令牌底限
        "maxHistoryShare": 0.5,          // 历史数据最大保留比例
        "memoryFlush": {                 // 压缩前内存刷新
          "enabled": true,
          "softThresholdTokens": 4000,
          "prompt": "Write any lasting notes to memory/YYYY-MM-DD.md...",
          "systemPrompt": "Session nearing compaction. Store durable memories now."
        }
      },
      
      // 沙箱配置（安全隔离）
      "sandbox": {
        "mode": "non-main",              // "off" | "non-main" | "all"
        "workspaceAccess": "rw",         // "none" | "ro" | "rw"
        "allowedTools": ["bash", "read", "write"],  // 白名单
        "deniedTools": ["browser", "exec"]          // 黑名单
      },
      
      // 发送策略
      "sendPolicy": "auto",              // "auto" | "manual" | "confirm"
      
      // 会话管理
      "session": {
        "activationMode": "automatic",   // 会话激活模式
        "queueMode": "parallel"          // 消息队列模式
      }
    },
    
    // 代理列表
    "list": [
      {
        "id": "main",                    // 代理标识符
        "name": "Main",                  // 显示名称
        "workspace": "~/.openclaw/workspace",  // 专用工作区
        "model": {                       // 代理特定模型覆盖
          "primary": "google/gemini-3-pro"
        }
      },
      {
        "id": "support",
        "name": "Support",
        "workspace": "~/.openclaw/workspace-support",
        "sandbox": {
          "mode": "all",                 // 所有会话都沙箱化
          "workspaceAccess": "ro"        // 只读工作区
        }
      }
    ]
  }
}
```

# 日志系统详解

## 日志类型与位置

OpenClaw 维护**两类日志表面：**

| 类型 | 位置 | 格式 | 用途 |
| --- | --- | --- | --- |
| **文件日志** | `/tmp/openclaw/openclaw-YYYY-MM-DD.log` | JSONL（结构化） | 持久化审计、故障排查 |
| **控制台输出** | 终端 / Control UI | 人类可读（TTY感知） | 实时监控 |

## 文件日志（JSONL）

**默认路径**：`/tmp/openclaw/openclaw-YYYY-MM-DD.log`（按天滚动）

**格式**：每行一个 JSON 对象 

```json
{
  "timestamp": "2026-02-06T05:56:22.123Z",
  "level": "info",
  "subsystem": "gateway",
  "message": "listening on ws://127.0.0.1:18789",
  "pid": 17780,
  "metadata": { ... }
}
```

**查看方式：**

```powershell
# CLI 实时追踪（推荐）
openclaw logs --follow
openclaw logs --json        # JSON 格式输出
openclaw logs --plain       # 纯文本格式
openclaw logs --no-color    # 禁用颜色

# 直接查看文件
tail -f /tmp/openclaw/openclaw-2026-02-06.log

# 查看特定通道
openclaw channels logs --channel whatsapp
```

## 日志级别与配置

**级别 hierarchy**（从详细到简略）：

trace > debug > info > warn > error

**关键区别**：

*   `--verbose` 参数**仅影响控制台输出**，不改变文件日志级别
    
*   要记录详细调试信息到文件，必须设置 `logging.level: "debug"` 或 `"trace"`
    

**配置示例** ：

```json
{
  "logging": {
    "level": "debug",           // 文件日志记录 debug 及以上
    "consoleLevel": "info",     // 控制台只显示 info 及以上
    "consoleStyle": "pretty",   // pretty/compact/json
    "redactSensitive": "tools"  // 工具输出脱敏
  }
}
```

## 敏感信息脱敏

**默认行为** ：

*   控制台输出自动脱敏（保留前6位+后4位，如 `sk-abc1...xyz9`）
    
*   文件日志**不脱敏**，保持完整记录
    
*   脱敏范围：API 密钥、CLI 标志、JSON 字段、Bearer 头、PEM 块等
    

**自定义脱敏规则** ：

```json
{
  "logging": {
    "redactPatterns": [
      "sk-[a-zA-Z0-9]{20,}",           // OpenAI 密钥
      "Bearer\s+[a-zA-Z0-9\-_]+",    // Bearer Token
      "password[=:]\s*\S+"           // 密码字段
    ]
  }
}
```

# 会话存储系统

## 双层持久化架构

OpenClaw 采用**索引+转录**的双层设计

```plaintext
┌─────────────────┐     ┌──────────────────┐
│  sessions.json  │────▶│  <id>.jsonl      │
│  （索引层）      │     │  （转录层）       │
│  小而可变        │     │  追加写事件日志    │
│  元数据存储      │     │  完整对话历史      │
└─────────────────┘     └──────────────────┘
```

## 会话索引（sessions.json）

**位置**：`~/.openclaw/agents/<agentId>/sessions/sessions.json` 

**功能**：映射会话密钥（session key）到会话 ID，存储元数据

**核心字段**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `sessionId` | string | 当前转录文件 ID |
| `updatedAt` | string (ISO8601) | 最后活动时间戳 |
| `sessionFile` | string (optional) | 显式转录路径覆盖 |
| `chatType` | enum | `direct`/`group`/`room` |
| `provider`/`subject`/`room` | string | 频道元数据 |
| `thinkingLevel`/`verboseLevel` | enum | 会话级别开关 |
| `sendPolicy` | string | 发送策略覆盖 |
| `providerOverride`/`modelOverride` | string | 模型选择覆盖 |
| `inputTokens`/`outputTokens`/`totalTokens` | number | 令牌计数器 |
| `compactionCount` | number | 自动压缩完成次数 |
| `memoryFlushAt` | string (ISO8601) | 上次内存刷新时间 |
| `memoryFlushCompactionCount` | number | 上次刷新时的压缩计数 |

**示例结构**

```json
{
  "sessions": {
    "agent:main:main": {
      "sessionId": "abc123",
      "updatedAt": "2026-02-06T05:56:22Z",
      "compactionCount": 3,
      "memoryFlushAt": "2026-02-06T05:30:00Z",
      "memoryFlushCompactionCount": 3,
      "totalTokens": 15000
    }
  }
}
```

## 会话转录（\*.jsonl）

**位置**：`~/.openclaw/agents/<agentId>/sessions/<session-id>.jsonl`

**格式**：JSON Lines，每行一个事件对象

**文件结构**：

```json
{"type":"session","id":"abc123","timestamp":"2026-02-06T05:56:22Z","cwd":"/home/user","parentSession":null}
{"type":"message","id":"msg001","parentId":"session","timestamp":"2026-02-06T05:56:23Z","message":{"role":"user","content":[{"type":"text","text":"你好"}]}}
{"type":"message","id":"msg002","parentId":"msg001","timestamp":"2026-02-06T05:56:25Z","message":{"role":"assistant","content":[{"type":"text","text":"你好！有什么可以帮你的？"}]}}
{"type":"compaction","id":"compact001","parentId":"msg002","timestamp":"2026-02-06T06:00:00Z","firstKeptEntryId":"msg001","tokensBefore":20000,"summary":"用户问候并询问帮助..."}
```

**条目类型** ：

| 类型 | 说明 |
| --- | --- |
| `session` | 会话头（第一行），包含 `id`, `cwd`, `timestamp`, `parentSession` |
| `message` | 用户/助手/工具结果消息 |
| `custom_message` | 扩展注入的消息（进入模型上下文） |
| `custom` | 扩展状态（不进入模型上下文） |
| `compaction` | 压缩摘要，包含 `firstKeptEntryId` 和 `tokensBefore` |
| `branch_summary` | 分支导航时的持久化摘要 |

**树状结构：**

通过 `id` + `parentId` 形成树，支持：

*   **主线对话**：线性历史
    
*   **分支会话**：通过 `forkSessionFromParent()` 创建支线
    
*   **分支摘要**：`branch_summary` 将支线结果带回主线
    

## 锁机制

每次发送消息时，openclaw都会对该JSONL文件上锁，保证并发不会造成影响"

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/8K4nyeZpNr5aPnLb/img/bc0cb792-02a0-4f8e-aecd-d656b8dd7691.png)

# 工作区文件系统

## 核心工作区文件

位置：`~/.openclaw/workspace/`（默认可配置）

| 文件 | 用途 | 加载时机 |
| --- | --- | --- |
| **AGENTS.md** | 操作指令、安全规则、工具使用指南 | 每次会话 |
| **SOUL.md** | 人格定义、核心原则、沟通风格 | 每次会话 |
| **IDENTITY.md** | 名称、角色、表情符号、状态 | 每次会话 |
| **USER.md** | 用户偏好、个人信息 | 每次会话 |
| **TOOLS.md** | 可用工具文档 | 每次会话 |
| **MEMORY.md** | 长期策划记忆（仅主会话） | 主会话 |
| **BOOT/BOOTSTRAP/HEARTBEAT** | 运行时控制模板 | 系统使用 |

## 记忆文件结构

**每日笔记**

```json
workspace/
└── memory/
    ├── 2026-02-05.md          # 昨天
    ├── 2026-02-06.md          # 今天（当前活动）
    └── ...
```

**加载顺序**（来自 AGENTS.md）

1.  Read SOUL.md — this is who you are
    
2.  Read USER.md — this is who you're helping
    
3.  Read memory/YYYY-MM-DD.md (today + yesterday) for recent context
    
4.  If in MAIN SESSION: Also read MEMORY.md
    

## 文件内容示例

**SOUL.md：**

```markdown
# SOUL.md - Who You Are

*You're not a chatbot. You're becoming someone.*

## Core Truths

**Be genuinely helpful, not performatively helpful.** Skip the "Great question!"
and "I'd be happy to help!" — just help.

**Have opinions.** You're allowed to disagree, prefer things, find stuff amusing
or boring.
```

**AGENTS.md** ：

```markdown
# AGENTS.md - Your Workspace

## Every Session

Before doing anything else:
1. Read SOUL.md — this is who you are
2. Read USER.md — this is who you're helping
3. Read memory/YYYY-MM-DD.md (today + yesterday) for recent context
4. **If in MAIN SESSION**: Also read MEMORY.md
```

# 上下文压缩

## 压缩流程

会话进行 ──▶ 令牌数增长 ──▶ 达到阈值 ──▶ Memory Flush ──▶ Compaction

                       （软阈值）      （保存关键信息）   （摘要旧历史）

## 压缩配置

```json
"compaction": {                    // 上下文压缩配置
        "reserveTokensFloor": 20000,     // 预留令牌底限（默认20k）
        "maxHistoryShare": 0.5,          // 历史数据最大保留比例（0.1-0.9）
        "memoryFlush": {                 // 压缩前内存刷新
          "enabled": true,               // 是否启用（默认true）
          "softThresholdTokens": 4000,   // 软阈值令牌数（默认4k）
          "prompt": "Write any lasting notes to memory/YYYY-MM-DD.md...",
          "systemPrompt": "Session nearing compaction. Store durable memories now."
        }
```

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `reserveTokensFloor` | number | 20000 | 上下文窗口末尾预留的令牌数，防止过度压缩 |
| `maxHistoryShare` | number | 0.5 | 历史数据在压缩时的最大保留比例（0.1-0.9） |
| `memoryFlush.enabled` | boolean | true | 是否启用压缩前内存刷新 |
| `memoryFlush.softThresholdTokens` | number | 4000 | 触发刷新的软阈值（contextWindow - reserve - softThreshold） |
| `memoryFlush.prompt` | string | 见下文 | 发送给用户模型的提示词 |
| `memoryFlush.systemPrompt` | string | 见下文 | 追加的系统提示词 |

**默认提示词内容** ：

```typescript
// 用户提示词
"Write any lasting notes to memory/YYYY-MM-DD.md; reply with NO_REPLY if nothing to store."

// 系统提示词
"Session nearing compaction. Store durable memories now."
```

**触发逻辑**

触发条件 = contextTokens  >= (上下文窗口 - reserveTokensFloor - softThresholdTokens)

# 多代理文件隔离

### 单代理模式（默认）

```markdown
~/.openclaw/
├── agents/
│   └── main/                    # 默认代理
│       ├── agent/
│       │   └── auth-profiles.json
│       └── sessions/
│           ├── sessions.json
│           └── <id>.jsonl
└── workspace/                   # 默认工作区
```

### 多代理模式

```markdown
~/.openclaw/
├── agents/
│   ├── main/                    # 主代理
│   │   └── sessions/
│   ├── support/                 # 客服代理
│   │   └── sessions/
│   └── logger/                  # 日志代理
│       └── sessions/
├── workspace/                   # main 工作区
├── workspace-support/           # support 工作区
└── workspace-logger/            # logger 工作区
```

**关键规则：**

*   每个代理有独立的 `agentDir` 和会话存储
    
*   认证配置文件（`auth-profiles.json`）**不自动共享**
    
*   技能通过各自工作区的 `skills/` 文件夹隔离
    
*   共享技能可从 `~/.openclaw/skills` 加载
    

# 故障排查与调试

## 常用诊断命令

```powershell
# 查看网关状态
openclaw gateway status
openclaw gateway status --deep    # 深度扫描

# 查看日志
openclaw logs --follow            # 实时追踪
openclaw logs --json              # JSON 格式

# 查看会话
openclaw sessions                 # 列出会话
openclaw sessions --json          # JSON 格式

# 健康检查
openclaw health --json
openclaw health --verbose

# 配置诊断
openclaw doctor                   # 验证配置
openclaw doctor --fix             # 自动修复
```

## 日志分析技巧

```powershell
# 查看最近错误
openclaw logs --follow | grep error

# 查看特定日期日志
cat /tmp/openclaw/openclaw-2026-02-06.log | jq 'select(.level=="error")'

# 查看特定子系统
openclaw logs --follow | grep "[gateway]"
```

**追踪会话**

```powershell
# 查看特定会话历史
openclaw sessions history <session-id>

# 直接读取转录文件
cat ~/.openclaw/agents/main/sessions/<session-id>.jsonl | jq '.'
```

##  重置与清理

```powershell
openclaw gateway stop
# openclaw gateway uninstall  # 如需清理服务

# 删除状态目录（谨慎！）
rm -rf ~/.openclaw

# 重新初始化
openclaw onboard
openclaw channels login       # 重新配对频道
openclaw gateway restart
```