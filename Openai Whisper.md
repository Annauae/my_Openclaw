# Openai Whisper

### 介绍：

本地语音转文字 (Whisper CLI)，无需 API key

*   音频转文字 (Speech-to-Text)
    
*   翻译为英文 (translate task)
    
*   支持多种格式输出 (txt, srt, vtt, json)
    

识别类型：

*   **MP3**
    
*   **M4A**
    
*   **WAV**
    
*   **FLAC**
    
*   **OGG**
    
*   **WebM**
    

### 使用

#### 下载：

```markdown
calwhub install openai-whisper
```

下载依赖出现网络问题

附件：《whisper下载.mp4》（见原钉钉文档，未包含在本仓库）

安装依赖：

```markdown
# macOS
brew install openai-whisper

# Ubuntu/Debian
pip install openai-whisper
```

安装openai-whisper依赖

![e26c1078-c95c-4e80-86d7-8201795e0b82.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/f0af4ac3-64c4-4d17-ab44-6811c21e65bf.png)

#### 更多案例：

该技能可以与edge-tts技能相配合，更多案例可见

[《Edge TTS》](Edge TTS.md)

#### 测试使用

识别语音文件，语音内容为：“hello，im fine，hello”。

附件：《录音 (2).mp3》（见原钉钉文档，未包含在本仓库）

执行结果：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/2M9qP5jkNR7WLO01/img/82d3c311-945a-427d-b724-60076f097e4f.png)

识别中文并翻译：

附件：《cn\_test.m4a》（见原钉钉文档，未包含在本仓库）

语音内容为“你好你好，这是一条语音测试”

![f7655e87-75ca-426f-ba45-294885d86b89.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/2M9qP5jkNR7WLO01/img/c21268ea-3b95-4b7c-b17d-dd26a3154547.png)

由于录音内容模糊，执行结果与实际情况有出入。

#### 执行过程：

过程遇到问题：缺少插件：

附件：《下载模型.mp4》（见原钉钉文档，未包含在本仓库）

手动下载插件：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/e34f0aa6-f0e1-488e-8845-54390f7228b2.png)

重新识别：

附件：《OpenaiWhisper过程.mp4》（见原钉钉文档，未包含在本仓库）

与实际语音内容相符，转文字成功

### 文件分析：

```plaintext
~/.openclaw/workspace/skills/openai-whisper/
├── SKILL.md              # 主技能文档 (725B)
└── _meta.json           # 元信息
```
```markdown
---
name: openai-whisper
description: Local speech-to-text with the Whisper CLI (no API key).
homepage: https://openai.com/research/whisper
metadata: {"clawdbot":{"emoji":"🎙️","requires":{"bins":["whisper"]},"install":[{"id":"brew","kind":"brew","formula":"openai-whisper","bins":["whisper"],"label":"Install OpenAI Whisper (brew)"}]}}
---

# Whisper (CLI)

Use `whisper` to transcribe audio locally.

Quick start
- `whisper /path/audio.mp3 --model medium --output_format txt --output_dir .`
- `whisper /path/audio.m4a --task translate --output_format srt`

Notes
- Models download to `~/.cache/whisper` on first run.
- `--model` defaults to `turbo` on this install.
- Use smaller models for speed, larger for accuracy.

```

该skill.md介绍了工具描述、告诉系统如何安装，使用以及注意事项。

### 文件：

附件：《openai-whisper.zip》（见原钉钉文档，未包含在本仓库）