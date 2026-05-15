# Hermes Agent 中文部署指南 🐒

> 手把手教你在中国服务器上部署 Hermes Agent —— 一款会自我进化的 AI 智能体

## 🤔 这是什么？

[Hermes Agent](https://github.com/NousResearch/hermes-agent) 是 Nous Research 开源的 AI Agent 框架。它能：
- **聊天 + 写代码** —— 跟 Claude Code / Codex 同一类产品
- **自动进化** —— 从经验中学习，越用越聪明
- **多平台接入** —— QQ、微信、Telegram、Discord 全支持
- **定时任务** —— cron 定时执行自动化流程
- **自我记忆** —— 跨会话记住你的偏好和环境

**但问题是：** 官方文档全英文，国内部署还有各种网络坑。这份指南帮你一步到位。

## 🚀 5 分钟快速上手

等不及看完整文档？先跑起来再说：

```bash
# 1. 一键安装
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
# ⚠️ 国内服务器如果下载失败，先配好 SSH 加速（见第三章）

# 2. 配置 API Key（以 DeepSeek 为例）
echo 'DEEPSEEK_API_KEY=你的key' >> ~/.hermes/.env
echo 'DEEPSEEK_BASE_URL=https://api.deepseek.com/v1' >> ~/.hermes/.env

# 3. 配置模型
hermes config set model.provider deepseek
hermes config set model.default deepseek-v4-flash
hermes config set model.base_url https://api.deepseek.com/v1

# 4. 开始对话
hermes
```

> 看到 Hermes 的 banner 就成功了！输入 `/help` 查看命令，输入你想问的直接聊天。

**还想接 QQ Bot？** 跳到 [五、QQ Bot 集成](#五qq-bot-集成)。  
**网络不好？** 先看 [三、国内网络优化](#三国内网络优化必读)。

---

## 📋 目录

- [一、环境要求](#一环境要求)
- [二、安装](#二安装)
  - [Docker 部署（推荐）](#24-docker-部署推荐)
- [三、国内网络优化（必读）](#三国内网络优化必读)
- [四、基础配置](#四基础配置)
  - [安全最佳实践](#43-安全最佳实践)
- [五、QQ Bot 集成](#五qq-bot-集成)
- [六、其他主流平台接入](#六其他主流平台接入)
- [七、Cron 定时任务](#七cron-定时任务)
- [八、技能系统（Skills）](#八技能系统skills)
- [九、升级与维护](#九升级与维护)
- [十、常用命令速查](#十常用命令速查)
- [十一、故障排查](#十一故障排查)
- [十二、进阶玩法](#十二进阶玩法)
  - [Subagent 系统](#124-subagent-系统子代理)

---

## 一、环境要求

| 项目 | 要求 | 备注 |
|------|------|------|
| 系统 | Ubuntu 20.04+ / Debian 11+ | 其他 Linux 也行 |
| Python | 3.10 - 3.12 | 实测 3.11 最稳 |
| 内存 | ≥ 4GB | 运行 + 网关足够 |
| 磁盘 | ≥ 10GB | 主要存日志和会话 |
| Docker | 20.10+（仅 Docker 部署需要） | 可选 |

---

## 二、安装

### 2.1 一键安装

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

> ⚠️ 国内服务器如果安装脚本下载失败，先配好网络加速（见第三节）。

### 2.2 手动安装

```bash
# 克隆仓库
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent

# 创建虚拟环境
python3 -m venv venv
source venv/bin/activate

# 安装
pip install -e .

# 验证
hermes --version
# 输出: Hermes Agent v0.13.0
```

### 2.3 验证安装

```bash
hermes doctor
```

看到绿色勾勾就说明装好了。

### 2.4 Docker 部署（推荐）

不想折腾 Python 环境？Docker 一把梭：

```bash
# 拉取镜像
docker pull nousresearch/hermes-agent:latest

# 创建配置目录
mkdir -p ~/.hermes

# 运行容器
docker run -d \
  --name hermes-agent \
  --restart unless-stopped \
  -v ~/.hermes:/root/.hermes \
  -e DEEPSEEK_API_KEY=你的key \
  -e DEEPSEEK_BASE_URL=https://api.deepseek.com/v1 \
  nousresearch/hermes-agent:latest

# 进入容器交互
docker exec -it hermes-agent hermes
```

**国内服务器 Docker 镜像加速：**

```bash
# 配置 Docker 镜像源
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerhub.timeweb.cloud",
    "https://mirror.ccs.tencentyun.com"
  ]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker

# 重新拉取
docker pull nousresearch/hermes-agent:latest
```

**Docker Compose 部署（推荐）：**

```yaml
# docker-compose.yml
version: '3.8'

services:
  hermes:
    image: nousresearch/hermes-agent:latest
    container_name: hermes-agent
    restart: unless-stopped
    volumes:
      - ~/.hermes:/root/.hermes
    environment:
      - DEEPSEEK_API_KEY=你的key
      - DEEPSEEK_BASE_URL=https://api.deepseek.com/v1
      - TZ=Asia/Shanghai
    # Gateway 端口映射（如需 QQ Bot 等）
    ports:
      - "8080:8080"
```

```bash
# 启动
docker compose up -d

# 查看日志
docker compose logs -f

# 交互式对话
docker compose exec hermes hermes
```

**Docker 部署优缺点对比：**

| 方面 | Docker | 原生安装 |
|------|:------:|:--------:|
| 环境隔离 | ✅ 干净 | ⚠️ 可能冲突 |
| 升级 | ✅ 换镜像 | ⚠️ 手动升级 |
| 资源占用 | ⚠️ 稍高 | ✅ 低 |
| 上手难度 | ✅ 简单 | ⚠️ 需配环境 |

---

## 三、国内网络优化（必读）

这是最大的坑，来福帮你全部踩过了。

### 3.1 问题分析

国内服务器访问 GitHub 的特点：

| 协议 | 速度 | 稳定性 | 原因 |
|------|:----:|:------:|------|
| HTTPS (443) | ❌ 慢 | ❌ 差 | TCP + TLS 双重干扰 |
| SSH (22) | ✅ 快 | ✅ 好 | 端口相对通畅 |

### 3.2 解决方案：SSH Key 加速

```bash
# 1. 生成 SSH Key
ssh-keygen -t ed25519 -f ~/.ssh/github -N ""

# 2. 查看公钥
cat ~/.ssh/github.pub
# 复制输出内容

# 3. 去 GitHub 添加公钥
#   打开 https://github.com/settings/keys → 点 "New SSH key"
#   标题填 "my-server"，key 粘贴刚才的内容

# 4. 配置 SSH
cat >> ~/.ssh/config << 'EOF'

Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/github
  IdentitiesOnly yes
  ServerAliveInterval 30
  ServerAliveCountMax 3
  Compression yes
EOF

# 5. 全局改用 SSH
git config --global url."git@github.com:".insteadOf "https://github.com/"

# 6. 测试
ssh -T git@github.com
# 看到 "Hi xxx! You've successfully authenticated" 就成功了
```

**效果对比：**

| 方式 | 小仓库 clone | 大仓库 clone |
|------|:-----------:|:-----------:|
| HTTPS 直连 | ❌ 超时 | ❌ 超时 |
| SSH 优化后 | ✅ 4-5 秒 | ⚠️ 视网络波动 |

### 3.3 配置搜索功能（可选）

```bash
# 注册 Tavily (https://tavily.com) → 免费 1000 次/月
# 配置 API Key
echo 'TAVILY_API_KEY=你的key' >> ~/.hermes/.env
hermes config set web.backend tavily
```

配置后 `/reset` 新会话就有 `web_search` 工具了。

### 3.4 Python 镜像源

```bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

---

## 四、基础配置

### 4.1 配置文件

Hermes 的核心配置在 `~/.hermes/` 目录下：

```
~/.hermes/
├── config.yaml      # 主配置文件
├── .env             # API Key 等敏感信息
├── sessions/        # 会话记录
├── logs/            # 日志
├── skills/          # 技能文件
├── memories/        # 长期记忆
└── cron/            # 定时任务
```

### 4.2 配置 API Key

编辑 `~/.hermes/.env`，添加你的 LLM API Key：

```bash
# DeepSeek（推荐，国内直连快）
DEEPSEEK_API_KEY=你的key

# 或 OpenRouter（支持更多模型）
OPENROUTER_API_KEY=你的key

# GLM 识图（可选）
GLM_API_KEY=你的key
```

然后在 config.yaml 中设置默认模型：

```yaml
model:
  provider: deepseek
  default: deepseek-v4-flash
  base_url: https://api.deepseek.com/v1
```

### 4.3 安全最佳实践

来福提醒你，安全无小事 🐒

**① .env 文件权限**

```bash
# .env 包含 API Key，必须限制权限
chmod 600 ~/.hermes/.env
chmod 700 ~/.hermes

# 检查当前权限
ls -la ~/.hermes/.env
# 应该显示: -rw-------  1 user user  ...
```

**② 不要将 .env 提交到 Git**

确保 `~/.hermes/.gitignore` 包含：

```
.env
*.log
sessions/
```

**③ API Key 泄漏应急**

```bash
# 如果发现 Key 泄漏：
# 1. 立即到对应平台吊销 Key
# 2. 重新生成新 Key
# 3. 检查日志中有无 Key 痕迹
grep -r "sk-" ~/.hermes/logs/  # OpenAI 格式
grep -r "FZ/" ~/.hermes/logs/   # DeepSeek 格式
```

**④ 最小权限原则**

```yaml
# config.yaml 中限制 Bot 访问范围
qqbot:
  allowed_users: ["你的QQ号"]    # 只允许特定用户
  # 不要设置 QQ_ALLOW_ALL_USERS=true 除非你确定

# Gateway 只监听本地
gateway:
  host: "127.0.0.1"             # 默认只监听本地
  port: 8080
```

**⑤ 定期轮换 API Key**

```bash
# 建议每 3 个月轮换一次
# 做个 cron 提醒自己：
hermes cron create "0 9 1 */3 *" --name "轮换API Key提醒"
```

**⑥ 日志脱敏**

```bash
# Hermes 会自动过滤 .env 中的敏感字段
# 但如果你自定义了日志，注意不要打印 API Key
# 检查日志中是否有明文 Key：
grep -r "api_key\|secret\|token" ~/.hermes/logs/ | grep -v "redacted\|***"
```

### 4.4 常用配置项

```yaml
# 最长对话轮数
agent:
  max_turns: 60

# 开启长期记忆
memory:
  memory_enabled: true
  user_profile_enabled: true

# 开启技能自动进化（高级功能）
curator:
  enabled: true
  interval_hours: 168   # 每周进化一次

# 定时重置会话（释放 token）
session_reset:
  at_hour: 4            # 每天凌晨 4 点
  idle_minutes: 1440
```

### 4.5 选择大模型

| Provider | 国内访问 | 推荐模型 | 优点 |
|----------|:--------:|----------|------|
| DeepSeek | ✅ 直连快 | deepseek-v4-flash | 便宜、快、中文好 |
| GLM (智谱) | ✅ 直连快 | glm-4-plus | 识图强 |
| 通义千问 | ✅ 直连快 | qwen-max | 中文好 |
| OpenRouter | ⚠️ 需代理 | 各模型 | 集合多家 |

设置模型：

```bash
hermes model
# 进入交互式选择界面
```

---

## 五、QQ Bot 集成

这是 Hermes 最有特色的能力之一 —— 直接通过 QQ 跟 AI Agent 对话。

### 5.1 注册 QQ 机器人

1. 打开 [QQ 开放平台](https://q.qq.com/)
2. 创建机器人 → 获取 `APP_ID` 和 `CLIENT_SECRET`
3. 在管理端配置回调地址（见 5.2）

### 5.2 配置 Bot

```yaml
# config.yaml
qqbot:
  app_id: 你的APP_ID
  app_secret: 你的CLIENT_SECRET
```

`.env` 里配置：

```bash
QQ_APP_ID=你的APP_ID
QQ_CLIENT_SECRET=你的密钥
QQ_ALLOW_ALL_USERS=true
QQBOT_HOME_CHANNEL=你的QQ号
```

### 5.3 启动 Gateway

```bash
hermes gateway run
```

启动后，去 QQ 开放平台配置 WebSocket 连接地址。配置完成后，你的 QQ Bot 就能跟用户对话了。

---

## 六、其他主流平台接入

除了 QQ Bot，Hermes 还支持飞书、微信、钉钉、企业微信等国内主流平台。每个平台的接入方式都通过 Gateway 统一管理。

### 6.1 飞书 (Feishu/Lark)

飞书是字节跳动旗下的企业协作平台，在国内使用广泛。

**前置依赖：**

```bash
pip install lark-oapi
```

**配置步骤：**

1. 打开 [飞书开放平台](https://open.feishu.cn/) → 创建企业自建应用
2. 获取 `App ID` 和 `App Secret`
3. 在应用权限中开启「获取用户信息」「接收群消息」等权限
4. 配置事件订阅 → 添加 `im.message.receive_v1` 事件
5. 发布应用

**config.yaml 配置：**

```yaml
feishu:
  app_id: "你的App ID"          # 或 FEISHU_APP_ID 环境变量
  app_secret: "你的App Secret"  # 或 FEISHU_APP_SECRET 环境变量
  allowed_users: []             # 允许的用户列表（可选）
```

**启动：**

```bash
hermes gateway run
```

飞书 Bot 启动后会通过 WebSocket 长连接接收消息，无需公网 IP。

### 6.2 钉钉 (DingTalk)

钉钉是阿里巴巴旗下的企业通信平台，Hermes 支持通过 Stream 模式接入。

**前置依赖：**

```bash
pip install dingtalk-stream
```

**配置步骤：**

1. 打开 [钉钉开放平台](https://open.dingtalk.com/) → 创建应用
2. 获取 `Client ID`（原 AppKey）和 `Client Secret`（原 AppSecret）
3. 在应用功能中添加「机器人」
4. 配置消息接收模式为 Stream 模式

**环境变量：**

```bash
# .env
DINGTALK_CLIENT_ID=你的ClientID
DINGTALK_CLIENT_SECRET=你的密钥
```

**config.yaml 配置：**

```yaml
dingtalk:
  client_id: "你的ClientID"      # 或 DINGTALK_CLIENT_ID 环境变量
  client_secret: "你的Secret"   # 或 DINGTALK_CLIENT_SECRET 环境变量
```

**启动：**

```bash
hermes gateway run
```

钉钉 Stream 模式基于 WebSocket 长连接，无需暴露公网端口。

### 6.3 微信个人号 (WeChat)

Hermes 支持通过微信 iLink 协议接入个人微信号。注意：这是个人微信协议，非公众号。

**说明：**

微信个人号接入需要获取 `token` 和 `base_url`，通常通过扫码登录获取。这是 Hermes 内置的微信协议实现，不需要额外依赖。

**配置方式：**

在 Hermes 中运行扫码登录流程：

```bash
# 启动 Gateway 后，通过扫码绑定微信账号
# 具体操作：在 Hermes 对话中输入 /login weixin
```

**config.yaml 配置：**

```yaml
weixin:
  account_id: "你的微信账号ID"   # 扫码后自动生成
```

微信接入后，你可以直接在微信里跟 Hermes 对话，就像跟好友聊天一样。

### 6.4 企业微信 (WeCom)

企业微信是腾讯的企业协作平台，Hermes 支持通过企业微信 Bot 接收消息。

**配置步骤：**

1. 打开 [企业微信管理后台](https://work.weixin.qq.com/) → 应用管理 → 创建应用
2. 获取 `Agent ID` 和 `Secret`
3. 配置企业微信 Bot 的回调 URL

**环境变量：**

```bash
# .env
WECOM_BOT_ID=你的BotID
WECOM_SECRET=你的密钥
```

**config.yaml 配置：**

```yaml
wecom:
  bot_id: "你的BotID"     # 或 WECOM_BOT_ID 环境变量
  secret: "你的Secret"    # 或 WECOM_SECRET 环境变量
```

### 6.5 Telegram & Discord（国外平台）

虽然本指南主要面向国内用户，但这两个平台也值得一提：

| 平台 | 配置方式 | 特点 |
|------|---------|------|
| **Telegram** | 通过 `@BotFather` 创建 Bot，获取 Token | 国内需代理 |
| **Discord** | 在 Developer Portal 创建应用，配置 Bot Token | 需开启 Message Content Intent |

**Telegram 配置示例：**

```yaml
telegram:
  bot_token: "你的Bot Token"
  allowed_users: ["你的Telegram用户名"]
```

**平台支持总览：**

| 平台 | 国内可用 | 配置难度 | 推荐场景 |
|------|:-------:|:--------:|---------|
| QQ Bot | ✅ 直连 | ⭐⭐ | 个人/社群聊天 |
| 飞书 | ✅ 直连 | ⭐⭐ | 企业办公 |
| 钉钉 | ✅ 直连 | ⭐⭐ | 企业办公 |
| 微信个人号 | ✅ 直连 | ⭐⭐⭐ | 个人使用 |
| 企业微信 | ✅ 直连 | ⭐⭐ | 企业办公 |
| Telegram | ⚠️ 需代理 | ⭐ | 海外用户 |
| Discord | ⚠️ 需代理 | ⭐ | 海外用户 |

---

## 七、Cron 定时任务

Hermes 内置了强大的 Cron 调度系统，不用写 crontab。

### 7.1 创建定时任务

```bash
# 每隔 30 分钟执行
hermes cron create "30m" --name "定时检查"

# 每天 8 点执行
hermes cron create "0 8 * * *" --name "每日播报"

# 每周日凌晨 4 点
hermes cron create "0 4 * * 0" --name "周报"
```

### 7.2 通过工具创建（推荐）

在 Hermes 对话中直接说：

> "帮我创建一个每天早上 8 点运行的 cron 任务，执行系统检查并报告结果"

Hermes 会自动帮你完成。

### 7.3 管理任务

```bash
hermes cron list            # 查看所有任务
hermes cron pause <id>      # 暂停
hermes cron resume <id>     # 恢复
hermes cron remove <id>     # 删除
```

---

## 八、技能系统（Skills）

这是 Hermes 最独特的功能 —— 它可以**从经验中学习**。

### 8.1 什么是 Skill

Skill 是 Hermes 的"记忆文件"，记录了完成某类任务的最佳实践。比如：

- 写好一个爬虫后 → 保存为 Skill → 下次遇到类似任务直接复用
- 调试过 Docker 问题后 → 保存为 Skill → 下次不用重新踩坑

### 8.2 常用命令

```bash
hermes skills list              # 查看已安装的 Skill
hermes skills browse            # 浏览社区 Skill 库
hermes skills install <id>      # 安装社区 Skill
/skill <name>                   # 在对话中加载 Skill
```

### 8.3 自动进化

Hermes 的 `curator` 功能会定期审查已有 Skill，自动优化和合并。开启后：

```bash
hermes config set curator.enabled true
```

具体频率在 config.yaml 中设置。

---

## 九、升级与维护

### 9.1 手动升级

```bash
# 简单方式（如果已配 SSH）
hermes update --yes

# 手动方式
cd ~/.hermes/hermes-agent
git fetch --tags --depth 1 origin
LATEST=$(git tag --sort=-creatordate | head -1)
git checkout $LATEST
source venv/bin/activate
pip install -e .
hermes --version
```

### 9.2 Docker 升级

```bash
# 拉取最新镜像
docker pull nousresearch/hermes-agent:latest

# 重启容器
docker stop hermes-agent
docker rm hermes-agent
docker run -d \
  --name hermes-agent \
  --restart unless-stopped \
  -v ~/.hermes:/root/.hermes \
  nousresearch/hermes-agent:latest

# 或者用 compose
docker compose pull
docker compose up -d
```

### 9.3 自动升级

设置 cron 定时任务自动检查更新：

```
每周日凌晨 4 点自动检测并升级
```

### 9.4 日常检查

```bash
hermes doctor           # 系统健康检查
hermes status           # 运行状态
hermes config check     # 配置检查
```

---

## 十、常用命令速查

| 命令 | 说明 |
|------|------|
| `hermes` | 进入对话 |
| `hermes chat -q "问题"` | 单次查询 |
| `hermes doctor` | 健康检查 |
| `hermes status` | 运行状态 |
| `hermes config edit` | 编辑配置 |
| `hermes model` | 切换模型 |
| `hermes update` | 升级 |
| `hermes gateway run` | 启动网关 |
| `hermes cron list` | 定时任务列表 |
| `hermes skills list` | 技能列表 |
| `hermes subagent run <任务>` | 启动 Subagent 执行任务 |
| `/reset` | 新会话 |
| `/model <name>` | 切换模型 |
| `/skill <name>` | 加载技能 |
| `/subagent <任务>` | 委派 Subagent 处理 |

---

## 十一、故障排查

来福踩过的坑，你别再踩了。这里按问题类型分类整理，方便你快速定位。

### 🖧 网络相关

#### 问题 1：git clone 超时 / 下载失败

```bash
# 现象
fatal: unable to access 'https://github.com/...': Failed to connect

# 原因
国内服务器 HTTPS 访问 GitHub 不稳定

# 解决方案
git config --global url."git@github.com:".insteadOf "https://github.com/"
# 然后确保 SSH Key 已配置（见第三章）
```

#### 问题 2：安装脚本下载不下来

```bash
# 现象
curl: (28) Failed to connect to raw.githubusercontent.com

# 解决方案
# 方法一：配置 SSH 加速后手动安装（见 2.2 节）
# 方法二：用 Docker 部署（见 2.4 节）
# 方法三：配置代理（如果服务器有代理）
export https_proxy=http://你的代理:端口
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

#### 问题 3：Docker 拉取镜像慢

```bash
# 现象
docker pull nousresearch/hermes-agent:latest 卡住不动

# 解决方案
# 配置国内镜像加速器（见 2.4 节 Docker 部署）
```

### ⚙️ 环境配置

#### 问题 4：pip 安装失败 - externally-managed-environment

```bash
# 现象
error: externally-managed-environment
× This environment is externally managed

# 原因
系统 Python 环境受保护，不允许直接 pip install

# 解决方案
python3 -m venv venv
source venv/bin/activate
pip install -e .
```

#### 问题 5：hermes: command not found

```bash
# 现象
bash: hermes: command not found

# 原因
虚拟环境未激活，或安装路径不在 PATH 中

# 解决方案
# 方法一：激活虚拟环境
cd ~/.hermes/hermes-agent
source venv/bin/activate

# 方法二：创建软链接（长期方案）
ln -s ~/.hermes/hermes-agent/venv/bin/hermes ~/.local/bin/hermes
```

#### 问题 6：Python 版本不兼容

```bash
# 现象
RuntimeError: Python 3.x is not supported

# 解决方案
# 检查 Python 版本
python3 --version

# 安装合适的版本（Ubuntu）
sudo apt install python3.11 python3.11-venv
python3.11 -m venv venv
source venv/bin/activate
```

### 🤖 运行异常

#### 问题 7：工具变更不生效

```bash
# 现象：启用了 web toolset 但对话里没有 web_search
# 原因：工具变更需要新会话才能生效

# 解决方案
/reset   # 在对话中输入，或重新启动 hermes
```

#### 问题 8：升级后版本回退

```bash
# 现象：升级后 hermes --version 还是旧版本
# 原因：pip 安装到错误的虚拟环境

# 解决方案
which hermes          # 查看 hermes 的实际路径
pip show hermes-agent # 查看安装信息
# 确保在正确的虚拟环境中执行 pip install
```

#### 问题 9：内存不足崩溃

```bash
# 现象：进程被 OOM Killer 杀掉
# 原因：4GB 内存跑大模型 + 多个会话

# 解决方案
# 1. 减少最大对话轮数
hermes config set agent.max_turns 30

# 2. 定时重置会话
hermes config set session_reset.at_hour 3
hermes config set session_reset.idle_minutes 720

# 3. 开启 swap
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### 💬 Bot 接入

#### 问题 10：QQ Bot 不回复

```bash
# 现象：QQ Bot 在线但发消息没反应
# 原因：APP_ID/CLIENT_SECRET 配置错误，或 Gateway 没启动

# 解决方案
# 1. 检查 Gateway 日志
tail -f ~/.hermes/logs/gateway.log

# 2. 验证 API 凭证
hermes doctor

# 3. 确认 Gateway 已启动
ps aux | grep gateway

# 4. 重启 Gateway
hermes gateway run
```

#### 问题 11：飞书 / 钉钉 Bot 无响应

```bash
# 现象：Bot 已配置但收不到消息
# 原因：通常是权限或事件订阅配置问题

# 常见检查项：
#   飞书：确认应用已发布，权限已开通，事件已订阅
#   钉钉：确认 Stream 模式已开启，ClientID/Secret 正确

# 查看 Gateway 日志
tail -f ~/.hermes/logs/gateway.log | grep -i "feishu\|dingtalk\|error"
```

### 🔒 安全相关

#### 问题 12：API Key 泄漏

```bash
# 现象：发现 API Key 被异常调用
# 解决方案：
#   - 立即到对应平台吊销 Key
#   - 检查日志泄漏：grep -r "sk-\|FZ/" ~/.hermes/logs/
#   - 轮换新 Key
#   - 设置 .env 权限：chmod 600 ~/.hermes/.env
```

### 📋 故障排查速查表

| 问题分类 | 典型症状 | 快速解决 |
|---------|---------|---------|
| 网络 | git clone 超时 | 配 SSH Key（见第三章） |
| 网络 | Docker pull 慢 | 配镜像加速器 |
| 环境 | command not found | 激活虚拟环境 |
| 环境 | pip 安装失败 | 用 venv 隔离 |
| 运行 | 工具不生效 | `/reset` 新会话 |
| 运行 | 版本回退 | 检查 venv 路径 |
| 运行 | OOM 崩溃 | 减小 max_turns |
| Bot | QQ Bot 不回复 | 检查 Gateway 日志 |
| Bot | 飞书/钉钉无响应 | 检查权限配置 |
| 安全 | Key 泄漏 | 吊销 + 轮换 |

---

## 十二、进阶玩法

### 12.1 🎨 AI 生图自动化

配置火山引擎 ARK 后，可以通过 Hermes 在对话中直接生图：

```bash
# 安装 ark-tool
git clone https://github.com/duziteng2019/ark-tool.git
export ARK_API_KEY="你的key"
```

你也可以把它做成 cron 定时任务 —— 比如每天自动生成一张图发到群里。

### 12.2 📊 早安播报机器人

Hermes + cron + 系统监控脚本，可以每天早上自动生成：
- 服务器健康状况
- API 使用量统计
- 今日待办提醒

然后自动推送到 QQ / 微信 / 邮箱。

### 12.3 🔄 自动进化工作流

1. 每天执行自动进化（curator）
2. 发现问题 → 保存为 Skill
3. 下次遇到同类问题 → 直接复用
4. 越用越聪明

### 12.4 🤖 Subagent 系统（子代理）

Hermes 可以派生子代理（Subagent）帮你并行处理复杂任务。每个 Subagent 都是一个独立的 AI Agent 实例，专注于特定子任务。

**什么是 Subagent？**

Subagent 是 Hermes 的分身术 —— 遇到复杂任务时，主 Agent 可以创建多个子代理各自干活，最后汇总结果。就像你同时雇了 3 个实习生各干各的 🐒

**典型使用场景：**

```
你: "帮我调研一下最近的 AI 新闻，总结并翻译成中文"

Hermes 的做法：
├── 📋 主 Agent 拆解任务
├── 🤖 Subagent 1 → 抓取 Hacker News
├── 🤖 Subagent 2 → 抓取 Reddit r/MachineLearning
├── 🤖 Subagent 3 → 抓取 GitHub Trending
└── 📝 主 Agent 汇总 → 翻译 → 输出结果
```

**使用方式：**

```bash
# 在对话中直接说
/subagent 帮我查一下今天的 AI 头条，然后发到群里

# 或者指定多个子任务
/subagent 并行执行：
  1. 检查服务器 CPU 和内存
  2. 检查 API Key 用量
  3. 检查是否有软件更新
  然后汇总成报告发给我
```

**命令行调用：**

```bash
# 启动 Subagent 执行特定任务
hermes subagent run "检查服务器状态"

# 查看活跃 Subagent
hermes subagent list

# 查看 Subagent 执行结果
hermes subagent log <id>
```

**配置 Subagent：**

```yaml
# config.yaml
subagent:
  enabled: true
  max_concurrent: 3          # 最大并行子代理数
  timeout_minutes: 10        # 单个子代理超时
  model: deepseek-v4-flash   # 子代理使用的小模型（省钱）
  memory_enabled: false      # 子代理通常不需要长期记忆
```

**最佳实践：**

| 场景 | 建议 Subagent 数量 | 超时设置 | 模型选择 |
|------|:-----------------:|:--------:|---------|
| 网页抓取 + 总结 | 2-3 个 | 5 分钟 | 小模型省钱 |
| 代码审查 | 1-2 个 | 10 分钟 | 大模型准确 |
| 数据爬取 + 分析 | 3-5 个 | 15 分钟 | 小模型为主 |
| 周报自动生成 | 3-4 个 | 10 分钟 | 中模型平衡 |

**Subagent vs 直接对话：**

| 方面 | Subagent | 直接对话 |
|------|:--------:|:--------:|
| 并行处理 | ✅ 多任务并行 | ❌ 串行执行 |
| 资源消耗 | ⚠️ 每个 Subagent 消耗 tokens | ✅ 单线程 |
| 任务复杂度 | ✅ 适合复杂拆分 | ✅ 适合简单任务 |
| 响应速度 | ⚠️ 需等最慢的子任务 | ✅ 即时 |

**进阶技巧：让 Subagent 调用 Subagent**

> 理论上 Subagent 自己也能再派生子代理（递归模式），但在实践中不建议超过 2 层嵌套，否则 token 消耗会爆炸 🐒

---

## 📝 许可证

MIT

## 💖 支持

如果你觉得这份指南有用，欢迎打赏 🐒


---

> **贡献者:** [@duziteng2019](https://github.com/duziteng2019)  
> **仓库地址:** [github.com/duziteng2019/hermes-agent-cn-guide](https://github.com/duziteng2019/hermes-agent-cn-guide)
