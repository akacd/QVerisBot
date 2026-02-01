---
title: "部署指南：Windows 与 RedHat GUI 环境"
summary: "QVerisBot 在 Windows（WSL2）和 RedHat GNOME 桌面环境下的详细部署步骤"
read_when:
  - Installing QVerisBot on Windows
  - Installing QVerisBot on RedHat with GUI
  - Looking for deployment guide in Chinese
---

# 部署指南：Windows 与 RedHat GUI 环境

本文档涵盖 QVerisBot 在两个平台上的完整部署流程：
- **Windows**（通过 WSL2 或 Docker Desktop）
- **RedHat**（RHEL 8/9 带 GNOME 桌面，直接安装或 Docker）

## 前提条件

- Node.js 22+（运行时基线要求）
- Git
- 网络连接（拉取依赖和 AI provider 通信）

---

## 一、Windows 部署

官方推荐通过 **WSL2 (Windows Subsystem for Linux)** 部署。原生 Windows 未经测试，
CLI + Gateway 在 Linux 环境下运行更稳定（Node native 模块、Bun、pnpm 兼容性更好）。

### 方案 A：WSL2 部署（推荐）

#### 1. 安装 WSL2 + Ubuntu

以管理员身份打开 PowerShell：

```powershell
wsl --install
# 或指定发行版：
wsl --list --online
wsl --install -d Ubuntu-24.04
```

按提示重启系统，然后打开 Ubuntu 终端完成初始化。

#### 2. 启用 systemd

Gateway 守护进程依赖 systemd。在 WSL 终端中：

```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```

回到 PowerShell 重启 WSL：

```powershell
wsl --shutdown
```

重新打开 Ubuntu，验证 systemd 已启用：

```bash
systemctl --user status
```

#### 3. 安装 Node.js 22+

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install 22
node -v   # 应显示 v22.x
```

#### 4. 安装 pnpm

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

#### 5. 克隆并构建项目

```bash
git clone <your-repo-url> QVerisBot
cd QVerisBot
pnpm install
pnpm build
pnpm ui:build
```

#### 6. 初始化与启动

```bash
# 交互式引导（配置 AI provider、消息渠道等）
pnpm moltbot onboard

# 安装为 systemd 用户服务（开机自启）
pnpm moltbot onboard --install-daemon
```

启动后，打开浏览器访问 `http://127.0.0.1:18789/` 进入 Control UI。

#### 7. 从局域网其他机器访问（可选）

WSL 有独立的虚拟网络，外部无法直接访问。需要设置端口转发。

PowerShell（管理员）：

```powershell
$Distro = "Ubuntu-24.04"
$ListenPort = 18789
$TargetPort = 18789

$WslIp = (wsl -d $Distro -- hostname -I).Trim().Split(" ")[0]
if (-not $WslIp) { throw "WSL IP not found." }

netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=$ListenPort `
  connectaddress=$WslIp connectport=$TargetPort

# 放行防火墙（仅需执行一次）
New-NetFirewallRule -DisplayName "QVerisBot Gateway" -Direction Inbound `
  -Protocol TCP -LocalPort $ListenPort -Action Allow
```

> **注意**：WSL 重启后 IP 会变化，需重新执行端口转发命令。可注册计划任务在登录时自动刷新。

刷新端口转发：

```powershell
netsh interface portproxy delete v4tov4 listenport=$ListenPort listenaddress=0.0.0.0 | Out-Null
$WslIp = (wsl -d $Distro -- hostname -I).Trim().Split(" ")[0]
netsh interface portproxy add v4tov4 listenport=$ListenPort listenaddress=0.0.0.0 `
  connectaddress=$WslIp connectport=$TargetPort | Out-Null
```

### 方案 B：Docker Desktop on Windows

不想配置 WSL 开发环境的话，可以使用 Docker Desktop（自带 WSL2 后端）：

```powershell
# 1. 安装 Docker Desktop for Windows
# 2. 克隆项目
git clone <your-repo-url> QVerisBot
cd QVerisBot

# 3. 构建镜像
docker build -t qverisbot:local -f Dockerfile .

# 4. 运行引导向导
docker compose run --rm moltbot-cli onboard

# 5. 启动网关
docker compose up -d moltbot-gateway
```

配置持久化在宿主机 `~/.clawdbot/` 和 `~/clawd` 目录。

浏览器访问 `http://127.0.0.1:18789/` 进入 Control UI。

---

## 二、RedHat GUI 环境部署

适用于 RHEL 8/9 带 GNOME 桌面的环境。

### 方案 A：直接安装（推荐）

#### 1. 安装 Node.js 22+

RHEL AppStream 默认的 Node 版本可能较老，推荐使用 nvm 或 NodeSource：

```bash
# 方式一：nvm（推荐，不需要 root）
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install 22

# 方式二：NodeSource RPM（需要 root）
sudo dnf install -y https://rpm.nodesource.com/pub_22.x/nodistro/repo/nodesource-release-nodistro-1.noarch.rpm
sudo dnf install -y nodejs

# 验证
node -v   # v22.x+
npm -v
```

#### 2. 安装系统依赖

```bash
# 基础构建工具（部分 npm 原生模块需要编译）
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y git python3

# 可选：媒体处理（需启用 EPEL 或 RPM Fusion）
sudo dnf install -y epel-release
sudo dnf install -y ffmpeg-free
```

#### 3. 安装 pnpm

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

若 corepack 不可用：

```bash
npm install -g pnpm
```

#### 4. 克隆并构建

```bash
git clone <your-repo-url> QVerisBot
cd QVerisBot
pnpm install
pnpm build
pnpm ui:build
```

#### 5. 初始化

```bash
pnpm moltbot onboard
```

按引导配置 AI provider（Claude/OpenAI API key 等）和消息渠道（WhatsApp、Telegram、飞书等）。

#### 6. 安装为 systemd 服务

**用户级服务**（当前用户登录后自动启动）：

```bash
pnpm moltbot onboard --install-daemon
```

这会创建 `~/.config/systemd/user/moltbot-gateway.service` 并启用。

**系统级服务**（服务器场景，开机即启动无需登录）：

```bash
sudo tee /etc/systemd/system/moltbot-gateway.service >/dev/null <<'EOF'
[Unit]
Description=QVerisBot Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<your-username>
ExecStart=/home/<your-username>/.nvm/versions/node/v22.x.x/bin/node /home/<your-username>/QVerisBot/dist/index.js gateway --bind lan --port 18789
Restart=always
RestartSec=5
Environment=HOME=/home/<your-username>
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now moltbot-gateway
```

> **注意**：将 `<your-username>` 和 Node 路径替换为实际值。用 `which node` 查看 Node 路径。

#### 7. 防火墙放行

```bash
sudo firewall-cmd --permanent --add-port=18789/tcp
sudo firewall-cmd --reload
```

#### 8. 在 GUI 环境中访问

GNOME 桌面下直接打开 Firefox 或 Chrome 访问：

```
http://127.0.0.1:18789/
```

进入 Control UI 后粘贴 Gateway Token（onboard 过程中生成并显示）即可管理所有渠道、对话和配置。

### 方案 B：Docker 部署

```bash
# 1. 安装 Docker（RHEL 9）
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
# 重新登录使 docker 组生效

# 2. 克隆并构建
git clone <your-repo-url> QVerisBot
cd QVerisBot
docker build -t qverisbot:local -f Dockerfile .

# 3. 引导 + 启动
docker compose run --rm moltbot-cli onboard
docker compose up -d moltbot-gateway

# 4. 防火墙
sudo firewall-cmd --permanent --add-port=18789/tcp
sudo firewall-cmd --reload
```

浏览器访问 `http://127.0.0.1:18789/` 进入 Control UI。

---

## 关键目录说明

| 路径 | 用途 |
|------|------|
| `~/.clawdbot/` | 主配置目录（凭证、会话、配置文件） |
| `~/clawd/` | 工作空间（Agent 持久状态） |
| `~/.clawdbot/credentials/` | Web provider 凭证 |
| `~/.clawdbot/agents/` | Agent 会话日志 |

## 常用运维命令

```bash
# 查看渠道状态
pnpm moltbot channels status --probe

# 查看完整状态
pnpm moltbot status --all

# 诊断问题
pnpm moltbot doctor

# 修改配置
pnpm moltbot config set <key> <value>

# 更新项目
git pull && pnpm install && pnpm build && pnpm ui:build
# 然后重启 gateway 服务
systemctl --user restart moltbot-gateway   # 用户级
sudo systemctl restart moltbot-gateway     # 系统级
```

## 硬件建议

| 配置 | 规格 |
|------|------|
| 最低 | 1 核 CPU、512MB 内存 |
| 推荐 | 2 核 CPU、2GB+ 内存 |
| 磁盘 | 预留 10GB+（含会话日志和媒体缓存） |

## 故障排查

- **`moltbot: command not found`**：检查 PATH 是否包含 npm 全局 bin 目录，参考 `npm prefix -g`
- **Gateway 启动失败**：运行 `pnpm moltbot doctor` 诊断
- **WSL 网络不通**：确认端口转发已设置且 WSL IP 未变化
- **RHEL 防火墙拦截**：确认 `firewall-cmd` 已放行 18789 端口
- **npm 原生模块编译失败**：确认已安装 `Development Tools` 和 `python3`
