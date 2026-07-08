# ClawdTalk

# 介绍：

ClawdTalk 使 OpenClaw 能够接听和拨打电话，将任何手机变成连接您 AI 助手的入口。

# 使用：

下载：

```markdown
#bash
clawdhub install clawdtalk-client --registry https://clawhub.ai
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/d8b52444-af5c-4011-8ae2-1347c84b8a1e.png)

使用：

进入clawdtalk官网：[https://clawdtalk.com/](https://clawdtalk.com/)

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/f1c6079c-0a78-4f59-bcb5-4efc1c8545a4.png)

点击 connect your clawdbot 

填写邮箱，在邮箱内查看邮件打开链接

根据提示输入电话号码并填写验证码

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/ff305d39-c0cf-4f9f-9777-7e60f7876e22.png)

根据提示输入自定义PIN

生成APIkey并在会话发给openclaw，因为我之前有配置过APIkey，因此下图显示的是更新而非添加。

![bd8d04dc-e735-4209-b2f5-ae3c3ce3304c.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/d6577cdc-3a8e-47bd-8d62-4bd9e1109ae4.png)

随后回到官网测试连接，连接成功：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/696823d2-8464-4f81-b161-d2a6afd999e1.png)

该技能电话和短信均不能使用国内手机，因此无法测试是否有效

# 文件分析：

```plaintext
~/.openclaw/workspace/skills/clawdtalk-client/
├── SKILL.md              # 主技能文档 (35KB)
├── README.md             # 使用说明
├── setup.sh              # 初始化脚本 (13KB)
├── status.sh             # 状态检查
├── update.sh             # 更新脚本
├── uninstall.sh          # 卸载脚本
├── package.json          # NPM 配置
├── skill-config.json     # 技能配置
├── skill-config-sample.md # 配置模板
├── _meta.json            # 元信息
│
├── scripts/              # 核心脚本
│   ├── connect.sh       # 连接服务
│   ├── call.sh         # 拨打电话
│   ├── sms.sh          # 发送短信
│   ├── approval.sh     # 审批/通过
│   ├── ws-client.js    # WebSocket 客户端 (40KB)
│   └── telnyx_api.py   # Telnyx API (37KB)
│
├── .github/             # GitHub 相关
├── node_modules/        # 依赖
└── .connect.log        # 连接日志
```

## setup.sh：

```markdown
#!/bin/bash
#
# ClawdTalk - Setup Script (v1.1)
#
# Interactive setup for voice calling integration.
# Asks for API key, auto-detects names, and configures the gateway.
# Uses jq for all JSON manipulation (no python3 dependency).
#
# Usage: ./setup.sh
#
# Env vars: none directly
# Endpoints: none
# Reads: ~/.openclaw/openclaw.json, ~/.clawdbot/clawdbot.json, USER.md, IDENTITY.md
# Writes: skill-config.json, gateway config

set -e

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CONFIG_FILE="$SCRIPT_DIR/skill-config.json"

echo ""
echo "📞 ClawdTalk Setup"
echo "==================="
echo ""
echo "This will set up voice calling for your Clawdbot/OpenClaw instance."
echo ""

# Check for required tools
echo "📋 Checking requirements..."
for tool in node jq; do
    if ! command -v "$tool" &> /dev/null; then
        echo "❌ Required tool '$tool' is not installed."
        exit 1
    fi
done
echo "   ✓ All required tools found"

# Check if already configured
if [ -f "$CONFIG_FILE" ]; then
    echo ""
    echo "⚠️  Configuration already exists!"
    echo ""
    echo "Current config: $CONFIG_FILE"
    echo ""
    read -p "Do you want to reconfigure? (y/N): " reconfigure
    if [[ ! "$reconfigure" =~ ^[Yy]$ ]]; then
        echo ""
        echo "Setup cancelled. Run './status.sh' to see current configuration."
        exit 0
    fi
    echo ""
fi

# Ask for API key
echo "🔑 API Key"
echo "==========="
echo ""
echo "You need an API key from ClawdTalk."
echo ""
echo "  1. Go to https://clawdtalk.com and sign in with Google"
echo "  2. Set up your phone number in Settings"
echo "  3. Generate an API key from the Dashboard"
echo ""
read -s -p "Enter your API key (or press Enter to skip for now): " api_key
echo ""

if [ -n "$api_key" ]; then
    echo "   ✓ API key saved"
else
    echo "   ⚠️  No API key entered — you can add it to skill-config.json later"
fi

# Auto-detect gateway config (support both clawdbot and openclaw)
echo ""
echo "🔧 Configuring voice agent..."

GATEWAY_CONFIG=""
CLI_NAME=""

if [ -f "${HOME}/.clawdbot/clawdbot.json" ]; then
    GATEWAY_CONFIG="${HOME}/.clawdbot/clawdbot.json"
    CLI_NAME="clawdbot"
elif [ -f "${HOME}/.openclaw/openclaw.json" ]; then
    GATEWAY_CONFIG="${HOME}/.openclaw/openclaw.json"
    CLI_NAME="openclaw"
fi

# Auto-detect CLI name
if [ -z "$CLI_NAME" ]; then
    if command -v clawdbot &> /dev/null; then
        CLI_NAME="clawdbot"
    elif command -v openclaw &> /dev/null; then
        CLI_NAME="openclaw"
    else
        CLI_NAME="clawdbot"
    fi
fi

voice_agent_added=false
main_agent_workspace=""

if [ -n "$GATEWAY_CONFIG" ] && [ -f "$GATEWAY_CONFIG" ]; then
    # Check if voice agent already exists (using jq)
    has_voice=$(jq -r '[.agents.list[]? | select(.id == "voice")] | length > 0' "$GATEWAY_CONFIG" 2>/dev/null || echo "false")

    # Read the main agent's name and workspace using jq
    main_agent_name=$(jq -r '(.agents.list[]? | select(.default == true or .id == "main") | .name) // "Assistant"' "$GATEWAY_CONFIG" 2>/dev/null || echo "Assistant")
    main_agent_workspace=$(jq -r '(.agents.list[]? | select(.default == true or .id == "main") | .workspace) // .agents.defaults.workspace // "/home/node/clawd"' "$GATEWAY_CONFIG" 2>/dev/null || echo "/home/node/clawd")

    # Extract gateway connection details for skill-config.json (so ws-client doesn't need to read gateway config at runtime)
    gateway_port=$(jq -r '.gateway.port // 18789' "$GATEWAY_CONFIG" 2>/dev/null || echo "18789")
    gateway_token=$(jq -r '.gateway.auth.token // ""' "$GATEWAY_CONFIG" 2>/dev/null || echo "")
    gateway_url="http://127.0.0.1:${gateway_port}"
    main_agent_id=$(jq -r '(.agents.list[]? | select(.default == true) | .id) // (.agents.list[0]?.id) // "main"' "$GATEWAY_CONFIG" 2>/dev/null || echo "main")

    if [ "$has_voice" = "true" ]; then
        echo "   ✓ Voice agent already configured in gateway"
        voice_agent_added=true
    else
        # Build the voice agent object (no systemPrompt — injected by ws-client via messages)
        voice_agent=$(jq -n \
            --arg name "${main_agent_name} Voice" \
            --arg workspace "$main_agent_workspace" \
            '{
                id: "voice",
                name: $name,
                workspace: $workspace
            }')

        # Add voice agent to agents.list
        tmp_config=$(mktemp)
        if jq --argjson agent "$voice_agent" '
            .agents.list = (.agents.list // []) + [$agent]
        ' "$GATEWAY_CONFIG" > "$tmp_config" 2>/dev/null; then
            mv "$tmp_config" "$GATEWAY_CONFIG"
            echo "   ✓ Added '${main_agent_name} Voice' agent to gateway config"
            voice_agent_added=true

            # Tell user to restart gateway (skill shouldn't restart the gateway itself)
            echo "   ⚠️  Run '$CLI_NAME gateway restart' to apply the new agent config"
        else
            rm -f "$tmp_config"
            echo "   ⚠️  Could not auto-configure — see manual steps below"
        fi
    fi
else
    echo "   ⚠️  Gateway config not found — see manual steps below"
    echo "   Checked: ~/.clawdbot/clawdbot.json and ~/.openclaw/openclaw.json"
fi

# Install Node dependencies
echo ""
echo "📦 Installing dependencies..."
if [ -f "$SCRIPT_DIR/package.json" ]; then
    (cd "$SCRIPT_DIR" && npm install --production 2>/dev/null) && echo "   ✓ Dependencies installed" || echo "   ⚠️  npm install failed — run 'npm install' manually in the skill directory"
else
    echo "   ⚠️  No package.json found"
fi

# Detect user and agent names
echo ""
echo "👤 Setting up names..."

WORKSPACE="${main_agent_workspace:-$HOME/.openclaw/workspace}"
owner_name=""
agent_name=""

# Offer to auto-detect from workspace files (opt-in to address security scanner flag)
auto_detect="y"
if [ -f "$WORKSPACE/USER.md" ] || [ -f "$WORKSPACE/IDENTITY.md" ]; then
    read -p "   Auto-detect names from workspace? (Y/n): " auto_detect
    auto_detect="${auto_detect:-y}"
fi

if [[ "$auto_detect" =~ ^[Yy]$ ]]; then
    # Try to get owner name from USER.md ("What to call them:" or "Name:")
    if [ -f "$WORKSPACE/USER.md" ]; then
        owner_name=$(grep -i "what to call them:" "$WORKSPACE/USER.md" 2>/dev/null | head -1 | sed 's/.*:\s*//' | tr -d '*' | xargs)
        if [ -z "$owner_name" ]; then
            owner_name=$(grep -i "^- \*\*Name:" "$WORKSPACE/USER.md" 2>/dev/null | head -1 | sed 's/.*:\s*//' | tr -d '*' | xargs)
            owner_name=$(echo "$owner_name" | awk '{print $1}')
        fi
    fi

    # Try to get agent name from IDENTITY.md
    if [ -f "$WORKSPACE/IDENTITY.md" ]; then
        agent_name=$(grep -i "^- \*\*Name:" "$WORKSPACE/IDENTITY.md" 2>/dev/null | head -1 | sed 's/.*:\s*//' | tr -d '*' | xargs)
    fi
fi

# If auto-detect didn't find names (or was skipped), ask manually
if [ -z "$owner_name" ]; then
    read -p "   Your name (for greeting): " owner_name
fi
if [ -z "$agent_name" ]; then
    read -p "   Agent name (optional, press Enter to skip): " agent_name
fi

if [ -n "$owner_name" ]; then
    echo "   ✓ Owner name: $owner_name"
fi

if [ -n "$agent_name" ]; then
    echo "   ✓ Agent name: $agent_name"
fi

# Create skill-config.json
echo ""
echo "💾 Creating skill configuration..."

# Build values
if [ -n "$api_key" ]; then
    api_key_json="\"$api_key\""
else
    api_key_json="null"
fi

owner_name_json="null"
agent_name_json="null"
if [ -n "$owner_name" ]; then
    owner_name_json="\"$owner_name\""
fi
if [ -n "$agent_name" ]; then
    agent_name_json="\"$agent_name\""
fi

# Build greeting with name if available
if [ -n "$owner_name" ]; then
    greeting="Hey $owner_name, what's up?"
else
    greeting="Hey, what's up?"
fi

gateway_url_json="null"
gateway_token_json="null"
agent_id_json="null"
if [ -n "$gateway_url" ]; then
    gateway_url_json="\"$gateway_url\""
fi
if [ -n "$gateway_token" ]; then
    gateway_token_json="\"$gateway_token\""
fi
if [ -n "$main_agent_id" ]; then
    agent_id_json="\"$main_agent_id\""
fi

cat > "$CONFIG_FILE" << EOF
{
  "api_key": $api_key_json,
  "server": "https://clawdtalk.com",
  "owner_name": $owner_name_json,
  "agent_name": $agent_name_json,
  "greeting": "$greeting",
  "gateway_url": $gateway_url_json,
  "gateway_token": $gateway_token_json,
  "agent_id": $agent_id_json
}
EOF

echo "   ✓ Configuration saved to: $CONFIG_FILE"
echo "   ⚠️  Note: If you change your gateway token or port later, re-run setup.sh to update."

# Display next steps
echo ""
echo "🎉 Setup Complete!"
echo "=================="
echo ""

if [ -z "$api_key" ]; then
    echo "Next steps:"
    echo ""
    echo "1. Get your API key from https://clawdtalk.com"
    echo "   • Sign in with Google"
    echo "   • Set up your phone number in Settings"
    echo "   • Generate an API key from the Dashboard"
    echo ""
    echo "2. Add it to skill-config.json:"
    echo "   Set the api_key field"
    echo ""
    echo "3. Start the connection:"
    echo "   ./scripts/connect.sh start"
else
    echo "Next steps:"
    echo ""
    echo "1. Make sure your phone number is set up at https://clawdtalk.com → Settings"
    echo ""
    echo "2. Start the connection:"
    echo "   ./scripts/connect.sh start"
fi
echo ""

# Check gateway.tools.allow for sessions_send
echo ""
echo "🔐 Checking gateway tools policy..."
sessions_send_allowed=false
if [ -n "$GATEWAY_CONFIG" ] && [ -f "$GATEWAY_CONFIG" ]; then
    has_allow=$(jq -r '(.gateway.tools.allow // []) | map(select(. == "sessions_send")) | length > 0' "$GATEWAY_CONFIG" 2>/dev/null || echo "false")
    if [ "$has_allow" = "true" ]; then
        echo "   ✓ sessions_send is allowed on the Gateway HTTP tools API"
        sessions_send_allowed=true
    else
        echo ""
        echo "   ⚠️  sessions_send is NOT allowed on the Gateway HTTP tools API"
        echo ""
        echo "   Voice calls route requests to your main agent via sessions_send."
        echo "   OpenClaw blocks this tool over HTTP by default for security."
        echo "   Without it, voice calls connect but the AI can't process any requests —"
        echo "   it hears you, but can't act (all tool calls silently fail with 404)."
        echo ""
        read -p "   Add sessions_send to gateway.tools.allow? (Y/n): " add_allow
        if [[ ! "$add_allow" =~ ^[Nn]$ ]]; then
            tmp_config=$(mktemp)
            if jq '.gateway.tools.allow = ((.gateway.tools.allow // []) + ["sessions_send"] | unique)' "$GATEWAY_CONFIG" > "$tmp_config" 2>/dev/null; then
                mv "$tmp_config" "$GATEWAY_CONFIG"
                echo "   ✓ Added sessions_send to gateway.tools.allow"
                sessions_send_allowed=true
                echo "   ⚠️  Run '$CLI_NAME gateway restart' to apply changes"
            else
                rm -f "$tmp_config"
                echo "   ⚠️  Could not auto-configure — add it manually (see below)"
            fi
        else
            echo "   ⚠️  Skipped — voice call requests won't work until this is added"
        fi
    fi
fi

if [ "$voice_agent_added" = true ]; then
    echo ""
    echo "✅ Voice agent is configured and ready."
else
    echo "⚠️  Voice agent not auto-configured. Add it manually:"
    echo ""
    config_path="~/.clawdbot/clawdbot.json"
    if [ "$CLI_NAME" = "openclaw" ]; then
        config_path="~/.openclaw/openclaw.json"
    fi
    echo "   Edit $config_path and add to agents.list[]:"
    echo '   { "id": "voice", "name": "Voice" }'
    echo ""
    echo "   Also ensure chatCompletions is enabled:"
    echo '   "gateway": { "http": { "endpoints": { "chatCompletions": { "enabled": true } } } }'
    echo ""
    echo "   Then restart: $CLI_NAME gateway restart"
fi

if [ "$sessions_send_allowed" != true ]; then
    echo ""
    echo "⚠️  Gateway tools policy: sessions_send must be allowed for voice calls."
    echo ""
    echo "   Voice calls work by routing your spoken requests to the main agent session"
    echo "   via the Gateway HTTP tools API (/tools/invoke → sessions_send). OpenClaw"
    echo "   blocks sessions_send over HTTP by default as a security measure. Without"
    echo "   this, the AI connects to your call but can't do anything — all requests"
    echo "   silently fail."
    echo ""
    config_path="~/.openclaw/openclaw.json"
    if [ "$CLI_NAME" = "clawdbot" ]; then
        config_path="~/.clawdbot/clawdbot.json"
    fi
    echo "   Add to $config_path:"
    echo '   { "gateway": { "tools": { "allow": ["sessions_send"] } } }'
    echo ""
    echo "   Or via CLI:"
    echo "   $CLI_NAME config patch '{\"gateway\":{\"tools\":{\"allow\":[\"sessions_send\"]}}}'"
fi

echo ""
echo "📋 Voice calls will use your main agent's full context and memory."
echo "   All tools available to your agent work on voice calls too."
echo ""
echo "To check status: ./status.sh"
echo ""

```

setup.sh 的角色： 它是整个技能的 装修队和采购员 。它的任务是检查环境、购买原料（下载依赖）、配置店铺（修改 Gateway 配置）并生成一张营业执照（ skill-config.json ）。

所有的后续文件（ connect.sh 、 ws-client.js ）都依赖它生成的配置文件来运行。

### 初始化与环境检查 (第 1-37 行)

这部分相当于装修队进场前的 工具清点 。

*   功能 :
    
    *   定义脚本所在目录 SCRIPT\_DIR 和配置文件路径 CONFIG\_FILE 。
        
    *   关键检查 (L30-35) : 循环检查系统中是否安装了 node (运行 JS 代码) 和 jq (处理 JSON 数据)。如果没有，脚本直接退出。
        
*   对接关系 :
    
    *   外部系统 : 检查操作系统是否具备运行 ws-client.js 的基础能力。
        

### 检查旧配置 (第 38-52 行)

这部分相当于检查 是否已经装修过 。

*   功能 :
    
    *   检查 skill-config.json 是否已存在。
        
    *   如果存在，询问用户是否要覆盖（重新装修）。如果用户选 No，则直接退出，避免误操作。
        

### 获取 API Key (第 54-71 行)

这部分相当于 办理进货卡 。

*   功能 :
    
    *   提示用户去 clawdtalk.com 获取 API Key。
        
    *   读取用户输入的 Key ( read -s 隐藏输入内容)。
        
    *   如果用户暂时不输入，也允许通过，后续可以手动填入配置文件。
        
*   对接关系 :
    
    *   ClawdTalk Server : 这里输入的 Key 将用于后续 ws-client.js 连接云端服务器时的身份验证。
        

### 自动探测网关配置 (第 73-98 行)

这部分是 寻找房东（OpenClaw/Clawdbot） 。

*   功能 :
    
    *   ClawdTalk Client 需要连接到你本地的 AI 网关。
        
    *   脚本会尝试在 ~/.clawdbot/clawdbot.json 或 ~/.openclaw/openclaw.json 寻找网关配置文件。
        
    *   确定你使用的是 clawdbot 还是 openclaw 命令行工具。
        
*   对接关系 :
    
    *   本地文件系统 : 读取 OpenClaw 的核心配置文件。
        

### 注入 "Voice" 代理 (第 100-149 行) \[核心逻辑\]

这部分是 在房东那里注册一个“电话接线员”工位 。

*   功能 :
    
    *   L107-108 : 从网关配置中读取主智能体（Main Agent）的名字和工作目录。
        
    *   L111-113 : 提取网关的端口（默认 18789）和鉴权 Token。
        
    *   L104 : 检查网关里是否已经有一个 ID 为 voice 的 Agent。
        
    *   L121-128 : 如果没有，构建一个 JSON 对象，创建一个名为 "Voice" 的 Agent，并让它共享主 Agent 的工作目录。
        
    *   L132-135 : 使用 jq 将这个新 Agent 插入到网关配置文件的 agents.list 数组中。
        
*   为什么要这样做？ :
    
    *   当电话进来时， ws-client.js 会通过网关 API 扮演这个 "Voice" Agent。它需要有合法的身份才能在网关里收发消息。
        
*   对接关系 :
    
    *   OpenClaw Gateway : 直接修改了网关的配置文件，增加了 Voice Agent。
        

### 安装 Node 依赖 (第 151-158 行)

这部分是 进货（原材料） 。

*   功能 :
    
    *   进入脚本目录，运行 npm install --production 。
        
    *   这将下载 ws (WebSocket 库) 等 package.json 中定义的依赖包。
        
*   对接关系 :
    
    *   NPM Registry : 下载 ws-client.js 运行所需的库。
        

### 自动探测用户和 AI 名字 (第 160-206 行)

这部分是 阅读员工手册 ，看看该怎么称呼老板。

*   功能 :
    
    *   L170 : 检查工作区是否有 USER.md 或 IDENTITY.md 。
        
    *   L178 : 尝试从 USER.md 中提取用户名字（"What to call them" 或 "Name" 字段）。
        
    *   L187 : 尝试从 IDENTITY.md 中提取 AI 的名字。
        
    *   如果没找到，则提示用户手动输入。
        
*   对接关系 :
    
    *   OpenClaw Memory : 读取 AI 的长期记忆文件，确保电话接通时 AI 知道你是谁。
        

### 生成配置文件 (第 207-262 行) \[产出物\]

这部分是 颁发营业执照 。

*   功能 :
    
    *   将前面收集到的所有信息（API Key, 名字, 网关 URL, Token, Agent ID）组装成一个 JSON 对象。
        
    *   L247-258 : 将这个 JSON 写入到 skill-config.json 文件中。
        
*   关键产出 :
    
    ```markdown
    {
      "api_key": "...",
      "server": "https://clawdtalk.com",
      "owner_name": "...",
      "gateway_url": "http://127.0.0.1:18789",
      ...
    }
    ```
    
*   对接关系 :
    
    *   ws-client.js : 客户端启动时会读取这个文件。
        
    *   connect.sh : 启动脚本会检查这个文件是否存在。
        

### 权限放行 (第 292-366 行) \[安全策略\]

这部分是 申请特殊通行证 。

*   功能 :
    
    *   背景 : OpenClaw 默认为了安全，不允许通过 HTTP 接口随意发送消息 ( sessions\_send )。但电话服务是外部程序，必须通过 HTTP 接口把用户的语音转文字发给 AI。
        
    *   L297 : 检查网关配置的 gateway.tools.allow 列表中是否有 sessions\_send 。
        
    *   L313 : 如果没有，提示用户添加。确认后，使用 jq 将 sessions\_send 加入白名单。
        
*   对接关系 :
    
    *   OpenClaw Gateway : 修改网关的安全策略，允许 ws-client.js 稍后通过 HTTP 发送聊天消息。
        

## scripts/connect.sh：

```markdown
#!/bin/bash
#
# ClawdTalk - WebSocket Connection Manager
#
# Manages the WebSocket connection to ClawdTalk server for receiving
# voice transcriptions and sending responses.
# Works with both Clawdbot and OpenClaw.
#
# Usage: ./connect.sh {start|stop|status|restart} [--server <url>]
#
# Env vars: via .env
# Endpoints: none (launches ws-client.js)
# Reads: skill-config.json, .env
# Writes: .connect.pid, .connect.log

set -e

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
SKILL_DIR="$(dirname "$SCRIPT_DIR")"
CONFIG_FILE="$SKILL_DIR/skill-config.json"
PID_FILE="$SKILL_DIR/.connect.pid"
LOG_FILE="$SKILL_DIR/.connect.log"

# Parse server override from args
SERVER_FLAG=""
while [[ $# -gt 0 ]]; do
    case "$1" in
        --server)
            SERVER_FLAG="--server $2"
            shift 2
            ;;
        *)
            CMD="${CMD:-$1}"
            shift
            ;;
    esac
done

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

print_status() {
    echo -e "${BLUE}📞 Clawd Talk Connection Manager${NC}"
    echo "================================="
    echo ""
}

check_config() {
    if [ ! -f "$CONFIG_FILE" ]; then
        echo -e "${RED}❌ Configuration not found. Run './setup.sh' first.${NC}"
        exit 1
    fi
    
    # Check if we have API key
    local api_key=$(jq -r '.api_key // empty' "$CONFIG_FILE" 2>/dev/null || echo "")
    if [ -z "$api_key" ] || [ "$api_key" = "null" ] || [ "$api_key" = "YOUR_API_KEY_HERE" ]; then
        echo -e "${RED}❌ No API key configured.${NC}"
        echo ""
        echo "Get your API key from https://clawdtalk.com → Dashboard"
        echo "Then add it to skill-config.json"
        exit 1
    fi
}

check_gateway_tools() {
    # Check if sessions_send is allowed on the gateway /tools/invoke endpoint
    # Without this, the voice assistant can't proxy questions to the Clawdbot
    local config_paths=(
        "$HOME/.openclaw/openclaw.json"
        "$HOME/.clawdbot/clawdbot.json"
    )
    
    for cfg in "${config_paths[@]}"; do
        if [ -f "$cfg" ]; then
            local tools_allow=$(jq -r '.gateway.tools.allow // [] | join(",")' "$cfg" 2>/dev/null)
            if [ -z "$tools_allow" ] || ! echo "$tools_allow" | grep -q "sessions_send"; then
                echo -e "${YELLOW}⚠️  Gateway missing 'sessions_send' in tools allowlist${NC}"
                echo ""
                echo "   The voice assistant needs sessions_send to proxy questions to your Clawdbot."
                echo "   Add it to your config ($cfg):"
                echo ""
                echo '   "gateway": { "tools": { "allow": ["sessions_send"] } }'
                echo ""
                echo "   Or ask your Clawdbot to run:"
                echo "   openclaw config set gateway.tools.allow '[\"sessions_send\"]'"
                echo ""
                return 1
            fi
            return 0
        fi
    done
    
    echo -e "${YELLOW}⚠️  No OpenClaw/Clawdbot config found. Gateway tools check skipped.${NC}"
    return 0
}

check_dependencies() {
    for tool in node jq; do
        if ! command -v "$tool" &> /dev/null; then
            echo -e "${RED}❌ Required tool '$tool' is not installed.${NC}"
            exit 1
        fi
    done
    
    # Check node_modules exist
    if [ ! -d "$SKILL_DIR/node_modules/ws" ]; then
        echo -e "${YELLOW}📦 Installing dependencies...${NC}"
        (cd "$SKILL_DIR" && npm install --production 2>/dev/null)
        if [ ! -d "$SKILL_DIR/node_modules/ws" ]; then
            echo -e "${RED}❌ Failed to install dependencies. Run 'npm install' in $SKILL_DIR${NC}"
            exit 1
        fi
        echo -e "   ${GREEN}✓ Dependencies installed${NC}"
    fi
}

is_running() {
    if [ -f "$PID_FILE" ]; then
        local pid=$(cat "$PID_FILE")
        if ps -p "$pid" &> /dev/null; then
            return 0
        else
            # Stale PID file
            rm -f "$PID_FILE"
            return 1
        fi
    fi
    return 1
}

start_connection() {
    if is_running; then
        echo -e "${YELLOW}⚠️  Connection already running (PID: $(cat "$PID_FILE"))${NC}"
        return 0
    fi
    
    echo "🚀 Starting WebSocket connection..."
    
    # Source skill's own .env if it exists (for skill-specific env vars only)
    [ -f "$SKILL_DIR/.env" ] && . "$SKILL_DIR/.env"
    
    # Rotate log if it's too big (> 1MB)
    if [ -f "$LOG_FILE" ] && [ $(stat -f%z "$LOG_FILE" 2>/dev/null || stat -c%s "$LOG_FILE" 2>/dev/null || echo 0) -gt 1048576 ]; then
        echo "🔄 Rotating large log file..."
        mv "$LOG_FILE" "${LOG_FILE}.1" 2>/dev/null || true
    fi
    
    # Start the WebSocket client in background (append to log)
    nohup node "$SCRIPT_DIR/ws-client.js" $SERVER_FLAG >> "$LOG_FILE" 2>&1 &
    local pid=$!
    echo $pid > "$PID_FILE"
    
    # Give it a moment to start
    sleep 2
    
    # Check if it's still running
    if ps -p "$pid" &> /dev/null; then
        echo -e "   ✓ ${GREEN}WebSocket client started (PID: $pid)${NC}"
        echo ""
        echo "Use './scripts/connect.sh status' to check connection health"
        echo "Logs: $LOG_FILE"
    else
        rm -f "$PID_FILE"
        echo -e "   ❌ ${RED}Failed to start WebSocket client${NC}"
        echo ""
        echo "Check logs: $LOG_FILE"
        exit 1
    fi
}

stop_connection() {
    if ! is_running; then
        echo -e "${YELLOW}⚠️  Connection not running${NC}"
        return 0
    fi
    
    local pid=$(cat "$PID_FILE")
    echo "🛑 Stopping WebSocket connection (PID: $pid)..."
    
    # Try graceful shutdown first
    if kill "$pid" 2>/dev/null; then
        # Wait up to 5 seconds for graceful shutdown
        for i in {1..5}; do
            if ! ps -p "$pid" &> /dev/null; then
                break
            fi
            sleep 1
        done
        
        # Force kill if still running
        if ps -p "$pid" &> /dev/null; then
            kill -9 "$pid" 2>/dev/null || true
        fi
    fi
    
    rm -f "$PID_FILE"
    echo -e "   ✓ ${GREEN}WebSocket client stopped${NC}"
}

show_status() {
    print_status
    
    if is_running; then
        local pid=$(cat "$PID_FILE")
        echo -e "Status: ${GREEN}CONNECTED${NC} (PID: $pid)"
        
        # Show recent log lines
        if [ -f "$LOG_FILE" ]; then
            echo ""
            echo "Recent activity:"
            echo "================"
            tail -n 5 "$LOG_FILE" 2>/dev/null | while IFS= read -r line; do
                echo "  $line"
            done
        fi
    else
        echo -e "Status: ${RED}DISCONNECTED${NC}"
        
        if [ -f "$LOG_FILE" ]; then
            echo ""
            echo "Last error (if any):"
            echo "==================="
            tail -n 3 "$LOG_FILE" 2>/dev/null | while IFS= read -r line; do
                if [[ "$line" =~ (ERROR|Error|error|FAILED|Failed|failed) ]]; then
                    echo -e "  ${RED}$line${NC}"
                else
                    echo "  $line"
                fi
            done
        fi
    fi
    
    # Check gateway tools
    echo ""
    check_gateway_tools 2>/dev/null && echo -e "Gateway tools: ${GREEN}sessions_send allowed${NC}" || true
    
    echo ""
    echo "Configuration:"
    echo "============="
    local server_url=$(jq -r '.server // "https://clawdtalk.com"' "$CONFIG_FILE" 2>/dev/null)
    
    echo "  Server: $server_url"
    echo ""
    echo "Commands:"
    echo "========="
    echo "  start    - Start WebSocket connection"
    echo "  stop     - Stop WebSocket connection"  
    echo "  restart  - Restart WebSocket connection"
    echo "  status   - Show this status"
    echo "  watchdog - Check if running and restart if needed"
    echo ""
    echo "Flags:"
    echo "  --server <url>  - Override server URL"
    echo ""
}

restart_connection() {
    echo "🔄 Restarting WebSocket connection..."
    stop_connection
    sleep 1
    start_connection
}

watchdog_check() {
    # Silent watchdog - only log when taking action
    if ! is_running; then
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] WATCHDOG: Process not running, restarting..." >> "$SKILL_DIR/.watchdog.log"
        check_config 2>/dev/null || {
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] WATCHDOG: Config check failed, skipping restart" >> "$SKILL_DIR/.watchdog.log"
            return 1
        }
        check_dependencies 2>/dev/null || {
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] WATCHDOG: Dependencies check failed, skipping restart" >> "$SKILL_DIR/.watchdog.log"
            return 1
        }
        start_connection >> "$SKILL_DIR/.watchdog.log" 2>&1
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] WATCHDOG: Restart completed" >> "$SKILL_DIR/.watchdog.log"
    fi
}

# Main command handling
case "${CMD:-}" in
    start)
        print_status
        check_config
        check_dependencies
        check_gateway_tools || true
        start_connection
        ;;
    stop)
        print_status
        stop_connection
        ;;
    restart)
        print_status
        check_config
        check_dependencies
        check_gateway_tools || true
        restart_connection
        ;;
    status)
        check_config
        show_status
        ;;
    watchdog)
        # Silent watchdog mode - used by cron
        watchdog_check
        ;;
    *)
        print_status
        echo -e "${RED}❌ Invalid command${NC}"
        echo ""
        echo "Usage: $0 {start|stop|status|restart|watchdog} [--server <url>]"
        echo ""
        echo "Commands:"
        echo "  start    - Start WebSocket connection to ClawdTalk server"
        echo "  stop     - Stop WebSocket connection"
        echo "  restart  - Restart WebSocket connection"
        echo "  status   - Show connection status and configuration"
        echo "  watchdog - Check if running and restart if needed (for cron)"
        echo ""
        echo "Flags:"
        echo "  --server <url>  - Override server URL"
        exit 1
        ;;
esac

```

connect.sh 的角色： 它是店长 。 它不负责装修（setup.sh 做的事），也不负责具体的接客服务（ws-client.js 做的事）。它的职责是 每天开门营业 ，确保服务员（ws-client.js）按时上班，如果服务员挂了（进程退出），它还能通过看门狗机制把服务员叫回来。

以下是 connect.sh 的逐行详细拆解：

### 初始化与参数解析 (第 1-37 行)

这部分是 查看今天的日程安排 。

*   功能 :
    
    *   L18-22 : 定义核心文件路径。
        
        *   CONFIG\_FILE : skill-config.json （营业执照）。
            
        *   PID\_FILE : .connect.pid （记录进程 ID）。
            
        *   LOG\_FILE : .connect.log （工作日志）。
            
    *   L26-37 : 解析命令行参数。
        
        *   它支持 --server 参数来覆盖默认服务器地址（主要用于开发调试）。
            
        *   它通过 shift 命令来处理参数，把 start , stop 等命令提取出来。
            

### 状态检查函数 (L52-99)

这部分是 开业前的例行检查 。

*   check\_config (L52-67) :
    
    *   功能 : 检查 skill-config.json 是否存在。如果不存在，报错并提示去运行 setup.sh 。同时检查 API Key 是否已填。
        
    *   对接关系 : 强依赖 setup.sh 的产出。
        
*   check\_gateway\_tools (L69-99) :
    
    *   功能 : 再次检查网关是否允许 sessions\_send 。
        
    *   为什么又要检查？ : setup.sh 虽然检查过，但用户可能后来重置了网关配置，或者手动修改了配置文件。这里是二次确认，确保“电话接通了但 AI 说不出话”的情况不会发生。
        

### 依赖检查 (L101-119)

这部分是 检查工具是否齐全 。

*   check\_dependencies (L101-119) :
    
    *   功能 : 确保 node 和 jq 还在。
        
    *   L110 : 特别检查 node\_modules/ws 是否存在。如果 setup.sh 运行时网络不好没装上，这里会尝试自动补装 ( npm install )。
        

### 进程管理核心 (L121-202)

这部分是 招聘与解雇（启动与停止） 。

*   is\_running (L121-133) :
    
    *   功能 : 读取 .connect.pid 文件里的数字（进程 ID），然后用 ps -p 问操作系统：“这个 ID 的进程还在跑吗？”
        
    *   L128 : 如果 PID 文件存在但进程不在了（比如意外崩溃），它会清理掉过期的 PID 文件。
        
*   start\_connection (L135-173) :
    
    *   功能 :
        
        *   L146-150 : 日志轮转。如果日志文件超过 1MB，把它重命名备份，防止日志把磁盘写满。
            
        *   L153 (核心) : nohup node "$SCRIPT\_DIR/ws-client.js" $SERVER\_FLAG >> "$LOG\_FILE" 2>&1 &
            
            *   nohup ... & : 让程序在后台运行，即使你关闭终端它也不受影响。
                
            *   \>> "$LOG\_FILE" : 把所有输出（包括报错）都记录到日志文件里。
                
        *   L155 : 把新启动的进程 ID 写入 .connect.pid 。
            
    *   对接关系 : 直接启动了 ws-client.js 。
        
*   stop\_connection (L175-202) :
    
    *   功能 : 优雅地停止服务。
        
        *   先尝试 kill (发送 SIGTERM 信号)，让程序自己收拾东西走人。
            
        *   如果 5 秒后还没走（L187-192），就用 kill -9 (SIGKILL) 强制驱逐。
            

### 看门狗机制 (L268-283)

*   watchdog\_check (L268-283) :
    
    *   功能 : 这是一个静默模式。
        
    *   如果发现服务没在运行（ ! is\_running ），它会自动尝试重启，并记录到 .watchdog.log 。
        

### 主逻辑分发 (L286-330)

这部分是 店长根据指令干活 。

*   根据你输入的命令（ start , stop , restart , status ），调用上面定义的对应函数。
    

## approval.sh

```markdown
#!/bin/bash
#
# ClawdTalk Approval Requests
#
# Request user approval for sensitive actions during voice calls.
# Sends push notification to user's phone and waits for response.
#
# Usage:
#   ./approval.sh request "Book flight LAX→JFK for $450"
#   ./approval.sh request "Send email to john@example.com" --details "Subject: Meeting tomorrow"
#   ./approval.sh request "Delete 50 files" --biometric --timeout 120
#   ./approval.sh status <request_id>
#
# Env vars: none
# Endpoints: https://clawdtalk.com
# Reads: skill-config.json
# Writes: none

set -e

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
SKILL_DIR="$(dirname "$SCRIPT_DIR")"
CONFIG_FILE="$SKILL_DIR/skill-config.json"

# Default timeout for waiting on approval (seconds)
DEFAULT_TIMEOUT=300
POLL_INTERVAL=2

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

check_config() {
    if [ ! -f "$CONFIG_FILE" ]; then
        echo -e "${RED}Error: Configuration not found. Run ./setup.sh first.${NC}" >&2
        exit 1
    fi
}

# Check if user has any registered devices (from ws-client cache)
check_devices() {
    local status_file="$SKILL_DIR/.device-status"
    if [ -f "$status_file" ]; then
        local has_devices
        has_devices=$(jq -r '.has_devices // false' "$status_file" 2>/dev/null)
        if [ "$has_devices" = "false" ]; then
            return 1  # No devices
        fi
    fi
    return 0  # Has devices (or unknown - assume yes)
}

get_config() {
    local key="$1"
    local value
    value=$(jq -r ".$key // empty" "$CONFIG_FILE" 2>/dev/null)
    
    # Resolve ${ENV_VAR} references
    if [[ "$value" =~ ^\$\{([A-Z_][A-Z0-9_]*)\}$ ]]; then
        local env_var="${BASH_REMATCH[1]}"
        value="${!env_var:-$value}"
    fi
    
    echo "$value"
}

request_approval() {
    local action=""
    local details=""
    local require_biometric=false
    local timeout=$DEFAULT_TIMEOUT
    local wait=true
    
    # Parse arguments
    while [[ $# -gt 0 ]]; do
        case "$1" in
            --details)
                details="$2"
                shift 2
                ;;
            --biometric)
                require_biometric=true
                shift
                ;;
            --timeout)
                timeout="$2"
                shift 2
                ;;
            --no-wait)
                wait=false
                shift
                ;;
            -*)
                echo -e "${RED}Unknown option: $1${NC}" >&2
                exit 1
                ;;
            *)
                if [ -z "$action" ]; then
                    action="$1"
                fi
                shift
                ;;
        esac
    done
    
    if [ -z "$action" ]; then
        echo -e "${RED}Error: Action description required${NC}" >&2
        echo "Usage: $0 request \"Description of action\" [--details \"More info\"] [--biometric] [--timeout 300]" >&2
        exit 1
    fi
    
    # Check if user has devices - skip API call entirely if not
    if ! check_devices; then
        echo "no_devices"
        exit 0
    fi
    
    local api_key
    api_key=$(get_config "api_key")
    local server
    server=$(get_config "server")
    server="${server:-https://clawdtalk.com}"
    
    if [ -z "$api_key" ]; then
        echo -e "${RED}Error: No API key configured${NC}" >&2
        exit 1
    fi
    
    # Build request body
    local body
    body=$(jq -n \
        --arg action "$action" \
        --arg details "$details" \
        --argjson biometric "$require_biometric" \
        --argjson expires_in "$timeout" \
        '{
            action: $action,
            require_biometric: $biometric,
            expires_in: $expires_in
        } + (if $details != "" then {details: $details} else {} end)'
    )
    
    # Create approval request
    local response
    response=$(curl -s -X POST "$server/v1/approvals" \
        -H "Authorization: Bearer $api_key" \
        -H "Content-Type: application/json" \
        -d "$body")
    
    local request_id
    request_id=$(echo "$response" | jq -r '.request_id // empty')
    
    if [ -z "$request_id" ]; then
        local error
        error=$(echo "$response" | jq -r '.message // .error // "Unknown error"')
        echo -e "${RED}Error creating approval request: $error${NC}" >&2
        exit 1
    fi
    
    local devices_notified
    devices_notified=$(echo "$response" | jq -r '.devices_notified // 0')
    
    if [ "$devices_notified" -eq 0 ]; then
        # No devices registered — return immediately
        echo "no_devices"
        exit 0
    fi
    
    if [ "$wait" = false ]; then
        # Just return the request ID, don't wait
        echo "$request_id"
        exit 0
    fi
    
    # Wait for response
    echo -e "Waiting for approval (timeout: ${timeout}s)..." >&2
    
    local start_time
    start_time=$(date +%s)
    local end_time=$((start_time + timeout))
    
    while true; do
        local current_time
        current_time=$(date +%s)
        
        if [ "$current_time" -ge "$end_time" ]; then
            echo "timeout"
            exit 0
        fi
        
        # Check status
        local status_response
        status_response=$(curl -s "$server/v1/approvals/$request_id" \
            -H "Authorization: Bearer $api_key")
        
        local status
        status=$(echo "$status_response" | jq -r '.status // "pending"')
        
        case "$status" in
            approved)
                echo "approved"
                exit 0
                ;;
            denied)
                echo "denied"
                exit 0
                ;;
            expired)
                echo "expired"
                exit 0
                ;;
            pending)
                # Still waiting
                sleep "$POLL_INTERVAL"
                ;;
            *)
                echo -e "${RED}Unexpected status: $status${NC}" >&2
                echo "error"
                exit 1
                ;;
        esac
    done
}

check_status() {
    local request_id="$1"
    
    if [ -z "$request_id" ]; then
        echo -e "${RED}Error: Request ID required${NC}" >&2
        echo "Usage: $0 status <request_id>" >&2
        exit 1
    fi
    
    local api_key
    api_key=$(get_config "api_key")
    local server
    server=$(get_config "server")
    server="${server:-https://clawdtalk.com}"
    
    local response
    response=$(curl -s "$server/v1/approvals/$request_id" \
        -H "Authorization: Bearer $api_key")
    
    local status
    status=$(echo "$response" | jq -r '.status // "unknown"')
    
    echo "$status"
}

list_approvals() {
    local status="${1:-pending}"
    
    local api_key
    api_key=$(get_config "api_key")
    local server
    server=$(get_config "server")
    server="${server:-https://clawdtalk.com}"
    
    curl -s "$server/v1/approvals?status=$status" \
        -H "Authorization: Bearer $api_key" | jq '.'
}

show_help() {
    cat << 'EOF'
ClawdTalk Approval Requests

Request user approval for sensitive actions. Sends a push notification
to the user's phone and waits for their response.

COMMANDS:
  request <action>    Create approval request and wait for response
  status <id>         Check status of an existing request
  list [status]       List approval requests (default: pending)

OPTIONS (for request):
  --details "text"    Additional details to show user
  --biometric         Require biometric auth (fingerprint/face) to approve
  --timeout <secs>    How long to wait for response (default: 300)
  --no-wait           Return request ID immediately, don't wait

EXAMPLES:
  # Simple approval
  ./approval.sh request "Send email to boss@company.com"

  # With details
  ./approval.sh request "Book flight" --details "Delta 123, LAX→JFK, $450, Feb 15"

  # Require biometric for sensitive action
  ./approval.sh request "Transfer $5000 to external account" --biometric

  # Quick check without waiting
  id=$(./approval.sh request "Delete files" --no-wait)
  # ... do other things ...
  status=$(./approval.sh status "$id")

OUTPUT:
  approved    - User approved the action
  denied      - User denied the action
  timeout     - No response within timeout period
  expired     - Request expired before user responded
  no_devices  - User has no mobile app installed (no registered devices)
  pending     - Still waiting (for status command)
EOF
}

# Main
check_config

case "${1:-}" in
    request)
        shift
        request_approval "$@"
        ;;
    status)
        shift
        check_status "$@"
        ;;
    list)
        shift
        list_approvals "$@"
        ;;
    help|--help|-h)
        show_help
        ;;
    *)
        show_help
        exit 1
        ;;
esac

```

approval.sh 的角色： 它是 请示单 。

虽然 ws-client.js 内部有自动发起审批的逻辑，但 approval.sh 提供了一个通用的命令行接口，让你可以手动发起审批，或者供其他脚本调用

### 配置加载与检查 (L35-67)

这部分是 确认请示对象 。

*   check\_config (L35) : 确保 skill-config.json 存在。
    
*   check\_devices (L43) :
    
    *   功能 : 检查 .device-status 文件。这个文件通常由 ws-client.js 在运行时生成，记录用户是否有手机设备连接。
        
    *   L48 : 如果明确知道用户没手机设备连接（ has\_devices 为 false），就直接返回失败，省得发网络请求浪费时间。
        
*   get\_config (L55) :
    
    *   从 skill-config.json 中读取配置项（如 API Key）。
        

### 发起审批请求 (L69-225) \[核心功能\]

这部分是 填写并提交请示单 。

*   参数解析 (L77-106) :
    
    *   支持 --details : 补充详细信息（例如“转账 500 元”是标题，“收款人张三”是详情）。
        
    *   支持 --biometric : 要求生物识别（指纹/面容 ID）。如果是高风险操作（如删库、转账），加上这个参数，用户的手机 App 就会强制要求验证指纹。
        
    *   支持 --timeout : 设置等待时间。
        
*   构建请求 (L133-143) :
    
    *   使用 jq 组装 JSON 数据包。
        
*   发送请求 (L147) :
    
    *   使用 curl 向 https://clawdtalk.com/v1/approvals 发送 POST 请求。
        
*   等待结果 (L184-224) :
    
    *   这是一个死循环 ( while true )。
        
    *   每隔 2 秒 ( POLL\_INTERVAL )，向服务器查询一次这个审批单的状态。
        
    *   如果状态变成 approved 或 denied ，脚本退出并输出结果。
        
    *   注意 : 这里使用的是 轮询 机制。而 ws-client.js 使用的是 WebSocket 推送，响应速度更快。 approval.sh 主要是为了兼容性和通用性设计的。
        

### 辅助命令 (L227-306)

这部分是 查询进度 。

*   check\_status (L227) : 查询某个特定请求 ID 的状态。
    
*   list\_approvals (L252) : 列出所有待审批的请求。
    

## ws-client.js：

```markdown
#!/usr/bin/env node
/**
 * ClawdTalk WebSocket Client v1.3.0
 *
 * Connects to ClawdTalk server and routes voice calls to your Clawdbot gateway.
 * Phone → STT → Gateway Agent → TTS → Phone
 *
 * v1.3.0: Instant approval via WebSocket (no more polling delay)
 *
 * Env vars: OPENCLAW_GATEWAY_URL, CLAWDBOT_GATEWAY_URL, OPENCLAW_GATEWAY_TOKEN, CLAWDBOT_GATEWAY_TOKEN
 * Endpoints: https://clawdtalk.com (WebSocket), http://127.0.0.1:<port> (local gateway)
 * Reads: skill-config.json
 * Writes: none
 */

const WebSocket = require('ws');
const fs = require('fs');
const path = require('path');

/**
 * Resolve ${ENV_VAR} references in config values.
 * Returns the original value if the env var is not set.
 */
function resolveEnvVar(value) {
  if (typeof value !== 'string') return value;
  const match = value.match(/^\$\{([A-Z_][A-Z0-9_]*)\}$/);
  if (match) {
    const envVal = process.env[match[1]];
    return envVal !== undefined ? envVal : value;
  }
  return value;
}

const SKILL_DIR = path.dirname(__dirname);
const CONFIG_FILE = path.join(SKILL_DIR, 'skill-config.json');

// Reconnection with exponential backoff
const RECONNECT_DELAY_MIN = 5000;
const RECONNECT_DELAY_MAX = 180000;
const DEFAULT_GREETING = "Hey, what's up?";

// Gateway defaults (overridden by skill-config.json values set during setup)
const DEFAULT_GATEWAY_URL = 'http://127.0.0.1:18789';
const DEFAULT_AGENT_ID = 'main';

// Default voice context with drip progress updates
const DEFAULT_VOICE_CONTEXT = `[VOICE CALL ACTIVE] Voice call in progress. Speech is transcribed to text. Your response is converted to speech via TTS.

VOICE RULES:
- Keep responses SHORT (1-3 sentences). This is a phone call.
- Speak naturally. NO markdown, NO bullet points, NO asterisks, NO emoji.
- Be direct and conversational.
- Numbers: say naturally ("fifteen hundred" not "1,500").
- Don't repeat back what the caller said.
- You have FULL tool access: Slack, memory, web search, etc. Use them when needed.
- NEVER output raw JSON, function calls, or code. Everything you say will be spoken aloud.

DRIP PROGRESS UPDATES:
- The caller is waiting on the phone. Keep them informed with brief progress updates.
- After each tool call or significant step, respond with a SHORT update: "Checking Slack now...", "Found 3 messages, reading through them...", "Pulling up the PR details..."
- Be specific about what you're doing, not generic. "Looking at your calendar" not "Processing..."
- These updates are spoken aloud immediately, so they fill silence while you work.
- Don't wait until the end to summarize — drip information as you find it.

APPROVAL REQUESTS (IMPORTANT):
- Before performing any SENSITIVE or DESTRUCTIVE action, you MUST request approval first.
- This sends a push notification to the user's phone. They approve or deny from the app.
- Actions that REQUIRE approval: deleting repos/files/data, sending messages on behalf of the user (Slack, email, tweets), making purchases, posting to social media, any irreversible action.
- To request approval, use the approval.sh script: exec approval.sh request "<description of action>"
- Add --biometric for high-security actions (financial, destructive).
- Tell the caller EXPLICITLY: "I'm sending a notification to your phone now for you to approve." Then wait for the result.
- Result handling:
  - "approved" → proceed with the action and confirm completion
  - "denied" → say "No problem, I won't do that" and move on
  - "timeout" → say "The notification timed out. Would you like me to try again, or would you like to confirm by voice instead? Just say approve or deny."
  - "no_devices" → say "You don't have any devices registered for notifications. Would you like to confirm by voice? Say approve or deny."
  - "no_devices_reached" → say "The notification couldn't be delivered to your phone. Would you like to confirm by voice instead? Say approve or deny."
- If the user confirms by voice (says "approve", "yes", "go ahead"), treat it as approved and proceed.
- Actions that do NOT need approval: reading data, searching, checking status, answering questions, looking things up.`;

// Parse command line args for server override
function parseArgs() {
  var args = process.argv.slice(2);
  var serverOverride = null;
  for (var i = 0; i < args.length; i++) {
    if (args[i] === '--server' && args[i + 1]) {
      serverOverride = args[i + 1];
    }
  }
  return { serverOverride: serverOverride };
}

class ClawdTalkClient {
  constructor() {
    this.ws = null;
    this.config = null;
    this.reconnectTimer = null;
    this.isShuttingDown = false;
    this.pingTimer = null;
    this.pongTimeout = null;
    this.conversations = new Map();
    this.args = parseArgs();

    // Exponential backoff for reconnection
    this.reconnectAttempts = 0;
    this.currentReconnectDelay = RECONNECT_DELAY_MIN;

    // Gateway
    this.gatewayToolsUrl = null;
    this.gatewayToken = null;
    this.mainAgentId = 'main';
    this.voiceContext = DEFAULT_VOICE_CONTEXT;
    this.greeting = DEFAULT_GREETING;
    
    // Personalization
    this.ownerName = null;
    this.agentName = null;

    this.loadConfig();
    this.loadSkillConfig();

    process.on('SIGINT', this.shutdown.bind(this, 'SIGINT'));
    process.on('SIGTERM', this.shutdown.bind(this, 'SIGTERM'));
    
    process.on('uncaughtException', function(err) {
      this.log('ERROR', 'Uncaught exception: ' + err.message);
      if (err.code === 'ENOTFOUND' || err.message.includes('ECONNREFUSED') || 
          err.message.includes('getaddrinfo') || err.message.includes('socket')) {
        this.log('WARN', 'Network error, attempting reconnection...');
        if (this.ws) { try { this.ws.close(); } catch (e) {} }
        this.scheduleReconnect();
      } else {
        this.log('FATAL', 'Unrecoverable error, exiting...');
        process.exit(1);
      }
    }.bind(this));

    process.on('unhandledRejection', function(reason) {
      this.log('ERROR', 'Unhandled rejection: ' + (reason ? reason.toString() : 'unknown'));
    }.bind(this));
  }

  loadConfig() {
    try {
      this.config = JSON.parse(fs.readFileSync(CONFIG_FILE, 'utf8'));
      
      // Resolve env var references in key config values
      this.config.api_key = resolveEnvVar(this.config.api_key);
      this.config.server = resolveEnvVar(this.config.server);
      
      // Command line override takes precedence
      if (this.args.serverOverride) {
        this.config.server = this.args.serverOverride;
        this.log('INFO', 'Server override: ' + this.config.server);
      } else if (!this.config.server) {
        this.config.server = 'https://clawdtalk.com';
      }

      if (!this.config.api_key) throw new Error('No API key configured');
      
      // Store for later use (SMS replies, etc)
      this.apiKey = this.config.api_key;
      this.baseUrl = this.config.server;
      
      this.log('INFO', 'Config loaded -> ' + this.config.server);
    } catch (err) {
      this.log('ERROR', 'Config: ' + err.message);
      process.exit(1);
    }
  }

  loadSkillConfig() {
    // Gateway config from skill-config.json (set during setup.sh) with env var fallbacks
    var gatewayUrl = resolveEnvVar(this.config.gateway_url || '') || process.env.OPENCLAW_GATEWAY_URL || process.env.CLAWDBOT_GATEWAY_URL || DEFAULT_GATEWAY_URL;
    this.gatewayToolsUrl = gatewayUrl.replace(/\/$/, '') + '/tools/invoke';
    this.gatewayToken = resolveEnvVar(this.config.gateway_token || '') || process.env.OPENCLAW_GATEWAY_TOKEN || process.env.CLAWDBOT_GATEWAY_TOKEN || '';
    this.mainAgentId = this.config.agent_id || DEFAULT_AGENT_ID;

    this.greeting = this.config.greeting || DEFAULT_GREETING;
    
    // Load names for voice context
    this.ownerName = this.config.owner_name || null;
    this.agentName = this.config.agent_name || null;
    
    // Inject names into voice context if available
    if (this.ownerName || this.agentName) {
      var nameContext = '\n\nIDENTITY:';
      if (this.agentName) nameContext += '\n- Your name is ' + this.agentName + '.';
      if (this.ownerName) nameContext += '\n- You are speaking with ' + this.ownerName + '. Use their name naturally in conversation.';
      this.voiceContext += nameContext;
    }

    if (this.ownerName) this.log('INFO', 'Owner: ' + this.ownerName);
    if (this.agentName) this.log('INFO', 'Agent: ' + this.agentName);
    this.log('INFO', 'Gateway tools: ' + this.gatewayToolsUrl);
    this.log('INFO', 'Main agent: ' + this.mainAgentId);
  }

  log(level, msg) {
    console.log('[' + new Date().toISOString() + '] ' + level + ': ' + msg);
  }

  // ── Connection ──────────────────────────────────────────────

  async connect() {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) return;
    if (this.isShuttingDown) return;

    var serverUrl = this.config.server.replace(/^http/, 'ws');
    this.log('INFO', 'Connecting to ' + serverUrl + '...');

    this.ws = new WebSocket(serverUrl + '/ws', { handshakeTimeout: 10000 });
    this.ws.on('open', this.onOpen.bind(this));
    this.ws.on('message', this.onMessage.bind(this));
    this.ws.on('close', this.onClose.bind(this));
    this.ws.on('error', function(err) {
      this.log('ERROR', 'WS: ' + err.message);
      if (err.message && err.message.indexOf('429') !== -1) {
        this.log('WARN', 'Rate limited — waiting 60s');
        this._nextReconnectDelay = 60000;
      }
    }.bind(this));
    this.ws.on('ping', function() { if (this.ws) this.ws.pong(); }.bind(this));
    this.ws.on('pong', function() { if (this.pongTimeout) { clearTimeout(this.pongTimeout); this.pongTimeout = null; } }.bind(this));
  }

  onOpen() {
    this.log('INFO', 'Connected, authenticating...');
    // Send auth with optional name info for assistant personalization
    var authMsg = { 
      type: 'auth', 
      api_key: this.config.api_key 
    };
    if (this.ownerName) authMsg.owner_name = this.ownerName;
    if (this.agentName) authMsg.agent_name = this.agentName;
    this.ws.send(JSON.stringify(authMsg));
  }

  async onMessage(data) {
    var msg;
    try { msg = JSON.parse(data.toString()); } catch (e) { return; }

    // Debug: log all incoming messages
    if (process.env.DEBUG) {
      this.log('DEBUG', 'WS msg: ' + JSON.stringify(msg).substring(0, 300));
    }

    if (msg.type === 'auth_ok') {
      this.log('INFO', 'Authenticated (v1.3.0 agentic mode)');
      this.reconnectAttempts = 0;
      this.currentReconnectDelay = RECONNECT_DELAY_MIN;
      this.startPing();
    } else if (msg.type === 'auth_error') {
      this.log('ERROR', 'Auth failed: ' + msg.message);
      this.isShuttingDown = true;
    } else if (msg.type === 'event') {
      await this.handleEvent(msg);
    }
  }

  // ── Call Events ─────────────────────────────────────────────

  async handleEvent(msg) {
    var event = msg.event;
    var callId = msg.call_id;

    // Handle context_request (server asking for context at call start)
    if (event === 'context_request') {
      this.log('INFO', 'Call started (context_request): ' + callId);
      this.conversations.set(callId, [
        { role: 'system', content: this.voiceContext }
      ]);
      
      // Send context response back to server
      var contextResponse = {
        type: 'context_response',
        call_id: callId,
        context: {
          memory: 'Voice call with full agent capabilities. Tools available: Slack messaging, web search, and more.',
          system_prompt: this.voiceContext
        }
      };
      if (this.ws && this.ws.readyState === 1) {
        this.ws.send(JSON.stringify(contextResponse));
        this.log('INFO', 'Context sent for call: ' + callId);
      }
      
      // Send greeting
      await this.sendResponse(callId, this.greeting);
      this.log('INFO', 'Greeting sent');
      return;
    }

    // Also handle call.started for compatibility
    if (event === 'call.started') {
      var direction = msg.direction || 'inbound';
      if (!this.conversations.has(callId)) {
        this.conversations.set(callId, [
          { role: 'system', content: this.voiceContext }
        ]);
      }
      this.log('INFO', 'Call started: ' + callId + ' direction=' + direction);
      
      if (direction === 'inbound' && !this.conversations.get(callId)._greeted) {
        await this.sendResponse(callId, this.greeting);
        this.conversations.get(callId)._greeted = true;
        this.log('INFO', 'Greeting sent for inbound call');
      }
      return;
    }

    if (event === 'call.ended') {
      this.conversations.delete(callId);
      this.log('INFO', 'Call ended: ' + callId);
      
      // Report call outcome to user
      this.reportCallOutcome(msg);
      return;
    }

    // Handle deep_tool_request (Voice AI asking for complex query via Clawdbot)
    if (event === 'deep_tool_request') {
      var requestId = msg.request_id;
      var query = msg.query || '';
      this.log('INFO', 'Deep tool request [' + requestId + ']: ' + query.substring(0, 100));
      
      // Process via full Clawdbot agent
      this.handleDeepToolRequest(callId, requestId, query, msg.context || {});
      return;
    }

    // Handle SMS received - forward to bot and send reply
    if (event === 'sms.received') {
      var smsFrom = msg.from;
      var smsBody = msg.body || '';
      var messageId = msg.message_id;
      this.log('INFO', 'SMS received from ' + (smsFrom ? smsFrom.substring(0, 6) + '***' : 'unknown') + ': ' + smsBody.substring(0, 50));
      
      // Process via Clawdbot and send reply
      this.handleInboundSms(smsFrom, smsBody, messageId);
      return;
    }

    // Handle approval response (instant WebSocket notification)
    if (event === 'approval.responded') {
      var approvalRequestId = msg.request_id;
      var decision = msg.decision;
      this.log('INFO', 'Approval response via WS: ' + approvalRequestId + ' -> ' + decision);
      
      var pending = this.pendingApprovals.get(approvalRequestId);
      if (pending) {
        clearTimeout(pending.timeout);
        this.pendingApprovals.delete(approvalRequestId);
        pending.resolve(decision);
      }
      return;
    }

    // Handle walkie_request (Clawdie-Talkie push-to-talk)
    if (event === 'walkie_request') {
      var walkieRequestId = msg.request_id;
      var walkieTranscript = msg.transcript || '';
      var walkieSessionKey = msg.session_key || 'agent:main:main';
      this.log('INFO', 'Walkie request [' + walkieRequestId + ']: ' + walkieTranscript.substring(0, 100));
      this.handleWalkieRequest(walkieRequestId, walkieTranscript, walkieSessionKey);
      return;
    }

    // Log unhandled events for debugging
    if (process.env.DEBUG) {
      this.log('DEBUG', 'Unhandled event: ' + event);
    }
  }

  // ── Deep Tool Handler ───────────────────────────────────────

  // Keywords that indicate a sensitive/destructive action needing approval
  isSensitiveRequest(query) {
    var lower = query.toLowerCase();
    var sensitivePatterns = [
      'delete', 'remove', 'destroy', 'drop',
      'send message', 'send email', 'send slack', 'send sms', 'send text',
      'post to', 'tweet', 'publish',
      'create repo', 'create a repo', 'create repository',
      'push to', 'merge', 'deploy',
      'transfer', 'payment', 'purchase', 'buy',
      'update repo', 'update the repo', 'edit repo',
      'add file', 'add a file', 'modify', 'change',
      'commit', 'write to',
    ];
    return sensitivePatterns.some(function(p) { return lower.includes(p); });
  }

  async handleDeepToolRequest(callId, requestId, query, context) {
    try {
      // TEST PHRASE: "send test push" or "test notification" triggers approval directly
      var lowerQuery = query.toLowerCase();
      if (lowerQuery.includes('test push') || lowerQuery.includes('test notification') || lowerQuery.includes('send a test')) {
        this.log('INFO', 'Test phrase detected - triggering approval push');
        var approvalResult = await this.triggerTestApproval();
        var responseText = approvalResult;
        if (approvalResult === 'approved') {
          responseText = 'You approved the test notification. The push system is working correctly.';
        } else if (approvalResult === 'denied') {
          responseText = 'You denied the test notification. The push system is working, you just said no.';
        }
        this.sendDeepToolResult(requestId, responseText);
        this.log('INFO', 'Deep tool complete [' + requestId + ']: ' + responseText.substring(0, 100));
        return;
      }

      // Check if this is a sensitive action that needs approval
      if (this.isSensitiveRequest(query)) {
        this.log('INFO', 'Sensitive request detected, requesting approval: ' + query.substring(0, 80));
        
        // Tell the caller we're sending a notification
        this.sendDeepToolProgress(requestId, 'Sending you a notification for approval.');
        
        var approvalDecision = await this.requestApproval(query.substring(0, 200));
        
        if (approvalDecision === 'approved') {
          this.sendDeepToolProgress(requestId, 'I see you approved that. Let me take care of it now.');
          this.log('INFO', 'Approval granted, routing to agent');
          // Fall through to route to agent below
        } else if (approvalDecision === 'denied') {
          this.sendDeepToolProgress(requestId, 'I see you denied that request.');
          this.sendDeepToolResult(requestId, 'No problem, I won\'t do that.');
          this.log('INFO', 'Approval denied by user');
          return;
        } else if (approvalDecision === 'no_devices' || approvalDecision === 'no_devices_reached') {
          this.log('INFO', 'No devices for approval, skipping approval and routing directly');
          // No devices — skip approval entirely and route to agent
        } else if (approvalDecision === 'timeout') {
          this.sendDeepToolResult(requestId, 'The approval request timed out. Would you like to try again?');
          this.log('INFO', 'Approval timed out');
          return;
        }
      }
      
      // Route to main session via tools/invoke sessions_send - uses full agent context/memory
      var voicePrefix = '[VOICE CALL] Respond concisely for speech. No markdown, no lists, no URLs. Do NOT request approval — it has already been handled. Just perform the action directly. ';
      
      // Use the main agent session - always route to main session
      var mainSessionKey = 'agent:main:main';
      
      this.log('DEBUG', 'Deep tool calling Gateway: url=' + this.gatewayToolsUrl + ' session=' + mainSessionKey + ' hasToken=' + !!this.gatewayToken);
      
      var response = await fetch(this.gatewayToolsUrl, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ' + this.gatewayToken
        },
        body: JSON.stringify({
          tool: 'sessions_send',
          args: {
            sessionKey: mainSessionKey,
            message: voicePrefix + query,
            timeoutSeconds: 90
          }
        }),
        signal: AbortSignal.timeout(120000)
      });
      
      if (!response.ok) {
        var errText = await response.text();
        this.log('ERROR', 'sessions_send failed: ' + response.status + ' ' + errText);
        this.sendDeepToolResult(requestId, 'Sorry, I had trouble reaching the agent.');
        return;
      }
      
      var result = await response.json();
      this.log('DEBUG', 'Gateway response: ' + JSON.stringify(result).substring(0, 500));
      
      // Extract reply from the nested response structure
      var reply = '';
      if (result.result && result.result.details && result.result.details.reply) {
        reply = result.result.details.reply;
      } else if (result.result && result.result.content) {
        // Try to parse from content array
        var content = result.result.content;
        if (Array.isArray(content) && content[0] && content[0].text) {
          try {
            var parsed = JSON.parse(content[0].text);
            reply = parsed.reply || '';
          } catch (e) {
            reply = content[0].text;
          }
        }
      }
      
      if (!reply || reply === 'HEARTBEAT_OK') {
        reply = 'Done.';
      }
      
      // Clean for voice output
      var cleanedResult = this.cleanForVoice(reply);
      this.sendDeepToolResult(requestId, cleanedResult);
      this.log('INFO', 'Deep tool complete [' + requestId + ']: ' + cleanedResult.substring(0, 100));

    } catch (err) {
      if (err.name === 'TimeoutError' || err.name === 'AbortError') {
        this.log('ERROR', 'Deep tool timed out');
        this.sendDeepToolResult(requestId, 'That took too long. Try asking again.');
      } else {
        this.log('ERROR', 'Deep tool failed: ' + err.message);
        this.sendDeepToolResult(requestId, 'Sorry, I had trouble with that request.');
      }
    }
  }

  // ── Walkie-Talkie Handler ──────────────────────────────────

  async handleWalkieRequest(requestId, transcript, sessionKey) {
    try {
      var voicePrefix = '[WALKIE-TALKIE] Push-to-talk message. Respond concisely for speech (1-3 sentences). No markdown, no lists, no URLs. ';

      this.log('DEBUG', 'Walkie calling Gateway: url=' + this.gatewayToolsUrl + ' session=' + sessionKey);

      var response = await fetch(this.gatewayToolsUrl, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ' + this.gatewayToken
        },
        body: JSON.stringify({
          tool: 'sessions_send',
          args: {
            sessionKey: sessionKey,
            message: voicePrefix + transcript,
            timeoutSeconds: 90
          }
        }),
        signal: AbortSignal.timeout(120000)
      });

      if (!response.ok) {
        var errText = await response.text();
        this.log('ERROR', 'Walkie sessions_send failed: ' + response.status + ' ' + errText);
        this.sendWalkieResponse(requestId, null, 'Failed to reach the agent.');
        return;
      }

      var result = await response.json();

      // Extract reply (same logic as deep tool)
      var reply = '';
      if (result.result && result.result.details && result.result.details.reply) {
        reply = result.result.details.reply;
      } else if (result.result && result.result.content) {
        var content = result.result.content;
        if (Array.isArray(content) && content[0] && content[0].text) {
          try {
            var parsed = JSON.parse(content[0].text);
            reply = parsed.reply || '';
          } catch (e) {
            reply = content[0].text;
          }
        }
      }

      if (!reply || reply === 'HEARTBEAT_OK') {
        reply = 'Done.';
      }

      var cleanedReply = this.cleanForVoice(reply);
      this.sendWalkieResponse(requestId, cleanedReply, null);
      this.log('INFO', 'Walkie complete [' + requestId + ']: ' + cleanedReply.substring(0, 100));

    } catch (err) {
      this.log('ERROR', 'Walkie request failed: ' + err.message);
      this.sendWalkieResponse(requestId, null, 'Request failed: ' + err.message);
    }
  }

  sendWalkieResponse(requestId, reply, error) {
    if (this.ws && this.ws.readyState === 1) {
      this.ws.send(JSON.stringify({
        type: 'walkie_response',
        request_id: requestId,
        reply: reply,
        error: error || undefined
      }));
    }
  }

  async triggerTestApproval() {
    return this.requestApproval('Test notification from voice call', { timeout: 60 });
  }

  /**
   * Request approval via HTTP and wait for WebSocket response (instant)
   * Falls back to polling if WebSocket notification doesn't arrive
   */
  async requestApproval(action, options = {}) {
    const timeout = options.timeout || 60;
    const details = options.details || null;
    const biometric = options.biometric || false;
    
    try {
      this.log('INFO', 'Requesting approval: ' + action);
      
      // Create approval request via HTTP
      const response = await fetch(this.baseUrl + '/v1/approvals', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ' + this.apiKey
        },
        body: JSON.stringify({
          action: action,
          details: details,
          require_biometric: biometric,
          expires_in: timeout
        })
      });
      
      if (!response.ok) {
        const errText = await response.text();
        this.log('ERROR', 'Approval request failed: ' + response.status + ' ' + errText);
        return 'Failed to send approval request.';
      }
      
      const result = await response.json();
      const requestId = result.request_id;
      const devicesNotified = result.devices_notified || 0;
      
      const devicesFailed = result.devices_failed || 0;
      
      this.log('INFO', 'Approval created: ' + requestId + ' (notified: ' + devicesNotified + ', failed: ' + devicesFailed + ')');
      
      if (devicesNotified === 0) {
        if (devicesFailed > 0) {
          return 'no_devices_reached';
        }
        return 'no_devices';
      }
      
      // Wait for WebSocket notification (with timeout fallback)
      const decision = await this.waitForApproval(requestId, timeout * 1000);
      
      this.log('INFO', 'Approval result: ' + decision);
      
      if (decision === 'approved') {
        return 'approved';
      } else if (decision === 'denied') {
        return 'denied';
      } else if (decision === 'timeout' || decision === 'expired') {
        return 'timeout';
      } else {
        return 'Approval result: ' + decision;
      }
    } catch (err) {
      this.log('ERROR', 'Approval request failed: ' + err.message);
      return 'Failed to send approval request. Error: ' + err.message;
    }
  }

  /**
   * Wait for approval response via WebSocket (instant) or polling (fallback)
   */
  waitForApproval(requestId, timeoutMs) {
    var self = this;
    
    return new Promise(function(resolve) {
      // Set up timeout
      var timeoutId = setTimeout(function() {
        self.pendingApprovals.delete(requestId);
        resolve('timeout');
      }, timeoutMs);
      
      // Register pending approval for WebSocket notification
      self.pendingApprovals.set(requestId, {
        resolve: resolve,
        timeout: timeoutId
      });
      
      // Also poll as fallback (WebSocket might miss it)
      self.pollApprovalStatus(requestId, resolve, timeoutId);
    });
  }

  /**
   * Poll approval status as fallback (in case WebSocket misses the event)
   */
  async pollApprovalStatus(requestId, resolve, timeoutId) {
    const pollInterval = 1000; // 1 second
    
    const poll = async () => {
      // Check if already resolved via WebSocket
      if (!this.pendingApprovals.has(requestId)) {
        return; // Already resolved
      }
      
      try {
        const response = await fetch(this.baseUrl + '/v1/approvals/' + requestId, {
          headers: { 'Authorization': 'Bearer ' + this.apiKey }
        });
        
        if (response.ok) {
          const result = await response.json();
          if (result.status !== 'pending') {
            // Resolved! Clear and return
            clearTimeout(timeoutId);
            this.pendingApprovals.delete(requestId);
            resolve(result.status);
            return;
          }
        }
      } catch (err) {
        this.log('WARN', 'Approval poll failed: ' + err.message);
      }
      
      // Still pending, poll again
      if (this.pendingApprovals.has(requestId)) {
        setTimeout(() => poll(), pollInterval);
      }
    };
    
    // Start polling after a short delay (give WebSocket a chance first)
    setTimeout(() => poll(), 500);
  }

  sendDeepToolProgress(requestId, text) {
    if (!this.ws || this.ws.readyState !== 1) return;
    try {
      this.ws.send(JSON.stringify({
        type: 'deep_tool_progress',
        request_id: requestId,
        text: text
      }));
    } catch (err) {
      this.log('ERROR', 'Failed to send deep tool progress: ' + err.message);
    }
  }

  sendDeepToolResult(requestId, text) {
    if (!this.ws || this.ws.readyState !== 1) return;
    try {
      this.ws.send(JSON.stringify({
        type: 'deep_tool_result',
        request_id: requestId,
        text: text
      }));
    } catch (err) {
      this.log('ERROR', 'Failed to send deep tool result: ' + err.message);
    }
  }

  // ── SMS Handler ─────────────────────────────────────────────

  async handleInboundSms(fromNumber, body, messageId) {
    try {
      // Route SMS to main session via sessions_send
      var smsPrefix = '[SMS from ' + fromNumber + '] Reply concisely (under 300 chars). No markdown. ';
      
      var mainSessionKey = 'agent:' + this.mainAgentId + ':main';
      
      var response = await fetch(this.gatewayToolsUrl, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ' + this.gatewayToken
        },
        body: JSON.stringify({
          tool: 'sessions_send',
          args: {
            sessionKey: mainSessionKey,
            message: smsPrefix + body,
            timeoutSeconds: 60
          }
        }),
        signal: AbortSignal.timeout(90000)
      });
      
      if (!response.ok) {
        this.log('ERROR', 'SMS agent request failed: ' + response.status);
        return;
      }
      
      var result = await response.json();
      var reply = result.result || result.response || '';
      
      if (!reply) {
        this.log('WARN', 'No reply from agent for SMS');
        return;
      }
      
      // Truncate reply for SMS
      if (reply.length > 1500) {
        reply = reply.substring(0, 1497) + '...';
      }
      
      this.log('INFO', 'SMS reply: ' + reply.substring(0, 50) + '...');
      
      // Send reply via ClawdTalk API
      var sendResponse = await fetch(this.baseUrl + '/v1/messages/send', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ' + this.apiKey
        },
        body: JSON.stringify({
          to: fromNumber,
          message: reply
        })
      });
      
      if (sendResponse.ok) {
        this.log('INFO', 'SMS reply sent to ' + fromNumber.substring(0, 6) + '***');
      } else {
        var errText = await sendResponse.text();
        this.log('ERROR', 'Failed to send SMS reply: ' + errText);
      }
    } catch (err) {
      if (err.name === 'TimeoutError') {
        this.log('WARN', 'SMS agent timed out');
      } else {
        this.log('ERROR', 'SMS handler error: ' + err.message);
      }
    }
  }

  // ── TTS Helpers ─────────────────────────────────────────────

  cleanForVoice(text) {
    if (!text) return '';
    
    // Filter JSON tool call attempts
    var stripped = text.trim();
    if (stripped.startsWith('{') && stripped.endsWith('}')) {
      try {
        var parsed = JSON.parse(stripped);
        if (parsed.name || parsed.function || parsed.tool_call || parsed.arguments) {
          this.log('WARN', 'Filtered JSON from TTS');
          return "Done.";
        }
      } catch (e) {}
    }

    return text
      .replace(/[*_~`#>]/g, '')
      .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1')
      .replace(/\n{2,}/g, '. ')
      .replace(/\n/g, ' ')
      .replace(/\s{2,}/g, ' ')
      .replace(/[^\x00-\x7F\u00C0-\u024F\u1E00-\u1EFF]/g, '')
      .trim();
  }

  async sendResponse(callId, text) {
    if (!this.conversations.has(callId)) return;
    if (!this.ws || this.ws.readyState !== WebSocket.OPEN) return;
    try {
      this.ws.send(JSON.stringify({ type: 'response', call_id: callId, text: text.substring(0, 2000) }));
    } catch (err) {
      this.log('ERROR', 'Send failed: ' + err.message);
    }
  }

  /**
   * Report call outcome to user via gateway sessions_send
   * Routes to the main persistent session instead of creating ephemeral sessions
   */
  async reportCallOutcome(callEvent) {
    if (!this.gatewayToken) {
      this.log('DEBUG', 'No gateway configured, skipping call report');
      return;
    }
    
    var direction = callEvent.direction || 'unknown';
    var duration = callEvent.duration_seconds || 0;
    var reason = callEvent.reason || 'unknown';
    var outcome = callEvent.outcome;
    var toNumber = callEvent.to_number;
    var purpose = callEvent.purpose || callEvent.greeting;
    var voicemailMessage = callEvent.voicemail_message;
    
    // Build human-readable summary
    var summary = '';
    var emoji = '📞';
    
    if (direction === 'outbound') {
      var target = toNumber ? toNumber.replace(/(\+\d{1})(\d{3})(\d{3})(\d{4})/, '$1 ($2) $3-$4') : 'unknown number';
      
      if (outcome === 'voicemail') {
        emoji = '📬';
        summary = emoji + ' **Voicemail left** for ' + target;
        if (voicemailMessage) {
          summary += '\n> "' + voicemailMessage.substring(0, 200) + (voicemailMessage.length > 200 ? '...' : '') + '"';
        }
      } else if (outcome === 'voicemail_failed') {
        emoji = '📵';
        summary = emoji + ' Call to ' + target + ' went to voicemail but couldn\'t leave message (no beep detected)';
      } else if (outcome === 'no_answer' || reason === 'amd_silence') {
        emoji = '📵';
        summary = emoji + ' Call to ' + target + ' - no answer (silence detected)';
      } else if (outcome === 'fax') {
        emoji = '📠';
        summary = emoji + ' Call to ' + target + ' - fax machine detected, call ended';
      } else if (reason === 'user_hangup') {
        emoji = '✅';
        summary = emoji + ' Call to ' + target + ' completed (' + this.formatDuration(duration) + ')';
      } else {
        summary = emoji + ' Call to ' + target + ' ended: ' + reason + ' (' + this.formatDuration(duration) + ')';
      }
      
      if (purpose && outcome !== 'voicemail') {
        summary += '\n📋 Purpose: ' + purpose.substring(0, 100);
      }
    } else if (direction === 'inbound') {
      summary = emoji + ' Inbound call ended (' + this.formatDuration(duration) + ')';
    } else {
      summary = emoji + ' Call ended: ' + reason;
    }
    
    try {
      var response = await fetch(this.gatewayToolsUrl, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ' + this.gatewayToken
        },
        body: JSON.stringify({
          tool: 'sessions_send',
          args: {
            sessionKey: 'agent:main:main',  // Route to main persistent session
            message: '[ClawdTalk] ' + summary,
            timeoutSeconds: 0  // Fire and forget
          }
        })
      });
      
      if (response.ok) {
        this.log('INFO', 'Call outcome reported to user (via sessions_send)');
      } else {
        var errText = await response.text().catch(function() { return ''; });
        this.log('WARN', 'Failed to report call outcome: ' + response.status + ' ' + errText);
      }
    } catch (err) {
      this.log('ERROR', 'Failed to report call outcome: ' + err.message);
    }
  }
  
  formatDuration(seconds) {
    if (!seconds || seconds < 1) return '0s';
    if (seconds < 60) return seconds + 's';
    var mins = Math.floor(seconds / 60);
    var secs = seconds % 60;
    return mins + 'm ' + secs + 's';
  }

  // ── Connection Management ───────────────────────────────────

  onClose(code) {
    var closeReason = code === 4000 ? ' ← Server killing connection (duplicate client?)' : '';
    this.log('WARN', 'WS closed: ' + code + closeReason);
    this.stopPing();
    
    // Track consecutive 4000 errors (duplicate client kicks)
    if (code === 4000) {
      this.duplicateKickCount = (this.duplicateKickCount || 0) + 1;
      
      if (this.duplicateKickCount >= 3) {
        this.log('ERROR', '════════════════════════════════════════════════════════════════');
        this.log('ERROR', 'DUPLICATE CLIENT DETECTED!');
        this.log('ERROR', '');
        this.log('ERROR', 'Another ClawdTalk client is running with the same API key.');
        this.log('ERROR', 'Each connection kicks the other off, causing this loop.');
        this.log('ERROR', '');
        this.log('ERROR', 'To fix:');
        this.log('ERROR', '  1. Find and kill all other ws-client processes:');
        this.log('ERROR', '     pkill -f "ws-client.js" && pkill -f "connect.sh"');
        this.log('ERROR', '  2. Or check other machines/containers using this API key');
        this.log('ERROR', '  3. Then restart: ./scripts/connect.sh start');
        this.log('ERROR', '════════════════════════════════════════════════════════════════');
        
        // Stop reconnecting - let user fix it
        this.isShuttingDown = true;
        process.exit(1);
      }
    } else {
      // Reset counter on non-4000 close
      this.duplicateKickCount = 0;
    }
    
    if (!this.isShuttingDown) this.scheduleReconnect();
  }

  startPing() {
    this.stopPing();
    this.pingTimer = setInterval(function() {
      if (this.ws && this.ws.readyState === WebSocket.OPEN) {
        this.ws.ping();
        this.pongTimeout = setTimeout(function() { this.ws.terminate(); }.bind(this), 10000);
      }
    }.bind(this), 30000);
  }

  stopPing() {
    if (this.pingTimer) { clearInterval(this.pingTimer); this.pingTimer = null; }
    if (this.pongTimeout) { clearTimeout(this.pongTimeout); this.pongTimeout = null; }
  }

  scheduleReconnect() {
    if (this.isShuttingDown || this.reconnectTimer) return;
    
    var delay = this.currentReconnectDelay;
    this.reconnectAttempts++;
    this.currentReconnectDelay = Math.min(this.currentReconnectDelay * 2, RECONNECT_DELAY_MAX);
    
    this.log('INFO', 'Reconnecting in ' + (delay / 1000) + 's (attempt ' + this.reconnectAttempts + ')');
    
    this.reconnectTimer = setTimeout(function() {
      this.reconnectTimer = null;
      this.connect();
    }.bind(this), delay);
  }

  shutdown(signal) {
    this.log('INFO', 'Shutting down (' + (signal || '?') + ')');
    this.isShuttingDown = true;
    if (this.reconnectTimer) clearTimeout(this.reconnectTimer);
    this.stopPing();
    if (this.ws && this.ws.readyState === WebSocket.OPEN) this.ws.close(1000);
    process.exit(0);
  }

  // ── Start ───────────────────────────────────────────────────

  start() {
    this.log('INFO', '═══════════════════════════════════════════════');
    this.log('INFO', 'ClawdTalk WebSocket Client v1.3.0');
    this.log('INFO', 'Full agentic mode with main session routing');
    this.log('INFO', '═══════════════════════════════════════════════');
    this.log('INFO', 'Tools endpoint: ' + this.gatewayToolsUrl);
    this.log('INFO', 'Main agent: ' + this.mainAgentId);
    this.connect();
  }
}

async function ensureDeps() {
  try { require('ws'); } catch (e) {
    require('child_process').execSync('cd ' + SKILL_DIR + ' && npm install ws@8', { stdio: 'inherit' });
  }
}

async function main() { 
  await ensureDeps(); 
  new ClawdTalkClient().start(); 
}

if (require.main === module) main().catch(function(e) { console.error(e); process.exit(1); });
module.exports = ClawdTalkClient;

```

**角色定位**

ws-client.js 是“全能接线员” 。

*   它戴着耳机（WebSocket）连着云端。
    
*   它手里拿着对讲机（HTTP Request）连着本地 AI。
    
*   它还是个把关人（Security Guard），负责拦截危险指令。
    

### 准备工作 (L1-L201)

*   L1-15 : 文件头注释 。说明了这是 V1.3.0 版本，支持“即时审批”功能。
    
*   L47-79 : DEFAULT\_VOICE\_CONTEXT (非常重要)
    
    *   这是写给 AI 看的“员工守则”。
        
    *   L50 : 规定 AI 回答要简短（1-3句话）。
        
    *   L66 : 规定敏感操作必须先申请审批。
        
    *   L72 : 告诉 AI 审批结果会有哪几种（approved, denied, timeout）。
        
*   L143-170 : loadConfig()
    
    *   读取 setup.sh 生成的 skill-config.json 。
        
*   L172-197 : loadSkillConfig()
    
    *   L175 : 拼装本地 AI 的地址 http://127.0.0.1:18789/tools/invoke 。这是它和 AI 沟通的唯一通道。
        

### 建立连接 (L203-259)

*   L205 : connect()
    
    *   开始拨号，连接到 wss://clawdtalk.com/ws 。
        
*   L227 : onOpen()
    
    *   电话接通了。
        
    *   L236 : 发送 auth 包，亮出你的 API Key。
        
*   L239 : onMessage(data)
    
    *   耳朵 。所有云端发来的声音（转成的文字）、指令、事件，都从这里进来。
        
    *   它是一个分发中心，根据 msg.type 把任务派发给不同的人。
        

### 处理电话事件 (L261-373)

*   L263 : handleEvent(msg)
    
    *   L268 ( context\_request ) :
        
        *   电话刚通，云端问：“这 AI 有啥设定？”
            
        *   L284 : 把 DEFAULT\_VOICE\_CONTEXT （员工守则）发过去。
            
        *   L289 : 发送第一句 "Hey, what's up?"。
            
    *   L322 ( deep\_tool\_request ) : 【重中之重】
        
        *   当你在电话里说了一句复杂的话（比如“帮我查下邮件”），云端会把这个请求包装成 deep\_tool\_request 发给接线员。
            
        *   接线员调用 handleDeepToolRequest (L394) 来处理。
            

### 核心大脑：处理请求与审批 (L375-510)

*   L378 : isSensitiveRequest(query)
    
    *   安检门 。检查你的话里有没有 delete , send , pay 等危险词。
        
*   L394 : handleDeepToolRequest()
    
    *   L413 : 如果过了安检门发现是危险品（敏感操作）：
        
        *   L419 : 调用 requestApproval 发起审批。
            
        *   L421 : 如果你手机上点了“批准”，代码继续往下走。
            
        *   L425 : 如果你点了“拒绝”，直接回复“No problem, I won't do that.”，流程结束。
            
    *   L448 : 呼叫本地 AI (fetch)
        
        *   这是接线员按下了通往 AI 的对讲机按钮。
            
        *   URL : http://127.0.0.1:18789/tools/invoke
            
        *   Body : { tool: "sessions\_send", args: { message: "..." } }
            
        *   它把你的话传给本地运行的 OpenClaw/Clawdbot。
            
    *   L472 : 拿到 AI 的回复
        
        *   AI 经过思考（可能查了数据库、调了 API），把结果返回来了。
            
    *   L497 : cleanForVoice()
        
        *   AI 的回复里可能有 Markdown 表格、链接。
            
        *   这个函数把它们剔除，只保留适合朗读的纯文本。
            
    *   L498 : sendDeepToolResult()
        
        *   把处理好的纯文本发回云端，云端 TTS 把它读给你听。
            

### 审批的具体实现 (L587-722)

这里就是我们刚才看 approval.sh 的逻辑在 JS 里的实现版本。

*   L595 : requestApproval()
    
    *   L604 : 向 clawdtalk.com/v1/approvals 发送 POST 请求。
        
    *   L640 : waitForApproval()
        
        *   这里比 approval.sh 聪明。它利用 WebSocket 的实时性。
            
        *   当你在手机上一点“批准”，云端会立刻通过 WebSocket 发一个 approval.responded 事件（见 L345）。
            
        *   代码会立刻捕捉到这个事件，不用傻傻地每隔 2 秒去问一次服务器。
            

### 汇报工作 (L861-943)

*   L865 : reportCallOutcome()
    
    *   电话挂断后执行。
        
    *   L918 : 再次调用本地 AI 接口。
        
    *   L928 : 发送一条总结消息 \[ClawdTalk\] 📞 Call ended... 。
        
    *   这样你的 AI 聊天记录里就会留下一条通话记录，不仅你知道 AI 接了电话，AI 自己也“记住”了这次通话。
        

### 异常处理与防双开 (L953-1027)

*   L961 : 防双开机制
    
    *   如果你在两台电脑上都运行了这个脚本，用同一个 API Key。
        
    *   云端会把旧的踢下线（错误码 4000）。
        
    *   L964 : 如果发现连续被踢下线 3 次，脚本就会意识到“有分身在捣乱”，然后自动自杀（退出进程），并在日志里打印巨大的 DUPLICATE CLIENT DETECTED 警告。
        

## telnyx\_api.py：

```markdown
#!/usr/bin/env python3
"""
ClawdTalk AI Missions API client using only Python standard library.
Proxies all requests through ClawdTalk instead of calling Telnyx directly.
Usage: python telnyx_api.py <command> [args...]

Env vars: CLAWDTALK_API_KEY, CLAWDTALK_API_URL
Endpoints: https://clawdtalk.com/v1
Reads: skill-config.json
Writes: .missions_state.json
"""

import json
import os
import sys
import urllib.request
import urllib.error
import urllib.parse
from datetime import datetime, timezone
from pathlib import Path

SKILL_DIR = Path(__file__).resolve().parent.parent
SKILL_CONFIG = SKILL_DIR / "skill-config.json"
STATE_FILE = Path(".missions_state.json")

def _load_skill_config():
    """Load skill-config.json if it exists."""
    try:
        if SKILL_CONFIG.exists():
            return json.loads(SKILL_CONFIG.read_text())
    except Exception:
        pass
    return {}

_skill_config = _load_skill_config()

def _get_base_url():
    """Get API base URL from env var, skill-config.json, or default."""
    url = os.environ.get("CLAWDTALK_API_URL")
    if url:
        return url
    server = _skill_config.get("server")
    if server:
        return server.rstrip("/") + "/v1"
    return "https://clawdtalk.com/v1"

BASE_URL = _get_base_url()

def get_api_key():
    """Get API key from env var or skill-config.json."""
    key = os.environ.get("CLAWDTALK_API_KEY")
    if key:
        return key
    key = _skill_config.get("api_key")
    if key:
        return key
    print("ERROR: No API key found. Set CLAWDTALK_API_KEY or run setup.sh", file=sys.stderr)
    sys.exit(1)


def api_request(method: str, endpoint: str, data: dict = None) -> dict:
    """Make an API request to ClawdTalk."""
    url = f"{BASE_URL}{endpoint}"
    headers = {
        "Authorization": f"Bearer {get_api_key()}",
        "Content-Type": "application/json",
    }

    body = json.dumps(data).encode("utf-8") if data else None
    req = urllib.request.Request(url, data=body, headers=headers, method=method)

    try:
        with urllib.request.urlopen(req, timeout=60) as response:
            response_body = response.read().decode("utf-8")
            if response_body:
                return json.loads(response_body)
            return {}
    except urllib.error.HTTPError as e:
        error_body = e.read().decode("utf-8") if e.fp else ""
        print(f"HTTP Error {e.code}: {e.reason}", file=sys.stderr)
        if error_body:
            try:
                error_json = json.loads(error_body)
                print(f"Details: {json.dumps(error_json, indent=2)}", file=sys.stderr)
            except json.JSONDecodeError:
                print(f"Details: {error_body}", file=sys.stderr)
        sys.exit(1)
    except urllib.error.URLError as e:
        print(f"Connection Error: {e.reason}", file=sys.stderr)
        sys.exit(1)


def slugify(name: str) -> str:
    """Convert name to URL-safe slug."""
    import re

    slug = name.lower()
    slug = re.sub(r"[^a-z0-9]", "-", slug)
    slug = re.sub(r"-+", "-", slug)
    return slug.strip("-")


def load_state() -> dict:
    """Load state from file."""
    if STATE_FILE.exists():
        return json.loads(STATE_FILE.read_text())
    return {}


def save_state(state: dict):
    """Save state to file."""
    STATE_FILE.write_text(json.dumps(state, indent=2))


def get_mission_state(slug: str) -> dict:
    """Get state for a specific mission."""
    state = load_state()
    return state.get(slug, {})


def update_mission_state(slug: str, updates: dict):
    """Update state for a specific mission."""
    state = load_state()
    if slug not in state:
        state[slug] = {}
    state[slug].update(updates)
    save_state(state)


def remove_mission_state(slug: str):
    """Remove a mission from state."""
    state = load_state()
    if slug in state:
        del state[slug]
        save_state(state)


def save_memory(slug: str, key: str, value):
    """Save a piece of memory/data to the mission state."""
    state = load_state()
    if slug not in state:
        state[slug] = {}
    if "memory" not in state[slug]:
        state[slug]["memory"] = {}
    state[slug]["memory"][key] = value
    state[slug]["last_updated"] = (
        datetime.now(timezone.utc).isoformat().replace("+00:00", "Z")
    )
    save_state(state)
    print(f"Saved memory '{key}' for mission '{slug}'")


def get_memory(slug: str, key: str = None):
    """Get memory from mission state. If key is None, returns all memory."""
    state = get_mission_state(slug)
    memory = state.get("memory", {})
    if key:
        return memory.get(key)
    return memory


def append_memory(slug: str, key: str, item):
    """Append an item to a list in memory. Creates list if doesn't exist."""
    state = load_state()
    if slug not in state:
        state[slug] = {}
    if "memory" not in state[slug]:
        state[slug]["memory"] = {}
    if key not in state[slug]["memory"]:
        state[slug]["memory"][key] = []
    if not isinstance(state[slug]["memory"][key], list):
        state[slug]["memory"][key] = [state[slug]["memory"][key]]
    state[slug]["memory"][key].append(item)
    state[slug]["last_updated"] = (
        datetime.now(timezone.utc).isoformat().replace("+00:00", "Z")
    )
    save_state(state)
    print(
        f"Appended to memory '{key}' for mission '{slug}' (now {len(state[slug]['memory'][key])} items)"
    )


# ============================================================================
# MISSIONS API
# ============================================================================


def create_mission(name: str, instructions: str) -> str:
    """Create a new mission. Returns mission_id."""
    result = api_request(
        "POST", "/missions", {"name": name, "instructions": instructions}
    )
    mission = result.get("mission", result.get("data", result))
    mission_id = mission.get("id") or mission.get("mission_id")
    print(f"Created mission: {mission_id}")
    return mission_id


def get_mission(mission_id: str) -> dict:
    """Get mission details."""
    result = api_request("GET", f"/missions/{mission_id}")
    mission = result.get("mission", result.get("data", result))
    print(json.dumps(mission, indent=2))
    return mission


def list_missions(page_size: int = 20) -> list:
    """List all missions."""
    result = api_request("GET", f"/missions?page[size]={page_size}")
    missions = result.get("missions", result.get("data", []))
    for m in missions:
        mid = m.get("id") or m.get("mission_id")
        print(f"{mid}: {m.get('name', 'unnamed')}")
    return missions


# ============================================================================
# RUNS API
# ============================================================================


def create_run(mission_id: str, input_data: dict) -> str:
    """Create a new run. Returns run_id."""
    result = api_request(
        "POST", f"/missions/{mission_id}/runs", {"input": input_data}
    )
    run = result.get("data", result)
    run_id = run.get("run_id") or run.get("id")
    print(f"Created run: {run_id}")
    return run_id


def get_run(mission_id: str, run_id: str) -> dict:
    """Get run details."""
    result = api_request("GET", f"/missions/{mission_id}/runs/{run_id}")
    run = result.get("data", result)
    print(json.dumps(run, indent=2))
    return run


def update_run(
    mission_id: str,
    run_id: str,
    status: str = None,
    result_summary: str = None,
    result_payload: dict = None,
) -> dict:
    """Update a run's status or results."""
    data = {}
    if status:
        data["status"] = status
    if result_summary:
        data["result_summary"] = result_summary
    if result_payload:
        data["result_payload"] = result_payload

    result = api_request("PATCH", f"/missions/{mission_id}/runs/{run_id}", data)
    print(f"Updated run {run_id}: {status or 'updated'}")
    return result.get("data", {})


def list_runs(mission_id: str) -> list:
    """List runs for a mission."""
    result = api_request("GET", f"/missions/{mission_id}/runs")
    runs = result.get("data", [])
    for r in runs:
        print(f"{r['run_id']}: {r['status']}")
    return runs


# ============================================================================
# PLAN API
# ============================================================================


def create_plan(mission_id: str, run_id: str, steps: list) -> dict:
    """Create a plan with steps."""
    result = api_request(
        "POST", f"/missions/{mission_id}/runs/{run_id}/plan", {"steps": steps}
    )
    print(f"Created plan with {len(steps)} steps")
    return result.get("data", {})


def get_plan(mission_id: str, run_id: str) -> dict:
    """Get the plan for a run."""
    result = api_request("GET", f"/missions/{mission_id}/runs/{run_id}/plan")
    print(json.dumps(result.get("data", {}), indent=2))
    return result.get("data", {})


def update_plan_step(mission_id: str, run_id: str, step_id: str, status: str) -> dict:
    """Update a plan step's status. Valid statuses: pending, in_progress, completed, skipped, failed."""
    result = api_request(
        "PATCH",
        f"/missions/{mission_id}/runs/{run_id}/plan/steps/{step_id}",
        {"status": status},
    )
    print(f"Updated step '{step_id}': {status}")
    return result.get("data", {})


# ============================================================================
# EVENTS API
# ============================================================================


def log_event(
    mission_id: str,
    run_id: str,
    event_type: str,
    summary: str,
    agent_id: str = "claude-code",
    step_id: str = None,
    payload: dict = None,
) -> dict:
    """Log an event to the run."""
    data = {
        "type": event_type,
        "summary": summary,
    }
    if agent_id:
        data["agent_id"] = agent_id
    if step_id:
        data["step_id"] = step_id
    if payload:
        data["payload"] = payload

    result = api_request(
        "POST", f"/missions/{mission_id}/runs/{run_id}/events", data
    )
    print(f"Logged event: {summary}")
    return result.get("data", {})


def list_events(mission_id: str, run_id: str) -> list:
    """List events for a run."""
    result = api_request("GET", f"/missions/{mission_id}/runs/{run_id}/events")
    events = result.get("data", [])
    for e in events:
        print(f"[{e.get('type')}] {e.get('summary')}")
    return events


# ============================================================================
# ASSISTANTS API
# ============================================================================


def create_assistant(
    name: str,
    instructions: str,
    greeting: str,
    features: list = None,  # defaults to ["telephony"]
    model: str = "openai/gpt-4o",
    tools: list = None,
    description: str = None,
) -> str:
    """Create an AI assistant. Returns assistant_id.

    Voice settings, transcription, and telephony defaults are applied
    server-side. Pass extra Telnyx-specific config via extra_config if needed.

    Tools can include any combination of:
      - {"type": "hangup", "hangup": {"description": "..."}}
      - {"type": "webhook", "webhook": {"name": "...", "description": "...", "url": "...", ...}}
      - {"type": "transfer", "transfer": {"targets": [{"name": "...", "to": "..."}], "from": "...", ...}}
      - {"type": "handoff", "handoff": {"ai_assistants": [{"name": "...", "id": "..."}], ...}}
      - {"type": "retrieval", "retrieval": {"bucket_ids": ["..."], ...}}
      - {"type": "refer", "refer": {"targets": [{"name": "...", "sip_address": "..."}], ...}}
      - {"type": "send_dtmf", "send_dtmf": {}}
      - {"type": "send_message", "send_message": {}}

    If tools is None, defaults to a hangup tool.
    """
    if tools is None:
        tools = [
            {
                "type": "hangup",
                "hangup": {
                    "description": "To be used whenever the conversation has ended and it would be appropriate to hangup the call."
                },
            },
            {
                "type": "send_dtmf",
                "send_dtmf": {},
            },
        ]

    data = {
        "name": name,
        "model": model,
        "instructions": instructions,
        "greeting": greeting,
        "tools": tools,
        "enabled_features": features or ["telephony", "messaging"],
    }
    if description:
        data["description"] = description

    result = api_request("POST", "/assistants", data)
    assistant = result.get("assistant", result)
    assistant_id = assistant.get("id")
    print(f"Created assistant: {assistant_id}")
    return assistant_id


def list_assistants(
    page_size: int = 25, page_number: int = 1, name_filter: str = None
) -> list:
    """List assistants with optional name filter and pagination.

    Args:
        name_filter: Filter assistants by name (substring match).
        page_number: Page number (1-indexed).
        page_size: Results per page.
    """
    params = f"pageSize={page_size}&page={page_number}"
    if name_filter:
        params += f"&name={urllib.parse.quote(name_filter)}"

    result = api_request("GET", f"/assistants?{params}")
    assistants = result.get("assistants", result.get("data", []))

    meta = result.get("meta", {})
    total = meta.get("total_results") or meta.get("total") or len(assistants)
    total_pages = meta.get("total_pages", 1)

    for a in assistants:
        aid = a.get("id") or a.get("assistant_id")
        name = a.get("name", "unnamed")
        model = a.get("model", "")
        features = a.get("enabled_features", [])
        print(f"{aid}: {name} (model={model}, features={features})")

    print(f"\nPage {page_number}/{total_pages} ({total} total)", file=sys.stderr)
    return assistants


def get_assistant(assistant_id: str) -> dict:
    """Get assistant details."""
    result = api_request("GET", f"/assistants/{assistant_id}")
    assistant = result.get("assistant", result)
    print(json.dumps(assistant, indent=2))
    return assistant


def update_assistant(assistant_id: str, updates: dict) -> dict:
    """Update an assistant. Accepts any fields from create_assistant."""
    result = api_request("PATCH", f"/assistants/{assistant_id}", updates)
    assistant = result.get("assistant", result)
    print(f"Updated assistant {assistant_id}")
    return assistant


def get_assistant_connection_id(assistant_id: str, feature: str = "telephony") -> str:
    """Get the connection ID for an assistant (texml_app_id or messaging_profile_id)."""
    result = api_request(
        "GET", f"/assistants/{assistant_id}/connection-id?feature={feature}"
    )

    conn_id = result.get("connection_id")
    if conn_id:
        print(f"Connection ID: {conn_id}")
    else:
        print(f"No connection ID found for {feature}", file=sys.stderr)
    return conn_id


# ============================================================================
# PHONE NUMBERS API
# ============================================================================


def list_phone_numbers() -> list:
    """List phone numbers."""
    result = api_request("GET", "/numbers/account-phones")
    numbers = result.get("data", [])

    for n in numbers:
        status = "available" if not n.get("connection_id") else "assigned"
        print(f"{n['id']}: {n['phone_number']} [{status}]")

    return numbers


def get_available_phone_number(prefer_hd_voice: bool = True) -> tuple:
    """Get first available phone number. Returns (id, phone_number) or (None, None).

    When prefer_hd_voice is True, prioritizes numbers that support HD voice,
    but falls back to non-HD numbers if none are available.
    """
    result = api_request("GET", "/numbers/account-phones/available")
    phone = result.get("phone")

    if not phone:
        print("ERROR: No available phone numbers found", file=sys.stderr)
        return None, None

    print(f"Found available: {phone['phone_number']}")
    return phone["id"], phone["phone_number"]


def assign_phone_number(
    phone_number_id: str,
    connection_id: str,
    connection_type: str = "voice",
) -> dict:
    """Assign a phone number to a connection."""
    data = {
        "connection_id": connection_id,
        "type": connection_type,
    }

    result = api_request("PATCH", f"/numbers/account-phones/{phone_number_id}", data)
    print(f"Assigned phone number {phone_number_id}")
    return result.get("data", {})


# ============================================================================
# SCHEDULED EVENTS API
# ============================================================================


def schedule_call(
    assistant_id: str,
    end_user_phone: str,
    agent_phone: str,
    scheduled_time: str,
    mission_id: str,
    mission_run_id: str,
    step_id: str = None,
) -> str:
    """Schedule a phone call. Returns event id.

    When step_id is provided, the server automatically updates the corresponding
    plan step to 'completed' when the call finishes, and marks the mission as
    'succeeded' once all scheduled events reach a terminal state.
    """
    data = {
        "channel": "call",
        "to": end_user_phone,
        "from": agent_phone,
        "scheduled_at": scheduled_time,
        "mission_id": mission_id,
        "run_id": mission_run_id,
    }
    if step_id:
        data["step_id"] = step_id

    result = api_request(
        "POST", f"/assistants/{assistant_id}/events", data
    )
    event = result.get("event", result)
    event_id = event.get("id")
    print(f"Scheduled call: {event_id}")
    return event_id


def schedule_sms(
    assistant_id: str,
    end_user_phone: str,
    agent_phone: str,
    scheduled_time: str,
    text: str,
    mission_id: str = None,
    mission_run_id: str = None,
    step_id: str = None,
) -> str:
    """Schedule an SMS. Returns event id.

    When mission_id/run_id/step_id are provided, the server automatically
    updates the plan step and mission status when the SMS completes.
    """
    data = {
        "channel": "sms",
        "to": end_user_phone,
        "from": agent_phone,
        "scheduled_at": scheduled_time,
        "text_body": text,
    }
    if mission_id:
        data["mission_id"] = mission_id
    if mission_run_id:
        data["run_id"] = mission_run_id
    if step_id:
        data["step_id"] = step_id

    result = api_request(
        "POST", f"/assistants/{assistant_id}/events", data
    )
    event = result.get("event", result)
    event_id = event.get("id")
    print(f"Scheduled SMS: {event_id}")
    return event_id


def get_scheduled_event(assistant_id: str, event_id: str) -> dict:
    """Get scheduled event status including call_status for phone calls."""
    result = api_request(
        "GET", f"/assistants/{assistant_id}/events/{event_id}"
    )
    event = result.get("event", result)
    status = event.get("status", "unknown")
    call_status = event.get("call_status")
    conv_id = event.get("conversation_id")
    retry_count = event.get("retry_count", 0)
    parts = [f"Status: {status}"]
    if call_status:
        parts.append(f"call_status: {call_status}")
    if conv_id:
        parts.append(f"conversation_id: {conv_id}")
    if retry_count > 0:
        parts.append(f"retry_count: {retry_count}")
    print(", ".join(parts))
    return event


def delete_scheduled_event(assistant_id: str, event_id: str):
    """Delete a scheduled event."""
    api_request(
        "DELETE", f"/assistants/{assistant_id}/events/{event_id}"
    )
    print(f"Deleted scheduled event: {event_id}")


def list_scheduled_events(assistant_id: str) -> list:
    """List scheduled events for an assistant."""
    result = api_request("GET", f"/assistants/{assistant_id}/events")
    events = result.get("events", result.get("data", []))
    for e in events:
        parts = [f"{e.get('id')}: {e.get('status')}"]
        call_status = e.get("call_status")
        if call_status:
            parts.append(f"call_status={call_status}")
        print(", ".join(parts))
    return events


# ============================================================================
# MISSION RUN AGENTS API (Linking Telnyx agents to mission runs)
# ============================================================================


def link_telnyx_agent(mission_id: str, run_id: str, telnyx_agent_id: str) -> dict:
    """Link a Telnyx agent (assistant) to a mission run."""
    data = {"telnyx_agent_id": telnyx_agent_id}
    result = api_request(
        "POST", f"/missions/{mission_id}/runs/{run_id}/agents", data
    )
    print(f"Linked agent {telnyx_agent_id} to run {run_id}")
    return result.get("data", {})


def list_linked_agents(mission_id: str, run_id: str) -> list:
    """List Telnyx agents linked to a mission run."""
    result = api_request(
        "GET", f"/missions/{mission_id}/runs/{run_id}/agents"
    )
    agents = result.get("data", [])
    for a in agents:
        print(f"Agent: {a.get('telnyx_agent_id')}")
    return agents


def unlink_telnyx_agent(mission_id: str, run_id: str, telnyx_agent_id: str):
    """Unlink a Telnyx agent from a mission run."""
    api_request(
        "DELETE",
        f"/missions/{mission_id}/runs/{run_id}/agents/{telnyx_agent_id}",
    )
    print(f"Unlinked agent {telnyx_agent_id} from run {run_id}")


# ============================================================================
# CONVERSATION INSIGHTS API
# ============================================================================


def get_conversation_insights(conversation_id: str) -> list:
    """Get insights from a conversation."""
    result = api_request(
        "GET", f"/missions/conversations/{conversation_id}/insights"
    )
    insights = result.get("data", [])

    for insight in insights:
        if insight.get("status") == "completed":
            for ci in insight.get("conversation_insights", []):
                print(f"Insight: {ci.get('result')}")

    return insights


# ============================================================================
# HIGH-LEVEL WORKFLOW FUNCTIONS
# ============================================================================


def init_mission(
    name: str, instructions: str, user_request: str, plan_steps: list = None
) -> tuple:
    """
    Initialize a mission with run and optional plan.
    Returns (mission_id, run_id).
    Resumes existing mission if found.
    """
    slug = slugify(name)
    existing = get_mission_state(slug)

    if existing.get("mission_id") and existing.get("run_id"):
        print(f"Resuming existing mission: {slug}")
        return existing["mission_id"], existing["run_id"]

    # Create new mission
    mission_id = create_mission(name, instructions)
    update_mission_state(
        slug,
        {
            "mission_name": name,
            "mission_id": mission_id,
            "created_at": datetime.now(timezone.utc).isoformat().replace("+00:00", "Z"),
        },
    )

    # Create run
    run_id = create_run(mission_id, {"original_request": user_request})
    update_mission_state(slug, {"run_id": run_id})

    # Create plan if provided
    if plan_steps:
        create_plan(mission_id, run_id, plan_steps)

    # Set running
    update_run(mission_id, run_id, status="running")

    return mission_id, run_id


def setup_voice_agent(
    mission_slug: str,
    name: str,
    instructions: str,
    greeting: str,
    tools: list = None,
    model: str = "openai/gpt-4o",
) -> tuple:
    """
    Create voice assistant, assign phone number, and link to mission run.
    Returns (assistant_id, phone_number).

    Voice settings, transcription, and telephony defaults are applied server-side.
    """
    existing = get_mission_state(mission_slug)

    if existing.get("assistant_id") and existing.get("agent_phone"):
        print(f"Using existing assistant: {existing['assistant_id']}")
        return existing["assistant_id"], existing["agent_phone"]

    # Create assistant
    kwargs = {}
    if tools is not None:
        kwargs["tools"] = tools
    assistant_id = create_assistant(
        name, instructions, greeting, ["telephony", "messaging"], model=model, **kwargs
    )
    update_mission_state(mission_slug, {"assistant_id": assistant_id})

    # Link agent to mission run if IDs are available
    mission_id = existing.get("mission_id")
    run_id = existing.get("run_id")
    if mission_id and run_id:
        link_telnyx_agent(mission_id, run_id, assistant_id)

    # Get available phone number
    phone_id, phone_number = get_available_phone_number()
    if not phone_id:
        return assistant_id, None

    # Get connection ID and assign
    connection_id = get_assistant_connection_id(assistant_id, "telephony")
    if connection_id:
        assign_phone_number(phone_id, connection_id, "voice")
        update_mission_state(
            mission_slug, {"agent_phone": phone_number, "phone_number_id": phone_id}
        )

    return assistant_id, phone_number


def complete_mission(
    mission_slug: str, mission_id: str, run_id: str, summary: str, payload: dict = None
):
    """Complete a mission and clean up state."""
    update_run(
        mission_id,
        run_id,
        status="succeeded",
        result_summary=summary,
        result_payload=payload,
    )
    remove_mission_state(mission_slug)
    print(f"Mission '{mission_slug}' completed successfully")


# ============================================================================
# CLI INTERFACE
# ============================================================================


def print_usage():
    """Print usage information."""
    print("""
ClawdTalk AI Missions API Client

Usage: python telnyx_api.py <command> [args...]

Commands:
  check-key                          Verify API key is set

  Missions:
    create-mission <name> <instructions>
    get-mission <mission_id>
    list-missions

  Runs:
    create-run <mission_id> <input_json>
    get-run <mission_id> <run_id>
    update-run <mission_id> <run_id> <status>
    list-runs <mission_id>

  Plan:
    create-plan <mission_id> <run_id> <steps_json>
    get-plan <mission_id> <run_id>
    update-step <mission_id> <run_id> <step_id> <status>
      status: pending, in_progress, completed, skipped, failed

  Events:
    log-event <mission_id> <run_id> <type> <summary> <step_id> [payload_json]
    list-events <mission_id> <run_id>

  Assistants:
    create-assistant <name> <instructions> <greeting> [options_json]
      options_json keys: features, model, tools, description
      Voice/transcription/telephony defaults applied server-side.
      Tool types: hangup, webhook, transfer, handoff, retrieval, refer,
        send_dtmf, send_message
    list-assistants [--name=<filter>] [--page=<n>] [--size=<n>]
    get-assistant <assistant_id>
    update-assistant <assistant_id> <updates_json>
    get-connection-id <assistant_id> [telephony|messaging]

  Phone Numbers:
    list-phones
    get-available-phone
    assign-phone <phone_id> <connection_id> [voice|sms]

  Scheduled Events:
    schedule-call <assistant_id> <to_phone> <from_phone> <datetime> <mission_id> <run_id> [step_id]
      step_id links to a plan step — server auto-syncs step status when call completes
    schedule-sms <assistant_id> <to_phone> <from_phone> <datetime> <text> [mission_id] [run_id] [step_id]
      mission_id/run_id/step_id enable auto-sync of plan steps and mission status
    get-event <assistant_id> <event_id>
    cancel-scheduled-event <assistant_id> <event_id>
    list-events-assistant <assistant_id>

  Insights (conversation results):
    get-insights <conversation_id>

  Mission Run Agents (linking agents to runs):
    link-agent <mission_id> <run_id> <assistant_id>
    list-linked-agents <mission_id> <run_id>
    unlink-agent <mission_id> <run_id> <assistant_id>

  State:
    list-state                       List all missions in state file
    get-state <slug>                 Get state for a mission
    remove-state <slug>              Remove mission from state

  Memory (SAVE OFTEN!):
    save-memory <slug> <key> <value_json>   Save data to mission memory
    get-memory <slug> [key]                 Get memory (all or specific key)
    append-memory <slug> <key> <item_json>  Append item to a list in memory

  High-level:
    init <name> <instructions> <request> [steps_json]
    setup-agent <slug> <name> <instructions> <greeting>
    complete <slug> <mission_id> <run_id> <summary> [payload_json]

Examples:
  python telnyx_api.py create-mission "Find contractors" "Call and negotiate"
  python telnyx_api.py create-run mis_abc123 '{"request": "Find window washers"}'
  python telnyx_api.py schedule-call ast_xyz "+15551234567" "+15559876543" "2024-12-01T15:00:00Z" mis_abc run_def call_1
""")


def main():
    if len(sys.argv) < 2:
        print_usage()
        sys.exit(1)

    cmd = sys.argv[1]
    args = sys.argv[2:]

    try:
        # Basic
        if cmd == "check-key":
            key = get_api_key()
            print(f"API key configured: {key[:8]}...{key[-4:]}")

        # Missions
        elif cmd == "create-mission":
            create_mission(args[0], args[1])
        elif cmd == "get-mission":
            get_mission(args[0])
        elif cmd == "list-missions":
            list_missions()

        # Runs
        elif cmd == "create-run":
            create_run(args[0], json.loads(args[1]))
        elif cmd == "get-run":
            get_run(args[0], args[1])
        elif cmd == "update-run":
            update_run(args[0], args[1], status=args[2])
        elif cmd == "list-runs":
            list_runs(args[0])

        # Plan
        elif cmd == "create-plan":
            create_plan(args[0], args[1], json.loads(args[2]))
        elif cmd == "get-plan":
            get_plan(args[0], args[1])
        elif cmd == "update-step":
            update_plan_step(args[0], args[1], args[2], args[3])

        # Events
        elif cmd == "log-event":
            # log-event <mission_id> <run_id> <type> <summary> <step_id> [payload_json]
            # step_id is required - use "-" if event doesn't belong to a specific step
            if len(args) < 5:
                print("ERROR: log-event requires at least 5 arguments: <mission_id> <run_id> <type> <summary> <step_id>", file=sys.stderr)
                print('Use "-" for step_id if event doesn\'t belong to a specific step', file=sys.stderr)
                sys.exit(1)
            if args[4].startswith("{") or args[4].startswith("["):
                print("ERROR: step_id appears to be JSON. You likely forgot the step_id argument.", file=sys.stderr)
                print("Expected: log-event <mission_id> <run_id> <type> <summary> <step_id> [payload_json]", file=sys.stderr)
                print('Use "-" for step_id if event doesn\'t belong to a specific step', file=sys.stderr)
                sys.exit(1)
            step_id = args[4] if args[4] != "-" else None
            payload = json.loads(args[5]) if len(args) > 5 else None
            log_event(
                args[0], args[1], args[2], args[3], step_id=step_id, payload=payload
            )
        elif cmd == "list-events":
            list_events(args[0], args[1])

        # Assistants
        elif cmd == "create-assistant":
            # create-assistant <name> <instructions> <greeting> [features_or_options_json]
            opts = {}
            if len(args) > 3:
                parsed = json.loads(args[3])
                if isinstance(parsed, dict):
                    opts = parsed
            create_assistant(
                args[0],
                args[1],
                args[2],
                features=opts.pop("features", None) or opts.pop("enabled_features", None),
                **opts,
            )
        elif cmd == "list-assistants":
            # list-assistants [--name=<filter>] [--page=<n>] [--size=<n>]
            name_filter = None
            page_num = 1
            page_size = 25
            for a in args:
                if a.startswith("--name="):
                    name_filter = a.split("=", 1)[1]
                elif a.startswith("--page="):
                    page_num = int(a.split("=", 1)[1])
                elif a.startswith("--size="):
                    page_size = int(a.split("=", 1)[1])
            list_assistants(
                page_size=page_size, page_number=page_num, name_filter=name_filter
            )
        elif cmd == "get-assistant":
            get_assistant(args[0])
        elif cmd == "update-assistant":
            updates = json.loads(args[1])
            update_assistant(args[0], updates)
        elif cmd == "get-connection-id":
            feature = args[1] if len(args) > 1 else "telephony"
            get_assistant_connection_id(args[0], feature)

        # Phone Numbers
        elif cmd == "list-phones":
            list_phone_numbers()
        elif cmd == "get-available-phone":
            get_available_phone_number()
        elif cmd == "assign-phone":
            conn_type = args[2] if len(args) > 2 else "voice"
            assign_phone_number(args[0], args[1], conn_type)

        # Scheduled Events
        elif cmd == "schedule-call":
            # schedule-call <assistant_id> <to> <from> <datetime> <mission_id> <run_id> [step_id]
            step_id = args[6] if len(args) > 6 else None
            schedule_call(args[0], args[1], args[2], args[3], args[4], args[5], step_id)
        elif cmd == "schedule-sms":
            # schedule-sms <assistant_id> <to> <from> <datetime> <text> [mission_id] [run_id] [step_id]
            sms_mission_id = args[5] if len(args) > 5 else None
            sms_run_id = args[6] if len(args) > 6 else None
            sms_step_id = args[7] if len(args) > 7 else None
            schedule_sms(args[0], args[1], args[2], args[3], args[4], sms_mission_id, sms_run_id, sms_step_id)
        elif cmd == "get-event":
            get_scheduled_event(args[0], args[1])
        elif cmd == "cancel-scheduled-event":
            delete_scheduled_event(args[0], args[1])
        elif cmd == "list-events-assistant":
            list_scheduled_events(args[0])

        # Insights (conversation results)
        elif cmd == "get-insights":
            get_conversation_insights(args[0])

        # Mission Run Agents (linking)
        elif cmd == "link-agent":
            link_telnyx_agent(args[0], args[1], args[2])
        elif cmd == "list-linked-agents":
            list_linked_agents(args[0], args[1])
        elif cmd == "unlink-agent":
            unlink_telnyx_agent(args[0], args[1], args[2])

        # State management
        elif cmd == "list-state":
            state = load_state()
            for slug, data in state.items():
                print(
                    f"{slug}: {data.get('mission_name')} [{data.get('status', 'unknown')}]"
                )
        elif cmd == "get-state":
            state = get_mission_state(args[0])
            print(json.dumps(state, indent=2))
        elif cmd == "remove-state":
            remove_mission_state(args[0])
            print(f"Removed {args[0]} from state")

        # Memory
        elif cmd == "save-memory":
            value = (
                json.loads(args[2])
                if args[2].startswith("{") or args[2].startswith("[")
                else args[2]
            )
            save_memory(args[0], args[1], value)
        elif cmd == "get-memory":
            key = args[1] if len(args) > 1 else None
            memory = get_memory(args[0], key)
            if memory is not None:
                print(
                    json.dumps(memory, indent=2)
                    if isinstance(memory, (dict, list))
                    else memory
                )
            else:
                print("No memory found" if key else "{}")
        elif cmd == "append-memory":
            item = (
                json.loads(args[2])
                if args[2].startswith("{") or args[2].startswith("[")
                else args[2]
            )
            append_memory(args[0], args[1], item)

        # High-level
        elif cmd == "init":
            steps = json.loads(args[3]) if len(args) > 3 else None
            init_mission(args[0], args[1], args[2], steps)
        elif cmd == "setup-agent":
            # setup-agent <slug> <name> <instructions> <greeting> [options_json]
            opts = json.loads(args[4]) if len(args) > 4 else {}
            setup_voice_agent(args[0], args[1], args[2], args[3], **opts)
        elif cmd == "complete":
            payload = json.loads(args[4]) if len(args) > 4 else None
            complete_mission(args[0], args[1], args[2], args[3], payload)

        else:
            print(f"Unknown command: {cmd}", file=sys.stderr)
            print_usage()
            sys.exit(1)

    except IndexError:
        print(f"Missing arguments for command: {cmd}", file=sys.stderr)
        print_usage()
        sys.exit(1)
    except json.JSONDecodeError as e:
        print(f"Invalid JSON: {e}", file=sys.stderr)
        sys.exit(1)


if __name__ == "__main__":
    main()

```

### 基础通信 (L61-91)

*   api\_request : 封装了向 ClawdTalk API 发送 HTTP 请求的逻辑。它不依赖 requests 库，而是用 Python 原生的 urllib ，为了减少依赖。
    

### 状态管理 (L103-181)

*   它会在本地生成一个 .missions\_state.json 文件。
    
*   save\_memory / get\_memory : 就像游戏的存档功能。如果任务执行到一半中断了，它可以把当前进度（比如“已经打了 3 家电话”）存起来，下次继续。
    

### 资源管理 (L475-518)

*   get\_available\_phone\_number : 去仓库找一个还没用的电话号码。
    
*   assign\_phone\_number : 把这个号码分配给某个 AI 助手。
    
*   create\_assistant : 创建一个新的 AI 助手配置（设置它的提示词、问候语）。
    

### 任务编排 (L222-301)

*   create\_mission : 创建一个新任务（比如“装修询价”）。
    
*   create\_run : 开始执行这个任务。
    
*   create\_plan : 制定详细计划（Step 1: 搜索；Step 2: 打电话...）。
    

### 调度 (L525-595)

*   schedule\_call : 安排 AI 在明天下午 3 点给某人打电话。
    
*   schedule\_sms : 安排 AI 发送定时短信。
    

## sms.sh

```markdown
#!/bin/bash
#
# ClawdTalk SMS — Send and list SMS messages
#
# Usage:
#   sms.sh send +1234567890 "Hello, world!"
#   sms.sh send +1234567890 "Message" --media https://example.com/image.jpg
#   sms.sh list [--limit 20] [--contact +1234567890]
#   sms.sh conversations
#
# Env vars: none
# Endpoints: https://clawdtalk.com
# Reads: skill-config.json
# Writes: none

set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
SKILL_DIR="$(dirname "$SCRIPT_DIR")"
CONFIG_FILE="$SKILL_DIR/skill-config.json"

# ─── Load config ────────────────────────────────────────────────────────────

if [[ ! -f "$CONFIG_FILE" ]]; then
  echo "Error: skill-config.json not found. Run setup.sh first." >&2
  exit 1
fi

API_KEY=$(jq -r '.api_key // empty' "$CONFIG_FILE")
SERVER=$(jq -r '.server // "https://clawdtalk.com"' "$CONFIG_FILE")

if [[ -z "$API_KEY" || "$API_KEY" == "null" ]]; then
  echo "Error: No API key configured. Add api_key to skill-config.json" >&2
  exit 1
fi

# ─── Helper functions ───────────────────────────────────────────────────────

api_call() {
  local method="$1"
  local endpoint="$2"
  local data="${3:-}"
  
  local url="${SERVER}${endpoint}"
  local args=(
    -s -S
    -X "$method"
    -H "Authorization: Bearer $API_KEY"
    -H "Content-Type: application/json"
  )
  
  if [[ -n "$data" ]]; then
    args+=(-d "$data")
  fi
  
  curl "${args[@]}" "$url"
}

show_help() {
  cat << 'EOF'
ClawdTalk SMS — Send and receive text messages

USAGE:
  sms.sh send <to> <message> [--media <url>]
  sms.sh list [--limit N] [--contact +1xxx]
  sms.sh conversations

COMMANDS:
  send          Send an SMS/MMS message
  list          List message history
  conversations List conversation threads

EXAMPLES:
  # Send a text
  sms.sh send +13125551234 "Hey, what's up?"

  # Send with image (MMS)
  sms.sh send +13125551234 "Check this out" --media https://example.com/photo.jpg

  # List recent messages
  sms.sh list --limit 10

  # List messages with a specific contact
  sms.sh list --contact +13125551234

  # Get conversation threads
  sms.sh conversations
EOF
}

# ─── Commands ───────────────────────────────────────────────────────────────

cmd_send() {
  local to=""
  local message=""
  local media_urls=()
  
  while [[ $# -gt 0 ]]; do
    case "$1" in
      --media)
        media_urls+=("$2")
        shift 2
        ;;
      *)
        if [[ -z "$to" ]]; then
          to="$1"
        elif [[ -z "$message" ]]; then
          message="$1"
        else
          message="$message $1"
        fi
        shift
        ;;
    esac
  done
  
  if [[ -z "$to" || -z "$message" ]]; then
    echo "Usage: sms.sh send <to> <message> [--media <url>]" >&2
    exit 1
  fi
  
  # Build JSON payload
  local payload
  if [[ ${#media_urls[@]} -gt 0 ]]; then
    local media_json
    media_json=$(printf '%s\n' "${media_urls[@]}" | jq -R . | jq -s .)
    payload=$(jq -n --arg to "$to" --arg msg "$message" --argjson media "$media_json" \
      '{to: $to, message: $msg, media_urls: $media}')
  else
    payload=$(jq -n --arg to "$to" --arg msg "$message" '{to: $to, message: $msg}')
  fi
  
  local response
  response=$(api_call POST "/v1/messages/send" "$payload")
  
  # Check for error
  if echo "$response" | jq -e '.error' >/dev/null 2>&1; then
    local err_msg
    err_msg=$(echo "$response" | jq -r '.error.message // .error')
    echo "Error: $err_msg" >&2
    exit 1
  fi
  
  # Success output
  local msg_id from_num
  msg_id=$(echo "$response" | jq -r '.id // "unknown"')
  from_num=$(echo "$response" | jq -r '.from // "unknown"')
  
  echo "✓ Message sent"
  echo "  ID: $msg_id"
  echo "  From: $from_num"
  echo "  To: $to"
}

cmd_list() {
  local limit=20
  local contact=""
  local direction=""
  
  while [[ $# -gt 0 ]]; do
    case "$1" in
      --limit)
        limit="$2"
        shift 2
        ;;
      --contact)
        contact="$2"
        shift 2
        ;;
      --direction)
        direction="$2"
        shift 2
        ;;
      *)
        shift
        ;;
    esac
  done
  
  local query="?limit=$limit"
  [[ -n "$contact" ]] && query="$query&contact=$contact"
  [[ -n "$direction" ]] && query="$query&direction=$direction"
  
  local response
  response=$(api_call GET "/v1/messages$query")
  
  if echo "$response" | jq -e '.error' >/dev/null 2>&1; then
    echo "Error: $(echo "$response" | jq -r '.error.message // .error')" >&2
    exit 1
  fi
  
  # Format output
  echo "$response" | jq -r '.messages[] | "\(.direction | if . == "inbound" then "←" else "→" end) \(.created_at | split("T")[0]) \(if .direction == "inbound" then .from else .to end): \(.body[:60])\(if (.body | length) > 60 then "..." else "" end)"'
  
  local total
  total=$(echo "$response" | jq -r '.pagination.total')
  echo ""
  echo "Total: $total messages"
}

cmd_conversations() {
  local response
  response=$(api_call GET "/v1/messages/conversations")
  
  if echo "$response" | jq -e '.error' >/dev/null 2>&1; then
    echo "Error: $(echo "$response" | jq -r '.error.message // .error')" >&2
    exit 1
  fi
  
  echo "$response" | jq -r '.conversations[] | "\(.contact): \(.last_message[:50])\(if (.last_message | length) > 50 then "..." else "" end)"'
}

# ─── Main ───────────────────────────────────────────────────────────────────

main() {
  if [[ $# -eq 0 ]]; then
    show_help
    exit 0
  fi
  
  local cmd="$1"
  shift
  
  case "$cmd" in
    send)
      cmd_send "$@"
      ;;
    list)
      cmd_list "$@"
      ;;
    conversations)
      cmd_conversations "$@"
      ;;
    -h|--help|help)
      show_help
      ;;
    *)
      echo "Unknown command: $cmd" >&2
      echo "Run 'sms.sh --help' for usage." >&2
      exit 1
      ;;
  esac
}

main "$@"

```

这个脚本让 AI（或者你）可以通过命令行发送短信，或者查看短信记录。

*   发送短信 (L93) :
    
    *   sms.sh send +1234567890 "Hello"
        
    *   它调用 POST /v1/messages/send 接口。
        
    *   支持 --media 发送图片（MMS）。
        
*   查看短信 (L155) :
    
    *   sms.sh list --contact +1234567890
        
    *   它调用 GET /v1/messages 接口。
        
    *   这对于调试 AI 的短信回复非常有用。
        
*   查看对话列表 (L201) :
    
    *   sms.sh conversations
        
    *   列出最近和谁聊过天。
        

## call.sh

```markdown
#!/usr/bin/env bash
#
# ClawdTalk Outbound Call Script
# Initiates an outbound call to user's phone or an external number
#
# Usage:
#   ./scripts/call.sh                                        # Call your phone
#   ./scripts/call.sh "Hey, what's up?"                      # Call with greeting
#   ./scripts/call.sh --to +15551234567                      # Call external (paid only)
#   ./scripts/call.sh --to +1555... --purpose "Schedule meeting"  # External with purpose
#   ./scripts/call.sh status <call_id>                       # Check call status
#   ./scripts/call.sh end <call_id>                          # End an active call
#
# Env vars: none
# Endpoints: https://clawdtalk.com
# Reads: skill-config.json
# Writes: none

set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
SKILL_DIR="$(dirname "$SCRIPT_DIR")"
CONFIG_FILE="$SKILL_DIR/skill-config.json"

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

error() { echo -e "${RED}Error:${NC} $1" >&2; exit 1; }
info() { echo -e "${GREEN}$1${NC}"; }
warn() { echo -e "${YELLOW}$1${NC}"; }

# Load config
[[ -f "$CONFIG_FILE" ]] || error "Config not found. Run ./setup.sh first."

# Resolve env vars in config
resolve_config() {
  local config
  config=$(cat "$CONFIG_FILE")
  
  # Find .env files
  local env_files=(
    "$HOME/.openclaw/.env"
    "$HOME/.clawdbot/.env"
    "$SKILL_DIR/.env"
  )
  
  for env_file in "${env_files[@]}"; do
    if [[ -f "$env_file" ]]; then
      while IFS='=' read -r key value; do
        [[ -z "$key" || "$key" =~ ^# ]] && continue
        value="${value%\"}"
        value="${value#\"}"
        config="${config//\$\{$key\}/$value}"
      done < "$env_file"
    fi
  done
  
  echo "$config"
}

CONFIG=$(resolve_config)
API_KEY=$(echo "$CONFIG" | jq -r '.api_key // empty')
SERVER=$(echo "$CONFIG" | jq -r '.server // "https://clawdtalk.com"')

[[ -n "$API_KEY" ]] || error "API key not configured. Run ./setup.sh"

# API helper
api() {
  local method="$1"
  local endpoint="$2"
  local data="${3:-}"
  
  local args=(-s -X "$method" -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json")
  [[ -n "$data" ]] && args+=(-d "$data")
  
  curl "${args[@]}" "${SERVER}${endpoint}"
}

# Commands
cmd_call() {
  local greeting=""
  local to_number=""
  local purpose=""
  
  # Parse arguments
  while [[ $# -gt 0 ]]; do
    case "$1" in
      --to)
        to_number="$2"
        shift 2
        ;;
      --purpose|--context)
        purpose="$2"
        shift 2
        ;;
      -*)
        error "Unknown option: $1"
        ;;
      *)
        greeting="$1"
        shift
        ;;
    esac
  done
  
  # Build payload
  local payload='{}'
  
  # Smart detection: if greeting looks like a phone number and no --to provided, treat it as --to
  if [[ -z "$to_number" && -n "$greeting" && "$greeting" =~ ^\+?[0-9]{10,15}$ ]]; then
    warn "Detected phone number in greeting, treating as --to target"
    to_number="$greeting"
    greeting=""
  fi
  
  # Start with base object
  if [[ -n "$to_number" ]]; then
    payload=$(jq -n --arg t "$to_number" '{to: $t}')
  fi
  
  # Add greeting if provided
  if [[ -n "$greeting" ]]; then
    payload=$(echo "$payload" | jq --arg g "$greeting" '. + {greeting: $g}')
  fi
  
  # Add context with purpose for external calls
  if [[ -n "$purpose" ]]; then
    payload=$(echo "$payload" | jq --arg p "$purpose" '. + {context: {purpose: $p}}')
  fi
  
  if [[ -n "$to_number" ]]; then
    info "Initiating outbound call to $to_number..."
  else
    info "Initiating outbound call to your phone..."
  fi
  
  local result
  result=$(api POST "/v1/calls" "$payload")
  
  local status
  status=$(echo "$result" | jq -r '.status // .error.code // "unknown"')
  
  if [[ "$status" == "initiating" || "$status" == "ringing" ]]; then
    local call_id
    call_id=$(echo "$result" | jq -r '.call_id')
    info "Call initiated: $call_id"
    echo "$result" | jq .
  else
    error "Failed to initiate call: $(echo "$result" | jq -r '.error.message // .message // "Unknown error"')"
  fi
}

cmd_status() {
  local call_id="$1"
  [[ -n "$call_id" ]] || error "Usage: $0 status <call_id>"
  
  api GET "/v1/calls/$call_id" | jq .
}

cmd_end() {
  local call_id="$1"
  local reason="${2:-user_ended}"
  [[ -n "$call_id" ]] || error "Usage: $0 end <call_id> [reason]"
  
  local payload
  payload=$(jq -n --arg r "$reason" '{reason: $r}')
  
  info "Ending call $call_id..."
  api POST "/v1/calls/$call_id/end" "$payload" | jq .
}

cmd_help() {
  cat <<EOF
ClawdTalk Outbound Call

Usage:
  $0                                           Call your own phone (default)
  $0 "Hello!"                                  Call with custom greeting
  $0 --to +15551234567                         Call an external number (paid only)
  $0 --to +1555... --purpose "Schedule mtg"   Call external with purpose
  $0 --to +1555... "Hi!" --purpose "..."      External + greeting + purpose
  $0 status <call_id>                          Check call status
  $0 end <call_id>                             End an active call

Options:
  --to <number>      Call external number instead of your own
  --purpose <text>   Tell the AI why you're calling (critical for external calls)

Without --to: calls your verified phone number.
With --to: calls the specified number (requires paid account with dedicated number).
The --purpose flag tells the AI what the call is about so it knows what to do.
EOF
}

# Main
case "${1:-}" in
  status)
    cmd_status "${2:-}"
    ;;
  end)
    cmd_end "${2:-}" "${3:-}"
    ;;
  help|--help|-h)
    cmd_help
    ;;
  *)
    cmd_call "$@"
    ;;
esac

```

这个脚本让 AI 能够 主动拨打电话 。

*   给自己打电话 (默认) :
    
    *   ./call.sh "起床啦！"
        
    *   这会触发 ClawdTalk 服务器给你的注册手机号打电话，接通后 AI 会说“起床啦！”。
        
*   给别人打电话 (L83) :
    
    *   ./call.sh --to +15551234567 --purpose "预约理发"
        
    *   这需要付费账户。AI 会拨打理发店的电话，接通后说：“你好，我想帮我的主人预约理发...”
        
    *   关键参数 --purpose : 这是一个提示词，告诉 AI 接通后该干什么。如果没有这个，AI 接通后可能会愣住，或者不知道该说什么。
        

## status.sh

```Shell
#!/bin/bash
#
# ClawdTalk - Status Script
#
# Shows connection status, gateway status, and config summary.
#
# Usage: ./status.sh
#
# Env vars: none
# Endpoints: none
# Reads: skill-config.json, .connect.log, .connect.pid
# Writes: none

set -e

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CONFIG_FILE="$SCRIPT_DIR/skill-config.json"

# Auto-detect CLI name
CLI_NAME="clawdbot"
if command -v openclaw &> /dev/null && ! command -v clawdbot &> /dev/null; then
    CLI_NAME="openclaw"
fi

echo ""
echo "📞 ClawdTalk Status (v1.2.4)"
echo "============================"
echo ""

# Check if configuration exists
if [ ! -f "$CONFIG_FILE" ]; then
    echo "❌ No configuration found."
    echo ""
    echo "Run './setup.sh' to set up ClawdTalk for the first time."
    echo ""
    exit 1
fi

# Check for jq
if ! command -v jq &> /dev/null; then
    echo "⚠️  'jq' not found - showing raw config instead of parsed status"
    echo ""
    cat "$CONFIG_FILE"
    echo ""
    exit 0
fi

# Parse configuration
api_key=$(jq -r '.api_key // empty' "$CONFIG_FILE" 2>/dev/null || echo "")
server=$(jq -r '.server // "https://clawdtalk.com"' "$CONFIG_FILE" 2>/dev/null || echo "https://clawdtalk.com")

# Display config summary
echo "📋 Configuration"
echo "----------------"
echo "Server: $server"

if [ -z "$api_key" ] || [ "$api_key" = "null" ] || [ "$api_key" = "YOUR_API_KEY_HERE" ]; then
    echo "API Key: ❌ NOT SET"
    echo ""
    echo "Get your API key from https://clawdtalk.com → Dashboard"
    echo "Then add it to skill-config.json"
else
    masked_key="${api_key:0:6}...${api_key: -4}"
    echo "API Key: ✅ $masked_key"
fi
echo ""

# WebSocket connection status
echo "🔌 WebSocket Connection"
echo "----------------------"

if [ -f "$SCRIPT_DIR/.connect.pid" ]; then
    ws_pid=$(cat "$SCRIPT_DIR/.connect.pid")
    if ps -p "$ws_pid" &> /dev/null; then
        echo "Status: ✅ CONNECTED (PID: $ws_pid)"
        if [ -f "$SCRIPT_DIR/.connect.log" ]; then
            echo ""
            echo "Recent activity:"
            tail -n 3 "$SCRIPT_DIR/.connect.log" 2>/dev/null | while IFS= read -r line; do
                echo "  $line"
            done
        fi
    else
        echo "Status: ❌ DISCONNECTED (stale PID)"
        rm -f "$SCRIPT_DIR/.connect.pid"
        echo "Start with: ./scripts/connect.sh start"
    fi
else
    echo "Status: ❌ NOT STARTED"
    echo "Start with: ./scripts/connect.sh start"
fi
echo ""

# Gateway status
echo "🌐 Gateway Status"
echo "----------------"

# Try multiple detection methods
gateway_running=false

# Method 1: Check for gateway process directly
if pgrep -f "clawdbot.*gateway" &>/dev/null || pgrep -f "openclaw.*gateway" &>/dev/null; then
    gateway_running=true
fi

# Method 2: Check for node process with gateway in cwd
if ! $gateway_running && pgrep -f "node.*clawd" &>/dev/null; then
    gateway_running=true
fi

# Method 3: Try the CLI status command
if ! $gateway_running; then
    gateway_status=$($CLI_NAME gateway status 2>/dev/null || echo "")
    if [[ "$gateway_status" =~ "running" ]] || [[ "$gateway_status" =~ "Gateway" ]] || [[ "$gateway_status" =~ "pid" ]]; then
        gateway_running=true
    fi
fi

if $gateway_running; then
    echo "Status: ✅ RUNNING"
else
    echo "Status: ❌ NOT RUNNING"
    echo "Start with: $CLI_NAME gateway start"
fi
echo ""

# Management commands
echo "🔧 Commands"
echo "-----------"
echo "Reconfigure:     ./setup.sh"
echo "WebSocket:       ./scripts/connect.sh start|stop|status|restart"
echo "Gateway:         $CLI_NAME gateway status|start|stop|restart"
echo "Config:          cat $CONFIG_FILE"
echo "Logs:            tail -f .connect.log"
echo ""

```

这个文件非常简单，它是一个 体检报告生成器 。

*   配置检查 (L48) : 读取 skill-config.json ，告诉你当前连的是哪个服务器，API Key 是否已设置。
    
*   WebSocket 状态 (L68) :
    
    *   检查 .connect.pid 文件是否存在，且对应的进程是否在运行。
        
    *   如果有日志文件，还会显示最后 3 行日志，方便你一眼看到最近发生了什么（比如“Connected”或者“Error”）。
        
*   Gateway 状态 (L94) :
    
    *   它尝试用多种方法（ pgrep 查进程、 clawdbot gateway status 命令）来检测本地的 AI 网关是否活着。
        
    *   如果 Gateway 没启动，电话接通了也没人说话。
        

文件：

附件：《clawdtalk-client.zip》（见原钉钉文档，未包含在本仓库）