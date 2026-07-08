# MCPorter

### 介绍：

这是一个管理和调用 MCP 服务器的工具，支持 HTTP 和 stdio 两种连接方式。

### 功能：

| 功能 | 说明 |
| --- | --- |
| **服务器管理** | 列出、配置、认证 MCP 服务器 |
| **工具调用** | 直接调用 MCP 服务器的工具 |
| **临时服务器** | 快速启动 ad-hoc MCP 服务器 |
| **代码生成** | 生成 CLI 工具和 TypeScript 类型 |
| **守护进程** | 后台运行 MCP 服务 |

### skill.md：

```markdown
---
name: mcporter
description: Use the mcporter CLI to list, configure, auth, and call MCP servers/tools directly (HTTP or stdio), including ad-hoc servers, config edits, and CLI/type generation.
homepage: http://mcporter.dev
metadata: {"clawdbot":{"emoji":"📦","requires":{"bins":["mcporter"]},"install":[{"id":"node","kind":"node","package":"mcporter","bins":["mcporter"],"label":"Install mcporter (node)"}]}}
---

# mcporter

Use `mcporter` to work with MCP servers directly.

Quick start
- `mcporter list`
- `mcporter list <server> --schema`
- `mcporter call <server.tool> key=value`

Call tools
- Selector: `mcporter call linear.list_issues team=ENG limit:5`
- Function syntax: `mcporter call "linear.create_issue(title: \"Bug\")"`
- Full URL: `mcporter call https://api.example.com/mcp.fetch url:https://example.com`
- Stdio: `mcporter call --stdio "bun run ./server.ts" scrape url=https://example.com`
- JSON payload: `mcporter call <server.tool> --args '{"limit":5}'`

Auth + config
- OAuth: `mcporter auth <server | url> [--reset]`
- Config: `mcporter config list|get|add|remove|import|login|logout`

Daemon
- `mcporter daemon start|status|stop|restart`

Codegen
- CLI: `mcporter generate-cli --server <name>` or `--command <url>`
- Inspect: `mcporter inspect-cli <path> [--json]`
- TS: `mcporter emit-ts <server> --mode client|types`

Notes
- Config default: `./config/mcporter.json` (override with `--config`).
- Prefer `--output json` for machine-readable results.

```

### 使用（Github）：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/0a86dad0-902f-4c2c-8250-e44fc1d9bd0b.png)

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/23a8d16b-2d6c-4f21-919b-5a14417935c4.png)

可以通过 MCP 工具：

| 功能 | 示例 |
| --- | --- |
| 📦 仓库管理 | 浏览文件、创建分支、提交代码 |
| 🐛 Issues | 创建/编辑/搜索 Issues |
| 🔀 Pull Requests | 创建、审查、合并 PR |
| ⚙️ Actions | 查看工作流、触发运行 |
| 🔍 搜索 | 搜索代码和仓库 |
| 👤 用户 | 获取个人信息、通知 |

### 文件：

附件：《mcporter.zip》（见原钉钉文档，未包含在本仓库）