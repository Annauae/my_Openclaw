# Openclaw Browser

### 介绍：

使用 OpenClaw 内置的隔离浏览器进行网页自动化操作。基于 Chrome DevTools Protocol (CDP)。

### 创建：

使用skill-creator技能创建：

附件：《openclaw-browser技能创建.mp4》（见原钉钉文档，未包含在本仓库）

### 使用：

#### 使用该技能让openclaw帮我创建/登录kimi

会话：_“到kimi帮我注册个账号”_

执行结果：成功在浏览器登录到kimi

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/4EZlweZ4K0K1BqxA/img/8c478209-19da-4498-96fe-9aa29857d436.png)

#### 执行过程：

1.  openclaw阅读skill.md，得到所有可执行的命令
    
2.  根据需求使用命令控制浏览器
    

由下视频可见，openclaw能实现对浏览器的控制，但出现问题：openclaw尝试点击某个部件，但未得到理想效果

附件：《browser使用-1.mp4》（见原钉钉文档，未包含在本仓库）

由下视频可见，问题出现在openclaw能识别到所有的组件，但由于页面并非最大化，部分部件被省略，openclaw无法对其进行操作

解决方案：**必须要将隔离浏览器最大化**，随后openclaw能正常使用。

附件：《browser使用-2.mp4》（见原钉钉文档，未包含在本仓库）

#### 让openclaw登录公司账号：

附件：《浏览器控制 (2).mp4》（见原钉钉文档，未包含在本仓库）

### 文件分析：

```plaintext
~/.openclaw/workspace/skills/agent-browser/
├── SKILL.md              # 主技能文档 (10KB)
├── CONTRIBUTING.md       # 贡献指南
└── _meta.json           # 元信息
```

#### skill.md：

```markdown
---
name: openclaw-browser
description: 使用 OpenClaw 内置隔离浏览器进行自动化操作。基于 Chrome DevTools Protocol (CDP)，无需安装额外浏览器。每次操作前后都应进行 snapshot 获取页面元素。
allowed-tools: browser
---

# OpenClaw Browser 技能

使用 OpenClaw 内置的**隔离浏览器**进行网页自动化操作。基于 Chrome DevTools Protocol (CDP)。

> ⚠️ **重要**：OpenClaw 官方文档：https://docs.openclaw.ai/zh-CN/tools/browser

## 核心参数

| 参数 | 说明 |
|------|------|
| `profile` | 浏览器配置：`openclaw` = 隔离浏览器（推荐），`chrome` = 扩展中继 |
| `targetId` | 标签页 ID，从 `open` 或 `tabs` 返回 |
| `action` | 操作类型：status/start/stop/tabs/open/snapshot/screenshot/act/navigate 等 |

## 隔离浏览器配置

```json
// 推荐配置 (openclaw.json)
{
  "browser": {
    "defaultProfile": "openclaw",
    "enabled": true
  }
}
```

## 核心工作流程

```
1. browser action=open → 获取 targetId
2. browser action=snapshot → 获取元素 ref (如 e36, e72)
3. browser action=act → 执行操作 (click/type/hover 等)
4. browser action=snapshot → 确认结果
```

## 常用命令

### 1. 浏览器状态与启动

```json
// 查看状态
{ "action": "status", "profile": "openclaw" }

// 启动浏览器
{ "action": "start", "profile": "openclaw" }

// 停止浏览器
{ "action": "stop", "profile": "openclaw" }

// 查看标签页
{ "action": "tabs", "profile": "openclaw" }
```

### 2. 打开网页

```json
// 打开 URL（返回 targetId）
{
  "action": "open",
  "profile": "openclaw",
  "targetUrl": "https://www.baidu.com"
}

// 导航到 URL（当前标签页）
{
  "action": "navigate",
  "targetId": "xxx",
  "targetUrl": "https://example.com"
}
```

### 3. 快照获取元素（最关键！）

```json
// 获取页面快照（包含 ref 元素）
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "xxx"
}

// 交互式快照（更紧凑）
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "xxx",
  "interactive": true
}

// 紧凑模式
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "xxx",
  "compact": true
}

// ARIA 格式快照
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "xxx",
  "snapshotFormat": "aria"
}

// 带标签的截图（返回 MEDIA: 路径）
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "xxx",
  "labels": true
}
```

**快照返回的元素 ref**：
- 角色 ref：如 `ref=e36`（搜索框）、`ref=e72`（搜索按钮）
- 用于 act 操作的元素定位

### 4. 交互操作（act）

```json
// 点击元素
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "click",
    "ref": "e72"
  }
}

// 输入文字
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "type",
    "ref": "e36",
    "text": "OpenClaw"
  }
}

// 填表（替换内容）
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "fill",
    "ref": "e36",
    "text": "hello"
  }
}

// 按键
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "press",
    "key": "Enter"
  }
}

// 悬停
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "hover",
    "ref": "e36"
  }
}

// 拖动
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "drag",
    "startRef": "e1",
    "endRef": "e2"
  }
}

// 选择
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "select",
    "ref": "e1",
    "values": ["OptionA", "OptionB"]
  }
}

// 等待元素
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "wait",
    "ref": "e36"
  }
}

// 等待加载
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "wait",
    "load": "networkidle"
  }
}
```

### 5. 等待操作

```json
// 等待元素/选择器
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "wait",
    "ref": "e36"
  }
}

// 等待 URL 变化
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "wait",
    "url": "**/dash"
  }
}

// 等待 JS 条件
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "wait",
    "fn": "window.ready===true"
  }
}
```

### 6. 截图

```json
// 截图
{
  "action": "screenshot",
  "profile": "openclaw",
  "targetId": "xxx"
}

// 完整页面截图
{
  "action": "screenshot",
  "profile": "openclaw",
  "targetId": "xxx",
  "fullPage": true
}

// 元素截图
{
  "action": "screenshot",
  "profile": "openclaw",
  "targetId": "xxx",
  "ref": "e36"
}
```

### 7. 标签页管理

```json
// 关闭标签页
{
  "action": "close",
  "targetId": "xxx"
}

// 聚焦标签页
{
  "action": "focus",
  "targetId": "xxx"
}
```

### 8. 执行 JavaScript

```json
// 执行 JS
{
  "action": "eval",
  "profile": "openclaw",
  "targetId": "xxx",
  "javaScript": "document.title"
}

// 高亮元素（调试用）
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": {
    "kind": "evaluate",
    "fn": "(el) => el.textContent",
    "ref": "e36"
  }
}
```

### 9. 状态管理

```json
// 获取 cookies
{ "action": "cookies", "profile": "openclaw", "targetId": "xxx" }

// 设置 cookie
{
  "action": "cookies",
  "profile": "openclaw",
  "targetId": "xxx",
  "name": "session",
  "value": "abc123",
  "url": "https://example.com"
}

// 清除 cookies
{ "action": "cookies", "profile": "openclaw", "targetId": "xxx", "clear": true }

// 离线模式
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "set", "offline": true }
}

// 设置请求头
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "set", "headers": {"X-Debug": "1"} }
}

// 设置地理位置
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "set", "geo": { "latitude": 37.7749, "longitude": -122.4194 } }
}

// 设置 User-Agent 设备
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "set", "device": "iPhone 14" }
}
```

## 完整工作流程示例

### 示例：百度搜索

```json
// 步骤 1：打开百度
{
  "action": "open",
  "profile": "openclaw",
  "targetUrl": "https://www.baidu.com"
}
// 返回: { "targetId": "D5082EBFDC64D7778F5B472307900445", ... }

// 步骤 2：获取快照，找到搜索框和按钮
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "D5082EBFDC64D7778F5B472307900445"
}
// 返回元素：ref=e36（搜索框）, ref=e72（百度一下按钮）

// 步骤 3：输入搜索内容
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "D5082EBFDC64D7778F5B472307900445",
  "request": {
    "kind": "type",
    "ref": "e36",
    "text": "OpenClaw"
  }
}

// 步骤 4：点击搜索按钮
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "D5082EBFDC64D7778F5B472307900445",
  "request": {
    "kind": "click",
    "ref": "e72"
  }
}

// 步骤 5：等待加载后获取新快照
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "D5082EBFDC64D7778F5B472307900445"
}
```

### 示例：填写表单并提交

```json
// 1. 打开表单页面
{
  "action": "open",
  "profile": "openclaw",
  "targetUrl": "https://example.com/login"
}

// 2. 获取表单元素
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "xxx"
}
// 假设返回: ref=e1（用户名）, ref=e2（密码）, ref=e5（登录按钮）

// 3. 填写表单
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "fill", "ref": "e1", "text": "myuser" }
}
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "fill", "ref": "e2", "text": "mypassword" }
}

// 4. 点击登录
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "click", "ref": "e5" }
}

// 5. 等待跳转
{
  "action": "act",
  "profile": "openclaw",
  "targetId": "xxx",
  "request": { "kind": "wait", "url": "**/dashboard" }
}

// 6. 获取新页面快照
{
  "action": "snapshot",
  "profile": "openclaw",
  "targetId": "xxx"
}
```

## 重要规则

1. ✅ **始终先 snapshot**：每次打开页面后，立即执行 snapshot 获取可交互元素
2. ✅ **使用 ref 操作**：使用 snapshot 返回的元素引用（如 `ref=e36`）进行操作
3. ✅ **页面变更后重新 snapshot**：点击按钮跳转、弹出对话框等，必须重新执行 snapshot
4. ✅ **使用 profile=openclaw**：启动 OpenClaw 隔离浏览器（推荐）
5. ✅ **保存 targetId**：每次打开或导航后，保存返回的 `targetId` 用于后续操作
6. ✅ **act 使用 request 参数**：操作通过 `request` 对象指定 `kind`, `ref`, `text` 等

## 错误处理

遇到错误时：
1. 检查浏览器状态：`{ "action": "status", "profile": "openclaw" }`
2. 如未运行，启动：`{ "action": "start", "profile": "openclaw" }`
3. 检查 targetId 是否正确
4. 重新执行 snapshot 获取最新元素
5. 使用 highlight 高亮元素调试：`{ "action": "act", "request": { "kind": "highlight", "ref": "e36" } }`

## CLI 参考（可选）

如果需要直接使用 CLI：

```bash
# 启动
openclaw browser --browser-profile openclaw start

# 打开页面
openclaw browser --browser-profile openclaw open https://example.com

# 快照
openclaw browser --browser-profile openclaw snapshot

# 点击
openclaw browser --browser-profile openclaw click e72

# 输入
openclaw browser --browser-profile openclaw type e36 "hello"
```

```

##### 元数据与简介 (Metadata & Intro)

*   核心机制 ： Snapshot 驱动 。文档开篇即强调“每次操作前后都应进行 snapshot 获取页面元素”，这是使用此技能的根本原则。
    
*   权限 ：申请了 browser 工具权限。
    

##### 核心参数 (Core Parameters)

文档定义了三个控制浏览器行为的关键参数：

*   profile ：浏览器配置文件。强烈推荐使用 "openclaw" （内置隔离环境），但也支持 "chrome" （用于扩展中继模式）。
    
*   targetId ： 标签页 ID 。这是后续所有操作的“句柄”，必须从 open 或 tabs 命令中获取并全程维护。
    
*   action ：操作指令。涵盖了从启动 ( start ) 到交互 ( act ) 再到截图 ( screenshot ) 的所有动作。
    

##### 隔离浏览器配置 (Configuration)

*   推荐在 openclaw.json 中启用隔离浏览器并设置默认 profile 为 openclaw 。这确保了环境的一致性和隔离性。
    

##### 核心工作流程 (Core Workflow)

文档概括了自动化的标准循环：

1.  Open ：打开网页 -> 获得 targetId 。
    
2.  Snapshot ：分析页面 -> 获得元素引用 (如 ref=e36 )。
    
3.  Act ：操作元素 -> 使用 ref 进行点击/输入。
    
4.  Snapshot ：确认结果 -> 再次快照以验证操作后的状态。
    

##### 常用命令详解 (Common Commands)

文档按功能模块详细列出了 9 类操作：  5.1 浏览器状态与启动

5.2 打开网页

5.3 快照获取元素 (关键！)

5.4 交互操作 (act)

5.5 等待操作 专门用于处理异步加载，确保操作稳定性： 

5.6 截图

5.7 标签页管理

5.8 执行 JavaScript

5.9 状态管理

##### 完整工作流程示例

文档提供了两个典型场景的“剧本”：

1.  百度搜索 ：演示了 Open -> Snapshot -> Type -> Click -> Snapshot 的标准链条。
    
2.  表单提交 ：演示了多字段填充 ( fill ) 和页面跳转等待 ( wait url ) 的处理。
    

##### 重要规则 (Important Rules)

文档总结了 6 条铁律，这是 AI 执行任务成功的保障：

1.  始终先 snapshot ：不要盲操作。
    
2.  使用 ref ：不要自己发明选择器。
    
3.  变更后重拍 ：页面变了，旧 ref 就失效了，必须重新 snapshot。
    
4.  Profile 设置 ：认准 openclaw 。
    
5.  维护 targetId ：不要弄丢了操作句柄。
    
6.  规范 Act 参数 ：正确构造 request 对象。
    

##### 错误处理

提供了标准的故障排查流程：检查状态 -> 确认 ID -> 重新快照 -> 使用高亮调试 ( highlight )。

##### CLI 参考

最后简要展示了如何在命令行直接调用这些功能，方便开发者进行手动测试和验证。

### 文件：

附件：《openclaw-browser.zip》（见原钉钉文档，未包含在本仓库）