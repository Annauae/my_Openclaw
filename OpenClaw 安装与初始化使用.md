# OpenClaw 安装与初始化使用

# 概述

OpenClaw 是一个开源的自行托管 AI 代理系统，旨在让用户运行自主 AI 助手，该助手可以执行诸如文件操作、命令执行、消息交互以及自动化任务等实际操作。

其核心特性包括：

*   自主性：AI 可以基于事件或特定条件自行执行任务。
    
*   多平台桥接：支持 Telegram、WhatsApp 等消息通道作为交互接口。
    
*   可扩展性：可以安装“skill”或插件以增强功能。
    

# 环境准备

在开始安装之前，必须确保运行环境满足以下条件：

**操作系统支持**

*   Linux（推荐如 Ubuntu 22.04 或者更高 LTS 版本）
    

*   macOS（推荐最新版本）
    

*   Windows（Windows 用户强烈建议使用 WSL2 (Ubuntu)）
    

**硬件要求**

*   至少 4 GB RAM。
    
*   LLM 具有 64k+ 上下文窗口。
    

**软件基础**

*   **Node.js ≥ 22**：OpenClaw 运行依赖 Node.js 环境。
    

*   包管理器（可选）：pnpm 或 npm。如使用 Docker 方案，则不需要本地安装 Node.js。
    

# 安装

## 命令行快速安装

命令行快速安装能自动检测并下载 Node.js、npm环境，并下载最新版openclaw

### Windows：

**powershell：**

iwr -useb [https://openclaw.ai/install.ps1](https://openclaw.ai/install.ps1) | iex

**cmd：** 

curl -fsSL [https://openclaw.ai/install.cmd](https://openclaw.ai/install.cmd) -o install.cmd && install.cmd && del install.cmd

### macOS/Linux

curl -fsSL [https://openclaw.ai/install.sh](https://openclaw.ai/install.sh) | bash

## npm/pnpm 全局安装

npm install -g openclaw@latest

pnpm add -g openclaw@latest

## 使用 Docker 或 Docker Compose 部署

1.  创建工作目录：mkdir ~/openclaw && cd ~/openclaw
    
2.  获取或编写 `docker-compose.yml` 文件：curl -fsSL [https://openclaw.ai/install.sh](https://openclaw.ai/install.sh) | bash  该脚本会拉取官方推荐的 docker 配置模板，并提示设置必要的密钥和令牌等。
    
3.  启动容器：docker compose up -d
    
4.  检查服务运行状态：docker compose ps
    

# 初始化

若在安装时使用命令行快速安装方法，会自动使用第一步命令，请从第二步开始

1.  安装完成后，运行以下命令进行初始设置：openclaw onboard
    
2.  提示 I understand this is powerful and inherently risky. Continue?  选择yes
    
3.  Onboarding mode
    
    *   QuickStart：本地 Gateway 网关、工作区、端口等保持默认（推荐选择）
        
    *   Manual：可自定义网关端口、工作区、渠道等步骤
        
4.  模型选择
    
    ![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/1241f0e4-0027-473a-a57d-f0f7eef47869.png)
    
    *   以openAI为例： 
        
        *   OpenAI Codex (ChatGPT OAuth)：选择后弹出网页获取你的登陆信息，按照提示登陆即可
            
        *   OpenAI API key：输入API key即可
            
    *   以Qwen为例
        
        *   Qwen OAuth：自动弹出页面获取千问登陆信息（无弹出页面可点击终端中链接打开）
            
            ![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/4b7976bc-1f16-47d4-9214-6ac415135269.png)
            
            *   在弹出界面中登陆千问    
                
                ![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/c6c19016-1f70-49a6-8451-882f2622e3eb.png)    
                
            *   点击确认即可返回终端。
                
    *   选择希望的模型
        
5.  选择channel（可以暂时跳过）
    
6.  选择技能（可暂时跳过，后续再按需下载）
    
7.  Enable zsh shell completion for openclaw? 选择no即可
    

在全部完成后，有默认浏览器情况下openclaw会自动打开到浏览器页面。在终端中也能找到openclaw的浏览器页面url（一般是 [http://127.0.0.1:18789/?token=](http://127.0.0.1:18789/?token=)<token>）

# 使用

## 常用（CLI）命令

*   openclaw onboard：运行交互式初始化向导，引导设置 API 密钥、渠道等参数
    
*   openclaw config：查看当前配置内容（如已设置的模型、API 密钥等）
    
*   openclaw gateway run：启动网关（启动openclaw）
    
*   openclaw gateway stop： 关闭网关
    
*   openclaw gateway status ：查看当前 OpenClaw 网关的服务状态（是否已启动并监听端口）
    
*   openclaw status：查看当前 OpenClaw 服务状态（是否正在运行，当前 Agent 状态等）
    
*   openclaw health：运行健康检查，确认运行环境及依赖状况是否正常
    
*   openclaw logs查看服务日志输出（用于定位错误或确认事件）
    
*   openclaw skills：管理技能插件（列出/安装/移除）
    
*   openclaw memory search "<关键词>"：在长期记忆中进行语义搜索（查找之前助手记录过的信息）
    
*   openclaw channels list：列出所有已配置的消息渠道及其当前状态
    
*   openclaw channels add：添加新的渠道配置
    
*   openclaw help：查看 CLI 帮助及可用子命令列表（与一般命令行工具的 help 功能类似）
    
*   openclaw doctor：运行诊断检查工具，用于检测配置或依赖问题，并在必要时提出修复建议（部分版本支持 --fix）
    
*   openclaw tui：打开 TUI。
    

## 远程连接

通过以下命令行，您可以将 Clawdbot 绑定到局域网并配置控制面板以实现于本地远程连接服务器openclaw：

```bash
openclaw config set "gateway.bind" "lan"
openclaw config set "gateway.controlUi" '{
  "allowedOrigins": ["http://${SERVER_IP}:18789"],
  "allowInsecureAuth": true,
  "dangerouslyDisableDeviceAuth": true
}'
loginctl enable-linger $(whoami) && export XDG_RUNTIME_DIR=/run/user/$(id -u)
openclaw gateway restart
sed -n 's/.*"token": "\([^"]*\)".*/\1/p' /root/.openclaw/openclaw.json

```

*   openclaw config set "gateway.bind" "lan"：将 Clawdbot 的网关绑定设置为局域网，使得它可以与其他设备进行通信。
    
*   openclaw config set "gateway.controlUi" '{"allowedOrigins": \["[http://$](http://$){SERVER\_IP}:18789"\],"allowInsecureAuth":true,"dangerouslyDisableDeviceAuth": true}'：修改控制面板的配置，允许不安全的认证，需要将[$](http://$){SERVER\_IP}改成实际IP地址
    
*   loginctl enable-linger：允许进程在用户注销后继续运行。
    
*   openclaw gateway restart：重启网关服务。
    
*   sed -n 's/..."token"...'：获取并提取 Token 用于远程连接。
    

token也可以在本地配置文件："~\.openclaw\openclaw.json"中获取。    

命令执行完成后，可以在浏览器中打开 http://服务器IP:18789，随后会出现 **5.3** 中浏览器的页面，此时处于连接失败状态，随后在菜单左侧点击Overview：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/f0408fd4-5177-4c78-80cf-6469fd24cf16.png)

*   在上图WebSocket URL中把127.0.0.1改成远程服务器公网IP。
    
*   在gateway token 内输入Token，随后点击connect，即可在本地连接服务器openclaw。
    

## 浏览器页面

初次聊天时，openclaw会向你询问基本信息，如双方的名字、习惯、偏好、风格等。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/7f30428d-2640-4d7c-9095-dfdd555cb524.png)

### Overview

展示网关状态、入口点，并提供快速健康状态检查。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/f0408fd4-5177-4c78-80cf-6469fd24cf16.png)

#### Gateway Access（网关访问）

*   WebSocket URL： ws://127.0.0.1:18789 这是网关服务的本地WebSocket地址，控制面板通过它与网关建立实时通信。
    
*   Gateway Token： 用于身份验证的令牌，确保只有持有者可以连接。
    
*   Password (not stored)： system or shared password 提示密码通常由系统或共享密码提供，但界面上不存储明文密码。
    
*   Default Session Key： agent:main:main 默认的会话标识符，用于区分不同的代理会话。
    
*   操作按钮： Connect 和 Refresh 点击 Connect 以应用新的连接设置；Refresh 可能用于手动刷新状态。
    

#### Snapshot（快照）

*   STATUS: Connected 表示网关当前已成功连接。    
    
*   UPTIME: 49s 网关本次已连续运行的时间。
    
*   TICK INTERVAL: n/a 定时心跳间隔，当前未显示或未设置。
    
*   LAST CHANNELS REFRESH: 20s ago 最近一次通道（如WhatsApp、Telegram、web等）信息刷新时间。
    

#### 数据指标卡片

*   INSTANCES: 1 过去5分钟内活跃的“实例”数量。
    
*   SESSIONS: 1 网关最近跟踪的会话数量。
    
*   CRON: Enabled / Next wake n/a 表示定时任务功能已启用，但下次唤醒时间未设定。
    

### channels

管理和配置channels

### Instances

已连接的客户端和节点发来的“存在信标”（即心跳或状态信号）。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/5968996e-ce9e-4eb2-8496-1c1871b31c1b.png)

列出了当前活跃连接的实例及其详细信息。

### Sessions

用于查看活动会话，并可以针对每个会话调整默认设置。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/5d3f6f58-10de-43bf-9a57-fd23622a04be.png)

### Cron Jobs

用于管理和创建定时任务![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/e8235a1d-db23-4fe3-8787-6002bbe9817e.png?x-oss-process=image/crop,x_0,y_0,w_2218,h_1261/ignore-error,1)

在右侧可以根据需求，自定义定时任务的名称、描述、定时时间等。

### Skills

管理skill及其配置，openclaw默认有五十个skill

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/ed324778-d5c9-4e76-b60b-73142f0aa4cf.png)

### Config

配置文件，点击下侧Raw可以查看openclaw配置信息，修改容易导致无法正常启动openclaw，不建议修改。

配置文件本地位置："~\.openclaw\openclaw.json"    

# 设置后台运行OpenClaw

为了避免关掉服务器远程终端（OrcaTerm）之后就无法与bot对话，可以参考以下教程实现让OpenClaw保持在后台持续运行。

首先在远程终端中依次向命令行内粘贴并运行以下命令：

loginctl enable-linger $(whoami) && export XDG\_RUNTIME\_DIR=/run/user/$(id -u)

这一步运行完之后不会有任何返回，这是正常的，继续往下，运行下一步的指令

openclaw daemon install

运行完成之后的效果如下：

![d4e1defe53194931db398576cfea7fc5.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/edd7ce64-b9d1-4e86-9b9f-9e8945fcd584.png)

接着：

openclaw daemon start

![f84c4d731aaa13fa00d6354ea8d2e6a7.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/933788aa-b754-48e9-9a2d-da33a9717f45.png)

最后：

openclaw daemon status

如果运行完这个脚本出现如下效果，则说明配置已经成功：

![062b0ae46338a7f22615b9b53ddd0ada.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Q35O851XeaJrJl9V/img/e38d10e9-985d-4c03-a355-fea1e17a184b.png)

之后就可以实现在关必服务器命令行页面情况下与OpenClaw交流。