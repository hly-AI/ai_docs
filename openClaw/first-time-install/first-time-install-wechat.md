# OpenClaw 第一次安装指南（微信公众号版）

> 本文面向从未安装过 OpenClaw 的用户，从环境要求、安装、引导配置到首次对话，手把手带你完成。若你已安装过，只需更新或改模型，可参考官方文档中的「安装更新与 GLM/Z.AI 配置」。

---

## 一、环境要求

- **Node.js 22+**（安装脚本会自动检测并提示安装）
- **系统**：macOS、Linux，或 Windows 下使用 **WSL2**（推荐 Ubuntu）
- 若从源码构建：需要 `pnpm`

Windows 用户建议在 WSL2 内按 Linux 步骤操作。

---

## 二、第一步：安装 CLI

### 推荐：使用官网安装脚本（一键安装 + 可选引导）

在终端执行：

```
curl -fsSL https://openclaw.ai/install.sh | bash
```

脚本会：检测并确保 Node.js 22+、默认使用 npm 全局安装 openclaw@latest、安装完成后可选运行引导向导（模型、网关、通道等）。

**Windows（PowerShell）用户**可执行：

```
iwr -useb https://openclaw.ai/install.ps1 | iex
```

### 其他安装方式

若已具备 Node 22+，可手动全局安装：

```
npm install -g openclaw@latest
```

或：`pnpm add -g openclaw@latest`

安装后在新终端中执行 `openclaw --version` 确认是否可用。若提示命令未找到，多为 PATH 问题，可查阅官方安装文档。

---

## 三、第二步：运行引导向导（首次必做）

引导向导会配置：**模型与认证**、**网关**、**通道**（如 WhatsApp/Telegram）、**配对与工作区**，并可安装后台服务。

在终端执行：

```
openclaw onboard --install-daemon
```

### 向导中需要选择的内容

- **网关**：本地运行 或 远程（SSH/其他主机）
- **认证与模型**：选一个或多个  
  - **Anthropic（Claude）**：API Key 或 setup-token，推荐  
  - **OpenAI（Codex）**：OAuth 订阅  
  - **Z.AI（GLM）**：若打算用 GLM-4.7 / GLM-4.7 Flash，选此项并填入 Z.AI API Key（Key 获取见下文）  
  - 其他：MiniMax、Moonshot、Google、OpenRouter 等按需选择
- **通道**：WhatsApp（扫码）、Telegram/Discord 等 bot token
- **后台服务**：是否安装 launchd（macOS）或 systemd（Linux），建议选「是」以便网关常驻
- **网关令牌**：向导会生成并写入 gateway.auth.token，用于 Control UI 等连接

仅配置模型与认证、暂不配通道也可以；之后可随时用 `openclaw onboard` 或 `openclaw config set` 补充。

### 若你打算用 GLM-4.7 Flash 作为默认模型

1. 在引导中选择 **Z.AI (GLM 4.7)**，按提示填入 Z.AI API Key（若还没有 Key，见下文「Z.AI API Key 从哪里获取」）。
2. 引导结束后，将默认模型设为 Flash 版本，执行：
   ```
   openclaw models set zai/glm-4.7-flash
   ```
3. 验证：执行 `openclaw models list`，应看到 `zai/glm-4.7-flash` 为默认。

更多 GLM 配置可参考官方文档「安装更新与 GLM/Z.AI 配置」。

---

## 四、第三步：启动网关并验证

### 若在引导中已安装后台服务

网关通常已在运行，可执行：

```
openclaw gateway status
```

### 若未安装服务、或需手动前台运行

```
openclaw gateway run --port 18789 --verbose
```

- 本地控制台：**http://127.0.0.1:18789/**
- 若配置了网关令牌，在 Control UI 设置中粘贴 gateway.auth.token 中的值（或使用向导写入的 connect.params.auth.token）。

**注意**：WhatsApp / Telegram 建议使用 Node 运行网关，不要用 Bun。

### 快速自检（约 2 分钟）

```
openclaw status
openclaw health
```

若有报错，可根据提示回到向导补填认证或检查通道配置。

---

## 五、第四步：第一次对话

### 方式一：在浏览器里聊（最快）

不接任何通道也能用。执行：

```
openclaw dashboard
```

在打开的页面中即可与 agent 对话。或直接访问网关地址：http://127.0.0.1:18789/（若已配置 token 需在 UI 中填写）。

### 方式二：接上 WhatsApp / Telegram 等

- **WhatsApp**：执行 `openclaw channels login`，用手机扫码绑定。
- **Telegram / Discord 等**：在引导中已可配置 token；未配置的可参考官方通道文档。

首次通过 DM 联系时，可能需先**批准配对**，例如：

```
openclaw pairing list whatsapp
openclaw pairing approve whatsapp <code>
```

详见官方文档中的 Pairing 说明。

### 方式三：命令行发一条测试消息

确认网关与认证正常后：

```
openclaw message send --target <你的目标标识> --message "Hello from OpenClaw"
```

目标标识依通道而定（如电话号码、Telegram 用户名等）。

---

## 六、Z.AI API Key 从哪里获取

若在引导中选择 Z.AI（GLM），需要先在 Z.AI 开放平台创建 API Key。

1. **打开 Z.AI 开放平台**：https://z.ai 或 https://z.ai/model-api，注册/登录。
2. **API Key 管理**：https://z.ai/manage-apikey/apikey-list，创建新密钥并复制。
3. **（如需）充值**：https://z.ai/manage-apikey/billing。

在向导中选「Z.AI (GLM 4.7)」后粘贴该 Key，或之后用：

```
openclaw onboard --auth-choice zai-api-key
```

按提示输入；非交互方式：`openclaw onboard --zai-api-key "你的Key"`。

---

## 七、安装后可选步骤

- **更新**：重新执行安装脚本或 `npm i -g openclaw@latest`。
- **切换模型**：`openclaw models set <provider/model>`，例如 `zai/glm-4.7-flash`。
- **调试信息**：`openclaw status --all` 可生成可粘贴的只读状态报告；`openclaw health` 或 `openclaw status --deep` 会探测网关健康。
- **macOS 菜单栏与语音**、**远程访问 / VPN** 等可参考官方平台与网关文档。

---

## 八、从源码安装（开发者）

若需要改代码或参与开发：

```
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm ui:build
pnpm build
openclaw onboard --install-daemon
```

若无全局 openclaw，可用 `pnpm openclaw ...` 执行命令。启动网关示例：

```
node openclaw.mjs gateway run --port 18789 --verbose
```

---

## 相关资源

- 安装更新与 GLM/Z.AI 配置、Getting Started、Install、Wizard、Configuration、FAQ 等详见 OpenClaw 官方文档：https://openclaw.ai

---

**说明**：本文基于 OpenClaw 第一次安装指南整理，便于在移动端阅读与复制命令。如有更新以官方文档为准。
