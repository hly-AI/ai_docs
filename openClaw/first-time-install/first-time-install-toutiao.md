# OpenClaw 从零到首次对话：第一次安装完整教程

**摘要**：本文面向从未安装过 OpenClaw 的读者，从环境要求、一键安装、引导配置到首次与 AI 对话，给出可照做的完整步骤。支持 macOS、Linux、Windows（WSL2），并说明如何用 GLM-4.7 Flash 做默认模型。已安装用户只需更新或改模型，可参考官网文档「安装更新与 GLM/Z.AI 配置」。

---

## 一、环境要求（安装前必看）

- **Node.js 22+**：安装脚本会自动检测，没有会提示安装（macOS 可用 Homebrew，Linux 可用 NodeSource）。
- **系统**：macOS、Linux，或 Windows 下使用 **WSL2**（推荐 Ubuntu）。
- 若从源码构建：需要先安装 **pnpm**。

Windows 用户建议在 WSL2 里按 Linux 步骤操作，体验更稳定。

---

## 二、第一步：安装 OpenClaw CLI

### 2.1 推荐方式：官网一键安装脚本

在终端中执行下面这一行（复制整行）：

```
curl -fsSL https://openclaw.ai/install.sh | bash
```

脚本会自动：检测并安装/确认 Node.js 22+、用 npm 全局安装 openclaw@latest、安装完成后可选是否运行引导向导（模型、网关、通道等）。

**Windows（PowerShell）用户**请执行：

```
iwr -useb https://openclaw.ai/install.ps1 | iex
```

### 2.2 其他安装方式

若本机已有 Node 22+，可手动全局安装：

```
npm install -g openclaw@latest
```

或使用 pnpm：

```
pnpm add -g openclaw@latest
```

安装完成后，**新开一个终端**执行：

```
openclaw --version
```

能输出版本号即表示安装成功。若提示「命令未找到」，多为环境变量 PATH 未配置好，可查阅 OpenClaw 官方安装文档排查。

---

## 三、第二步：运行引导向导（首次必做）

引导向导会帮你配置：**模型与认证**、**网关**、**通道**（如 WhatsApp/Telegram）、**配对与工作区**，并可安装后台服务（推荐）。

在终端执行：

```
openclaw onboard --install-daemon
```

### 3.1 向导里需要选什么

- **网关**：选本地运行，或远程（SSH/其他主机）。
- **认证与模型**（可多选）：
  - **Anthropic（Claude）**：填 API Key 或 setup-token，推荐。
  - **OpenAI（Codex）**：OAuth 订阅。
  - **Z.AI（GLM）**：若要用 GLM-4.7 / GLM-4.7 Flash，选此项并填入 Z.AI API Key（Key 获取见第六节）。
  - 其他：MiniMax、Moonshot、Google、OpenRouter 等按需选择。
- **通道**：WhatsApp（扫码）、Telegram/Discord 等需填 bot token。
- **后台服务**：建议选「是」，安装 launchd（macOS）或 systemd（Linux），网关可常驻运行。
- **网关令牌**：向导会生成并写入 gateway.auth.token，后续 Control UI 等会用到。

只先配「模型与认证」、不配通道也可以，之后随时执行 `openclaw onboard` 或 `openclaw config set` 补充即可。

### 3.2 想用 GLM-4.7 Flash 当默认模型

1. 在引导里选择 **Z.AI (GLM 4.7)**，按提示填入 Z.AI API Key（没有 Key 见第六节）。
2. 引导结束后执行：
   ```
   openclaw models set zai/glm-4.7-flash
   ```
3. 验证：执行 `openclaw models list`，列表中应看到 `zai/glm-4.7-flash` 为默认。

更多 GLM 配置见官网文档「安装更新与 GLM/Z.AI 配置」。

---

## 四、第三步：启动网关并自检

### 4.1 若引导时已安装后台服务

网关一般已在跑，可直接查状态：

```
openclaw gateway status
```

### 4.2 若未装服务或想手动前台运行

```
openclaw gateway run --port 18789 --verbose
```

- 本地控制台地址：**http://127.0.0.1:18789/**
- 若配置了网关令牌，在 Control UI 里粘贴 gateway.auth.token 中的值（或向导写入的 connect.params.auth.token）。

注意：WhatsApp / Telegram 建议用 **Node** 跑网关，不要用 Bun。

### 4.3 快速自检（约 2 分钟）

```
openclaw status
openclaw health
```

有报错可根据提示回到向导补填认证或检查通道。

---

## 五、第四步：第一次对话

### 5.1 在浏览器里聊（最快）

不接任何通道也能用。执行：

```
openclaw dashboard
```

在打开的页面里即可与 agent 对话。也可直接打开：http://127.0.0.1:18789/（若配了 token 需在页面里填写）。

### 5.2 接 WhatsApp / Telegram 等

- **WhatsApp**：执行 `openclaw channels login`，手机扫码绑定。
- **Telegram / Discord**：在引导里可配置 token；未配的可看官网对应通道文档。

首次通过私信联系时，可能要先**批准配对**，例如：

```
openclaw pairing list whatsapp
openclaw pairing approve whatsapp <code>
```

详见官网 Pairing 说明。

### 5.3 命令行发一条测试消息

确认网关和认证都正常后：

```
openclaw message send --target <你的目标标识> --message "Hello from OpenClaw"
```

目标标识按通道来（如电话号码、Telegram 用户名等）。

---

## 六、Z.AI API Key 从哪里获取

在引导里选了 Z.AI（GLM）的话，需要先在 Z.AI 开放平台创建 API Key。

1. 打开 Z.AI 开放平台：https://z.ai 或 https://z.ai/model-api，注册/登录。
2. API Key 管理：https://z.ai/manage-apikey/apikey-list，创建新密钥并复制。
3. 如需充值：https://z.ai/manage-apikey/billing。

在向导里选「Z.AI (GLM 4.7)」后粘贴该 Key。也可以之后补填：

```
openclaw onboard --auth-choice zai-api-key
```

按提示输入；非交互：`openclaw onboard --zai-api-key "你的Key"`。

---

## 七、安装后可选操作

- **更新**：重新执行安装脚本，或 `npm i -g openclaw@latest`。
- **切换模型**：`openclaw models set <provider/model>`，例如 `zai/glm-4.7-flash`。
- **调试**：`openclaw status --all` 可生成可粘贴的只读状态；`openclaw health` 或 `openclaw status --deep` 可查网关健康。
- **macOS 菜单栏、语音唤醒、远程访问/VPN** 等见官网对应文档。

---

## 八、从源码安装（开发者）

需要改代码或参与开发时：

```
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm ui:build
pnpm build
openclaw onboard --install-daemon
```

若无全局 openclaw，可用 `pnpm openclaw ...`。启动网关示例：

```
node openclaw.mjs gateway run --port 18789 --verbose
```

---

## 相关链接

- OpenClaw 官网与文档：https://openclaw.ai
- Z.AI 开放平台：https://z.ai

本文为「OpenClaw 第一次安装指南」的今日头条发布版，内容与官方文档一致，便于在头条内阅读与复制命令。如有更新以官网为准。
