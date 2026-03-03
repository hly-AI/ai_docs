# OpenClaw 第一次安装｜Mac 从零到和 AI 聊天

从来没装过 OpenClaw？照着做就能从安装到第一次对话搞定。

📌 **环境**：Mac，Node.js 22+（脚本会检查）

🔧 **第一步** 终端执行：
```
curl -fsSL https://openclaw.ai/install.sh | bash
```
有 Node 22+ 也可：`npm i -g openclaw@latest`。装完新开终端输 `openclaw --version` 有版本号就对。

🎯 **第二步** 跑引导：`openclaw onboard --install-daemon`。选网关(本地)、模型(Claude/OpenAI/Z.AI)、通道、后台服务选「是」。用 GLM-4.7 Flash：选 Z.AI 填 Key，完后 `openclaw models set zai/glm-4.7-flash`。

✅ **第三步** 网关：`openclaw gateway status` 看是否在跑；没装就 `openclaw gateway run --port 18789 --verbose`，浏览器开 http://127.0.0.1:18789/。自检：`openclaw status`、`openclaw health`。

💬 **第四步** 对话：`openclaw dashboard` 在网页里和 AI 聊。接 WhatsApp：`openclaw channels login` 扫码。

🔑 **Z.AI Key**：z.ai/model-api 登录 → z.ai/manage-apikey/apikey-list 创建复制，引导选 Z.AI 粘贴或 `openclaw onboard --auth-choice zai-api-key`。

更多 openclaw.ai  #OpenClaw #AI助手 #Mac #Claude #GLM #安装教程
