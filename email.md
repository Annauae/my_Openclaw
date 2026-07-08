# email

## 介绍：

它通过 IMAP 协议接收和管理邮件，通过 SMTP 协议发送邮件。

| 常见邮箱 | SMTP 服务器 | 端口 |
| --- | --- | --- |
| Gmail | smtp.gmail.com | 587 |
| QQ邮箱 | smtp.qq.com | 587 |
| 163邮箱 | smtp.163.com | 587 |
| 126邮箱 | smtp.126.com | 587 |
| Outlook | smtp.office365.com | 587 |
| Yahoo | smtp.mail.yahoo.com | 587 |
| iCloud | smtp.mail.me.com | 587 |

需要配置：开启 IMAP/SMTP 、应用专用密码

## 使用：

技能创建：详见

[《Skill Creator》](Skill Creator.md)

另可下载文件保存到~/.openclaw/workspace/skills/

### 功能测试

#### 发送邮件：

用户提出需求：“_我需要你使用此技能管理的邮箱向__xxxxx__@xx.com发送一封邮件，主题和内容随意”_

结果：在我的QQ邮箱成功收到相关邮件。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/82ec9944-9f52-47f9-91ba-18af57fbaf80.png)

执行过程：

附件：《email发送测试.mp4》（见原钉钉文档，未包含在本仓库）

#### 读取未读邮件

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/ad909dfd-34de-4b66-b33b-442a34db6e64.png)

过程与上文类似，均为读取并执行技能目录下的py文件。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/2957e315-056c-464f-96f2-062ec3d8d4d0.png)

#### 完整案例

附件：《email技能案例.mp4》（见原钉钉文档，未包含在本仓库）

### 场景测试：

查询电话接通率，并且发送至邮箱

#### 发送内容：

会话：“我想查询昨天手机端的电话接通率，把结果作为附件发送到我的邮箱”

openclaw阅读技能查询接通率，并使用email技能发送到邮箱，过程如下：

附件：《email场景.mp4》（见原钉钉文档，未包含在本仓库）

#### 执行结果：成功收到邮件：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/WgZOZA8576ojrqLX/img/de6eafd8-ff85-4c71-8903-8928614d4968.png)

附件文档为3月2日手机端的电话接通率，共852条数据

附件：《mobile\_call\_rate\_2026-03-02.xlsx》（见原钉钉文档，未包含在本仓库）

## 文件分析：

```plaintext
~/.openclaw/workspace/skills/email/
├── SKILL.md              # 主技能文档 (2KB)
│
├── scripts/
│   └── gmail_manager.py  # Gmail 管理器 (11KB)
│
└── references/           # 参考资料（空）
```

#### skill.md：

```markdown
---
name: email
description: 邮箱管理技能。支持连接Gmail、查看文件夹、列出邮件、搜索邮件、读取邮件内容、发送邮件等操作。使用IMAP/SMTP协议，需要Gmail应用专用密码。
---

# Email Manager

使用IMAP/SMTP协议管理邮箱的Python脚本。

## 账号配置

- 邮箱: （需询问用户配置）
- 应用密钥: （需询问用户配置）

## 使用方法

### 连接测试

```bash
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py
```

### 命令行操作

```bash
# 列出所有文件夹
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py list

# 查看未读邮件数量
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py unread

# 列出最近邮件 (默认10封)
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py recent
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py recent 20

# 搜索邮件
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py search "关键词"

# 读取邮件内容
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py read <邮件ID>

# 发送邮件
python3 ~/.openclaw/workspace/skills/email/scripts/gmail_manager.py send <收件人> <主题> <正文>
```

## 功能列表

- ✅ 连接Gmail
- ✅ 列出文件夹
- ✅ 查看未读数量
- ✅ 列出最近邮件
- ✅ 搜索邮件
- ✅ 读取邮件内容
- ✅ 发送邮件
- ✅ 标记已读/未读
- ✅ 删除邮件

## 在AI对话中使用

你可以直接告诉我你想做什么，例如：
- "查看收件箱有多少未读邮件"
- "列出最近5封邮件"
- "搜索包含'账单'的邮件"
- "查看某封邮件的内容"
- "发送邮件到 xxx@xx.com"

```

其中使用时需要在skill.md的第12、13行配置邮箱及应用密码，或直接在会话中向openclaw提供。

#### gmail\_manager.py

```python
#!/usr/bin/env python3
"""
Gmail Manager - 使用IMAP/SMTP管理Gmail邮箱
需要先在Gmail中启用IMAP并生成应用专用密码
"""

import imaplib
import smtplib
import email
from email.header import decode_header
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
import os
from datetime import datetime, timedelta

# 配置 (可以从环境变量或配置文件读取)
EMAIL = os.environ.get('GMAIL_EMAIL', '')
PASSWORD = os.environ.get('GMAIL_APP_PASSWORD', '')
IMAP_SERVER = 'imap.gmail.com'
SMTP_SERVER = 'smtp.gmail.com'
SMTP_PORT = 587

def connect():
    """连接到Gmail IMAP服务器"""
    try:
        mail = imaplib.IMAP4_SSL(IMAP_SERVER)
        mail.login(EMAIL, PASSWORD)
        print(f"✓ 已连接到 {EMAIL}")
        return mail
    except Exception as e:
        print(f"✗ 连接失败: {e}")
        return None

def list_folders(mail):
    """列出所有文件夹"""
    status, folders = mail.list()
    if status == 'OK':
        print("\n📁 文件夹列表:")
        for folder in folders:
            print(f"  - {folder.decode()}")
    return folders

def get_unread_count(mail, folder='INBOX'):
    """获取未读邮件数量"""
    try:
        status, _ = mail.select(folder)
        if status == 'OK':
            # 搜索未读邮件
            status, messages = mail.search(None, 'UNSEEN')
            if status == 'OK':
                unread_count = len(messages[0].split())
                print(f"📬 {folder} 未读邮件: {unread_count}")
                return unread_count
    except Exception as e:
        print(f"✗ 获取未读失败: {e}")
    return 0

def list_recent_emails(mail, folder='INBOX', limit=10):
    """列出最近的邮件"""
    try:
        status, _ = mail.select(folder)
        if status != 'OK':
            print(f"✗ 无法打开文件夹: {folder}")
            return []
        
        # 获取最近的邮件 (倒序)
        status, messages = mail.search(None, 'ALL')
        if status != 'OK':
            print("✗ 无法搜索邮件")
            return []
        
        message_ids = messages[0].split()
        recent_ids = message_ids[-limit:] if len(message_ids) > limit else message_ids
        
        emails = []
        print(f"\n📧 最近 {limit} 封邮件:")
        for msg_id in reversed(recent_ids):
            status, msg_data = mail.fetch(msg_id, '(FLAGS BODY.PEEK[HEADER.FIELDS (FROM SUBJECT DATE)])')
            if status == 'OK':
                msg = email.message_from_bytes(msg_data[0][1])
                
                # 解码发件人
                from_header = msg.get('From', '')
                subject = msg.get('Subject', '')
                date = msg.get('Date', '')
                
                # 解码主题
                if subject:
                    decoded = decode_header(subject)
                    subject = decoded[0][0] if decoded[0][1] is None else decoded[0][0].decode(decoded[0][1])
                
                print(f"  [{date[:25]}] {from_header[:40]}")
                print(f"    主题: {subject[:60]}...")
                emails.append({'id': msg_id, 'from': from_header, 'subject': subject, 'date': date})
        
        return emails
    except Exception as e:
        print(f"✗ 列出邮件失败: {e}")
        return []

def search_emails(mail, query, folder='INBOX', limit=20):
    """搜索邮件"""
    try:
        status, _ = mail.select(folder)
        if status != 'OK':
            print(f"✗ 无法打开文件夹: {folder}")
            return []
        
        # 使用Gmail搜索语法
        status, messages = mail.search(None, f'(TEXT "{query}")')
        if status != 'OK':
            print(f"✗ 搜索失败")
            return []
        
        message_ids = messages[0].split()
        search_ids = message_ids[-limit:] if len(message_ids) > limit else message_ids
        
        if not search_ids:
            print(f"未找到包含 '{query}' 的邮件")
            return []
        
        print(f"\n🔍 搜索 '{query}' (找到 {len(message_ids)} 封, 显示前 {len(search_ids)} 封):")
        emails = []
        for msg_id in reversed(search_ids):
            status, msg_data = mail.fetch(msg_id, '(FLAGS BODY.PEEK[HEADER.FIELDS (FROM SUBJECT DATE)])')
            if status == 'OK':
                msg = email.message_from_bytes(msg_data[0][1])
                
                from_header = msg.get('From', '')
                subject = msg.get('Subject', '')
                date = msg.get('Date', '')
                
                if subject:
                    decoded = decode_header(subject)
                    subject = decoded[0][0] if decoded[0][1] is None else decoded[0][0].decode(decoded[0][1])
                
                print(f"  [{date[:25]}] {from_header[:40]}")
                print(f"    主题: {subject[:60]}")
                emails.append({'id': msg_id, 'from': from_header, 'subject': subject, 'date': date})
        
        return emails
    except Exception as e:
        print(f"✗ 搜索失败: {e}")
        return []

def get_email_content(mail, msg_id, folder='INBOX'):
    """获取邮件详细内容"""
    try:
        status, _ = mail.select(folder)
        if status != 'OK':
            return None
        
        status, msg_data = mail.fetch(msg_id, '(BODY[])')
        if status != 'OK':
            return None
        
        msg = email.message_from_bytes(msg_data[0][1])
        
        # 提取内容
        content = {
            'from': msg.get('From', ''),
            'to': msg.get('To', ''),
            'subject': msg.get('Subject', ''),
            'date': msg.get('Date', ''),
            'body': '',
            'html': ''
        }
        
        # 解码主题
        if content['subject']:
            decoded = decode_header(content['subject'])
            content['subject'] = decoded[0][0] if decoded[0][1] is None else decoded[0][0].decode(decoded[0][1])
        
        # 提取正文
        if msg.is_multipart():
            for part in msg.walk():
                content_type = part.get_content_type()
                if content_type == 'text/plain' and not content['body']:
                    content['body'] = part.get_payload(decode=True).decode('utf-8', errors='ignore')
                elif content_type == 'text/html' and not content['html']:
                    content['html'] = part.get_payload(decode=True).decode('utf-8', errors='ignore')
        else:
            content['body'] = msg.get_payload(decode=True).decode('utf-8', errors='ignore')
        
        # 标记为已读
        mail.store(msg_id, '+FLAGS', '\Seen')
        
        return content
    except Exception as e:
        print(f"✗ 获取邮件内容失败: {e}")
        return None

def mark_as_unread(mail, msg_id, folder='INBOX'):
    """标记邮件为未读"""
    try:
        status, _ = mail.select(folder)
        if status == 'OK':
            mail.store(msg_id, '-FLAGS', '\Seen')
            print("✓ 已标记为未读")
            return True
    except Exception as e:
        print(f"✗ 标记失败: {e}")
    return False

def delete_email(mail, msg_id, folder='INBOX'):
    """删除邮件 (移到废纸篓)"""
    try:
        status, _ = mail.select(folder)
        if status == 'OK':
            mail.store(msg_id, '+FLAGS', '\Deleted')
            mail.expunge()
            print("✓ 已删除邮件")
            return True
    except Exception as e:
        print(f"✗ 删除失败: {e}")
    return False

def send_email(to_email, subject, body, html_body=None):
    """发送邮件"""
    try:
        print(f"📤 正在发送邮件到 {to_email}...")
        
        # 创建邮件
        msg = MIMEMultipart('alternative')
        msg['From'] = EMAIL
        msg['To'] = to_email
        msg['Subject'] = subject
        
        # 添加纯文本正文
        msg.attach(MIMEText(body, 'plain', 'utf-8'))
        
        # 添加HTML正文（如果提供）
        if html_body:
            msg.attach(MIMEText(html_body, 'html', 'utf-8'))
        
        # 连接SMTP服务器并发送
        server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
        server.starttls()
        server.login(EMAIL, PASSWORD)
        server.sendmail(EMAIL, to_email, msg.as_string())
        server.quit()
        
        print(f"✓ 邮件已成功发送到 {to_email}")
        return True
    except Exception as e:
        print(f"✗ 发送失败: {e}")
        return False
      
def logout(mail):
    """登出IMAP连接"""
    if mail:
        mail.logout()
        print("✓ 已登出")

def main():
    """主函数 - 演示功能"""
    print("=== Gmail 管理器 ===\n")
    
    # 连接
    mail = connect()
    if not mail:
        return
    
    try:
        # 列出文件夹
        list_folders(mail)
        
        # 获取未读数量
        get_unread_count(mail)
        
        # 列出最近邮件
        list_recent_emails(mail, limit=5)
        
    finally:
        logout(mail)

if __name__ == '__main__':
    import sys
    
    if len(sys.argv) > 1:
        command = sys.argv[1]
        
        # send 命令不需要IMAP连接
        if command == 'send':
            to_email = sys.argv[2] if len(sys.argv) > 2 else None
            subject = sys.argv[3] if len(sys.argv) > 3 else '无主题'
            body = sys.argv[4] if len(sys.argv) > 4 else ' '
            
            if to_email:
                send_email(to_email, subject, body)
            else:
                print("用法: python gmail_manager.py send <收件人> <主题> <正文>")
            sys.exit(0)
        
        # 其他命令需要IMAP连接
        mail = connect()
        if not mail:
            sys.exit(1)
        
        try:
            if command == 'list':
                list_folders(mail)
            elif command == 'unread':
                get_unread_count(mail)
            elif command == 'recent':
                limit = int(sys.argv[2]) if len(sys.argv) > 2 else 10
                list_recent_emails(mail, limit=limit)
            elif command == 'search':
                query = sys.argv[2] if len(sys.argv) > 2 else ''
                if query:
                    search_emails(mail, query)
                else:
                    print("用法: python gmail_manager.py search <关键词>")
            elif command == 'read':
                msg_id = sys.argv[2] if len(sys.argv) > 2 else None
                if msg_id:
                    content = get_email_content(mail, msg_id)
                    if content:
                        print(f"\n发件人: {content['from']}")
                        print(f"主题: {content['subject']}")
                        print(f"日期: {content['date']}")
                        print(f"\n内容:\n{content['body'][:1000]}")
                else:
                    print("用法: python gmail_manager.py read <邮件ID>")
            else:
                print(f"未知命令: {command}")
                print("可用命令: list, unread, recent, search, read, send")
        finally:
            logout(mail)
    else:
        main()

```

连接邮箱：

*   connect函数实现了连接邮箱 (IMAP)，从环境变量读取 GMAIL\_EMAIL 和 GMAIL\_APP\_PASSWORD ，如果不存在则使用默认值。使用 imaplib.IMAP4\_SSL 连接到 imap.gmail.com (端口 993)，确保通信加密。
    

管理邮箱：

*   list\_folders：使用 mail.list() 获取邮箱中的所有标签/文件夹。
    
*   get\_unread\_count（获取未读数）：先 select 文件夹，然后使用 mail.search(None, 'UNSEEN') 搜索未读邮件 ID 列表并计算长度。
    
*   list\_recent\_emails（获取邮件列表）：
    
    *   使用 mail.search 获取 ID 列表
        
    *   使用 mail.fetch 获取邮件头。 关键点 是使用了 BODY.PEEK ，这样查看邮件列表时 不会 自动将邮件标记为已读。
        
    *   使用 email.header.decode\_header 处理多语言编码（如中文主题）。
        
*   search\_emails（搜索邮件）：利用 Gmail 的搜索语法 (TEXT "query") 进行全文搜索。
    
*   get\_email\_content（读取内容）：
    
    *   使用 mail.fetch(msg\_id, '(BODY\[\])') 获取完整内容。
        
    *   解析 multipart 邮件，优先提取 text/plain 或 text/html
        
    *   自动标记已读 ：读取详情时，代码显式调用了 mail.store(msg\_id, '+FLAGS', '\\Seen') 。
        
*   mark\_as\_unread（标记未读）：mail.store(..., '-FLAGS', '\\Seen') (移除 Seen 标志)。
    
*   delete\_email（删除邮件）：mail.store(..., '+FLAGS', '\\Deleted') (添加 Deleted 标志)，随后调用 mail.expunge() 永久移除。
    

发送邮件：

send\_email：

*   构建邮件 ：使用 email.mime 模块构建 MIMEMultipart 对象，支持同时发送纯文本和 HTML 版本（ alternative 类型），让客户端自动选择最佳显示方式。
    
*   协议 ：使用 smtplib.SMTP 连接 smtp.gmail.com (端口 587)。
    
*   加密 ：关键步骤是调用 server.starttls() 将普通连接升级为加密连接。
    

### 技能文件：

附件：《email.zip》（见原钉钉文档，未包含在本仓库）