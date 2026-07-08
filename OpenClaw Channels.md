# OpenClaw Channels

# 概述

## 定义

**Channels** 是 OpenClaw 的**消息通道层**，负责将 AI 代理与外部消息平台连接，使用户能够通过日常使用的聊天应用与 OpenClaw 交互

## 核心定位

"OpenClaw 的设计让用户通过自己熟悉的界面指挥 AI，而不用打开额外软件" 

# 配置详解

##  配置文件位置

渠道配置存储于 `~/.openclaw/openclaw.json` 的 `channels` 节点 ：

```json
{
  "channels": {
    "telegram": { ... },
    "discord": { ... },
    "imessage": { ... },
    // 其他渠道
  }
}
```

## 通用配置结构

```json
{
  "channels": {
    "<channelName>": {
      "enabled": true,           // 是否启用
      "accounts": {              // 多账号支持（可选）
        "<accountId>": {
          "name": "Display Name",
          // 渠道特定凭证
        }
      }
    }
  }
}
```

# channels安装

## 钉钉

参考文档：[https://open.dingtalk.com/document/dingstart/build-dingtalk-ai-employees](https://open.dingtalk.com/document/dingstart/build-dingtalk-ai-employees)

### 创建钉钉应用

本示例已企业内部应用为例，如需创建第三方企业应用，可根据实际场景进行创建。

1.  登录[开发者后台](https://open-dev.dingtalk.com/?hash=%23%2F#/)。
    
2.  在开发者后台，点击**应用开发**，并点击**创建应用**。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/550fe492-b2af-42df-b3e1-fed7c086dce7.png)
    
3.  在右侧展示应用创建页，根据内容填写应用的基本信息（包括应用名称和应用描述），最后单击**保存**即可。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/eee9af81-aebf-4a07-80a9-fc9a0b6de322.png)
    
    创建成功后，在应用列表会显示已创建的应用，如下图所示：
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/43f9139a-81bc-42b4-b82b-7bcad1fc1d50.png)
    
4.  在应用详情页中的**凭证与基础信息**模块内，获取应用的Client ID和Client Secret。
    

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/315cce73-c251-4ec7-b6d8-4a139f876deb.png)

### 创建钉钉机器人

1.  选择目标应用，进入目标详情页。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/2db6991a-31d2-4c09-b404-78f817aa67de.png)
    
2.  在左侧菜单中选中**添加应用能力**，并添加**机器人**能力。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/985854ed-031d-4256-a47d-a3cbbdd7ef5b.png)
    
3.  在配置页面开启机器人配置功能，并填写机器人名称等必填项，最后单击**发布**即可。
    

说明

在配置机器人信息时，默认消息接收模式为Stream模式。

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/7c72fd14-f4cb-47d7-a5d0-fbaad8deb0f2.png)

### 发布钉钉应用

1.  选择目标应用，进入目标详情页。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/6e072f1c-8c4b-42a9-996f-300639f4c70b.png)
    
2.  在**权限管理**中依次添加`Card.Streaming.Write`、`Card.Instance.Write`、`qyapi_robot_sendmsg`三个权限点。
    
    **重要**
    
    应用正式发布前，请确保已经添加了`Card.Streaming.Write`、`Card.Instance.Write`和`qyapi_robot_sendmsg`三个权限点，如果未添加请按下方图示中的步骤进行添加。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/c7f51c06-af5a-4421-a951-aaa36f7a6f24.png)
    
3.  在左侧菜单中选中**版本管理与发布**，并点击**创建新版本**。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/42fab2c9-9bf3-4dd4-93f4-a756798cf1cd.png)
    
4.  在版本详情中，填写**应用版本号**和**版本描述**，并选择应用的可用范围，最后单击**保存**即可。
    

**说明**

在选择应用可用范围时，请根据业务实际需求选择可见范围，若选择全部员工，则当应用发布后，当前企业下所有的员工都可见。

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/251089ed-091b-48de-a0c9-fcf1e30088f1.png)

### 配置AI 卡片

应用发布成功后，可以通过创建卡片模板，让钉钉机器人通过卡片消息支持流式返回结果，从而获得更优的消息输出体验。

1.  访问钉钉[卡片平台](https://open-dev.dingtalk.com/fe/card)。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/a3b0ac59-0a8d-41a5-b646-4f51d3f7fb93.png)
    
2.  在模板列表中，点击新建模板，如下图所示：
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/11a03108-4ff4-44a5-bfda-3edab5cb1e74.png)
    
3.  在创建模板输入框，填入模板信息，单击**创建**。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/f5d78dd5-9953-4c3d-9961-5903f8b3837f.png)
    
    1.  **模板名称**：输入模板的名称。
        
    2.  **卡片类型**：选择**消息卡片**类型。
        
    3.  **卡片模板场景**：选择AI 卡片。
        
    4.  **关联应用**：绑定刚创建且已经发布的钉钉应用。
        
4.  在模拟编辑页面，不要使用预设模板，不需要进行任何额外操作，直接**保存**并**发布**模板，最后点击返回模板列表页面。
    

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/2054bc99-4f6c-4634-9b7e-83f3be7e8e0f.png)

### OpenClaw和钉钉机器人打通

### 安装钉钉插件

首先安装钉钉官方插件，输入以下命令直接运行 OpenClaw 插件安装命令，OpenClaw 会自动处理下载、安装依赖和注册。

**说明**

时间有可能比较久，请耐心等待即可。

1

效果如下图所示：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/f52d8699-7392-44f8-88b2-035cf651912f.png)

### 在 OpenClaw 中添加钉钉配置

#### 方式一：在 `**~/.openclaw/openclaw.json**` 中添加配置

完成上方步骤后，你需要在 `~/.openclaw/openclaw.json` 文件中添加`channels/dingtalk-connector`、`gateway/auth` 和 `gateway/http/endpoints`3 个配置项属性：

_**说明**_

_下方已省略其他配置项，只提供了核心配置项及需要配置钉钉的相关属性内容_。

执行 `vim ~/.openclaw/openclaw.json`进入文件编辑：

```json
{
  "channels": {
    "dingtalk-connector": {
      "clientId": "钉钉应用的Client Secret",       // 必选：填入上方的 钉钉 Client ID
      "clientSecret": "钉钉应用的Client Secret", // 必选：填入上方的 Client Secret
      "gatewayToken": "Gateway 认证 token",  // 必选：Gateway 认证 token, openclaw.json配置中 gateway.auth.token 的值 
      "gatewayPassword": "",              // 可选：Gateway 认证 password（与 token 二选一）
      "sessionTimeout": 1800000           // 可选：会话超时(ms)，默认 30 分钟
    }
  },
  "gateway": { // gateway通常是已有的节点，配置时注意把http部分追加到已有节点下
    "auth": {
      "mode": "token",
      "token": "Gateway 认证 token" // 必选：一般是安装时默认就有
    },
    "http": {
      "endpoints": {
        "chatCompletions": {
          "enabled": true // 必选
        }
      }
    }
  }
}
```

#### 方式二：本地AI工具自动配置

通过本地的AI工具（本示例以Qoder IDE为例），帮助完成配置。在Qoder IDE中输入下方文本内容：

_我现在想使用openclaw对接钉钉，请按照我下方的json配置和注释，在我的~/.openclaw/openclaw.json 中添加下方“channels/dingtalk-connector、gateway/auth 和 gateway/http/endpoints”3 个配置属性，不要改动其他属性。并最后帮我展示整个openclaw.json文件，让我可以人工修改查验相关内容。相关json配置和注释如下：_`_... ... 这是一处 json 数据占位。需要提前修改方式一中的 json 配置信息，修改clientId和clientSecret后，复制放到这里 ... ..._`_。_

案例如下图所示：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/d301209f-45a9-4120-babe-48e3902e5d3f.png)

工具执行效果如下：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/152734bf-69b2-4879-9ac2-b7d1a4674079.png)

#### 重启 Gateway

执行命令：openclaw gateway restart

重启需等待一段时间，直至出现“Restarted LaunchAgent: gui/502/ai.openclaw.gateway”提示，如下图所示：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/f4acb44d-c1b1-41ba-b252-6b09b968f07f.png)

### 使用钉钉机器人

#### 场景一：群聊中使用机器人

1.  打开钉钉客户端，进入任意群聊。
    
    *   如果是已有群聊，需要确保群归属组织与创建机器人时的组织相同。
        
    *   创建新的群聊，请确保创建时候选择的归属组织与创建机器人时的组织相同。
        
2.  单击群设置（右上角），进入群设置，然后选择**机器人**。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/dc94c0ee-5f6c-4850-85f1-36a48251b90e.png)
    
3.  在机器人管理模块下，选择**添加机器人**。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/9f6b8656-1016-4e72-97f6-e65c0f646268.png)
    
4.  在添加机器人界面，通过搜索已经创建并发布的机器人，点击机器人进行添加即可。
    
    **说明**
    
    请确保需要添加的机器人已经发布，且已经完成了本文步骤四：应用部署步骤。搜索机器人时只能搜索已经发布的机器人。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/9225caa4-244f-4f62-81ae-5c780f56cd16.png)
    
5.  机器人添加成功后，通过@机器人，实现自动回复。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/fa7027a3-5350-4895-b625-3feec430ecff.png)
    
6.  至此，恭喜您已经完成了基于 OpenClaw 构建钉钉AI 员工的所有操作。
    

#### 场景二：单聊中使用机器人

1.  在顶部搜索框中搜索已创建机器人名称直接使用。
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/e0a8809e-13ef-47f9-9192-e7b5e928206f.png)
    
2.  通过发送消息，实现机器人单聊回复，如下图所示：
    
    ![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/e75e8d77-bdfb-4500-b433-88aff7337798.png)
    
3.  至此，恭喜您已经完成了基于 OpenClaw 构建钉钉AI 员工的所有操作。
    

### 常见问题

#### 钉钉机器人配置后无法收到消息怎么办？

请检查以下几点：

1.  确认钉钉插件已正确安装（`openclaw plugins install @dingtalk-real-ai/dingtalk-connector`）。
    
2.  检查 Client ID 和 Client Secret 配置是否正确。
    
3.  确认已申请 `Card.Streaming.Write`、`Card.Instance.Write`和`qyapi_robot_sendmsg`权限。
    
4.  检查机器人消息接收地址是否正确配置。
    
5.  确保服务器 18789 端口对外开放。
    
6.  确保应用版本已发布。
    

#### 群添加机器人时，找不到创建的机器人

原因可能是：

1.  该群聊的归属组织与创建机器人时的组织不同。请选择或重新创建一个正确的群聊。
    
2.  群聊归属组织正确，但不是内部群，需转换为内部群。
    

## 企业微信

### 前提

在您正式开始为OpenClaw（Clawdbot）配置企业微信前，请依次检查如下事项是否准备完成：

*   是否已经准备好了一个拥有管理员权限的企业微信企业。如尚未拥有满足条件的企业，可以参考[创建&注册企业](https://cloud.tencent.com/developer/tools/blog-entry?target=https%3A%2F%2Fopen.work.weixin.qq.com%2Fwwopen%2Fmanual%2Fdetail%3Ft%3Dregister&objectId=2625147&objectType=1&contentType=rich)来创建一个新企业，以此来体验OpenClaw 的能力。
    
*   如果您的企业微信已经进行了企业认证，那么在后续配置URL时，必须要配置已经完成备案且备案主体和认证企业一致的域名。
    
*   如果您的企业微信尚未进行企业认证，那么可以在后续配置URL时，可先使用由Lighthouse公网IP地址组成的链接来进行测试。
    

### 接入企业微信

#### 新建一个企业微信机器人

前往[企业微信官网](https://cloud.tencent.com/developer/tools/blog-entry?target=https%3A%2F%2Fwork.weixin.qq.com%2F&objectId=2625147&objectType=1&contentType=rich)，使用有企业管理员权限的账号登录。

![63943104b22c61f90bd9d723489c1bdd.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/9e18803c-b430-49b0-a049-ec95241c5d70.png)

在企业微信管理后台左侧导航依次找到并进入**安全与管理 > 管理工具**，并且在页面内点击**创建机器人**。

![40e18a25b7085823d4b1fce250deed1f.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/41aea26b-2461-4601-9fe7-62491bffe6fe.png)

滑到页面最底端，点击**API模式创建**按钮。![27b2bd2af5428c069203c92df9db8ba6.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/45398411-9136-4d26-ba4f-c7622939bc51.png)

在切换后的页面，依次填写名称、简介、可见范围、**URL**，并且点击**随机获取**按钮生成**Token**和**Encoding-AESKey**（这是企业微信与OpenClaw进行加密通信的密钥）。注意此处先不用点击创建按钮。

在企业微信机器人的URL处填入：http://公网IP:18789/wecom 

#### 配置openclaw

在channel中选择wecom

继续选择Modify settings

输入刚刚保存的**Token**和**Encoding-AESKey**即可

现在可以回到企业微信管理后台创建机器人。

#### 使用企微机器人

创建成功后，在接下来的页面中找到企业微信机器人的二维码，用手机扫码后添加。

![69e5278bcc0bd4fa7a93749dffc7acd7.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/e4bde8dd-d243-42f3-a1cd-f5268b3dcb28.png)

添加完成后，无需配对即可在聊天窗中与机器人进行对话。

![d97f9564467d66227ad19852c505423b.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/f3fe2b9f-9ef6-4361-808c-e15591c8e6a0.png)

### 支持的消息类型

目前仅支持接受、发送文本消息。

### 连接到微信

####  OpenClaw配置成公网

打开OpenClaw.json文件，需要修改如下几个选项

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/51a5c761-2317-4068-a08f-de590078adea.png)

bind从loopback改成lan, 这样就从127.0.0.1变成使用公网IP。

增加controlUi选项，其中allowedOrigins配置你的公网IP。

allowInsecureAuth和dangerouslyDisableDeviceAuth设置为True, 这2个参数的意义是用HTTP的方式也能访问，不需要HTTPS。如果配置HTTPS的话，还的配置安全证书，比较麻烦

配置完成后执行：openclaw gateway restart 重启生效

通过公网地址打开网页，状态显示Connected，就表示公网gateway地址是通的了。

#### 安装微信插件

openclaw的官方插件库中有一个微信插件，运行命令安装：

openclaw plugins install @openclaw-china/wecom-app

#### 接入微信

首先进入企业微信后台，点击应用管理->自建应用

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/6aee64d2-68a5-403d-a9d1-e5456bf65d91.png)

创建完成后，有2个值需要保存下来。分别是AgentID和Secret

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/8dda9eda-6cc1-4753-8466-80bbd65e5b4d.png)

点击查看，系统会发送一条消息到企业微信查看

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/cbcbbda5-4597-4c8f-8fc2-b5c362711db5.png)

这里先把Secret和AgentID保存下来

然后，在应用的接受消息中，点击API接受

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/45366159-4acb-4d03-aea4-e8e2ba886351.png)

其中需要填到API回调URL。格式就是公网IP:端口/wecom/app

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/c0a76030-791a-4bd2-98f0-cdc1e6343776.png)

这里先暂时不配置，先点击下面的随机获取，得到token和ASEKey。先保存下来，后面会用到

最后，在公众号后台找到"我的企业"，找到企业ID。保存下来，后面配置需要

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/187f7bf3-d13a-47ae-b67b-fa98086ae603.png)

然后打开openclaw.json文件，在channel中配置wecom-app

按照如下格式配置，把前面获取的token，key, 企业ID,agentid分别填入

```markdown
    "wecom-app":    {
    "enabled":true, 
    "webhookPath":"/wecom-app",
    "token":"", 
    "encodingAESKey":"",
    "corpId":"",
    "corpSecret":"",
    "agentId":""    
    }，
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/6864381c-346a-4592-a58d-37fea671b096.png)

配置完成后，继续执行openclaw gateway restart命令重启。

没有报错的话，回到企业微信后台，在URL中填入回调地址，地址格式 公网IP:端口/wecom/app

比如你的公网IP是1.1.1.1。 那么这里就填入http://1.1.1.1:18789/wecom/app

配置完成后，点击保存。没有任何报错的话，就说明API通道OK了

找到微信插件，上传logo，然后扫提供的二维码

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/2460c1e4-cff1-4e22-807b-1d4a993a79f6.png)

然后微信中就能找到这个应用了，你就可以在微信中和它对话指挥OpenClaw了

## QQ

### 前置准备工作

在正式开始为OpenClaw（Clawdbot）配置接入QQ机器人之前，请依次检查如下事项是否准备完成：

*   您已经拥有一个完成实名认证的腾讯QQ账号。
    

### 接入QQ

前往腾讯[QQ开放平台](https://q.qq.com/#/)官网，目前官网已推出龙虾专用入口

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/4d236e00-3db6-46cc-8983-55c393dcb1a9.png)

点击下方去使用后，点击创建机器人，根据OpenClaw原生接入流程操作

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/7700eccc-5a08-4c42-9884-2ad848958a28.png)

在操作完成后，直接扫码聊天即可

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/5c082a70-914d-4d2b-95e1-05a977f87483.png)

### 支持的消息类型

支持文字、markdown、图片、文件、语音（mp3）等多媒体消息收发。

## 飞书

### 插件与添加飞书

若openclaw未更新到最新版，可能在channels选择中没有飞书选项，此时需要下载插件

```json
#安装 Feishu 插件：
openclaw plugins install @openclaw/feishu

#本地 checkout（在 git 仓库内运行）：
openclaw plugins install ./extensions/feishu
```

如果您已经完成了初始安装，可以用以下命令添加飞书渠道：

openclaw channels add

然后根据交互式提示选择 Feishu，输入 App ID 和 App Secret 即可。

### 创建飞书应用

#### 打开飞书开放平台

问 [**飞书开放平台**](https://open.feishu.cn/app)，使用飞书账号登录。

Lark（国际版）请使用 [https://open.larksuite.com/app，并在配置中设置](https://open.larksuite.com/app%EF%BC%8C%E5%B9%B6%E5%9C%A8%E9%85%8D%E7%BD%AE%E4%B8%AD%E8%AE%BE%E7%BD%AE)`domain: "lark"`。

#### 创建应用

1.  点击 创建企业自建应用
    
2.  填写应用名称和描述
    
3.  选择应用图标
    

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/d123545d-910d-4919-8c9f-8003aa95cb78.png)

### 获取应用凭证

在应用的 **凭证与基础信息** 页面，复制：

*   **App ID**（格式如 `cli_xxx`）
    
*   **App Secret**
    

**重要**：请妥善保管 App Secret，不要分享给他人。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/27d08e27-4362-4148-a795-4e5761ca0ed7.png)

### 配置 OpenClaw

在openclaw onboard的channels选择中选择feishu，根据提示输入

*   **App ID**
    
*   **App Secret**
    

或者通过环境变量配置：

```json
export FEISHU_APP_ID="cli_xxx"
export FEISHU_APP_SECRET="xxx"
```

### 配置应用权限

在 **权限管理** 页面，点击 **批量导入** 按钮，粘贴以下 JSON 配置一键导入所需权限：

```json
{
  "scopes": {
    "tenant": [
      "aily:file:read",
      "aily:file:write",
      "application:application.app_message_stats.overview:readonly",
      "application:application:self_manage",
      "application:bot.menu:write",
      "cardkit:card:write",
      "contact:user.employee_id:readonly",
      "corehr:file:download",
      "docs:document.content:read",
      "event:ip_list",
      "im:chat",
      "im:chat.access_event.bot_p2p_chat:read",
      "im:chat.members:bot_access",
      "im:message",
      "im:message.group_at_msg:readonly",
      "im:message.group_msg",
      "im:message.p2p_msg:readonly",
      "im:message:readonly",
      "im:message:send_as_bot",
      "im:resource",
      "sheets:spreadsheet",
      "wiki:wiki:readonly"
    ],
    "user": ["aily:file:read", "aily:file:write", "im:chat.access_event.bot_p2p_chat:read"]
  }
}
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/1f269dff-6bf8-46ab-9863-99ba27386530.png)

### 启用机器人能力

在 **应用能力** > **机器人** 页面：

1.  开启机器人能力
    
2.  配置机器人名称
    

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/0b764baf-4ac5-46dd-910f-51f0942fdf23.png)

### 配置事件订阅

**重要提醒**：在配置事件订阅前，请务必确保已完成以下步骤：

1.  运行 `openclaw channels add` 添加了 Feishu 渠道
    
2.  网关处于启动状态（可通过 `openclaw gateway status` 检查状态）
    

在 **事件订阅** 页面：

1.  选择 **使用长连接接收事件**（WebSocket 模式）  [激活长连接](https://ccnsf953l8ul.feishu.cn/wiki/LZn7wE9HXiqMvnkmqL1chIZ1nBe)
    
2.  添加事件：`im.message.receive_v1`（接收消息）
    

**注意**：如果网关未启动或渠道未添加，长连接设置将保存失败。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/b802e84c-646b-4955-86f3-d59369998f3e.png)

### 发布应用

1.  在 **版本管理与发布** 页面创建版本
    
2.  提交审核并发布
    
3.  等待管理员审批（企业自建应用通常自动通过）
    

### 启动并测试

1.  启动网关：
    
    openclaw gateway
    
2.  发送测试消息
    
3.  配对授权
    

默认情况下，机器人会回复一个 **配对码**。您需要批准此代码：

openclaw pairing approve feishu <配对码>

![9378f5952826398d1890612dd1d1536a.jpeg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/5a4cd2d9-7635-4df5-8f2d-cc9433d1a705.jpeg?x-oss-process=image/auto-orient,1/ignore-error,1)

批准后即可正常对话。

### 访问控制

私聊访问：

*   **默认**：`dmPolicy: "pairing"`，陌生用户会收到配对码
    
*   **批准配对**：
    

```json
openclaw pairing list feishu      # 查看待审批列表
openclaw pairing approve feishu <CODE>  # 批准
```

**白名单模式**：通过 `channels.feishu.allowFrom` 配置允许的用户 Open ID

群组访问：

 **群组策略**（`channels.feishu.groupPolicy`）：

*   `"open"` = 允许群组中所有人（默认）
    
*   `"allowlist"` = 仅允许 `groupAllowFrom` 中的用户
    
*   `"disabled"` = 禁用群组消息
    

**2. @提及要求**（`channels.feishu.groups.<chat_id>.requireMention`）：

*   `true` = 需要 @机器人才响应（默认）
    
*   `false` = 无需 @也响应
    

### 获取群组/用户 ID

**获取群组 ID（chat\_id）：**

群组 ID 格式为 `oc_xxx`，可以通过以下方式获取：**方法一**（推荐）：

1.  启动网关并在群组中 @机器人发消息
    
2.  运行 `openclaw logs --follow` 查看日志中的 `chat_id`
    

**方法二**： 使用飞书 API 调试工具获取机器人所在群组列表。

**获取用户 ID（open\_id）：**

用户 ID 格式为 `ou_xxx`，可以通过以下方式获取：**方法一**（推荐）：

1.  启动网关并给机器人发消息
    
2.  运行 `openclaw logs --follow` 查看日志中的 `open_id`
    

**方法二**： 查看配对请求列表，其中包含用户的 Open ID：

openclaw pairing list feishu

### 支持的消息类型

文本消息、图片、文件、视频等。

### 飞书更多内容查看官方文档：

[https://docs.openclaw.ai/zh-CN/channels/feishu](https://docs.openclaw.ai/zh-CN/channels/feishu)

[https://docs.openclaw.ai/channels/feishu](https://docs.openclaw.ai/channels/feishu)

## Telegram

### 创建机器人

在telegram中搜索BotFather，向其发送/newbot，随后按照提示输入机器人的名字和账户，随后BotFather会创建一个机器人，复制下Http API

![4eb652ba57ef353d7276f9fff5c14b42.jpeg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/9966ee5e-63e5-4836-9b04-0286c77c32ac.jpeg)

### 添加机器人到openclaw

在openclaw onboard中的channels中选择telegram，随后按照提示输入上一步中获得的API

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/afc950dd-853b-43f6-a91c-72dd4ffbaa58.png)

正常完成剩余选项

### 修改openclaw.json配置（可选）

在国内可能会无法连接到 Telegram 服务器，因此需要在~/.openclaw/openclaw.json中修改channels配置

```markdown
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "你的Token",
      "proxy": "http://127.0.0.1:7890",
      // 其他配置...
    }
  }
}
```

保存

### 配对openclaw与telegram机器人

回到telegram，找到刚创建的机器人，点击下方的“start”或发送/start

![c2bc0feca3c8b8da1c0e113318222830.jpeg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/f2666b35-e5d3-4487-be89-064275a08ab2.jpeg)

根据提示在命令行发送 openclaw pairing approve telegram <Pairing code>即可

成功后即可正常在telegram与openclaw发送消息![fed7f23d809bc247f09e1558884b9113.jpeg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/6aad815b-f3e9-4a14-b418-a556c65b8df2.jpeg)

## 腾讯云服务器快速添加channels

在腾讯云服务器后台，应用管理处

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/1d67f60f-39df-4331-9588-52b2b0462ef9.png)

点击中间的“通道配置”

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/41a8f5a7-0607-4a92-a209-a9aadada706d.png)

点击新增通道，按照提示输入各渠道所需的ID和Secret即可。

## 多channel管理

在openclaw 安装与初始化使用文档中，我们在本地远程连接了服务器openclaw，此时打开浏览器控制页。点击左侧channels

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/f9fbddfd-eb17-4ab6-a039-636d8851d356.png)

此处可以直接管理配置好的channels，同样，也可以在该页面处配置Client ID、Client Secret等信息添加、修改钉钉机器人

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/3b0698ea-6e9f-46d2-a225-cf933fa33c13.png)

# 存储与会话管理

##  会话存储位置

```json
~/.openclaw/
└── agents/
    └── <agentId>/
        └── sessions/
            ├── sessions.json          # 会话索引
            └── <session-id>.jsonl     # 会话转录
```

## WebChat 

WebChat 附加到**选定的代理**，并默认使用该代理的主会话。因此 WebChat 可以查看该代理在所有渠道中的跨渠道上下文。（图片右上角）

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3BMqYybYG3QwAqwZ/img/3f66deb3-c054-4f27-a0ef-2805d75c9bcd.png)

# 故障排查

## 常用诊断命令

```json
# 查看渠道状态
openclaw channels status

# 查看特定渠道日志
openclaw channels logs --channel telegram

# 重新配对渠道
openclaw pairing approve <channel> <CODE>

# 测试渠道连接
openclaw doctor
```