# Edge TTS

## 介绍：

将文字转换为高质量语音（Text-to-Speech），使用 Microsoft Edge 的神经网络 TTS 服务。

主要功能：

*   多语言/多音色支持
    
*   可调节语速、音调、音量
    
*   支持字幕生成（JSON格式，含每个词的时间戳）
    
*   无需 API Key，免费使用
    
*   输出 MP3 格式
    

| 语言 | 声音 |
| --- | --- |
| 英语(女) | en-US-MichelleNeural（默认） |
| 英语(女) | en-US-AriaNeural |
| 英语(男) | en-US-GuyNeural |
| 英式英语（女） | en-GB-SoniaNeural |
| 英式英语（男） | en-GB-RyanNeural |
| 中文 | zh-CN-XiaoxiaoNeural |
| 日语 | ja-JP-NanamiNeural |
| 法语 | fr-FR-DeniseNeural |
| 德语 | de-DE-KatjaNeural |
| 阿拉伯语 | ar-SA-ZariyahNeural |
| 西班牙语 | es-ES-ElviraNeural |

## 使用：

### 下载：

```markdown
clawhub install edge-tts
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/7e27afc4-bbe3-4d41-9597-f5a9eacb361e.png)

### 安装依赖：

```markdown
cd ~/.openclaw/workspace/skills/edge-tts/scripts
npm install
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/ce9fcb24-595c-44fa-8479-24c46cbbd748.png)

### 设置音色：

默认声音

```markdown
node config-manager.js --set-voice zh-CN-XiaoxiaoNeural
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/18f1666b-1c71-41ba-85f6-e098c854cb4b.png)

语速

```markdown
node config-manager.js --set-rate +10%
```

其他：

| 参数 | 含义 | 示例值 |
| --- | --- | --- |
| `-v` / `--voice` | 指定发音人/音色 | `en-US-AriaNeural` |
| `-r` / `--rate` | 语速调整 | `+10%` = 快10%，`-10%` = 慢10% |
| `-o` / `--output` | 输出文件名 | `output.mp3` |
| `--pitch` | 音调调整 | `+10%`, `-20%` |
| `--volume` | 音量调整 | `+0%`, `-10%` |
| `-l` / `--lang` | 语言代码 | `en-US`, `zh-CN` |
| `-L` / `--list-voices` | 列出所有可用声音 | （无） |
| `-s` / `--save-subtitles` | 生成字幕文件 | 保存为 JSON |
| `-p` / `--proxy` | 代理地址 | `http://localhost:7890` |

输出质量：

| 格式 | 用途 |
| --- | --- |
| `audio-24khz-48kbitrate-mono-mp3` | 标准质量（语音消息、默认） |
| `audio-24khz-96kbitrate-mono-mp3` | 高质量（演示、文案） |
| `audio-48khz-96kbitrate-stereo-mp3` | 最高质量（专业音频、音乐） |

### 文字转语音

可跳过2.4.1测试直接看效果2.4.2[《Edge TTS》](Edge TTS.md)

#### 测试：

使用openai-whisper语音转文字后，使用该技能创建语音：

附件：《tts.mp4》（见原钉钉文档，未包含在本仓库）

##### 实现效果：

telegram：

附件：《voice.mp3》（见原钉钉文档，未包含在本仓库）

附件：《语音转文字测试.mp4》（见原钉钉文档，未包含在本仓库）

飞书：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/da06f0e7-aa5b-4e37-a50c-ce4409c7e574.png)

附件：《转文字语音测试.mp3》（见原钉钉文档，未包含在本仓库）

##### 过程：

在tg中接受该语音，但接受失败:

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/8329170f-a978-45d5-9530-982c486bfcd2.png)

问题原因：openclaw没有权限读取文件：

![23108ebf-e670-4629-a7c2-1ae9948fc3e6.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/33d07cb3-683d-4763-b82e-fd8eea98175b.png)

解决方案：把文件放在openclaw有权限读取的文件夹内：_“把这个文件放在C:\Users\admin.openclaw\workspace或者任何你能读取的文件夹内，然后再向我发送”_

![5e1dc307-272d-49d0-8ef1-d14aec8b7759.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/2eb71bf7-3160-40f4-b6d4-c853c541d989.png)

结果如下图：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/f1b5bde7-830c-43e6-bc09-6bc885a65487.png)

在飞书上发送:

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/61127ce8-f9f1-43ce-97d1-f8c7c3a54389.png)

由此可见无法正常收到语音，原因如下图：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/13dbcdb6-2a83-4682-8d9b-8e6414481f0d.png)

飞书因为消息限制无法发送语音

#### 实际场景测试（发送语音指示openclaw操作，将操作结果以语音形式返回）：

##### 在tg中发送语音：

“I would like to know the content of the first and second paragraphs of the first article on the homepage of Xinhua News Agency. Please read them out and let me know. You can use the openclaw browser skill to search for them”

附件：《tg发送语音.mp4》（见原钉钉文档，未包含在本仓库）

附件：《tg发送.ogg》（见原钉钉文档，未包含在本仓库）

（查询新华网首页第一篇文章的第一段和第二段的内容是什么）

##### openclaw操作步骤：

1.  使用openai-whisper技能语音转文字
    
2.  使用openclaw-browser技能执行查询新华网文章
    
3.  使用edge-tts技能文字转语音并发送
    

操作过程如下：

附件：《tts场景.mp4》（见原钉钉文档，未包含在本仓库）

##### 得到结果：

MP3文件为查找文章结果的的语音

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jj64XM2OXo/img/77338e43-c1bc-49a2-ba08-62715802e8df.png)

附件：《转文字效果.mp4》（见原钉钉文档，未包含在本仓库）

openclaw爬取到的文章地址为：[https://www.news.cn/politics/leaders/20260302/3748cc44379b4454b362f3d2a9c93bf3/c.html](https://www.news.cn/politics/leaders/20260302/3748cc44379b4454b362f3d2a9c93bf3/c.html)

回复的mp3文件为：

附件：《tts回复.mp3》（见原钉钉文档，未包含在本仓库）

```plaintext
好的 我用浏览器打开新华网 找到了第一篇文章江山壮阔万象新 习近平总书记引领中国式现代化新征程
第一段内容 追寻梦想的远征 一程接着一程
2026年3月5日开幕的14届全国人大四次会议上
按照15个规划建议编制的国民经济和社会发展第15个五年规划纲要草案将提请
大会审查 党的主张通过法定程序 转化为国家意志
成为团结带领亿万人民 全面建设社会主义现代化国家新的一程上的行动纲领
第二段内容 五年 时间的刻度 更是奋斗的标尺
刚刚收官了14.5 中国式现代化迈出新的坚实步伐
这是风景这边独好的壮美篇章
从实现第一个百年奋斗目标到开启第二个百年奋斗目标新征程
从全面建成小康社会到促进全体人民共同富裕
我国经济实力 科技实力 综合国力 跃上新台阶
```

## 文件分析：

```plaintext
~/.openclaw/workspace/skills/edge-tts/
├── SKILL.md              # 主技能文档 (7KB)
├── install.sh            # 安装脚本
├── skill-info.json       # 技能信息
├── DISTRIBUTION.md      # 分发说明
├── _meta.json           # 元信息
│
├── scripts/             # 核心脚本
│   ├── tts-converter.js    # TTS 转换器 (8KB)
│   ├── config-manager.js   # 配置管理器 (8KB)
│   ├── package.json        # NPM 配置
│   └── node_modules/       # 依赖
│
└── references/
    └── node_edge_tts_guide.md  # 详细文档 (6KB)
```

### SKILL.md

```markdown
---
name: edge-tts
description: |
  Text-to-speech conversion using node-edge-tts npm package for generating audio from text.
  Supports multiple voices, languages, speed adjustment, pitch control, and subtitle generation.
  Use when: (1) User requests audio/voice output with the "tts" trigger or keyword. (2) Content needs to be spoken rather than read (multitasking, accessibility, driving, cooking). (3) User wants a specific voice, speed, pitch, or format for TTS output.
---

# Edge-TTS Skill

## Overview

Generate high-quality text-to-speech audio using Microsoft Edge's neural TTS service via the node-edge-tts npm package. Supports multiple languages, voices, adjustable speed/pitch, and subtitle generation.

## Quick Start

When you detect TTS intent from triggers or user request:

1. **Call the tts tool** (Clawdbot built-in) to convert text to speech
2. The tool returns a MEDIA: path
3. Clawdbot routes the audio to the current channel

```javascript
// Example: Built-in tts tool usage
tts("Your text to convert to speech")
// Returns: MEDIA: /path/to/audio.mp3
```

## Trigger Detection

Recognize "tts" keyword as TTS requests. The skill automatically filters out TTS-related keywords from text before conversion to avoid converting the trigger words themselves to audio.

## Advanced Customization

### Using the Node.js Scripts

For more control, use the bundled scripts directly:

#### TTS Converter
```bash
cd scripts
npm install
node tts-converter.js "Your text" --voice en-US-AriaNeural --rate +10% --output output.mp3
```

**Options:**
- `--voice, -v`: Voice name (default: en-US-AriaNeural)
- `--lang, -l`: Language code (e.g., en-US, es-ES)
- `--format, -o`: Output format (default: audio-24khz-48kbitrate-mono-mp3)
- `--pitch`: Pitch adjustment (e.g., +10%, -20%, default)
- `--rate, -r`: Rate adjustment (e.g., +10%, -20%, default)
- `--volume`: Volume adjustment (e.g., +0%, -10%, default)
- `--save-subtitles, -s`: Save subtitles as JSON file
- `--output, -f`: Output file path (default: tts_output.mp3)
- `--proxy, -p`: Proxy URL (e.g., http://localhost:7890)
- `--timeout`: Request timeout in milliseconds (default: 10000)
- `--list-voices, -L`: List available voices

#### Configuration Manager
```bash
cd scripts
npm install
node config-manager.js --set-voice en-US-AriaNeural

node config-manager.js --set-rate +10%

node config-manager.js --get

node config-manager.js --reset
```

### Voice Selection

Common voices (use `--list-voices` for full list):

**English:**
- `en-US-MichelleNeural` (female, natural, **default**)
- `en-US-AriaNeural` (female, natural)
- `en-US-GuyNeural` (male, natural)
- `en-GB-SoniaNeural` (female, British)
- `en-GB-RyanNeural` (male, British)

**Other Languages:**
- `es-ES-ElviraNeural` (Spanish, Spain)
- `fr-FR-DeniseNeural` (French)
- `de-DE-KatjaNeural` (German)
- `ja-JP-NanamiNeural` (Japanese)
- `zh-CN-XiaoxiaoNeural` (Chinese)
- `ar-SA-ZariyahNeural` (Arabic)

### Rate Guidelines

Rate values use percentage format:
- `"default"`: Normal speed
- `"-20%"` to `"-10%"`: Slow, clear (tutorials, stories, accessibility)
- `"+10%"` to `"+20%"`: Slightly fast (summaries)
- `"+30%"` to `"+50%"`: Fast (news, efficiency)

### Output Formats

Choose audio quality based on use case:
- `audio-24khz-48kbitrate-mono-mp3`: Standard quality (voice notes, messages)
- `audio-24khz-96kbitrate-mono-mp3`: High quality (presentations, content)
- `audio-48khz-96kbitrate-stereo-mp3`: Highest quality (professional audio, music)

## Resources

### scripts/tts-converter.js
Main TTS conversion script using node-edge-tts. Generates audio files with customizable voice, rate, volume, pitch, and format. Supports subtitle generation and voice listing.

### scripts/config-manager.js
Manages persistent user preferences for TTS settings (voice, language, format, pitch, rate, volume). Stores config in `~/.tts-config.json`.

### scripts/package.json
NPM package configuration with node-edge-tts dependency.

### references/node_edge_tts_guide.md
Complete documentation for node-edge-tts npm package including:
- Full voice list by language
- Prosody options (rate, pitch, volume)
- Usage examples (CLI and Module)
- Subtitle generation
- Output formats
- Best practices and limitations

### Voice Testing
Test different voices and preview audio quality at: https://tts.travisvn.com/

Refer to this when you need specific voice details or advanced features.

## Installation

To use the bundled scripts:

```bash
cd /home/user/clawd/skills/public/tts-skill/scripts
npm install
```

This installs:
- `node-edge-tts` - TTS library
- `commander` - CLI argument parsing

## Workflow

1. **Detect intent**: Check for "tts" trigger or keyword in user message
2. **Choose method**: Use built-in `tts` tool for simple requests, or `scripts/tts-converter.js` for customization
3. **Generate audio**: Convert the target text (message, search results, summary)
4. **Return to user**: The tts tool returns a MEDIA: path; Clawdbot handles delivery

## Testing

### Basic Test
Run the test script to verify TTS functionality:
```bash
cd /home/user/clawd/skills/public/edge-tts/scripts
npm test
```
This generates a test audio file and verifies the TTS service is working.

### Voice Testing
Test different voices and preview audio quality at: https://tts.travisvn.com/

### Integration Test
Use the built-in `tts` tool for quick testing:
```javascript
// Example: Test TTS with default settings
tts("This is a test of the TTS functionality.")
```

### Configuration Test
Verify configuration persistence:
```bash
cd /home/user/clawd/skills/public/edge-tts/scripts
node config-manager.js --get
node config-manager.js --set-voice en-US-GuyNeural
node config-manager.js --get
```

## Troubleshooting

- **Test connectivity**: Run `npm test` to check if TTS service is accessible
- **Check voice availability**: Use `node tts-converter.js --list-voices` to see available voices
- **Verify proxy settings**: If using proxy, test with `node tts-converter.js "test" --proxy http://localhost:7890`
- **Check audio output**: The test should generate `test-output.mp3` in the scripts directory

## Notes

- node-edge-tts uses Microsoft Edge's online TTS service (updated, working authentication)
- No API key needed (free service)
- Output is MP3 format by default
- Requires internet connection
- Supports subtitle generation (JSON format with word-level timing)
- **Temporary File Handling**: By default, audio files are saved to the system's temporary directory (`/tmp/edge-tts-temp/` on Unix, `C:\Users\<user>\AppData\Local\Temp\edge-tts-temp\` on Windows) with unique filenames (e.g., `tts_1234567890_abc123.mp3`). Files are not automatically deleted - the calling application (Clawdbot) should handle cleanup after use. You can specify a custom output path with the `--output` option if permanent storage is needed.
- **TTS keyword filtering**: The skill automatically filters out TTS-related keywords (tts, TTS, text-to-speech) from text before conversion to avoid converting the trigger words themselves to audio
- For repeated preferences, use `config-manager.js` to set defaults
- **Default voice**: `en-US-MichelleNeural` (female, natural)
- Neural voices (ending in `Neural`) provide higher quality than Standard voices

```

#### 标题与概述 (Lines 9-14)

*   作用 ：文档的主标题和简介。
    
*   详细解读 ：
    
    *   简要介绍了该 Skill 的核心技术栈：基于 Microsoft Edge 的 Neural TTS 服务，通过 node-edge-tts npm 包实现。强调了“高质量”和“无需 API Key”的特性。
        

#### 快速开始 (Lines 15-27)

*   作用 ：针对开发者的集成指南。
    
*   详细解读 ：
    
    *   Lines 19-21 : 描述了标准的调用流程：调用 tts 工具 -> 返回媒体路径 ( MEDIA: path ) -> 机器人播放音频。
        
    *   Lines 23-27 : 提供了一个 JavaScript 代码示例，展示了如何在代码中直接调用 tts("text") 函数。
        

#### 触发检测 (Lines 29-32)

*   作用 ：说明 Skill 如何被用户触发。
    
*   详细解读 ：
    
    *   定义了关键词 "tts" 作为触发器。
        
    *   关键逻辑说明 ：特别提到了 Skill 会自动过滤掉触发词（如 "tts"），防止 TTS 引擎把 "tts" 这个词本身也读出来，优化了用户体验。
        

#### 高级自定义 (Lines 33-71)

*   作用 ：介绍了如何直接使用底层脚本进行更精细的控制。
    
*   详细解读 ：
    
    *   Lines 39-44 (TTS Converter) : 展示了核心脚本 tts-converter.js 的 CLI 用法，包括安装依赖和运行命令的完整示例。
        
    *   Lines 46-58 : 列出了所有支持的命令行参数，如 --voice (语音), --rate (语速), --save-subtitles (保存字幕) 等。这部分对应了 tts-converter.js 中的 program 定义。
        
    *   Lines 59-70 (Config Manager) : 展示了配置管理脚本 config-manager.js 的用法，允许用户持久化保存偏好设置（如默认语音），避免每次都要输入长参数。
        

#### 语音与参数参考 (Lines 72-105)

*   作用 ：提供了常用参数的速查表。
    
*   详细解读 ：
    
    *   Lines 72-90 (Voice Selection) : 列出了常用的 Neural 语音 ID，按语言分类（英语、西班牙语、法语等）。特别指出了 en-US-MichelleNeural 是默认语音。
        
    *   Lines 91-98 (Rate Guidelines) : 指导用户如何设置语速参数（如 +10% , -20% ），并给出了不同场景下的推荐值（如新闻用快语速，教程用慢语速）。
        
    *   Lines 99-105 (Output Formats) : 解释了不同的音频质量选项，从标准质量到专业音频质量。
        

#### 项目资源说明 (Lines 106-130)

*   作用 ：代码导览，解释了项目结构中各个文件的角色。
    
*   详细解读 ：
    
    *   Lines 108-109 : 介绍 scripts/tts-converter.js 是主转换逻辑。
        
    *   Lines 111-112 : 介绍 scripts/config-manager.js 用于管理 ~/.tts-config.json 配置文件。
        
    *   Lines 117-125 : 指向 references/node\_edge\_tts\_guide.md ，这是更底层的 API 文档。
        
    *   Lines 126-127 : 提供了一个在线测试语音的网站链接，方便用户在集成前预览声音。
        

#### 安装与工作流 (Lines 131-150)

*   作用 ：部署指南和系统工作原理。
    
*   详细解读 ：
    
    *   Lines 133-138 : 提供了具体的 npm install 命令，用于安装项目依赖。
        
    *   Lines 144-150 (Workflow) : 梳理了完整的交互闭环：
        
        1.  Detect intent : 识别用户意图。
            
        2.  Choose method : 选择简单调用或脚本调用。
            
        3.  Generate audio : 生成音频。
            
        4.  Return to user : 返回路径并播放。
            

#### 测试与调试 (Lines 151-186)

*   作用 ：质量保证（QA）和故障排查指南。
    
*   详细解读 ：
    
    *   Lines 153-159 : 基础测试 ( npm test )。
        
    *   Lines 164-169 : 集成测试（在 Bot 中直接调用）。
        
    *   Lines 171-178 : 配置持久化测试。
        
    *   Lines 180-186 (Troubleshooting) : 常见问题解决方案，如检查网络连接（因为是云端 TTS）、代理设置和语音列表可用性。
        

#### 技术注意事项 (Lines 187-198)

*   行号 ：187-198
    
*   作用 ：重要的技术约束和实现细节补充。
    
*   详细解读 ：
    
    *   Lines 189-190 : 明确指出使用的是 Edge 在线服务，免费且无需 Key。
        
    *   Lines 194 : 关键实现细节 —— 说明了临时文件的处理机制。文件保存在系统临时目录（Windows 下是 AppData\Local\Temp ），且文件名唯一。强调了调用方（Clawdbot）需要负责清理这些文件。
        
    *   Lines 195 : 再次强调了关键词过滤逻辑。
        

### scripts/tts-converter.js

这个脚本是整个 Skill 的核心引擎，负责将文本转换为语音文件。

```markdown
#!/usr/bin/env node
/**
 * TTS Converter using node-edge-tts
 *
 * Converts text to speech using Microsoft Edge's online TTS service.
 * Supports multiple voices, languages, speeds, and output formats.
 *
 * Usage:
 *   node tts-converter.js "Your text here" --voice en-US-AriaNeural --rate +10% --output audio.mp3
 */

const { EdgeTTS } = require('node-edge-tts');
const { program } = require('commander');
const fs = require('fs/promises');
const path = require('path');
const os = require('os');

// Constants
const DEFAULT_TIMEOUT_MS = 10000;
const MAX_TEXT_LENGTH = 10000;
const TEMP_DIR = path.join(os.tmpdir(), 'edge-tts-temp');

// Default voice configurations
const DEFAULT_VOICES = {
  en: 'en-US-MichelleNeural',
  es: 'es-ES-ElviraNeural',
  fr: 'fr-FR-DeniseNeural',
  de: 'de-DE-KatjaNeural',
  it: 'it-IT-ElsaNeural',
  ja: 'ja-JP-NanamiNeural',
  zh: 'zh-CN-XiaoxiaoNeural',
  ar: 'ar-SA-ZariyahNeural',
};

/**
 * Validate prosody value (pitch, rate, volume)
 * @param {string} value - Value to validate
 * @returns {boolean} True if valid
 */
function validateProsodyValue(value) {
  if (value === 'default') return true;
  if (typeof value === 'string' && value.endsWith('%')) {
    const num = parseInt(value);
    return !isNaN(num) && num >= -100 && num <= 100;
  }
  return false;
}

/**
 * Ensure temp directory exists
 * @returns {Promise<void>}
 */
async function ensureTempDir() {
  try {
    await fs.access(TEMP_DIR);
  } catch (error) {
    await fs.mkdir(TEMP_DIR, { recursive: true });
  }
}

/**
 * Generate unique temporary file path
 * @param {string} extension - File extension (e.g., '.mp3')
 * @returns {string} Temporary file path
 */
function generateTempPath(extension = '.mp3') {
  const timestamp = Date.now();
  const random = Math.random().toString(36).substring(2, 8);
  const filename = `tts_${timestamp}_${random}${extension}`;
  return path.join(TEMP_DIR, filename);
}

/**
 * Convert text to speech
 * @param {string} text - Text to convert
 * @param {object} options - TTS options
 * @returns {Promise<string>} Path to generated audio file
 */
async function textToSpeech(text, options = {}) {
  const {
    voice,
    lang = 'en-US',
    outputFormat = 'audio-24khz-48kbitrate-mono-mp3',
    pitch = 'default',
    rate = 'default',
    volume = 'default',
    saveSubtitles = false,
    outputPath = null, // If null, use temp file
    proxy,
    timeout = DEFAULT_TIMEOUT_MS,
  } = options;

  // Validate input text
  if (!text || typeof text !== 'string' || text.trim().length === 0) {
    throw new Error('Text cannot be empty');
  }
  
  // Warn about very long text
  if (text.length > MAX_TEXT_LENGTH) {
    console.warn(`⚠  Warning: Text is very long (${text.length} characters), may cause issues`);
  }
  
  // Validate prosody values
  if (!validateProsodyValue(pitch)) {
    throw new Error(`Invalid pitch value: "${pitch}". Must be "default" or a percentage (e.g., "+10%", "-20%")`);
  }
  if (!validateProsodyValue(rate)) {
    throw new Error(`Invalid rate value: "${rate}". Must be "default" or a percentage (e.g., "+10%", "-20%")`);
  }
  if (!validateProsodyValue(volume)) {
    throw new Error(`Invalid volume value: "${volume}". Must be "default" or a percentage (e.g., "+10%", "-20%")`);
  }
  
  // Validate timeout
  if (timeout && timeout <= 0) {
    throw new Error(`Invalid timeout: ${timeout}. Must be a positive number`);
  }

  const finalVoice = voice || DEFAULT_VOICES[lang.split('-')[0]] || DEFAULT_VOICES.en;

  // Ensure temp directory exists and use temp file if no output path specified
  await ensureTempDir();
  const finalOutputPath = outputPath || generateTempPath('.mp3');

  // Filter out TTS-related words from text to avoid converting them to audio
  const ttsKeywords = ['tts', 'text-to-speech', 'text to speech'];
  const filteredText = text.split(/\s+/).filter(word => {
    const lowerWord = word.toLowerCase().replace(/[^\w\s-]/g, '');
    return !ttsKeywords.includes(lowerWord);
  }).join(' ');

  if (filteredText !== text.trim()) {
    console.log(`ℹ  Filtered TTS keywords from text: "${text}" -> "${filteredText}"`);
  }

  console.log(`Converting text to speech...`);
  console.log(`  Text: ${filteredText.substring(0, 50)}${filteredText.length > 50 ? '...' : ''}`);
  console.log(`  Voice: ${finalVoice}`);
  console.log(`  Language: ${lang}`);
  console.log(`  Rate: ${rate}`);
  console.log(`  Pitch: ${pitch}`);
  console.log(`  Volume: ${volume}`);

  try {
    // Create TTS instance with configuration
    const tts = new EdgeTTS({
      voice: finalVoice,
      lang,
      outputFormat,
      saveSubtitles,
      proxy,
      timeout,
      pitch,
      rate,
      volume,
    });

    // Synthesize speech
    await tts.ttsPromise(filteredText, finalOutputPath);

    // Check if file was created
    const stats = await fs.stat(finalOutputPath);
    console.log(`\n✓ Audio saved to: ${finalOutputPath}`);
    console.log(`✓ File size: ${stats.size} bytes`);

    if (saveSubtitles) {
      const subtitlePath = finalOutputPath.replace(/\.[^/.]+$/, '.json');
      try {
        const subStats = await fs.stat(subtitlePath);
        console.log(`✓ Subtitles saved to: ${subtitlePath}`);
        console.log(`✓ Subtitle size: ${subStats.size} bytes`);
      } catch (e) {
        console.log(`ℹ  No subtitles generated`);
      }
    }

    return finalOutputPath;
  } catch (error) {
    console.error('\n✗ Conversion failed:', error.message);
    throw error;
  }
}

/**
 * List available voices (shows common ones - full list available from Microsoft Edge service)
 */
function listVoices() {
  console.log('Common voices by language:\n');

  const voicesByLang = {
    'en': ['en-US-MichelleNeural', 'en-US-AriaNeural', 'en-US-GuyNeural', 'en-GB-SoniaNeural', 'en-GB-RyanNeural'],
    'es': ['es-ES-ElviraNeural', 'es-MX-DaliaNeural'],
    'fr': ['fr-FR-DeniseNeural', 'fr-FR-HenriNeural'],
    'de': ['de-DE-KatjaNeural', 'de-DE-ConradNeural'],
    'it': ['it-IT-ElsaNeural'],
    'ja': ['ja-JP-NanamiNeural'],
    'zh': ['zh-CN-XiaoxiaoNeural', 'zh-CN-YunyangNeural'],
    'ar': ['ar-SA-ZariyahNeural', 'ar-SA-HamedNeural'],
  };

  for (const [lang, voices] of Object.entries(voicesByLang)) {
    console.log(`${lang}:`);
    voices.forEach(v => console.log(`  ${v}`));
  }

  console.log('\nVoice name format: {lang}-{region}-{Name}{VoiceType}');
  console.log('Example: en-US-AriaNeural = English (US), Aria, Neural voice');
}

// CLI setup
program
  .argument('<text>', 'Text to convert to speech')
  .option('-v, --voice <voice>', 'Voice name (e.g., en-US-MichelleNeural)')
  .option('-l, --lang <language>', 'Language code (e.g., en-US, es-ES)', 'en-US')
  .option('-o, --format <format>', 'Output format (e.g., audio-24khz-48kbitrate-mono-mp3)', 'audio-24khz-48kbitrate-mono-mp3')
  .option('--pitch <pitch>', 'Pitch adjustment (e.g., +10%, -20%, default)', 'default')
  .option('-r, --rate <rate>', 'Rate adjustment (e.g., +10%, -20%, default)', 'default')
  .option('--volume <volume>', 'Volume adjustment (e.g., +0%, -50%, default)', 'default')
  .option('-s, --save-subtitles', 'Save subtitles as JSON file', false)
  .option('-f, --output <path>', 'Output file path (default: temp file in system temp dir)')
  .option('-p, --proxy <proxy>', 'Proxy URL (e.g., http://localhost:7890)')
  .option('--timeout <ms>', 'Request timeout in milliseconds', '10000')
  .option('-L, --list-voices', 'List available voices')
  .description('Convert text to speech using node-edge-tts')
  .version('2.0.0');

program.parse(process.argv);
const options = program.opts();
const text = program.args[0];

if (options.listVoices) {
  listVoices();
  process.exit(0);
}

if (!text) {
  console.error('Error: No text provided');
  console.log('Usage: node tts-converter.js "Your text" [options]');
  console.log('Run: node tts-converter.js --list-voices to see available voices');
  process.exit(1);
}

textToSpeech(text, {
  voice: options.voice,
  lang: options.lang,
  outputFormat: options.format,
  pitch: options.pitch,
  rate: options.rate,
  volume: options.volume,
  saveSubtitles: options.saveSubtitles,
  outputPath: options.output,
  proxy: options.proxy,
  timeout: parseInt(options.timeout),
}).catch(error => {
  console.error('Error:', error.message);
  process.exit(1);
});

module.exports = { textToSpeech, listVoices };
```

#### 头部声明与依赖 (Lines 1-17)

```plaintext
#!/usr/bin/env node
// ... 注释 ...
const { EdgeTTS } = require
('node-edge-tts');
const { program } = require
('commander');
const fs = require('fs/promises');
const path = require('path');
const os = require('os');

```

*   Line 1 : #!/usr/bin/env node ，Shebang 行，告诉系统用 Node.js 来执行此脚本。
    
*   Line 12 : 引入核心库 node-edge-tts ，这是与微软 Edge TTS 服务交互的关键。
    
*   Line 13 : 引入 commander ，用于解析命令行参数（如 --voice , --rate 等）。
    
*   Lines 14-16 : 引入 Node.js 原生模块，用于文件系统操作 ( fs/promises )、路径处理 ( path ) 和操作系统信息 ( os )，主要用于生成临时文件。
    

#### 常量定义 (Lines 18-33)

*   Line 19 : DEFAULT\_TIMEOUT\_MS = 10000 ，默认超时时间为 10 秒，防止请求一直挂起。
    
*   Line 20 : MAX\_TEXT\_LENGTH = 10000 ，文本长度限制，虽然 Edge TTS 支持长文本，但为了稳定性做了软限制。
    
*   Line 21 : TEMP\_DIR ，定义临时文件存放目录，使用 os.tmpdir() 获取系统临时目录（Windows 下通常是 AppData\Local\Temp ），并加上 edge-tts-temp 子目录。
    
*   Lines 24-33 : DEFAULT\_VOICES ，定义了不同语言的默认推荐语音（例如英语默认用 en-US-MichelleNeural ）。这是一个兜底策略，当用户只指定语言没指定语音时使用。
    

#### 辅助函数 (Lines 35-71)

*   validateProsodyValue (Lines 35-47) :
    
    *   作用 ：验证音调 (pitch)、语速 (rate)、音量 (volume) 的参数格式。
        
    *   逻辑 ：只接受 "default" 或百分比字符串（如 "+10%" ），防止传入非法值导致 API 报错。
        
*   ensureTempDir (Lines 49-59) :
    
    *   作用 ：确保临时目录存在。如果不存在则递归创建 ( mkdir { recursive: true } )。
        
*   generateTempPath (Lines 61-71) :
    
    *   作用 ：生成唯一的临时文件路径。
        
    *   实现 ：结合当前时间戳 ( Date.now() ) 和随机字符串，格式如 tts\_1740900000000\_abc123.mp3 ，确保并发调用时文件名不冲突。
        

#### 核心转换函数 textToSpeech (Lines 73-182)

这是脚本的心脏部分。

*   参数解构与默认值 (Lines 80-91) :
    
    *   接收 text 和 options 对象。
        
    *   设置了大量默认值，如 lang='en-US' , outputFormat='audio-24khz-48kbitrate-mono-mp3' 。
        
*   输入验证 (Lines 93-117) :
    
    *   检查文本是否为空。
        
    *   检查文本长度是否过长（仅警告）。
        
    *   调用 validateProsodyValue 检查音调、语速、音量格式。
        
    *   检查超时时间是否合法。
        
*   语音与路径准备 (Lines 119-124) :
    
    *   语音选择 ：如果用户没指定 voice，尝试根据语言代码（如 fr-FR -> fr ）从 DEFAULT\_VOICES 中查找默认语音。
        
    *   路径处理 ：如果没指定 outputPath ，则调用 ensureTempDir 和 generateTempPath 生成临时文件路径。
        
*   关键词过滤 (Lines 125-134) \[关键特性\] :
    
    *   目的 ：防止 TTS 读出触发词。
        
    *   逻辑 ：定义了 ttsKeywords (\['tts', 'text-to-speech', ...\])，遍历输入文本，移除这些词。例如用户输入 "TTS hello world"，实际转换的只有 "hello world"。
        
*   日志输出 (Lines 136-142) :
    
    *   打印即将进行的转换任务详情（文本摘要、语音、语速等），方便调试。
        
*   执行转换 (Lines 144-181) :
    
    *   Line 146 : 实例化 EdgeTTS 对象，传入所有配置。
        
    *   Line 159 : 调用 tts.ttsPromise(filteredText, finalOutputPath) 执行转换。这是一个异步操作，会等待音频文件写入完成。
        
    *   Lines 161-175 :
        
        *   验证音频文件是否成功生成（检查文件大小）。
            
        *   如果开启了 saveSubtitles ，还会检查同名的 .json 字幕文件是否生成。
            
    *   Line 177 : 返回最终的音频文件路径。
        
    *   错误处理 ：如果转换失败，捕获异常并打印错误信息。
        

#### 语音列表功能 (Lines 184-208)

*   listVoices :
    
    *   简单打印了常用语音列表。注意这里是硬编码的推荐列表，不是实时从 API 获取的全量列表（全量列表非常长）。
        

#### CLI 参数解析与执行 (Lines 210-257)

使用 commander 库处理命令行交互。

*   定义参数 (Lines 211-225) :
    
    *   定义了所有支持的选项，如 -v/--voice , -r/--rate 等，并设置了默认值。
        
    *   .argument('') 表示必须传入文本参数。
        
*   解析与分发 (Lines 227-240) :
    
    *   program.parse(process.argv) 解析用户输入。
        
    *   分支 1 : 如果有 --list-voices ，调用 listVoices() 并退出。
        
    *   分支 2 : 如果没有提供文本，打印错误和用法并退出。
        
*   调用核心函数 (Lines 243-257) :
    
    *   将解析出的 options 整理后传递给 textToSpeech 函数。
        
    *   处理 Promise 的结果：成功则脚本正常结束，失败则 process.exit(1) 。
        

#### 导出 (Line 259)

```plaintext
module.exports = { textToSpeech, 
listVoices };

```

*   将核心函数导出，使得其他 Node.js 模块（如测试脚本或其他 Skill 逻辑）可以直接引用此文件作为库使用，而不仅仅是作为 CLI 工具。
    

### scripts/config-manager.js

这个脚本作为 配置管理器 ，负责处理用户偏好的持久化存储（读写 JSON 文件），使用户无需每次转换都输入长串参数。

```markdown
#!/usr/bin/env node
/**
 * TTS Configuration Manager
 *
 * Manages user preferences for TTS including voice, language, rate, pitch, and volume.
 * Stores preferences in a JSON file for persistence.
 *
 * Usage:
 *   node config-manager.js --set-voice en-US-AriaNeural
 *   node config-manager.js --get
 *   node config-manager.js --reset
 */

const fs = require('fs/promises');
const path = require('path');
const { program } = require('commander');

const DEFAULT_CONFIG_PATH = path.join(require('os').homedir(), '.tts-config.json');

const DEFAULT_CONFIG = {
  voice: 'en-US-MichelleNeural',
  lang: 'en-US',
  outputFormat: 'audio-24khz-48kbitrate-mono-mp3',
  pitch: 'default',
  rate: 'default',
  volume: 'default',
  saveSubtitles: false,
  proxy: '',
  timeout: 10000,
};

/**
 * Load TTS configuration from file
 * @param {string} configPath - Optional custom config path
 * @returns {Promise<object>} Configuration object
 */
async function loadConfig(configPath = DEFAULT_CONFIG_PATH) {
  try {
    const data = await fs.readFile(configPath, 'utf-8');
    const loaded = JSON.parse(data);
    // Merge with defaults to ensure all fields exist
    return { ...DEFAULT_CONFIG, ...loaded };
  } catch (error) {
    // File doesn't exist or is invalid - return defaults
    console.log(`ℹ  Config file not found or invalid, using defaults`);
    return { ...DEFAULT_CONFIG };
  }
}

/**
 * Save TTS configuration to file
 * @param {object} config - Configuration object to save
 * @param {string} configPath - Optional custom config path
 * @returns {Promise<boolean>} Success status
 */
async function saveConfig(config, configPath = DEFAULT_CONFIG_PATH) {
  try {
    const configDir = path.dirname(configPath);
    await fs.mkdir(configDir, { recursive: true });
    await fs.writeFile(configPath, JSON.stringify(config, null, 2));
    return true;
  } catch (error) {
    console.error('Error saving config:', error.message);
    return false;
  }
}

/**
 * Get configuration value(s)
 * @param {string|null} key - Optional key to get (null for all)
 * @param {string} configPath - Optional custom config path
 * @returns {Promise<any>} Configuration value or entire config
 */
async function getConfig(key = null, configPath = DEFAULT_CONFIG_PATH) {
  const config = await loadConfig(configPath);
  return key ? config[key] : config;
}

/**
 * Set configuration value
 * @param {string} key - Configuration key
 * @param {any} value - Value to set
 * @param {string} configPath - Optional custom config path
 * @returns {Promise<boolean>} Success status
 */
async function setConfig(key, value, configPath = DEFAULT_CONFIG_PATH) {
  const config = await loadConfig(configPath);
  config[key] = value;
  return saveConfig(config, configPath);
}

/**
 * Reset configuration to defaults
 * @param {string} configPath - Optional custom config path
 * @returns {Promise<object>} Default configuration
 */
async function resetConfig(configPath = DEFAULT_CONFIG_PATH) {
  try {
    await fs.unlink(configPath);
  } catch (error) {
    // File doesn't exist - that's fine
  }
  return { ...DEFAULT_CONFIG };
}

/**
 * Convert config to CLI arguments for tts-converter
 * @param {object} config - Configuration object
 * @returns {Array<string>} CLI arguments
 */
function configToArgs(config) {
  const args = [];

  if (config.voice) {
    args.push(`--voice`, config.voice);
  }
  if (config.lang) {
    args.push(`--lang`, config.lang);
  }
  if (config.outputFormat) {
    args.push(`--format`, config.outputFormat);
  }
  if (config.pitch && config.pitch !== 'default') {
    args.push(`--pitch`, config.pitch);
  }
  if (config.rate && config.rate !== 'default') {
    args.push(`--rate`, config.rate);
  }
  if (config.volume && config.volume !== 'default') {
    args.push(`--volume`, config.volume);
  }
  if (config.saveSubtitles) {
    args.push(`--save-subtitles`);
  }
  if (config.proxy) {
    args.push(`--proxy`, config.proxy);
  }
  if (config.timeout !== 10000) {
    args.push(`--timeout`, config.timeout.toString());
  }

  return args;
}

// CLI setup
program
  .option('--config-path <path>', 'Path to config file')
  .option('-g, --get [key]', 'Get config value (or all if no key specified)')
  .option('-s, --set <key> <value>', 'Set config value')
  .option('--set-voice <voice>', 'Set default voice')
  .option('--set-lang <lang>', 'Set default language code')
  .option('--set-format <format>', 'Set default output format')
  .option('--set-pitch <pitch>', 'Set default pitch')
  .option('--set-rate <rate>', 'Set default rate')
  .option('--set-volume <volume>', 'Set default volume')
  .option('--toggle-subtitles', 'Toggle subtitle saving')
  .option('--set-proxy <proxy>', 'Set proxy URL')
  .option('--set-timeout <ms>', 'Set timeout in milliseconds')
  .option('--reset', 'Reset to defaults')
  .option('--export', 'Export config as JSON')
  .option('--to-cli', 'Convert config to CLI arguments')
  .description('Manage TTS configuration')
  .version('2.0.0');

program.parse(process.argv);
const options = program.opts();
const configPath = options.configPath || DEFAULT_CONFIG_PATH;

async function main() {
  if (options.reset) {
    const config = await resetConfig(configPath);
    console.log('✓ Configuration reset to defaults');
    console.log(JSON.stringify(config, null, 2));
    return;
  }

  if (options.get !== undefined) {
    const config = await getConfig(options.get || null, configPath);
    console.log(JSON.stringify(config, null, 2));
    return;
  }

  if (options.toCli) {
    const config = await getConfig(null, configPath);
    const args = configToArgs(config);
    console.log(args.join(' '));
    return;
  }

  if (options.set) {
    const [key, value] = options.set;
    const success = await setConfig(key, value, configPath);
    if (success) {
      console.log(`✓ Set ${key} = ${value}`);
    }
    return;
  }

  if (options.setVoice) {
    await setConfig('voice', options.setVoice, configPath);
    console.log(`✓ Set voice = ${options.setVoice}`);
    return;
  }

  if (options.setLang) {
    await setConfig('lang', options.setLang, configPath);
    console.log(`✓ Set lang = ${options.setLang}`);
    return;
  }

  if (options.setFormat) {
    await setConfig('outputFormat', options.setFormat, configPath);
    console.log(`✓ Set format = ${options.setFormat}`);
    return;
  }

  if (options.setPitch) {
    await setConfig('pitch', options.setPitch, configPath);
    console.log(`✓ Set pitch = ${options.setPitch}`);
    return;
  }

  if (options.setRate) {
    await setConfig('rate', options.setRate, configPath);
    console.log(`✓ Set rate = ${options.setRate}`);
    return;
  }

  if (options.setVolume) {
    await setConfig('volume', options.setVolume, configPath);
    console.log(`✓ Set volume = ${options.setVolume}`);
    return;
  }

  if (options.toggleSubtitles) {
    const config = await getConfig(null, configPath);
    await setConfig('saveSubtitles', !config.saveSubtitles, configPath);
    console.log(`✓ Toggled subtitles: ${config.saveSubtitles} -> ${!config.saveSubtitles}`);
    return;
  }

  if (options.setProxy) {
    await setConfig('proxy', options.setProxy, configPath);
    console.log(`✓ Set proxy = ${options.setProxy}`);
    return;
  }

  if (options.setTimeout) {
    await setConfig('timeout', parseInt(options.setTimeout), configPath);
    console.log(`✓ Set timeout = ${options.setTimeout}ms`);
    return;
  }

  if (options.export) {
    const config = await getConfig(null, configPath);
    console.log(JSON.stringify(config, null, 2));
    return;
  }

  // Show current config if no action specified
  const config = await getConfig(null, configPath);
  console.log(JSON.stringify(config, null, 2));
}

main().catch(error => {
  console.error('Error:', error.message);
  process.exit(1);
});

module.exports = {
  loadConfig,
  saveConfig,
  getConfig,
  setConfig,
  resetConfig,
  configToArgs,
};

```

#### 配置路径与默认值 (Lines 18-30)

*   Line 18 : DEFAULT\_CONFIG\_PATH
    
    *   关键点 ：使用 os.homedir() 获取用户主目录，配置文件名为 .tts-config.json 。
        
    *   作用 ：跨平台兼容（Windows/Mac/Linux），确保配置跟随用户而非项目目录，避免重装项目后配置丢失。
        
*   Lines 20-30 : DEFAULT\_CONFIG
    
    *   定义了所有可配置项的默认值，如 voice: 'en-US-MichelleNeural' , rate: 'default' 等。
        
    *   这是当配置文件不存在或损坏时的兜底配置。
        

#### 核心配置操作函数 (Lines 32-104)

*   loadConfig (Lines 37-48)
    
    *   作用 ：读取并解析配置文件。
        
    *   容错处理 ：使用 try-catch 包裹。如果文件不存在或 JSON 格式错误，捕获异常并返回 DEFAULT\_CONFIG ，保证程序不会崩溃。
        
    *   合并逻辑 ： return { ...DEFAULT\_CONFIG, ...loaded }; —— 即使配置文件中缺少某些字段（可能是旧版本配置），也会用默认值补全，防止读取 undefined 属性。
        
*   saveConfig (Lines 56-66)
    
    *   作用 ：将配置对象写入文件。
        
    *   目录检查 ：先调用 fs.mkdir(configDir, { recursive: true }) 确保配置文件的父目录存在（虽然在主目录下通常存在，但这是一个健壮的编程习惯）。
        
    *   格式化 ：使用 JSON.stringify(config, null, 2) 进行缩进格式化，方便用户手动阅读和编辑。
        
*   getConfig (Lines 74-77)
    
    *   作用 ：获取单个配置项或全部配置。
        
    *   逻辑 ：如果 key 为空，返回整个对象；否则返回指定字段。
        
*   setConfig (Lines 86-90)
    
    *   作用 ：更新单个配置项。
        
    *   逻辑 ：先 load ，修改对应属性，再 save 。这保证了部分更新时不会覆盖掉其他未修改的配置项。
        
*   resetConfig (Lines 97-104)
    
    *   作用 ：重置配置。
        
    *   实现 ：直接删除 ( fs.unlink ) 配置文件。下次运行时 loadConfig 会自动返回默认值。
        

#### 辅助函数 configToArgs (Lines 106-143)

*   作用 ：将配置对象转换为命令行参数数组。
    
*   场景 ：这个函数非常关键。它允许其他脚本（如 tts-converter.js 或外部调用者）读取配置后，将其转换为 spawn 或 exec 命令可以直接使用的参数列表（如 \['--voice', 'en-US-Aria', '--rate', '+10%'\] ）。
    
*   逻辑 ：逐个检查配置字段，如果非空或非默认值，则推入参数数组。
    

#### CLI 参数定义 (Lines 145-163)

定义了丰富的命令行操作：

*   通用操作 ： --get , --set , --reset 。
    
*   快捷设置 ： --set-voice , --set-rate , --set-volume 等。提供了针对常用属性的快捷开关，比通用的 --set key value 更易用。
    
*   功能操作 ： --export (导出 JSON), --to-cli (转换为 CLI 参数字符串)。
    

#### 主逻辑 main (Lines 169-263)

处理具体的命令分发：

*   Line 170 (Reset) : 调用 resetConfig 并打印结果。
    
*   Line 177 (Get) : 调用 getConfig 并以 JSON 格式打印。
    
*   Line 183 (To CLI) : 调用 configToArgs 并打印参数字符串（如 --voice xxx --rate yyy ）。这对 Shell 脚本集成非常有用，例如 node tts.js $(node config-manager.js --to-cli) 。
    
*   Line 190 (Generic Set) : 处理通用的 --set key value 。
    
*   Lines 199-252 (Specific Sets) :
    
    *   处理各种快捷设置（Voice, Lang, Rate, Pitch 等）。
        
    *   每种设置都调用 setConfig 并打印确认信息。
        
    *   Line 235 (Toggle Subtitles) : 特殊处理布尔值的切换逻辑。
        
*   Line 260 (Default) : 如果没有任何参数，默认打印当前配置。
    

#### 导出 (Lines 270-277)

```plaintext
module.exports = {
  loadConfig,
  saveConfig,
  getConfig,
  setConfig,
  resetConfig,
  configToArgs,
};

```

*   导出所有核心函数，使得 tts-converter.js 或其他模块可以直接 require 并使用这些配置管理能力，而不仅仅依赖 CLI 调用。
    

### DISTRIBUTION.md

该文件主要用于指导开发者或系统管理员如何分发、安装和验证这个 Skill 包。

```markdown
# Edge-TTS Skill Distribution

## Overview

This document provides information for distributing the Edge-TTS skill package.

## Package Contents

The distributable package includes:

- `SKILL.md` - Complete skill documentation
- `scripts/` - Node.js scripts for TTS conversion and configuration
- `references/` - Additional documentation and guides
- `dist/` - Distribution artifacts and installation scripts

## Installation Requirements

### System Requirements
- Node.js (v14.0.0 or higher)
- npm (v6.0.0 or higher)
- Internet connection for TTS service
- Approximately 50MB disk space

### Dependencies
The package includes all required dependencies:
- `node-edge-tts` - Microsoft Edge TTS service wrapper
- `commander` - CLI argument parsing

## Installation Instructions

### Method 1: Direct Installation (Recommended)
```bash
# Clone or download the package
git clone https://github.com/clawdbot/edge-tts-skill.git
cd edge-tts-skill

# Install dependencies
npm install

# Test the installation
npm test
```

### Method 2: Manual Installation
```bash
# Create installation directory
mkdir -p /home/user/clawd/skills/public/edge-tts
cd /home/user/clawd/skills/public/edge-tts

# Copy package contents
cp -r /path/to/edge-tts-package/* .

# Install dependencies
npm install

# Run tests
npm test
```

## Usage

### Basic TTS
```javascript
// Simple TTS conversion
tts("Hello, world!")
```

### Advanced Usage
```bash
# Convert text with custom voice
node scripts/tts-converter.js "Hello, world!" --voice en-US-GuyNeural

# List available voices
node scripts/tts-converter.js --list-voices

# Configure default settings
node scripts/config-manager.js --set-voice en-US-AriaNeural
```

## Testing

### Package Validation
```bash
# Run package tests
npm test

# Verify voice list
node scripts/tts-converter.js --list-voices

# Test TTS conversion
node scripts/tts-converter.js "This is a test." --output test.mp3
```

## Voice Testing

Test different voices and preview audio quality at: https://tts.travisvn.com/

## Support

For issues and support, please contact the skill maintainer or visit the official documentation.

## License

MIT License - See LICENSE file for details.
```

#### 概览与包内容 (Lines 1-14)

*   作用 ：明确了分发包的边界。
    
*   内容 ：列出了标准分发包中应包含的核心文件：
    
    *   SKILL.md : 用户文档。
        
    *   scripts/ : 核心代码。
        
    *   references/ : 参考资料。
        
    *   dist/ : 构建产物（如果有）。
        

#### 安装指南 (Lines 29-58)

*   作用 ：提供了两种安装路径。
    
*   Method 1 (Git Clone) : 适用于开发者，直接从源码仓库拉取。
    
*   Method 2 (Manual Copy) : 适用于生产环境部署，手动将文件复制到 Skill 目录。
    
*   关键步骤 ：无论哪种方式，核心都是 npm install 来还原依赖。
    

#### 使用示例 (Lines 60-78)

*   作用 ：快速验证安装是否成功的“冒烟测试”用例。
    
*   内容 ：复述了 tts("...") 的简单用法和 node scripts/tts-converter.js 的高级用法。这部分内容与 SKILL.md 有重叠，但在分发文档中出现是为了方便运维人员快速测试。
    

#### 测试验证 (Lines 80-92)

*   作用 ：验收测试（UAT）流程。
    
*   步骤 ：
    
    1.  npm test : 运行自动化测试。
        
    2.  \--list-voices : 验证网络连接和 API 可达性。
        
    3.  \--output test.mp3 : 验证文件写入权限和实际转换功能。
        

### references/node\_edge\_tts\_guide.md

这份文档是针对底层依赖库 node-edge-tts 的深度指南，比 SKILL.md 更侧重于技术细节和 API 参数。

```markdown
# node-edge-tts Reference

node-edge-tts is a Node.js module that utilizes Microsoft Edge's online TTS (Text-to-Speech) service. It supports multiple voices, languages, and audio formats.

## Installation

```bash
npm install node-edge-tts
# or
npx node-edge-tts -t "Hello world"
```

## Core Concepts

### Voices

node-edge-tts provides access to Microsoft Edge's neural voices. Voice names follow this pattern:
- `en-US-AriaNeural` - English (US), female voice
- `en-US-GuyNeural` - English (US), male voice
- `es-ES-ElviraNeural` - Spanish (Spain), female voice

Format: `{language_code}-{region_code}-{Name}{VoiceType}`

### Output Formats

node-edge-tts supports various output formats for audio quality:
- `audio-24khz-48kbitrate-mono-mp3` - 24kHz, 48kbps, mono MP3 (default)
- `audio-24khz-96kbitrate-mono-mp3` - 24kHz, 96kbps, mono MP3 (higher quality)
- `audio-48khz-96kbitrate-stereo-mp3` - 48kHz, 96kbps, stereo MP3 (highest quality)

## Common Voice Names

### English
- `en-US-AriaNeural` (female, natural, recommended)
- `en-US-GuyNeural` (male, natural)
- `en-GB-SoniaNeural` (female, British)
- `en-GB-RyanNeural` (male, British)

### Spanish
- `es-ES-ElviraNeural` (female, Spain)
- `es-MX-DaliaNeural` (female, Mexico)

### French
- `fr-FR-DeniseNeural` (female)
- `fr-FR-HenriNeural` (male)

### German
- `de-DE-KatjaNeural` (female)
- `de-DE-ConradNeural` (male)

### Asian Languages
- `ja-JP-NanamiNeural` (Japanese, female)
- `zh-CN-XiaoxiaoNeural` (Chinese, female)
- `ko-KR-SunHiNeural` (Korean, female)

### Arabic
- `ar-SA-ZariyahNeural` (female)
- `ar-SA-HamedNeural` (male)

## Usage Patterns

### Command Line Usage

```bash
# Basic usage
npx node-edge-tts -t "Hello world" -f output.mp3

# With voice and language
npx node-edge-tts -t "Hello world" -v en-US-AriaNeural -l en-US -f output.mp3

# With pitch and rate
npx node-edge-tts -t "Hello world" --rate "+10%" --pitch "-10%" -f output.mp3

# With subtitles
npx node-edge-tts -t "Hello world" -f output.mp3 -s
```

### Module Usage

```javascript
const { EdgeTTS } = require('node-edge-tts');

async function generateSpeech(text, outputFile) {
  const tts = new EdgeTTS({
    voice: 'en-US-AriaNeural',
    lang: 'en-US',
    outputFormat: 'audio-24khz-48kbitrate-mono-mp3',
    pitch: 'default',
    rate: 'default',
    volume: 'default',
  });

  await tts.ttsPromise(text, outputFile);
}

generateSpeech('Hello world!', 'output.mp3');
```

### With Options

```javascript
const { EdgeTTS } = require('node-edge-tts');

async function generateSpeech(text, outputFile) {
  const tts = new EdgeTTS({
    voice: 'en-US-AriaNeural',
    lang: 'en-US',
    outputFormat: 'audio-24khz-96kbitrate-mono-mp3',
    saveSubtitles: true,
    proxy: 'http://localhost:7890',
    timeout: 10000,
    pitch: '+10%',
    rate: '+20%',
    volume: '-10%',
  });

  await tts.ttsPromise(text, outputFile);
  // Subtitles saved to output.json
}
```

## Prosody Options

### Rate (Speed)
Control speech speed with percentage adjustments:
- `"default"` - Normal speed (default)
- `"+10%"` - 10% faster
- `"-20%"` - 20% slower
- `"+50%"` - 50% faster

### Pitch
Adjust voice pitch in percentages:
- `"default"` - Normal pitch (default)
- `"+10%"` - Higher pitch
- `"-10%"` - Lower pitch

### Volume
Adjust volume level in percentages:
- `"default"` - Normal volume (default)
- `"+10%"` - 10% louder
- `"-20%"` - 20% quieter

## Subtitles

node-edge-tts supports JSON subtitle generation with word-level timing:

```bash
npx node-edge-tts -t "Hello world" -f output.mp3 -s
```

This generates:
- `output.mp3` - Audio file
- `output.json` - Subtitle file with timing data

**Subtitle format:**
```json
[
  {
    "part": "Hello ",
    "start": 100,
    "end": 500
  },
  {
    "part": "world",
    "start": 500,
    "end": 900
  }
]
```

- `part`: Word or phrase
- `start`: Start time in milliseconds
- `end`: End time in milliseconds

## Best Practices

1. **Choose appropriate voices**: Neural voices (ending in `Neural`) are higher quality
2. **Adjust rate for content**: Faster for news, slower for stories
3. **Use natural phrasing**: Punctuation affects speech rhythm
4. **Test voices**: Different voices work better for different content types
5. **Consider audience**: Choose voices that match your target audience
6. **Use subtitles for accessibility**: Generate subtitles for videos and presentations
7. **Optimize output format**: Higher bitrate for music/pro use, lower for voice notes

## CLI Options Reference

| Option | Short | Description | Default |
|--------|---------|-------------|----------|
| --help | -h | Show help | - |
| --version | | Show version number | - |
| --text | -t | Text to convert (required) | - |
| --filepath | -f | Output file path | "./output.mp3" |
| --voice | -v | Voice name | "zh-CN-XiaoyiNeural" |
| --lang | -l | Language code | "zh-CN" |
| --outputFormat | -o | Output format | "audio-24khz-48kbitrate-mono-mp3" |
| --pitch | | Pitch of voice | "default" |
| --rate | -r | Rate of voice | "default" |
| --volume | | Volume of voice | "default" |
| --saveSubtitles | -s | Save subtitles | false |
| --proxy | -p | Proxy URL | - |
| --timeout | | Request timeout (ms) | 10000 |

## Limitations

- Requires internet connection (uses Microsoft Edge online service)
- Maximum text length depends on the service
- Rate limiting may apply for excessive use
- Voice availability depends on Microsoft Edge service
- Not all prosody options work with all voices

## Integration with Clawdbot

When using with the `tts` tool:
1. Generate audio using node-edge-tts
2. Save the audio file to the workspace
3. Return the MEDIA: path to Clawdbot
4. Clawdbot routes the audio to the appropriate channel

Example flow:
```javascript
// Generate audio
const outputPath = await textToSpeech("Your text here", {
  voice: "en-US-AriaNeural",
  lang: "en-US",
});

// Return to Clawdbot via tts tool
// (handled internally by Clawdbot when you call the tts tool)
```

## Version Information

- Current version: 1.2.9
- Last published: 3 days ago
- License: MIT
- Homepage: github.com/SchneeHertz/node-edge-tts

```

#### 核心概念 (Lines 1-30)

*   Voices : 解释了语音 ID 的命名格式 {language}-{region}-{Name}{Type} （如 en-US-AriaNeural ）。这有助于开发者理解如何拼凑或猜测新的语音 ID。
    
*   Output Formats : 详细列出了支持的音频格式。默认是 24khz-48kbitrate （标准 MP3），但也支持 96kbitrate （高音质）甚至 stereo （立体声）。
    

#### 常用语音速查 (Lines 31-59)

*   提供了一份比 SKILL.md 更详细的推荐语音列表，涵盖了英语、西班牙语、法语、德语、亚洲语言和阿拉伯语。
    
*   注意 : 这里的推荐列表与 tts-converter.js 中的默认值是呼应的。
    

#### . 使用模式 (Lines 60-120)

*   CLI Usage : 展示了直接使用 npx node-edge-tts 的原生命令。注意这与 Skill 封装的 tts-converter.js 略有不同（例如参数名可能是 --filepath 而不是 --output ），这份文档主要供想绕过 Skill 直接调用底层库的高级用户参考。
    
*   Module Usage : 展示了如何在 Node.js 代码中 require('node-edge-tts') 并实例化 EdgeTTS 类。这正是 tts-converter.js 内部实现的参考依据。
    

#### 韵律控制 (Lines 122-142)

*   Prosody Options : 详细解释了 Rate (语速), Pitch (音调), Volume (音量) 的参数格式。
    
*   关键点 : 明确指出了必须使用百分比字符串（如 "+10%" ），这解释了为什么 tts-converter.js 中会有 validateProsodyValue 函数来强制校验这种格式。
    

#### 字幕功能 (Lines 143-174)

*   Subtitles : 这是一个高级功能。文档展示了生成的 JSON 字幕结构，包含每个单词的 start 和 end 时间戳（毫秒级）。这对于开发卡拉OK歌词或同步高亮阅读功能非常有用。
    

#### 限制与最佳实践 (Lines 175-210)

*   Limitations : 诚实地列出了限制条件，主要是必须联网、文本长度限制以及可能的速率限制。
    
*   Best Practices : 建议使用 Neural 语音（更高质量）并根据内容调整语速。
    

#### 与 Clawdbot 集成 (Lines 211-230)

*   这部分似乎是特意为本项目添加的，说明了底层库如何配合宿主系统工作：生成文件 -> 返回路径 -> Bot 播放。
    

## 文件：

附件：《edge-tts.zip》（见原钉钉文档，未包含在本仓库）