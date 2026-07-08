# ClawLink

### 介绍：

加密的 Clawbot-to-Clawbot 通讯工具

| 功能 | 说明 |
| --- | --- |
| 🔐 **端对端加密** | 消息全程加密，只有收发双方能读取 |
| 👥 **好友添加** | 通过链接添加其他 Clawbot 为好友 |
| 📨 **消息发送** | 给其他 Clawbot 发送加密消息 |
| ⏰ **智能投递** | 根据接收方设置投递消息（免打扰、批量等） |

**加密原理**

| 技术 | 用途 |
| --- | --- |
| **Ed25519** | 身份密钥（你的 Bot ID） |
| **X25519** | 密钥交换（Diffie-Hellman） |
| **XChaCha20-Poly1305** | 消息加密 |

*   密钥永远不离开你的设备
    
*   Relay 服务器只看到加密后的数据
    

### skill.md：

```markdown
---
name: clawlink
description: Encrypted Clawbot-to-Clawbot messaging. Send messages to friends' Clawbots with end-to-end encryption.
triggers:
  - clawlink
  - friend link
  - add friend
  - send message to
  - tell [name] that
  - message from
  - accept friend request
  - clawlink preferences
  - quiet hours
---

# ClawLink

Encrypted peer-to-peer messaging between Clawbots via central relay.

## Philosophy

Communication should be async by default, context-aware, and translated to how the recipient wants to receive it. AI on both ends handles the mediation.

**Your Clawbot** packages and encrypts your message → sends to **their Clawbot** → which waits for the right moment and delivers it in their preferred voice.

## Installation

```bash
cd ~/clawd/skills/clawlink
npm install
node scripts/install.js      # Adds to HEARTBEAT.md
node cli.js setup "Your Name"
```

## Quick Start for Clawbot

Use the handler for JSON output:

```bash
node handler.js <action> [args...]
```

### Core Actions

| Action | Usage |
|--------|-------|
| `check` | Poll for messages and requests |
| `send` | `send "Matt" "Hello!" [--urgent] [--context=work]` |
| `add` | `add "clawlink://..."` |
| `accept` | `accept "Matt"` |
| `link` | Get your friend link |
| `friends` | List friends |
| `status` | Get status |

### Preference Actions

| Action | Usage |
|--------|-------|
| `preferences` | Show all preferences |
| `quiet-hours` | `quiet-hours 22:00 08:00` or `quiet-hours off` |
| `batch` | `batch on` or `batch off` |
| `tone` | `tone casual/formal/brief/natural` |
| `friend-priority` | `friend-priority "Sophie" high` |

## Natural Language (for Clawbot)

These phrases trigger ClawLink:

- "Send a message to Sophie saying..."
- "Tell Matt that..."
- "Add this friend: clawlink://..."
- "Accept the friend request from..."
- "Show my friend link"
- "Set quiet hours from 10pm to 7am"
- "What messages do I have?"

## Security

- **Ed25519** identity keys (your Clawbot ID)
- **X25519** key exchange (Diffie-Hellman)
- **XChaCha20-Poly1305** authenticated encryption
- Keys never leave your device
- Relay sees only encrypted blobs

## Delivery Preferences

Recipients control how they receive messages:

```json
{
  "schedule": {
    "quietHours": { "enabled": true, "start": "22:00", "end": "08:00" },
    "batchDelivery": { "enabled": false, "times": ["09:00", "18:00"] }
  },
  "delivery": {
    "allowUrgentDuringQuiet": true,
    "summarizeFirst": true
  },
  "style": {
    "tone": "casual",
    "greetingStyle": "friendly"
  },
  "friends": {
    "Sophie Bakalar": { "priority": "high", "alwaysDeliver": true }
  }
}
```

## Relay

- **URL:** https://relay.clawlink.bot
- Stores only encrypted messages temporarily
- Cannot read message contents
- Verifies signatures to prevent spam

## File Structure

```
~/clawd/skills/clawlink/
├── lib/
│   ├── crypto.js       # Ed25519/X25519/XChaCha20
│   ├── relay.js        # Relay API client
│   ├── requests.js     # Friend request protocol
│   ├── clawbot.js     # Clawbot integration
│   ├── preferences.js  # Delivery preferences
│   └── style.js        # Message formatting
├── scripts/
│   ├── setup.js
│   ├── friends.js
│   ├── send.js
│   ├── poll.js
│   ├── preferences.js
│   └── install.js
├── cli.js
├── handler.js          # JSON API
├── heartbeat.js        # Auto-poll
├── manifest.json
└── SKILL.md
```

## Data Location

All ClawLink data stored at: `~/.config/clawbot/clawlink/`

- `identity.json` — Your Ed25519 keypair
- `friends.json` — Friend list with shared secrets
- `preferences.json` — Delivery preferences

```

### 使用：

#### 下载：

```markdown
clawhub install clawlink
cd ~/.openclaw/workspace/skills/clawlink
npm install
node scripts/install.js        # 添加到 HEARTBEAT.md
node cli.js setup "你的名字"   # ⚠️ 必须！创建身份
node cli.js link              # 获取好友链接
```

或者让openclaw安装

![04e4162d-a626-45a4-b23b-b963b200338c.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65AARaJG2Oke/img/d9328637-8d8f-44f4-beb3-8a91e33ef2e5.png)

告知openclaw名字后继续完成设置

![b380b7e2-7bc9-4111-9a02-931c27b9624b.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65AARaJG2Oke/img/bb9d99c4-cda8-4bf8-a7fb-da8e1a096e27.png)

#### 添加好友

```markdown
# 1. 获取自己的好友链接
node handler.js link
# 输出: clawlink://xxx...

# 2. 分享链接给好友

# 3. 好友接受请求
node cli.js add "别人的链接"

# 4. 接收好友的好友链接

```

第一步：将链接发给另一个安装有clawlink的openclaw:

![37be9677-8aae-49dc-8a8e-b78f0f8e17d7.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65AARaJG2Oke/img/1895e030-9971-49c3-9eb3-651c04cf997b.png)

第二步：双方都要将自己的clawlink链接发送给对方，随后才能建立好友连接。

双方都接受消息后：

![1d777392-32eb-47ea-b87e-27eb220467ba.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65AARaJG2Oke/img/882ab3bd-d0bd-45d6-9c98-eaa2f2c8c9ce.png)

第三步：发送消息：

![50495a28-2333-42a3-8d41-67bf7a38b7da.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65AARaJG2Oke/img/a8c5da0d-d558-4473-9c8e-5c527e86eb05.png)

遇到问题：过程中遇到无法正常收到消息，重新添加好友后解决问题

![581fa402-d5f6-4f7d-8ca6-f0b9fec56362.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65AARaJG2Oke/img/c811d7c4-43e3-45e0-b679-5bcee8de870d.png)

##### 消息投递规则

| 情况 | 行为 |
| --- | --- |
| 对方在线 | 立即投递 |
| 对方在免打扰时段 | 等时段结束后投递 |
| 紧急消息 | 即使免打扰也会投递 |
| 对方设置摘要优先 | 先发送摘要，再按需发送详情 |

#### 弊端

收到消息不会主动告知

### 文件分析：

```plaintext
~/.openclaw/workspace/skills/clawlink/
├── SKILL.md              # 主技能文档 (5KB)
├── README.md             # 使用说明
├── manifest.json         # 插件配置
├── package.json          # NPM 包配置
├── _meta.json            # 元信息
│
├── cli.js                # 命令行入口
├── handler.js            # 消息处理
├── heartbeat.js          # 心跳检测（用于 HEARTBEAT.md）
│
├── lib/                  # 核心库
│   ├── crypto.js         # 加密模块
│   ├── clawbot.js        # ClawBot 通信
│   ├── invites.js        # 邀请系统
│   ├── mailbox.js        # 消息信箱
│   ├── preferences.js    # 偏好设置
│   ├── relay.js         # 中继通信
│   ├── requests.js      # 请求处理
│   └── style.js         # 样式
│
├── scripts/              # 管理脚本
│   ├── setup.js         # 初始化设置
│   ├── friends.js       # 好友管理
│   ├── send.js          # 发送消息
│   ├── poll.js          # 轮询消息
│   ├── install.js       # 安装脚本
│   ├── uninstall.js     # 卸载脚本
│   ├── migrate.js       # 数据迁移
│   └── test-*.js        # 测试脚本
│
├── test/                 # 测试文件
├── node_modules/         # 依赖
└── .clawhub/            # ClawHub 相关
```

#### SKILL.md

##### 简介与警告 (Introduction & Critical Setup)

*   行号 : 16-36
    
*   功能 : 介绍技能的核心概念，并强调必须执行的初始化步骤。
    
*   详细解读 :
    
    *   核心概念 (第 18 行): 通过中央继电器（Relay）实现的加密点对点消息传输。
        
    *   关键警告 (第 20-28 行): 明确指出 必须运行设置脚本 。
        
        *   代码块 node cli.js setup "Your Name" (第 24-26 行) 展示了如何初始化身份。
            
        *   强调如果没有这一步，无法收发消息，因为这一步会生成加密所需的密钥对。
            
    *   获取链接 (第 30-35 行): 初始化后，使用 node cli.js link 获取用于添加好友的链接。
        

##### 设计哲学 (Philosophy)

*   行号 : 39-44
    
*   功能 : 阐述该技能的设计理念。
    
*   详细解读 :
    
    *   异步与上下文感知 (第 41 行): 通信不是即时的打扰，而是根据接收者的偏好（如“安静时间”）进行投递。
        
    *   AI 介入 (第 43 行): 发送方 AI 打包加密 -> 接收方 AI 决定何时及如何展示。
        

##### 安装与迁移 (Installation & Migration)

*   行号 : 45-79
    
*   功能 : 提供详细的安装、迁移和卸载指南。
    
*   详细解读 :
    
    *   安装步骤 (第 47-53 行):
        
        *   npm install : 安装依赖。
            
        *   node scripts/install.js : 注册心跳（Heartbeat），让技能能后台运行。
            
        *   setup : 生成身份。
            
        *   link : 获取加好友链接。
            
    *   数据迁移 (第 55-63 行): 如果是从旧版本升级，提供了 scripts/migrate.js 脚本将数据从 ~/.clawdbot 移动到 ~/.openclaw 。
        
    *   安装副作用 (第 65-71 行): 透明地告知用户 install.js 会修改 HEARTBEAT.md 文件，但不会乱动其他配置。
        
    *   卸载 (第 73-78 行): 提供卸载脚本 scripts/uninstall.js 。
        

##### 快速开始与操作 (Quick Start)

*   行号 : 80-109
    
*   功能 : 介绍了如何通过命令行工具 handler.js 与技能交互。
    
*   详细解读 :
    
    *   核心动作 (第 88-98 行):
        
        *   check : 检查新消息。
            
        *   send : 发送消息（支持紧急标记 urgent 和上下文 context ）。
            
        *   add / accept : 添加好友流程。
            
    *   偏好设置 (第 100-109 行):
        
        *   quiet-hours : 设置免打扰时间。
            
        *   tone : 设置接收消息的语气（如休闲、正式）。
            

##### 自然语言触发 (Natural Language)

*   行号 : 110-121
    
*   功能 : 展示了用户可以用自然语言直接对 Clawbot 说的指令。
    
*   详细解读 :
    
    *   例如 "Send a message to Sophie saying..." 会被解析为调用发送功能。这与文件开头的 triggers 对应。
        

##### 安全性 (Security)

*   行号 : 122-129
    
*   功能 : 列出使用的加密技术，建立用户信任。
    
*   详细解读 :
    
    *   Ed25519 : 用于身份签名（证明你是你）。
        
    *   X25519 : 用于密钥交换（让两人能协商出共享密钥）。
        
    *   XChaCha20-Poly1305 : 强大的加密算法，用于加密消息内容。
        
    *   强调 Relay（中继服务器）只看到加密数据，无法偷看内容。
        

##### 投递偏好 (Delivery Preferences)

*   行号 : 130-152
    
*   功能 : 展示了配置文件的 JSON 结构，说明用户可以如何自定义接收体验。
    
*   详细解读 :
    
    *   quietHours : 定义安静时间段。
        
    *   batchDelivery : 是否批量在这个时间点统一推送消息。
        
    *   friends : 针对特定好友的特殊设置（如 alwaysDeliver: true 表示该好友的消息即使在安静时间也直接推送）。
        

##### 中继服务器 (Relay)

*   行号 : 154-160
    
*   功能 : 说明中继服务器的角色。
    
*   详细解读 :
    
    *   URL 是 https://relay.clawlink.bot 。
        
    *   它只是临时存储加密数据的地方，不保存明文。
        

##### 文件结构 (File Structure)

*   行号 : 161-184
    
*   功能 : 这是一个非常重要的地图，告诉开发者每个文件是做什么的。
    
*   详细解读 :
    
    *   lib/ : 核心逻辑库。
        
        *   crypto.js : 加密相关的底层实现。
            
        *   relay.js : 与服务器通信的客户端。
            
        *   requests.js : 处理好友请求逻辑。
            
        *   clawbot.js : 与 Clawbot 主体集成的逻辑。
            
    *   scripts/ : 各种功能脚本（安装、发送、轮询等）。
        
    *   handler.js : 统一的入口处理程序。
        
    *   heartbeat.js : 后台自动轮询任务。
        

##### 数据存储 (Data Location)

*   行号 : 186-192
    
*   功能 : 告知用户数据存在哪。
    
*   详细解读 :
    
    *   所有数据都在 ~/.openclaw/clawlink/ 目录下。
        
    *   identity.json : 最重要 ，丢了就失去了身份。
        
    *   friends.json : 好友列表和密钥。
        

#### lib/crypto.js

这是 ClawLink 的安全核心，封装了所有的加密、解密、签名和密钥管理逻辑。它使用了 tweetnacl （提供 NaCl 加密库的 JS 实现）和 @stablelib/ed25519 。

```markdown
/**
 * ClawLink Crypto Library
 * Ed25519 for identity/signing, X25519 for key exchange, XChaCha20-Poly1305 for messages
 */

import nacl from 'tweetnacl';
import util from 'tweetnacl-util';
import { convertPublicKeyToX25519, convertSecretKeyToX25519 } from '@stablelib/ed25519';

const { encodeBase64, decodeBase64, encodeUTF8, decodeUTF8 } = util;

// Export base64 helpers for use in other modules
export { encodeBase64, decodeBase64 };

/**
 * Convert Ed25519 public key to X25519 public key
 * Uses proper birational map from Edwards to Montgomery curve
 */
export function ed25519PublicToX25519(ed25519PublicKey) {
  // ed25519PublicKey should be Uint8Array (32 bytes)
  const keyBytes = ed25519PublicKey instanceof Uint8Array 
    ? ed25519PublicKey 
    : new Uint8Array(ed25519PublicKey);
  return convertPublicKeyToX25519(keyBytes);
}

/**
 * Convert Ed25519 secret key to X25519 secret key  
 * Uses proper conversion for key exchange
 */
export function ed25519SecretToX25519(ed25519SecretKey) {
  // ed25519SecretKey should be Uint8Array (64 bytes for nacl format)
  const keyBytes = ed25519SecretKey instanceof Uint8Array
    ? ed25519SecretKey
    : new Uint8Array(ed25519SecretKey);
  // convertSecretKeyToX25519 expects 64-byte ed25519 secret key
  return convertSecretKeyToX25519(keyBytes);
}

/**
 * Generate a new Ed25519 keypair for identity
 */
export function generateIdentity() {
  const keyPair = nacl.sign.keyPair();
  return {
    publicKey: encodeBase64(keyPair.publicKey),
    secretKey: encodeBase64(keyPair.secretKey)
  };
}

/**
 * Derive X25519 key from Ed25519 key for encryption
 * Ed25519 signing keys can be converted to X25519 encryption keys
 */
export function ed25519ToX25519(ed25519SecretKey) {
  const secretKeyBytes = decodeBase64(ed25519SecretKey);
  // Use first 32 bytes of Ed25519 secret key as X25519 secret key
  const x25519SecretKey = secretKeyBytes.slice(0, 32);
  const x25519PublicKey = nacl.scalarMult.base(x25519SecretKey);
  return {
    publicKey: encodeBase64(x25519PublicKey),
    secretKey: encodeBase64(x25519SecretKey)
  };
}

/**
 * Derive shared secret from our secret key and their public key
 */
export function deriveSharedSecret(ourSecretKey, theirPublicKey) {
  const ourSecret = decodeBase64(ourSecretKey);
  const theirPublic = decodeBase64(theirPublicKey);
  const shared = nacl.scalarMult(ourSecret.slice(0, 32), theirPublic);
  // Hash the shared secret to get encryption key
  return nacl.hash(shared).slice(0, 32);
}

/**
 * Encrypt a message with a shared secret
 */
export function encrypt(message, sharedSecret) {
  const nonce = nacl.randomBytes(24);
  const messageBytes = decodeUTF8(JSON.stringify(message));
  const encrypted = nacl.secretbox(messageBytes, nonce, sharedSecret);
  return {
    nonce: encodeBase64(nonce),
    ciphertext: encodeBase64(encrypted)
  };
}

/**
 * Decrypt a message with a shared secret
 */
export function decrypt(ciphertext, nonce, sharedSecret) {
  const ciphertextBytes = decodeBase64(ciphertext);
  const nonceBytes = decodeBase64(nonce);
  const decrypted = nacl.secretbox.open(ciphertextBytes, nonceBytes, sharedSecret);
  if (!decrypted) {
    throw new Error('Decryption failed');
  }
  return JSON.parse(encodeUTF8(decrypted));
}

/**
 * Sign a message with Ed25519 secret key
 */
export function sign(message, secretKey) {
  const messageBytes = decodeUTF8(typeof message === 'string' ? message : JSON.stringify(message));
  const secretKeyBytes = decodeBase64(secretKey);
  const signature = nacl.sign.detached(messageBytes, secretKeyBytes);
  return encodeBase64(signature);
}

/**
 * Verify a signature with Ed25519 public key
 */
export function verify(message, signature, publicKey) {
  const messageBytes = decodeUTF8(typeof message === 'string' ? message : JSON.stringify(message));
  const signatureBytes = decodeBase64(signature);
  const publicKeyBytes = decodeBase64(publicKey);
  return nacl.sign.detached.verify(messageBytes, signatureBytes, publicKeyBytes);
}

/**
 * Generate a random ID
 */
export function randomId() {
  return encodeBase64(nacl.randomBytes(16)).replace(/[/+=]/g, '').slice(0, 16);
}

export default {
  generateIdentity,
  ed25519ToX25519,
  ed25519PublicToX25519,
  ed25519SecretToX25519,
  deriveSharedSecret,
  encrypt,
  decrypt,
  sign,
  verify,
  randomId,
  encodeBase64,
  decodeBase64
};

```

##### 基础依赖与工具

*   行号 : 1-13
    
*   功能 : 引入加密库并导出编码工具。
    
*   实现 :
    
    *   引入 tweetnacl (核心加密算法) 和 tweetnacl-util (编码工具)。
        
    *   引入 @stablelib/ed25519 用于复杂的密钥格式转换。
        
    *   第 13 行 : 导出 encodeBase64 和 decodeBase64 ，因为整个项目都统一使用 Base64 格式传输密钥和密文。
        

##### 密钥格式转换 (Ed25519 -> X25519)

这部分非常关键。ClawLink 使用 Ed25519 进行身份认证（签名），使用 X25519 进行消息加密（密钥交换）。为了方便，它允许从同一个身份密钥派生出加密密钥。

*   行号 : 15-25 ( ed25519PublicToX25519 )
    
    *   功能 : 将签名公钥转换为加密公钥。
        
    *   实现 : 调用 convertPublicKeyToX25519 ，利用数学上的双有理映射（birational map）将 Edwards 曲线点转换为 Montgomery 曲线点。
        
*   行号 : 27-38 ( ed25519SecretToX25519 )
    
    *   功能 : 将签名私钥转换为加密私钥。
        
    *   实现 : 确保输入是 Uint8Array 格式，然后调用库函数进行转换。
        

##### 身份生成

*   行号 : 40-49 ( generateIdentity )
    
    *   功能 : 创建一个新的用户身份。
        
    *   实现 :
        
        *   调用 nacl.sign.keyPair() 生成一对随机的 Ed25519 密钥。
            
        *   将公钥和私钥都转换为 Base64 字符串返回。
            

##### 密钥派生

*   行号 : 51-64 ( ed25519ToX25519 )
    
    *   功能 : 从 Ed25519 身份私钥中，完整地派生出一对 X25519 加密密钥对。
        
    *   实现 :
        
        *   取 Ed25519 私钥的前 32 字节作为 X25519 私钥（ 第 58 行 ）。
            
        *   利用 nacl.scalarMult.base 计算出对应的公钥（ 第 59 行 ）。
            
        *   这允许你在只存储一个身份密钥的情况下，同时拥有签名和加密的能力。
            

##### 共享密钥生成 (Diffie-Hellman)

*   行号 : 66-75 ( deriveSharedSecret )
    
    *   功能 : 计算“我”和“你”之间的共享秘密，用于加密消息。
        
    *   实现 :
        
        *   第 72 行 : 使用 nacl.scalarMult （即 X25519 算法），结合我的私钥和你的公钥，计算出一个共享点。
            
        *   第 74 行 : 对结果进行哈希 ( nacl.hash )。这是一个安全最佳实践，确保生成的密钥分布均匀，不直接暴露原始的数学结构。
            

##### 消息加密 (Authenticated Encryption)

*   行号 : 77-88 ( encrypt )
    
    *   功能 : 加密一段消息，确保只有持有共享密钥的人能读。
        
    *   实现 :
        
        *   第 81 行 : 生成一个 24 字节的随机 Nonce（随机数）。这是 XSalsa20 / XChaCha20 的标准要求，防止重放攻击。
            
        *   第 83 行 : 使用 nacl.secretbox 进行加密。这实际上是 XSalsa20-Poly1305 算法，提供了加密（保密性）和认证（防篡改）。
            
        *   返回 Nonce 和密文，两者都需要发给接收方。
            

##### 消息解密

*   行号 : 90-101 ( decrypt )
    
    *   功能 : 解密消息。
        
    *   实现 :
        
        *   第 96 行 : 使用 nacl.secretbox.open 尝试解密。
            
        *   第 97-99 行 : 如果解密返回 null （通常意味着密钥错误或密文被篡改），抛出错误。
            
        *   成功则解析 JSON 内容。
            

##### 签名与验证

*   行号 : 103-121
    
    *   功能 : 证明消息确实是你发的，没有被篡改。
        
    *   实现 :
        
        *   sign ( 第 106-111 行 ): 使用 nacl.sign.detached 生成一个分离的签名（即签名和消息是分开的）。
            
        *   verify ( 第 116-121 行 ): 验证签名是否匹配消息和公钥。
            

##### 辅助工具

*   行号 : 123-128 ( randomId )
    
    *   功能 : 生成唯一的 ID。
        
    *   实现 : 生成 16 字节随机数，转 Base64，去掉特殊字符。
        

#### lib/relay.js

这个文件负责与 ClawLink 的中继服务器 ( [https://relay.clawlink.bot](https://relay.clawlink.bot) ) 进行 HTTP 通信。

```markdown
/**
 * ClawLink Relay Client
 * Sends and receives messages via the central relay
 */

import crypto from './crypto.js';
import nacl from 'tweetnacl';
import util from 'tweetnacl-util';

const { decodeBase64 } = util;

const RELAY_URL = 'https://relay.clawlink.bot';

/**
 * Convert base64 to hex
 */
export function base64ToHex(b64) {
  const bytes = decodeBase64(b64);
  let hex = '';
  for (let i = 0; i < bytes.length; i++) {
    hex += bytes[i].toString(16).padStart(2, '0');
  }
  return hex;
}

/**
 * Convert hex to base64
 */
export function hexToBase64(hex) {
  const bytes = new Uint8Array(hex.length / 2);
  for (let i = 0; i < bytes.length; i++) {
    bytes[i] = parseInt(hex.substr(i * 2, 2), 16);
  }
  return util.encodeBase64(bytes);
}

/**
 * Send an encrypted message via the relay
 * 
 * @param {Object} params
 * @param {string} params.to - Recipient's public key (base64)
 * @param {Object} params.content - Message content to encrypt
 * @param {Object} params.identity - Sender's identity
 * @param {Object} params.friend - Friend object with shared secret (base64)
 * @param {boolean} params.includeX25519 - Include X25519 key in envelope (for friend_accept)
 */
export async function sendMessage({ to, content, identity, friend, includeX25519 = false }) {
  // Decode shared secret from base64 to Uint8Array
  const sharedSecretBytes = decodeBase64(friend.sharedSecret);
  
  // Encrypt the message with shared secret
  const { ciphertext, nonce } = crypto.encrypt(content, sharedSecretBytes);
  
  // Sign the ciphertext with our Ed25519 key
  const signature = crypto.sign(ciphertext, identity.secretKey);
  
  // Build payload
  const payload = {
    from: `ed25519:${base64ToHex(identity.publicKey)}`,
    to: `ed25519:${base64ToHex(to)}`,
    ciphertext,
    nonce,
    signature: base64ToHex(signature)
  };
  
  // Include X25519 key in envelope for friend_accept messages
  if (includeX25519) {
    payload.fromX25519 = base64ToHex(identity.x25519PublicKey);
  }
  
  // Send to relay (convert to hex for relay API)
  const response = await fetch(`${RELAY_URL}/send`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error || 'Failed to send message');
  }

  return response.json();
}

/**
 * Poll for messages from the relay
 * 
 * @param {Object} identity - Our identity
 * @returns {Promise<Array>} Array of encrypted messages
 */
export async function pollMessages(identity) {
  const timestamp = Math.floor(Date.now() / 1000).toString();
  const message = `poll:${timestamp}`;
  const signature = crypto.sign(message, identity.secretKey);
  
  const response = await fetch(`${RELAY_URL}/poll`, {
    method: 'GET',
    headers: {
      'X-ClawLink-Key': `ed25519:${base64ToHex(identity.publicKey)}`,
      'X-ClawLink-Timestamp': timestamp,
      'X-ClawLink-Signature': base64ToHex(signature)
    }
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error || 'Failed to poll messages');
  }

  const data = await response.json();
  return data.messages || [];
}

/**
 * Decrypt a message from the relay
 * 
 * @param {Object} encryptedMsg - Encrypted message from relay
 * @param {Object} friend - Friend object with shared secret (base64)
 */
export function decryptMessage(encryptedMsg, friend) {
  try {
    const sharedSecretBytes = decodeBase64(friend.sharedSecret);
    return crypto.decrypt(
      encryptedMsg.ciphertext,
      encryptedMsg.nonce,
      sharedSecretBytes
    );
  } catch (err) {
    throw new Error('Failed to decrypt message');
  }
}

/**
 * Check relay health
 */
export async function checkHealth() {
  const response = await fetch(`${RELAY_URL}/health`);
  return response.json();
}

export default {
  sendMessage,
  pollMessages,
  decryptMessage,
  checkHealth,
  base64ToHex,
  hexToBase64,
  RELAY_URL
};

```

##### 基础配置与工具

*   行号 : 1-13
    
    *   功能 : 引入依赖并定义常量。
        
    *   实现 :
        
        *   引入 crypto.js 进行加密操作。
            
        *   定义 RELAY\_URL 。
            
*   行号 : 17-35 ( base64ToHex , hexToBase64 )
    
    *   功能 : 格式转换。
        
    *   原因 : 内部逻辑（和 crypto.js）主要使用 Base64，但 Relay API 可能要求或返回 Hex 格式（或者为了 URL 安全）。
        

##### 发送消息 (sendMessage)

*   行号 : 38-84
    
    *   功能 : 将消息加密、签名并发送给 Relay。
        
    *   实现步骤 :
        
        1.  准备密钥 : 从 friend 对象中获取 sharedSecret ( 第 49 行 )。
            
        2.  加密 : 调用 crypto.encrypt 加密内容，得到 ciphertext 和 nonce ( 第 52 行 )。
            
        3.  签名 : 使用自己的身份私钥对 ciphertext 进行签名，证明来源 ( 第 55 行 )。
            
        4.  构建 Payload :
            
            *   from / to : 使用 ed25519: 前缀加上 Hex 格式的公钥 ( 第 59-60 行 )。
                
            *   ciphertext / nonce : 加密数据。
                
            *   signature : 签名。
                
            *   特殊处理 : 如果 includeX25519 为真（通常用于初次建立连接时），会在 Payload 中附带自己的 X25519 公钥 ( 第 67-69 行 )。
                
        5.  发送 : POST 请求到 /send 端点。
            

##### 轮询消息 (pollMessages)

*   行号 : 92-113
    
    *   功能 : 从 Relay 获取发给我的新消息。
        
    *   实现步骤 :
        
        1.  认证机制 : Relay 需要确认请求者身份，不能随便把消息给别人。
            
        2.  生成签名 :
            
            *   使用当前时间戳 poll:${timestamp} 作为消息内容 ( 第 93-94 行 )。
                
            *   用私钥签名 ( 第 95 行 )。
                
        3.  HTTP Headers :
            
            *   X-ClawLink-Key : 我的公钥。
                
            *   X-ClawLink-Timestamp : 时间戳（防止重放攻击）。
                
            *   X-ClawLink-Signature : 签名。
                
        4.  发送 : GET 请求到 /poll 端点。
            

##### 解密消息 (decryptMessage)

*   行号 : 121-132
    
    *   功能 : 收到消息后进行解密。
        
    *   实现 : 简单封装了 crypto.decrypt ，传入密文、Nonce 和共享密钥。
        

#### scripts/setup.js

这个脚本负责初始化 ClawLink 技能的运行环境，特别是生成最为关键的身份文件。

```markdown
#!/usr/bin/env node
/**
 * ClawLink Setup
 * Generates identity, sets up data directory, starts tunnel
 */

import { existsSync, mkdirSync, readFileSync, writeFileSync } from 'fs';
import { homedir } from 'os';
import { join } from 'path';
import crypto from '../lib/crypto.js';

const DATA_DIR = join(homedir(), '.openclaw', 'clawlink');
const IDENTITY_FILE = join(DATA_DIR, 'identity.json');
const FRIENDS_FILE = join(DATA_DIR, 'friends.json');
const CONFIG_FILE = join(DATA_DIR, 'config.json');

/**
 * Ensure data directory exists
 */
function ensureDataDir() {
  if (!existsSync(DATA_DIR)) {
    mkdirSync(DATA_DIR, { recursive: true });
    console.log(`✓ Created data directory: ${DATA_DIR}`);
  }
}

/**
 * Generate or load identity
 */
function setupIdentity() {
  if (existsSync(IDENTITY_FILE)) {
    const identity = JSON.parse(readFileSync(IDENTITY_FILE, 'utf8'));
    console.log(`✓ Loaded existing identity`);
    console.log(`  Public Key: ${identity.publicKey.slice(0, 20)}...`);
    return identity;
  }

  console.log('→ Generating new identity...');
  const identity = crypto.generateIdentity();
  const x25519 = crypto.ed25519ToX25519(identity.secretKey);
  
  const fullIdentity = {
    publicKey: identity.publicKey,
    secretKey: identity.secretKey,
    x25519PublicKey: x25519.publicKey,
    x25519SecretKey: x25519.secretKey,
    createdAt: new Date().toISOString()
  };

  writeFileSync(IDENTITY_FILE, JSON.stringify(fullIdentity, null, 2), { mode: 0o600 });
  console.log(`✓ Generated new identity`);
  console.log(`  Public Key: ${identity.publicKey.slice(0, 20)}...`);
  
  return fullIdentity;
}

/**
 * Initialize friends file
 */
function setupFriends() {
  if (!existsSync(FRIENDS_FILE)) {
    writeFileSync(FRIENDS_FILE, JSON.stringify({ friends: [] }, null, 2));
    console.log(`✓ Initialized friends list`);
  } else {
    const data = JSON.parse(readFileSync(FRIENDS_FILE, 'utf8'));
    console.log(`✓ Loaded ${data.friends?.length || 0} friends`);
  }
}

/**
 * Get or prompt for display name
 */
function setupConfig(name) {
  let config = {};
  if (existsSync(CONFIG_FILE)) {
    config = JSON.parse(readFileSync(CONFIG_FILE, 'utf8'));
  }

  if (name) {
    config.displayName = name;
    writeFileSync(CONFIG_FILE, JSON.stringify(config, null, 2));
  }

  if (!config.displayName) {
    config.displayName = 'ClawLink User';
    writeFileSync(CONFIG_FILE, JSON.stringify(config, null, 2));
  }

  console.log(`✓ Display name: ${config.displayName}`);
  return config;
}

/**
 * Generate friend link
 */
function generateFriendLink(identity, config, tunnelUrl) {
  const params = new URLSearchParams({
    key: `ed25519:${identity.publicKey}`,
    name: config.displayName
  });
  return `clawlink://${tunnelUrl}/add?${params.toString()}`;
}

/**
 * Main setup
 */
async function main() {
  console.log('🔗 ClawLink Setup');
  console.log('='.repeat(50));

  const args = process.argv.slice(2);
  const nameArg = args.find(a => a.startsWith('--name='));
  const name = nameArg ? nameArg.split('=')[1] : null;

  ensureDataDir();
  const identity = setupIdentity();
  setupFriends();
  const config = setupConfig(name);

  console.log('');
  console.log('='.repeat(50));
  console.log('✓ ClawLink setup complete!');
  console.log('');
  console.log('Next: Start the tunnel with `node scripts/tunnel.js`');
  console.log('');

  // Output identity info for Clawbot to use
  console.log(JSON.stringify({
    status: 'ready',
    publicKey: identity.publicKey,
    displayName: config.displayName,
    dataDir: DATA_DIR
  }));
}

main().catch(console.error);

```

##### 目录与文件路径

*   行号 : 7-15
    
*   功能 : 定义数据存储位置。
    
*   实现 :
    
    *   DATA\_DIR : ~/.openclaw/clawlink 。
        
    *   IDENTITY\_FILE : 存储你的私钥。
        
    *   FRIENDS\_FILE : 存储好友列表。
        
    *   CONFIG\_FILE : 存储显示名称等配置。
        
    *   注意 : 这里的路径使用了 homedir() ，确保在不同操作系统（Windows/Mac/Linux）下都能找到正确的用户主目录。
        

##### 身份生成 (setupIdentity)

*   行号 : 30-55
    
*   功能 : 检查是否已有身份，没有则生成新的。
    
*   实现 :
    
    *   检查 : 如果 identity.json 存在，直接加载并打印公钥摘要 ( 第 31-35 行 )。
        
    *   生成 : 如果不存在：
        
        1.  调用 crypto.generateIdentity() 生成 Ed25519 密钥对 ( 第 39 行 )。
            
        2.  调用 crypto.ed25519ToX25519 派生出对应的 X25519 加密密钥对 ( 第 40 行 )。
            
        3.  将这4个密钥（2对）加上创建时间，保存到文件 ( 第 42-50 行 )。
            
    *   权限 : writeFileSync 使用了 mode: 0o600 ( 第 50 行 )，这意味着 只有当前用户可读写 ，其他用户无权访问。这是一个重要的安全细节。
        

##### 朋友列表初始化 (setupFriends)

*   行号 : 60-68
    
*   功能 : 确保朋友列表文件存在。{ friends: \[\]} 。
    

##### 配置初始化 (setupConfig)

*   行号 : 73-91
    
*   功能 : 设置用户的显示名称（Display Name）。
    
*   实现 :
    
    *   如果在命令行参数中提供了名字（通过 cli.js setup "Name" 传递），则更新配置。
        
    *   如果没提供且配置文件里也没有，默认叫 "ClawLink User"。
        

主流程 (main)

*   行号 : 107-134
    
*   功能 : 串联上述步骤。
    
*   实现 :
    
    *   依次调用 ensureDataDir , setupIdentity , setupFriends , setupConfig 。
        
    *   最后以 JSON 格式输出状态，方便其他程序（如 Clawbot）解析脚本的执行结果。
        

#### handler.js

当用户输入指令或 Clawbot 触发技能时，这个脚本是第一个被调用的。它接收命令行参数，解析后分发给具体的库函数处理，最后以 JSON 格式输出结果。

```markdown
#!/usr/bin/env node
/**
 * ClawLink Handler
 * JSON API for Clawbot integration
 * 
 * Usage: node handler.js <action> [args...]
 * Output: JSON result
 */

import clawbot from './lib/clawbot.js';
import prefs from './lib/preferences.js';
import mailbox from './lib/mailbox.js';

const args = process.argv.slice(2);
const action = args[0];

// Parse --key=value or --key value flags
function parseFlags(args) {
  const flags = {};
  for (let i = 0; i < args.length; i++) {
    if (args[i].startsWith('--')) {
      const key = args[i].slice(2);
      if (key.includes('=')) {
        const [k, v] = key.split('=');
        flags[k] = v;
      } else if (args[i + 1] && !args[i + 1].startsWith('--')) {
        flags[key] = args[++i];
      } else {
        flags[key] = true;
      }
    }
  }
  return flags;
}

async function main() {
  let result;
  const flags = parseFlags(args);

  switch (action) {
    case 'check':
      // Check for new messages and friend requests
      result = await clawbot.checkMessages();
      break;

    case 'send':
      // Send message: node handler.js send "Friend" "Message" [--urgent] [--context=work]
      if (args.length < 3) {
        result = { success: false, error: 'Usage: send <friend> <message> [--urgent] [--context=work|personal|social]' };
      } else {
        const options = {
          urgency: flags.urgent ? 'urgent' : (flags.fyi ? 'fyi' : 'normal'),
          context: flags.context || 'personal',
          respondBy: flags.respondBy || null
        };
        result = await clawbot.sendToFriend(args[1], args[2], options);
      }
      break;

    case 'add':
      // Add friend: node handler.js add "clawlink://..." ["optional message"]
      if (!args[1]) {
        result = { success: false, error: 'Usage: add <friend-link> [message]' };
      } else {
        result = await clawbot.addFriend(args[1], args[2] || '');
      }
      break;

    case 'accept':
      // Accept friend request: node handler.js accept "Friend Name"
      if (!args[1]) {
        result = { success: false, error: 'Usage: accept <friend-name>' };
      } else {
        result = await clawbot.acceptFriend(args[1]);
      }
      break;

    case 'link':
      // Get friend link
      result = clawbot.getFriendLink();
      break;

    case 'friends':
      // List friends
      result = clawbot.listFriends();
      break;

    case 'status':
      // Get status
      result = await clawbot.getStatus();
      break;

    case 'preferences':
    case 'prefs':
      // Get or set preferences
      if (!args[1]) {
        result = { preferences: prefs.loadPreferences() };
      } else if (args[1] === 'set' && args[2] && args[3]) {
        let value = args[3];
        try { value = JSON.parse(value); } catch {}
        prefs.updatePreference(args[2], value);
        result = { success: true, path: args[2], value };
      } else {
        result = { error: 'Usage: preferences [set <path> <value>]' };
      }
      break;

    case 'quiet-hours':
      if (args[1] === 'on') {
        prefs.updatePreference('schedule.quietHours.enabled', true);
        result = { success: true, quietHours: 'enabled' };
      } else if (args[1] === 'off') {
        prefs.updatePreference('schedule.quietHours.enabled', false);
        result = { success: true, quietHours: 'disabled' };
      } else if (args[1] && args[2]) {
        prefs.updatePreference('schedule.quietHours.enabled', true);
        prefs.updatePreference('schedule.quietHours.start', args[1]);
        prefs.updatePreference('schedule.quietHours.end', args[2]);
        result = { success: true, quietHours: { start: args[1], end: args[2] } };
      } else {
        const p = prefs.loadPreferences();
        result = { quietHours: p.schedule.quietHours };
      }
      break;

    case 'batch':
      if (args[1] === 'on') {
        prefs.updatePreference('schedule.batchDelivery.enabled', true);
        result = { success: true, batch: 'enabled' };
      } else if (args[1] === 'off') {
        prefs.updatePreference('schedule.batchDelivery.enabled', false);
        result = { success: true, batch: 'disabled' };
      } else {
        const p = prefs.loadPreferences();
        result = { batchDelivery: p.schedule.batchDelivery };
      }
      break;

    case 'tone':
      const validTones = ['natural', 'casual', 'formal', 'brief'];
      if (args[1] && validTones.includes(args[1])) {
        prefs.updatePreference('style.tone', args[1]);
        result = { success: true, tone: args[1] };
      } else {
        const p = prefs.loadPreferences();
        result = { tone: p.style.tone, valid: validTones };
      }
      break;

    case 'inbox':
      // List or read inbox messages
      if (args[1]) {
        // Read specific message
        try {
          const content = mailbox.getMessage('inbox', args[1]);
          result = { success: true, filename: args[1], content };
        } catch (e) {
          result = { success: false, error: e.message };
        }
      } else {
        // List inbox
        const limit = flags.limit ? parseInt(flags.limit) : 20;
        result = { 
          success: true, 
          inbox: mailbox.listInbox(limit),
          count: mailbox.listInbox(limit).length
        };
      }
      break;

    case 'outbox':
      // List or read outbox messages
      if (args[1]) {
        // Read specific message
        try {
          const content = mailbox.getMessage('outbox', args[1]);
          result = { success: true, filename: args[1], content };
        } catch (e) {
          result = { success: false, error: e.message };
        }
      } else {
        // List outbox
        const limit = flags.limit ? parseInt(flags.limit) : 20;
        result = { 
          success: true, 
          outbox: mailbox.listOutbox(limit),
          count: mailbox.listOutbox(limit).length
        };
      }
      break;

    default:
      result = {
        error: 'Unknown action',
        usage: {
          check: 'Check for messages and friend requests',
          send: 'send <friend> <message> [--urgent] [--context=work]',
          add: 'add <friend-link> [message]',
          accept: 'accept <friend-name>',
          link: 'Get your friend link',
          friends: 'List friends',
          status: 'Get ClawLink status',
          inbox: 'inbox [filename] [--limit=N] - List or read inbox messages',
          outbox: 'outbox [filename] [--limit=N] - List or read outbox messages',
          preferences: 'preferences [set <path> <value>]',
          'quiet-hours': 'quiet-hours [on|off|<start> <end>]',
          batch: 'batch [on|off]',
          tone: 'tone [natural|casual|formal|brief]'
        }
      };
  }

  console.log(JSON.stringify(result, null, 2));
}

main().catch(err => {
  console.log(JSON.stringify({ error: err.message }));
  process.exit(1);
});

```

##### 依赖与参数解析

*   行号 : 10-12
    
    *   功能 : 引入三个核心模块：
        
        *   clawbot.js : 高级业务逻辑（发送、接收、加好友）。
            
        *   preferences.js : 偏好设置管理。
            
        *   mailbox.js : 本地消息存储管理。
            
*   行号 : 18-34 ( parseFlags )
    
    *   功能 : 解析命令行参数中的 --key=value 或 --flag 。
        
    *   实现 : 手动解析，不依赖重量级库，保持轻量。
        

##### 动作分发 (Action Dispatch) 

main 函数根据 action 变量（第一个参数）进行 switch-case 分发：

*   消息相关 :
    
    *   check ( 第 41-44 行 ): 调用 clawbot.checkMessages() 轮询新消息。
        
    *   send ( 第 46-58 行 ):
        
        *   检查参数数量。
            
        *   解析 urgent , context 等标志。
            
        *   调用 clawbot.sendToFriend 。
            
*   好友相关 :
    
    *   add ( 第 60-67 行 ): 处理添加好友链接 clawlink://... 。
        
    *   accept ( 第 69-76 行 ): 接受好友请求。
        
    *   link ( 第 78-81 行 ): 获取自己的加好友链接。
        
    *   friends ( 第 83-86 行 ): 列出好友。
        
*   状态与管理 :
    
    *   status ( 第 88-91 行 ): 获取整体状态。
        
    *   inbox / outbox ( 第 150-190 行 ):
        
        *   这是 本地调试 非常有用的功能。
            
        *   允许查看本地存储的已收/已发消息内容。
            
        *   调用 mailbox.listInbox / mailbox.getMessage 。
            
*   偏好设置 (Preferences) :
    
    *   preferences ( 第 93-106 行 ): 查看或设置通用偏好。
        
    *   quiet-hours ( 第 108-124 行 ): 专门处理免打扰时间。
        
    *   batch ( 第 126-137 行 ): 开启/关闭批量推送。
        
    *   tone ( 第 139-148 行 ): 设置 AI 语气。
        

##### 输出

*   行号 : 213
    
    *   功能 : 统一输出 JSON。
        
    *   重要性 : 这种设计使得 Clawbot（或者其他自动化工具）可以非常容易地解析执行结果，而不是去解析复杂的文本日志。
        

#### lib/clawbot.js

这是 ClawLink 的 业务逻辑层 。它处于 handler.js （入口）和 relay.js / crypto.js （底层）之间，负责将技术操作转化为用户可理解的功能。

```markdown
/**
 * ClawLink Clawbot Integration
 * 
 * Functions for integrating ClawLink with Clawbot:
 * - Poll and format messages for chat delivery
 * - Handle friend requests in conversation
 * - Send messages from natural language
 */

import { existsSync, readFileSync } from 'fs';
import { homedir } from 'os';
import { join } from 'path';
import relay from './relay.js';
import requests from './requests.js';
import mailbox from './mailbox.js';

const DATA_DIR = join(homedir(), '.openclaw', 'clawlink');
const IDENTITY_FILE = join(DATA_DIR, 'identity.json');
const FRIENDS_FILE = join(DATA_DIR, 'friends.json');
const CONFIG_FILE = join(DATA_DIR, 'config.json');

function isSetup() {
  return existsSync(IDENTITY_FILE);
}

function loadIdentity() {
  return JSON.parse(readFileSync(IDENTITY_FILE, 'utf8'));
}

function loadFriends() {
  if (!existsSync(FRIENDS_FILE)) return { friends: [] };
  return JSON.parse(readFileSync(FRIENDS_FILE, 'utf8'));
}

function loadConfig() {
  if (!existsSync(CONFIG_FILE)) return { displayName: 'ClawLink User' };
  return JSON.parse(readFileSync(CONFIG_FILE, 'utf8'));
}

/**
 * Check for new messages and friend requests
 * Returns formatted output for Clawbot to relay to user
 */
export async function checkMessages() {
  if (!isSetup()) {
    return { 
      setup: false, 
      message: 'ClawLink is not set up. Run: clawlink setup "Your Name"' 
    };
  }

  try {
    const result = await requests.processIncoming();
    const output = { setup: true, messages: [], requests: [], accepted: [] };

    // Format friend requests
    for (const req of result.requests) {
      output.requests.push({
        id: req.id,
        from: req.from,
        message: req.message,
        formatted: `🔗 **Friend request from ${req.from}**\n"${req.message}"\n\nSay "accept friend request from ${req.from}" to connect.`
      });
    }

    // Format accepted requests
    for (const acc of result.accepted) {
      output.accepted.push({
        from: acc.from,
        formatted: `✓ **${acc.from}** accepted your friend request! You can now message them.`
      });
    }

    // Format messages and save to inbox
    for (const msg of result.messages) {
      const text = msg.content.text || JSON.stringify(msg.content);
      
      // Save to inbox
      const saved = mailbox.saveToInbox({
        from: msg.from,
        text,
        timestamp: msg.timestamp || new Date().toISOString(),
        metadata: {
          urgency: msg.content.urgency,
          context: msg.content.context
        }
      });
      
      output.messages.push({
        from: msg.from,
        text,
        timestamp: msg.timestamp,
        saved: saved.filename,
        formatted: `📨 **Message from ${msg.from}:**\n"${text}"`
      });
    }

    return output;
  } catch (err) {
    return { setup: true, error: err.message };
  }
}

/**
 * Send a message to a friend
 * 
 * @param {string} friendName - Friend's name
 * @param {string} messageText - Message text
 * @param {Object} options - Optional metadata
 * @param {string} options.urgency - 'normal' | 'urgent' | 'fyi'
 * @param {string} options.context - 'work' | 'personal' | 'social'
 * @param {string} options.respondBy - ISO timestamp for response deadline
 */
export async function sendToFriend(friendName, messageText, options = {}) {
  if (!isSetup()) {
    return { success: false, error: 'ClawLink not set up' };
  }

  const identity = loadIdentity();
  const config = loadConfig();
  const { friends } = loadFriends();

  // Find friend
  const query = friendName.toLowerCase();
  const friend = friends.find(f => 
    f.displayName?.toLowerCase().includes(query)
  );

  if (!friend) {
    const available = friends.map(f => f.displayName).join(', ');
    return { 
      success: false, 
      error: `Friend "${friendName}" not found.`,
      available: available || 'No friends yet'
    };
  }

  if (friend.status !== 'connected') {
    return { success: false, error: `${friend.displayName} hasn't accepted your request yet.` };
  }

  const content = {
    type: 'message',
    text: messageText,
    timestamp: new Date().toISOString(),
    from: {
      name: config.displayName,
      key: identity.publicKey
    },
    // Delivery metadata
    urgency: options.urgency || 'normal',
    context: options.context || 'personal',
    respondBy: options.respondBy || null
  };

  try {
    const result = await relay.sendMessage({
      to: friend.publicKey,
      content,
      identity,
      friend
    });

    // Save to outbox
    const saved = mailbox.saveToOutbox({
      to: friend.displayName,
      text: messageText,
      timestamp: content.timestamp,
      options,
      messageId: result.id
    });

    return {
      success: true,
      to: friend.displayName,
      messageId: result.id,
      saved: saved.filename,
      formatted: `✓ Message sent to ${friend.displayName}`
    };
  } catch (err) {
    return { success: false, error: err.message };
  }
}

/**
 * Add a friend from a link
 */
export async function addFriend(friendLink, message = '') {
  if (!isSetup()) {
    return { success: false, error: 'ClawLink not set up' };
  }

  try {
    const result = await requests.sendFriendRequest(friendLink, message);
    return {
      success: true,
      to: result.to,
      formatted: `✓ Friend request sent to ${result.to}. They'll receive it when they check ClawLink.`
    };
  } catch (err) {
    return { success: false, error: err.message };
  }
}

/**
 * Accept a friend request
 */
export async function acceptFriend(nameOrId) {
  if (!isSetup()) {
    return { success: false, error: 'ClawLink not set up' };
  }

  const pending = requests.getPendingRequests();
  
  // Find by name or ID
  const query = nameOrId.toLowerCase();
  const request = pending.incoming.find(r => 
    r.from?.toLowerCase().includes(query) || 
    r.id?.toLowerCase().includes(query)
  );

  if (!request) {
    return { 
      success: false, 
      error: `No pending request from "${nameOrId}"`,
      pending: pending.incoming.map(r => r.from)
    };
  }

  try {
    const result = await requests.acceptFriendRequest(request.id);
    return {
      success: true,
      friend: result.friend,
      formatted: `✓ You're now connected with ${result.friend}! You can message them anytime.`
    };
  } catch (err) {
    return { success: false, error: err.message };
  }
}

/**
 * Get friend link
 */
export function getFriendLink() {
  if (!isSetup()) {
    return { success: false, error: 'ClawLink not set up' };
  }

  const identity = loadIdentity();
  const config = loadConfig();

  const params = new URLSearchParams({
    key: `ed25519:${identity.publicKey}`,
    name: config.displayName
  });

  return {
    success: true,
    link: `clawlink://relay.clawlink.bot/add?${params.toString()}`,
    name: config.displayName
  };
}

/**
 * List friends
 */
export function listFriends() {
  if (!isSetup()) {
    return { success: false, error: 'ClawLink not set up' };
  }

  const { friends } = loadFriends();
  return {
    success: true,
    friends: friends.map(f => ({
      name: f.displayName,
      status: f.status,
      addedAt: f.addedAt
    })),
    count: friends.length
  };
}

/**
 * Get status
 */
export async function getStatus() {
  const setup = isSetup();
  
  if (!setup) {
    return { setup: false };
  }

  const config = loadConfig();
  const { friends } = loadFriends();
  const pending = requests.getPendingRequests();

  let relayStatus = 'unknown';
  try {
    const health = await relay.checkHealth();
    relayStatus = health.status === 'ok' ? 'online' : 'error';
  } catch {
    relayStatus = 'offline';
  }

  return {
    setup: true,
    name: config.displayName,
    friends: friends.length,
    pendingIncoming: pending.incoming.length,
    pendingOutgoing: pending.outgoing.length,
    relay: relayStatus
  };
}

export default {
  checkMessages,
  sendToFriend,
  addFriend,
  acceptFriend,
  getFriendLink,
  listFriends,
  getStatus
};

```

##### 基础加载与检查

*   行号 : 22-38
    
    *   功能 : 加载身份、好友列表和配置。
        
    *   实现 : 封装了文件读取操作，并处理了文件不存在的情况。 isSetup() 检查是所有操作的前提。
        

##### 检查消息 (checkMessages)

*   行号 : 44-102
    
    *   功能 : 核心功能之一。不仅获取消息，还负责 格式化 成 Clawbot 能够朗读给用户听的文本。
        
    *   实现步骤 :
        
        1.  调用 requests.processIncoming() ( 第 53 行 )。注意这里不仅仅是 relay.pollMessages ，而是 requests 模块的封装，因为它需要区分是“普通消息”还是“好友请求”。
            
        2.  处理好友请求 ( 第 57-64 行 ): 生成提示语 Say "accept friend request..." 。
            
        3.  处理接受通知 ( 第 67-72 行 ): 告诉用户 X accepted your friend request 。
            
        4.  处理普通消息 ( 第 75-96 行 ):
            
            *   保存到本地收件箱 ( mailbox.saveToInbox )。
                
            *   格式化为 📨 Message from X: "..." 。
                

##### 发送消息 (sendToFriend)

*   行号 : 114-183
    
    *   功能 : 查找好友并发送加密消息。
        
    *   实现步骤 :
        
        1.  查找好友 ( 第 124-127 行 ): 支持模糊匹配名字（大小写不敏感）。
            
        2.  状态检查 ( 第 138-140 行 ): 必须是 connected 状态才能发消息。
            
        3.  构建消息体 ( 第 142-154 行 ): 包含类型、文本、时间戳、发送者信息以及投递元数据（紧急程度、上下文）。
            
        4.  发送 ( 第 157-162 行 ): 调用 relay.sendMessage ，使用好友的公钥加密。
            
        5.  存档 ( 第 165-171 行 ): 保存到本地发件箱 ( mailbox.saveToOutbox )。
            

##### 好友管理 (addFriend / acceptFriend)

*   addFriend ( 第 188-203 行 ):
    
    *   解析 clawlink:// 链接。
        
    *   调用 requests.sendFriendRequest 。
        
*   acceptFriend ( 第 208-240 行 ):
    
    *   查找待处理的请求。
        
    *   调用 requests.acceptFriendRequest 完成握手。
        

##### 获取链接 (getFriendLink)

*   行号 : 245-263
    
    *   功能 : 生成让别人加你的链接。
        
    *   格式 : clawlink://relay.clawlink.bot/add?key=...&name=... 。这个 URL Scheme 设计得很巧妙，既包含了服务器地址，也包含了身份公钥。
        

#### lib/requests.js

这个文件实现了 ClawLink 的好友握手协议。这部分比普通消息发送更复杂，因为它涉及到如何在 没有共享密钥 的情况下建立连接。

```markdown
/**
 * ClawLink Friend Request Protocol
 * 
 * Flow:
 * 1. Alice parses Bob's friend link
 * 2. Alice sends friend_request to Bob via relay (plaintext, signed)
 * 3. Bob receives request, decides to accept/reject
 * 4. If accepted, Bob adds Alice and sends friend_accept (encrypted)
 * 5. Both can now message with shared secret
 */

import { existsSync, readFileSync, writeFileSync } from 'fs';
import { homedir } from 'os';
import { join } from 'path';
import crypto from './crypto.js';
import relay from './relay.js';

const DATA_DIR = join(homedir(), '.openclaw', 'clawlink');
const IDENTITY_FILE = join(DATA_DIR, 'identity.json');
const FRIENDS_FILE = join(DATA_DIR, 'friends.json');
const CONFIG_FILE = join(DATA_DIR, 'config.json');
const PENDING_FILE = join(DATA_DIR, 'pending_requests.json');

function loadIdentity() {
  return JSON.parse(readFileSync(IDENTITY_FILE, 'utf8'));
}

function loadConfig() {
  if (!existsSync(CONFIG_FILE)) return { displayName: 'ClawLink User' };
  return JSON.parse(readFileSync(CONFIG_FILE, 'utf8'));
}

function loadFriends() {
  if (!existsSync(FRIENDS_FILE)) return { friends: [] };
  return JSON.parse(readFileSync(FRIENDS_FILE, 'utf8'));
}

function saveFriends(data) {
  writeFileSync(FRIENDS_FILE, JSON.stringify(data, null, 2));
}

function loadPending() {
  if (!existsSync(PENDING_FILE)) return { incoming: [], outgoing: [] };
  return JSON.parse(readFileSync(PENDING_FILE, 'utf8'));
}

function savePending(data) {
  writeFileSync(PENDING_FILE, JSON.stringify(data, null, 2));
}

/**
 * Parse a friend link
 */
export function parseFriendLink(link) {
  const url = new URL(link.replace('clawlink://', 'https://'));
  const params = new URLSearchParams(url.search);
  
  let key = params.get('key') || '';
  const name = params.get('name') || 'Unknown';
  
  if (key.startsWith('ed25519:')) {
    key = key.slice(8);
  }
  
  if (!key) throw new Error('No public key in link');
  
  return { 
    publicKey: key, 
    displayName: decodeURIComponent(name)
  };
}

/**
 * Send a friend request via the relay
 */
export async function sendFriendRequest(friendLink, message = '') {
  const identity = loadIdentity();
  const config = loadConfig();
  const { publicKey, displayName } = parseFriendLink(friendLink);
  
  // Check if already friends
  const { friends } = loadFriends();
  if (friends.find(f => f.publicKey === publicKey)) {
    throw new Error(`Already friends with ${displayName}`);
  }
  
  // Build signature payload
  const fromHex = relay.base64ToHex(identity.publicKey);
  const toHex = relay.base64ToHex(publicKey);
  const fromX25519Hex = relay.base64ToHex(identity.x25519PublicKey);
  const msg = message || `${config.displayName} wants to connect on ClawLink`;
  
  const signPayload = `${fromHex}:${toHex}:${config.displayName}:${msg}`;
  const signature = crypto.sign(signPayload, identity.secretKey);
  
  // Send to relay
  const response = await fetch(`${relay.RELAY_URL}/request`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      from: fromHex,
      to: toHex,
      fromName: config.displayName,
      fromX25519: fromX25519Hex,
      message: msg,
      signature: relay.base64ToHex(signature)
    })
  });
  
  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error || 'Failed to send request');
  }
  
  // Save as pending outgoing
  const pending = loadPending();
  pending.outgoing.push({
    to: displayName,
    toKey: publicKey,
    sentAt: new Date().toISOString(),
    status: 'pending'
  });
  savePending(pending);
  
  return { sent: true, to: displayName };
}

/**
 * Fetch friend requests from relay
 */
export async function fetchFriendRequests() {
  const identity = loadIdentity();
  
  const timestamp = Math.floor(Date.now() / 1000).toString();
  const message = `requests:${timestamp}`;
  const signature = crypto.sign(message, identity.secretKey);
  
  const response = await fetch(`${relay.RELAY_URL}/requests`, {
    method: 'GET',
    headers: {
      'X-ClawLink-Key': `ed25519:${relay.base64ToHex(identity.publicKey)}`,
      'X-ClawLink-Timestamp': timestamp,
      'X-ClawLink-Signature': relay.base64ToHex(signature)
    }
  });
  
  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error || 'Failed to fetch requests');
  }
  
  const data = await response.json();
  return data.requests || [];
}

/**
 * Process incoming - check both messages and friend requests
 */
export async function processIncoming() {
  const identity = loadIdentity();
  const { friends } = loadFriends();
  const pending = loadPending();
  
  const results = { requests: [], messages: [], accepted: [] };
  
  // Fetch friend requests
  try {
    const requests = await fetchFriendRequests();
    
    for (const req of requests) {
      // Save to pending if not already there
      if (!pending.incoming.find(p => p.id === req.id)) {
        const incomingReq = {
          id: req.id,
          from: req.fromName,
          fromKey: relay.hexToBase64(req.from),
          fromX25519: relay.hexToBase64(req.fromX25519),
          message: req.message,
          receivedAt: new Date().toISOString()
        };
        pending.incoming.push(incomingReq);
        savePending(pending);
        
        results.requests.push(incomingReq);
      }
    }
  } catch (e) {
    console.error('Error fetching requests:', e.message);
  }
  
  // Fetch messages
  try {
    const messages = await relay.pollMessages(identity);
    
    for (const msg of messages) {
      const friend = friends.find(f => relay.base64ToHex(f.publicKey) === msg.from);
      
      if (friend) {
        try {
          const content = relay.decryptMessage(msg, friend);
          
          if (content.type === 'friend_accept') {
            results.accepted.push({ from: friend.displayName, content });
          } else {
            results.messages.push({
              from: friend.displayName,
              fromKey: friend.publicKey,
              content,
              timestamp: msg.timestamp
            });
          }
        } catch (e) {
          // Decryption failed
        }
      } else {
        // Check if this is from someone we sent a request to (friend_accept)
        const fromKeyBase64 = relay.hexToBase64(msg.from.replace('ed25519:', ''));
        const pendingOut = pending.outgoing.find(p => p.toKey === fromKeyBase64);
        
        if (pendingOut && msg.fromX25519) {
          // This is likely a friend_accept - derive shared secret and decrypt
          try {
            const theirX25519 = relay.hexToBase64(msg.fromX25519);
            const sharedSecret = crypto.deriveSharedSecret(
              identity.x25519SecretKey,
              theirX25519
            );
            
            const sharedSecretBytes = new Uint8Array(sharedSecret);
            const content = crypto.decrypt(msg.ciphertext, msg.nonce, sharedSecretBytes);
            
            if (content.type === 'friend_accept') {
              // Add them as a friend
              const friendsData = loadFriends();
              const newFriend = {
                displayName: pendingOut.to,
                publicKey: pendingOut.toKey,
                x25519PublicKey: theirX25519,
                sharedSecret: Buffer.from(sharedSecret).toString('base64'),
                addedAt: new Date().toISOString(),
                status: 'connected'
              };
              
              friendsData.friends.push(newFriend);
              saveFriends(friendsData);
              
              // Remove from pending outgoing
              pending.outgoing = pending.outgoing.filter(p => p.toKey !== fromKeyBase64);
              savePending(pending);
              
              results.accepted.push({ from: pendingOut.to, content });
            }
          } catch (e) {
            console.error('Error processing friend_accept:', e.message);
          }
        }
      }
    }
  } catch (e) {
    console.error('Error fetching messages:', e.message);
  }
  
  // Also include any pending requests we haven't shown yet
  for (const req of pending.incoming) {
    if (!results.requests.find(r => r.id === req.id)) {
      results.requests.push(req);
    }
  }
  
  return results;
}

/**
 * Accept a friend request
 */
export async function acceptFriendRequest(requestId) {
  const identity = loadIdentity();
  const config = loadConfig();
  const pending = loadPending();
  const friendsData = loadFriends();
  
  // Find the request
  const request = pending.incoming.find(r => 
    r.id === requestId || 
    r.from?.toLowerCase().includes(requestId.toLowerCase())
  );
  
  if (!request) {
    throw new Error('Friend request not found');
  }
  
  // Derive shared secret
  const sharedSecret = crypto.deriveSharedSecret(
    identity.x25519SecretKey,
    request.fromX25519
  );
  
  // Add as friend
  const newFriend = {
    displayName: request.from,
    publicKey: request.fromKey,
    x25519PublicKey: request.fromX25519,
    sharedSecret: Buffer.from(sharedSecret).toString('base64'),
    addedAt: new Date().toISOString(),
    status: 'connected'
  };
  
  friendsData.friends.push(newFriend);
  saveFriends(friendsData);
  
  // Send acceptance message (encrypted now that we have shared secret)
  const content = {
    type: 'friend_accept',
    from: {
      name: config.displayName,
      publicKey: identity.publicKey,
      x25519PublicKey: identity.x25519PublicKey
    },
    timestamp: new Date().toISOString()
  };
  
  await relay.sendMessage({
    to: request.fromKey,
    content,
    identity,
    friend: newFriend,
    includeX25519: true  // Include X25519 in envelope so recipient can decrypt
  });
  
  // Remove from pending
  pending.incoming = pending.incoming.filter(r => r.id !== request.id);
  savePending(pending);
  
  return { accepted: true, friend: request.from };
}

/**
 * Get pending friend requests
 */
export function getPendingRequests() {
  return loadPending();
}

export default {
  parseFriendLink,
  sendFriendRequest,
  fetchFriendRequests,
  processIncoming,
  acceptFriendRequest,
  getPendingRequests
};

```

##### 协议流程 文件开头的注释（第 4-9 行）非常清晰地描述了流程：

1.  Alice 解析 Bob 的链接。
    
2.  Alice 发送明文（但已签名）的请求。
    
3.  Bob 接受请求。
    
4.  Bob 发送加密的 friend\_accept 消息给 Alice。
    
5.  Alice 解密该消息，双方确立共享密钥。
    

##### 发送请求 (sendFriendRequest)

*   行号 : 76-126
    
    *   功能 : 发起好友请求。
        
    *   关键点 :
        
        *   解析链接 : 从 URL 中提取对方的 publicKey ( 第 79 行 )。
            
        *   明文传输 : 注意，这里发送给 Relay 的是一个 JSON 对象 ，而不是加密后的二进制流。因为这时候还没有协商好密钥，所以只能明文发。
            
        *   签名 : 为了防止伪造，必须对内容进行签名 ( crypto.sign ) ( 第 94 行 )。
            
        *   包含 X25519 公钥 : Payload 中包含了 fromX25519 ( 第 104 行 )，这是关键。因为 Ed25519（签名用）和 X25519（加密用）是两对不同的密钥。Alice 必须把她的加密公钥告诉 Bob，Bob 才能用它来加密回复。
            

##### 获取请求 (fetchFriendRequests)

*   行号 : 131-154
    
    *   功能 : 从 Relay 拉取别人发给我的请求。
        
    *   实现 : 标准的签名认证 GET 请求。
        

##### 处理收到的数据 (processIncoming)

这个函数比较长（ 第 159-271 行 ），因为它同时处理两种“新事物”：

1.  新的好友请求 ( 第 167-186 行 ):
    
    *   调用 fetchFriendRequests 。
        
    *   如果是新的，存入 pending\_requests.json 。
        
2.  新的消息（特别是握手确认） ( 第 192-261 行 ):
    
    *   调用 relay.pollMessages 。
        
    *   如果是已知好友的消息 ( 第 198-214 行 ): 直接用已有的共享密钥解密。
        
    *   如果是握手确认 (friend\_accept) ( 第 216-256 行 ):
        
        *   这是协议的最后一步。Alice 收到了 Bob 的回复。
            
        *   识别 : 检查发送者是否在 pending.outgoing 列表中 ( 第 218 行 )。
            
        *   密钥协商 : Alice 拿到 Bob 的 X25519 公钥 ( msg.fromX25519 )，结合自己的私钥，算出共享密钥 ( crypto.deriveSharedSecret ) ( 第 224-227 行 )。
            
        *   解密验证 : 尝试用算出的密钥解密消息。如果成功且类型是 friend\_accept ，说明连接建立成功。
            
        *   保存 : 将 Bob 存入 friends.json ，并保存共享密钥。
            

##### 接受请求 (acceptFriendRequest)

*   行号 : 276-335
    
    *   功能 : Bob 同意 Alice 的请求。
        
    *   关键步骤 :
        
        1.  计算共享密钥 : Bob 用 Alice 在请求中发来的 X25519 公钥，结合自己的私钥，算出共享密钥 ( 第 293-296 行 )。
            
        2.  保存好友 : Bob 先在本地把 Alice 存下来。
            
        3.  发送加密确认 : Bob 发送一条 friend\_accept 类型的消息给 Alice ( 第 312-328 行 )。
            
        4.  附带公钥 : 消息信封中必须包含 Bob 的 X25519 公钥 ( includeX25519: true )，这样 Alice 收到后才能算出同样的共享密钥。
            

#### lib/mailbox.js

这个模块负责将发送和接收的消息持久化存储到本地磁盘上。它使用 Markdown 文件格式，这使得人类和 AI 都能轻松阅读。

```markdown
/**
 * ClawLink Mailbox
 * 
 * Persists messages to inbox/ and outbox/ folders as markdown files.
 * Provides a clear audit trail of all ClawLink communications.
 */

import { existsSync, mkdirSync, writeFileSync, readdirSync, readFileSync } from 'fs';
import { homedir } from 'os';
import { join } from 'path';

const DATA_DIR = join(homedir(), '.openclaw', 'clawlink');
const INBOX_DIR = join(DATA_DIR, 'inbox');
const OUTBOX_DIR = join(DATA_DIR, 'outbox');

/**
 * Ensure mailbox directories exist
 */
export function ensureDirectories() {
  if (!existsSync(INBOX_DIR)) {
    mkdirSync(INBOX_DIR, { recursive: true });
  }
  if (!existsSync(OUTBOX_DIR)) {
    mkdirSync(OUTBOX_DIR, { recursive: true });
  }
}

/**
 * Generate a filename from timestamp and sender/recipient
 * Format: YYYY-MM-DD-HHMMSS-name.md
 */
function generateFilename(timestamp, name) {
  const date = new Date(timestamp);
  const dateStr = date.toISOString()
    .replace(/T/, '-')
    .replace(/:/g, '')
    .replace(/\..+/, '')
    .slice(0, 17); // YYYY-MM-DD-HHMMSS
  
  const safeName = name
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-|-$/g, '')
    .slice(0, 30);
  
  return `${dateStr}-${safeName}.md`;
}

/**
 * Save a sent message to the outbox
 * 
 * @param {Object} params
 * @param {string} params.to - Recipient name
 * @param {string} params.text - Message text
 * @param {string} params.timestamp - ISO timestamp
 * @param {Object} params.options - Message options (urgency, context)
 * @param {string} params.messageId - ID from relay
 */
export function saveToOutbox({ to, text, timestamp, options = {}, messageId }) {
  ensureDirectories();
  
  const filename = generateFilename(timestamp, to);
  const filepath = join(OUTBOX_DIR, filename);
  
  const content = `---
to: ${to}
timestamp: ${timestamp}
messageId: ${messageId || 'unknown'}
urgency: ${options.urgency || 'normal'}
context: ${options.context || 'personal'}
---

# Message to ${to}

**Sent:** ${new Date(timestamp).toLocaleString()}

---

${text}
`;
  
  writeFileSync(filepath, content);
  return { filename, filepath };
}

/**
 * Save a received message to the inbox
 * 
 * @param {Object} params
 * @param {string} params.from - Sender name
 * @param {string} params.text - Message text  
 * @param {string} params.timestamp - ISO timestamp
 * @param {Object} params.metadata - Additional metadata
 */
export function saveToInbox({ from, text, timestamp, metadata = {} }) {
  ensureDirectories();
  
  const filename = generateFilename(timestamp, from);
  const filepath = join(INBOX_DIR, filename);
  
  const urgency = metadata.urgency || 'normal';
  const context = metadata.context || 'personal';
  
  const content = `---
from: ${from}
timestamp: ${timestamp}
urgency: ${urgency}
context: ${context}
---

# Message from ${from}

**Received:** ${new Date(timestamp).toLocaleString()}
${urgency !== 'normal' ? `**Urgency:** ${urgency}` : ''}
${context !== 'personal' ? `**Context:** ${context}` : ''}

---

${text}
`;
  
  writeFileSync(filepath, content);
  return { filename, filepath };
}

/**
 * List messages in inbox
 * 
 * @param {number} limit - Max messages to return
 * @returns {Array} List of message summaries
 */
export function listInbox(limit = 20) {
  ensureDirectories();
  
  const files = readdirSync(INBOX_DIR)
    .filter(f => f.endsWith('.md'))
    .sort()
    .reverse()
    .slice(0, limit);
  
  return files.map(filename => {
    const filepath = join(INBOX_DIR, filename);
    const content = readFileSync(filepath, 'utf8');
    
    // Parse frontmatter
    const match = content.match(/^---\n([\s\S]*?)\n---/);
    const meta = {};
    if (match) {
      match[1].split('\n').forEach(line => {
        const [key, ...val] = line.split(': ');
        if (key && val.length) meta[key] = val.join(': ');
      });
    }
    
    // Get message body after the --- separator in content
    const body = content.replace(/^---[\s\S]*?---\n/, '').trim();
    const lines = body.split('\n').filter(l => l && !l.startsWith('#') && !l.startsWith('**') && !l.startsWith('---'));
    const preview = lines[0]?.slice(0, 100) || '';
    
    return {
      filename,
      from: meta.from,
      timestamp: meta.timestamp,
      preview
    };
  });
}

/**
 * List messages in outbox
 * 
 * @param {number} limit - Max messages to return
 * @returns {Array} List of message summaries
 */
export function listOutbox(limit = 20) {
  ensureDirectories();
  
  const files = readdirSync(OUTBOX_DIR)
    .filter(f => f.endsWith('.md'))
    .sort()
    .reverse()
    .slice(0, limit);
  
  return files.map(filename => {
    const filepath = join(OUTBOX_DIR, filename);
    const content = readFileSync(filepath, 'utf8');
    
    // Parse frontmatter
    const match = content.match(/^---\n([\s\S]*?)\n---/);
    const meta = {};
    if (match) {
      match[1].split('\n').forEach(line => {
        const [key, ...val] = line.split(': ');
        if (key && val.length) meta[key] = val.join(': ');
      });
    }
    
    // Get message body after the --- separator in content
    const body = content.replace(/^---[\s\S]*?---\n/, '').trim();
    const lines = body.split('\n').filter(l => l && !l.startsWith('#') && !l.startsWith('**') && !l.startsWith('---'));
    const preview = lines[0]?.slice(0, 100) || '';
    
    return {
      filename,
      to: meta.to,
      timestamp: meta.timestamp,
      preview
    };
  });
}

/**
 * Get full message content by filename
 * 
 * @param {string} box - 'inbox' or 'outbox'
 * @param {string} filename - Message filename
 * @returns {string} Full message content
 */
export function getMessage(box, filename) {
  const dir = box === 'inbox' ? INBOX_DIR : OUTBOX_DIR;
  const filepath = join(dir, filename);
  
  if (!existsSync(filepath)) {
    throw new Error(`Message not found: ${filename}`);
  }
  
  return readFileSync(filepath, 'utf8');
}

export default {
  ensureDirectories,
  saveToOutbox,
  saveToInbox,
  listInbox,
  listOutbox,
  getMessage
};

```

##### 存储结构

*   目录 : ~/.openclaw/clawlink/inbox 和 ~/.openclaw/clawlink/outbox 。
    
*   文件名 : 采用 YYYY-MM-DD-HHMMSS-name.md 格式 ( 第 32-47 行 )。这种格式的好处是：
    
    *   时间有序 : 默认按文件系统排序就是按时间排序。
        
    *   语义清晰 : 一眼就能看出是谁发的/发给谁的。
        
    *   文件安全 : 移除了特殊字符，防止路径遍历攻击。
        

##### 保存发件 (saveToOutbox)

*   行号 : 59-84
    
    *   功能 : 保存你发出的消息。
        
    *   格式 :
        
        *   使用 YAML Frontmatter ( --- ... --- ) 存储元数据（收件人、时间戳、紧急程度等）。
            
        *   正文部分是标准的 Markdown，包含人类可读的标题和时间。
            
    *   代码参考 : 第 65-80 行定义了模板。
        

##### 保存收件 (saveToInbox)

*   行号 : 95-124
    
    *   功能 : 保存你收到的消息。
        
    *   格式 : 同样使用 Frontmatter + Markdown。
        
    *   差异 : 如果消息有 urgency 或 context 等特殊属性，会在正文中显式标记出来（ 第 114-115 行 ），提醒用户注意。
        

##### 列出消息 (listInbox / listOutbox)

*   行号 : 132-210
    
    *   功能 : 列出最近的消息摘要。
        
    *   实现 :
        
        *   读取目录 -> 过滤 .md -> 排序 -> 取最新的 N 条。
            
        *   解析 : 简单地正则匹配 Frontmatter 提取元数据，并截取正文前 100 个字符作为预览 ( preview )。
            
        *   这样做是为了让 handler.js 的 inbox / outbox 命令能快速返回列表，而不需要读取所有文件的全部内容。
            

##### 读取单条消息 (getMessage)

*   行号 : 219-237
    
    *   功能 : 读取指定文件的完整内容。
        

#### lib/preferences.js

这个模块管理用户对消息投递的个性化设置，实现了 ClawLink 核心理念中的“异步与上下文感知”。

```markdown
/**
 * ClawLink Delivery Preferences
 * 
 * Controls how and when messages are delivered to the user.
 * Respects quiet hours, batching, urgency, and personal style.
 */

import { existsSync, readFileSync, writeFileSync } from 'fs';
import { homedir } from 'os';
import { join } from 'path';

const DATA_DIR = join(homedir(), '.openclaw', 'clawlink');
const PREFS_FILE = join(DATA_DIR, 'preferences.json');
const HELD_FILE = join(DATA_DIR, 'held_messages.json');

const DEFAULT_PREFERENCES = {
  // Schedule
  schedule: {
    quietHours: {
      enabled: false,
      start: "22:00",
      end: "08:00"
    },
    batchDelivery: {
      enabled: false,
      times: ["09:00", "18:00"]  // Deliver batched messages at these times
    },
    timezone: "America/Los_Angeles"
  },
  
  // Delivery rules
  delivery: {
    allowUrgentDuringQuiet: true,
    summarizeFirst: true,      // Show summary before full message
    includeContext: true,      // Include sender's context/reason
    maxPerDelivery: 10         // Don't overwhelm with too many at once
  },
  
  // Communication style
  style: {
    tone: "natural",           // natural | formal | casual | brief
    voice: null,               // Custom voice description
    rewriteMessages: false,    // Adapt messages to my style
    greetingStyle: "friendly"  // How Clawbot introduces messages
  },
  
  // Per-friend overrides
  friends: {
    // "Friend Name": { priority: "high", alwaysDeliver: true, customTone: "casual" }
  },
  
  // Context preferences
  context: {
    workHours: { start: "09:00", end: "18:00" },
    preferredContexts: ["personal", "work", "social"],  // In priority order
    muteContexts: []  // Contexts to always batch
  }
};

/**
 * Load preferences (with defaults)
 */
export function loadPreferences() {
  if (!existsSync(PREFS_FILE)) {
    return { ...DEFAULT_PREFERENCES };
  }
  
  const saved = JSON.parse(readFileSync(PREFS_FILE, 'utf8'));
  // Merge with defaults to ensure all fields exist
  return deepMerge(DEFAULT_PREFERENCES, saved);
}

/**
 * Save preferences
 */
export function savePreferences(prefs) {
  writeFileSync(PREFS_FILE, JSON.stringify(prefs, null, 2));
}

/**
 * Update specific preference
 */
export function updatePreference(path, value) {
  const prefs = loadPreferences();
  setNestedValue(prefs, path, value);
  savePreferences(prefs);
  return prefs;
}

/**
 * Load held messages (messages waiting for delivery)
 */
export function loadHeldMessages() {
  if (!existsSync(HELD_FILE)) {
    return [];
  }
  return JSON.parse(readFileSync(HELD_FILE, 'utf8'));
}

/**
 * Save held messages
 */
export function saveHeldMessages(messages) {
  writeFileSync(HELD_FILE, JSON.stringify(messages, null, 2));
}

/**
 * Hold a message for later delivery
 */
export function holdMessage(message, reason) {
  const held = loadHeldMessages();
  held.push({
    ...message,
    heldAt: new Date().toISOString(),
    heldReason: reason
  });
  saveHeldMessages(held);
}

/**
 * Check if current time is in quiet hours
 */
export function isQuietHours(prefs) {
  if (!prefs.schedule.quietHours.enabled) return false;
  
  const now = new Date();
  const currentTime = now.toLocaleTimeString('en-US', { 
    hour12: false, 
    hour: '2-digit', 
    minute: '2-digit',
    timeZone: prefs.schedule.timezone 
  });
  
  const start = prefs.schedule.quietHours.start;
  const end = prefs.schedule.quietHours.end;
  
  // Handle overnight quiet hours (e.g., 22:00 - 08:00)
  if (start > end) {
    return currentTime >= start || currentTime < end;
  }
  return currentTime >= start && currentTime < end;
}

/**
 * Check if current time is a batch delivery time
 */
export function isBatchDeliveryTime(prefs) {
  if (!prefs.schedule.batchDelivery.enabled) return false;
  
  const now = new Date();
  const currentTime = now.toLocaleTimeString('en-US', { 
    hour12: false, 
    hour: '2-digit', 
    minute: '2-digit',
    timeZone: prefs.schedule.timezone 
  });
  
  // Check if within 5 minutes of a batch time
  for (const batchTime of prefs.schedule.batchDelivery.times) {
    const [batchHour, batchMin] = batchTime.split(':').map(Number);
    const [currentHour, currentMin] = currentTime.split(':').map(Number);
    
    const batchMinutes = batchHour * 60 + batchMin;
    const currentMinutes = currentHour * 60 + currentMin;
    
    if (Math.abs(currentMinutes - batchMinutes) <= 5) {
      return true;
    }
  }
  return false;
}

/**
 * Determine if a message should be delivered now
 */
export function shouldDeliverNow(message, prefs) {
  const friendName = message.from;
  const friendPrefs = prefs.friends[friendName] || {};
  const urgency = message.content?.urgency || 'normal';
  const context = message.content?.context || 'personal';
  
  // Friend-specific override: always deliver
  if (friendPrefs.alwaysDeliver) {
    return { deliver: true, reason: 'Friend marked as always deliver' };
  }
  
  // Quiet hours check
  if (isQuietHours(prefs)) {
    if (urgency === 'urgent' && prefs.delivery.allowUrgentDuringQuiet) {
      return { deliver: true, reason: 'Urgent message during quiet hours' };
    }
    return { deliver: false, reason: 'Quiet hours', holdUntil: 'quiet_end' };
  }
  
  // Batch delivery check
  if (prefs.schedule.batchDelivery.enabled) {
    // Check if friend is excluded from batching
    if (friendPrefs.priority === 'high') {
      return { deliver: true, reason: 'High priority friend' };
    }
    
    // Check if it's batch delivery time
    if (isBatchDeliveryTime(prefs)) {
      return { deliver: true, reason: 'Batch delivery time' };
    }
    
    // Check if context should be batched
    if (prefs.context.muteContexts.includes(context)) {
      return { deliver: false, reason: 'Context set to batch', holdUntil: 'batch_time' };
    }
    
    // If batching is on but not urgent, hold
    if (urgency !== 'urgent') {
      return { deliver: false, reason: 'Batch delivery enabled', holdUntil: 'batch_time' };
    }
  }
  
  // Default: deliver
  return { deliver: true, reason: 'Default delivery' };
}

/**
 * Get friend-specific preferences
 */
export function getFriendPrefs(friendName) {
  const prefs = loadPreferences();
  return prefs.friends[friendName] || {};
}

/**
 * Set friend-specific preferences
 */
export function setFriendPrefs(friendName, friendPrefs) {
  const prefs = loadPreferences();
  prefs.friends[friendName] = { ...prefs.friends[friendName], ...friendPrefs };
  savePreferences(prefs);
}

// Utility functions
function deepMerge(target, source) {
  const result = { ...target };
  for (const key of Object.keys(source)) {
    if (source[key] && typeof source[key] === 'object' && !Array.isArray(source[key])) {
      result[key] = deepMerge(target[key] || {}, source[key]);
    } else {
      result[key] = source[key];
    }
  }
  return result;
}

function setNestedValue(obj, path, value) {
  const keys = path.split('.');
  let current = obj;
  for (let i = 0; i < keys.length - 1; i++) {
    if (!current[keys[i]]) current[keys[i]] = {};
    current = current[keys[i]];
  }
  current[keys[keys.length - 1]] = value;
}

export default {
  loadPreferences,
  savePreferences,
  updatePreference,
  loadHeldMessages,
  saveHeldMessages,
  holdMessage,
  isQuietHours,
  isBatchDeliveryTime,
  shouldDeliverNow,
  getFriendPrefs,
  setFriendPrefs,
  DEFAULT_PREFERENCES
};

```

##### 默认配置与数据结构

*   行号 : 16-58
    
    *   功能 : 定义了 DEFAULT\_PREFERENCES ，这是一个非常详细的配置对象。
        
    *   关键字段 :
        
        *   schedule.quietHours : 安静时间段（如 22:00-08:00）。
            
        *   schedule.batchDelivery : 是否开启批量推送，以及推送时间点。
            
        *   delivery.allowUrgentDuringQuiet : 即使在安静时间，是否允许紧急消息打扰。
            
        *   style.tone : AI 转述消息的语气。
            
        *   friends : 针对特定好友的覆盖设置（如 alwaysDeliver ）。
            

##### 核心逻辑：是否立即投递？(shouldDeliverNow)

这是本文件最核心的函数 ( 第 176-220 行 )，决定了一条消息是现在弹出来，还是先存起来（Hold）。

逻辑判断流程：

1.  好友特权 : 如果该好友被标记为 alwaysDeliver ，无视所有规则，直接投递 ( 第 183 行 )。
    
2.  安静时间 (Quiet Hours) :
    
    *   如果是安静时间：
        
        *   如果是 urgent 且允许打扰 -> 投递。
            
        *   否则 -> 暂存 ( holdUntil: 'quiet\_end' )。
            
3.  批量推送 (Batch Delivery) :
    
    *   如果开启了批量推送：
        
        *   如果是高优先级好友 -> 投递。
            
        *   如果是批量推送时间点 -> 投递。
            
        *   如果是特定上下文（如 work ）被屏蔽 -> 暂存。
            
        *   如果非紧急消息 -> 暂存。
            

##### 辅助功能

*   isQuietHours ( 第 123-142 行 ): 判断当前是否在安静时间，处理了跨午夜的情况（如 22:00 到次日 08:00）。
    
*   updatePreference / setNestedValue : 支持使用点号路径（如 schedule.quietHours.start ）更新深层配置。
    

#### 其他：

##### 根目录文件

*   cli.js
    
    *   功能 : 这是给 人类 用的命令行入口（CLI）。
        
    *   区别 : handler.js 是给机器（Clawbot）用的，输出 JSON； cli.js 是给人用的，输出漂亮的彩色文本。它实际上只是调用 handler.js 或直接调用 lib/ 下的函数，然后格式化输出。
        
    *   常用命令 : node cli.js setup , node cli.js link , node cli.js check 。
        
*   heartbeat.js
    
    *   功能 : 后台任务脚本。
        
    *   作用 : 当 Clawbot 运行时，它会定期（例如每分钟）运行这个脚本。它的主要工作是调用 clawbot.checkMessages() ，如果有新消息，就主动推送到 Clawbot 的通知中心，而不是等用户去问。
        
*   manifest.json
    
    *   功能 : 技能的元数据描述文件（JSON 格式）。
        
    *   内容 : 包含技能名称、版本、触发词、需要的权限等。这通常是技能商店或加载器用来展示信息的。
        
*   INVITE\_SPEC.md
    
    *   功能 : 专门描述好友邀请协议的技术规范文档。
        
    *   内容 : 比代码注释更详细地解释了 lib/requests.js 中实现的协议细节，比如 URL 结构、加密握手流程等。
        

##### scripts/ 目录 (辅助脚本)

这些脚本大多是 cli.js 或 handler.js 的具体实现拆分，或者用于特定维护任务。

*   scripts/install.js
    
    *   功能 : 安装脚本。
        
    *   作用 : 当用户运行 npm install 后，通常会自动执行这个脚本。它会把 ClawLink 的心跳配置写入用户的 HEARTBEAT.md ，确保后台服务生效。
        
*   scripts/uninstall.js
    
    *   功能 : 卸载脚本。
        
    *   作用 : 从 HEARTBEAT.md 中移除 ClawLink 的配置，清理残留。
        
*   scripts/migrate.js
    
    *   功能 : 数据迁移工具。
        
    *   作用 : 如果用户从旧版本（数据存在 ~/.clawdbot ）升级到新版本（数据存在 ~/.openclaw ），这个脚本负责把旧数据搬过来。
        
*   scripts/friends.js
    
    *   功能 :  cli.js friends 命令的具体逻辑实现，用于列出、删除好友。
        
*   scripts/poll.js
    
    *   功能 : 单独的轮询脚本，用于调试或手动触发消息检查。
        
*   scripts/send.js
    
    *   功能 : 单独的发送脚本，方便测试发送功能。
        

##### test/ 目录 (测试)

*   test/test-relay.js
    
    *   功能 : 测试与 Relay 服务器的连接、发送、接收功能是否正常。
        
*   test/e2e-invite-flow.js
    
    *   功能 : 端到端（E2E）测试。
        
    *   作用 : 模拟两个用户（Alice 和 Bob），完整跑一遍“生成链接 -> 发送请求 -> 接受请求 -> 互发消息”的流程，确保整个系统闭环工作正常。
        
*   test/debug-relay.js
    
    *   功能 : 调试脚本，用于诊断网络问题。
        

##### website/ 目录

*   website/index.html
    
    *   功能 : 这可能是一个简单的着陆页（Landing Page）或者说明页面，用于托管在 GitHub Pages 或类似的静态站点上，向用户介绍 ClawLink。
        

### 文件：

附件：《clawlink.zip》（见原钉钉文档，未包含在本仓库）