# OpenClaw 安装更新 + GLM/Z.AI 配置｜一篇搞懂

想升级？想**免费用** GLM-4.7 Flash？Z.AI Key 从哪拿？这篇写清楚。**第一次安装**先看《第一次安装》～

📌 **一、安装/更新** 官网脚本：`curl -fsSL https://openclaw.ai/install.sh | bash`。不跑引导加 `bash -s -- --no-onboard`；git 装的加 `--install-method git --no-onboard`。npm/pnpm 全局：`npm i -g openclaw@latest`。升级后 `openclaw doctor`、`openclaw gateway restart`、`openclaw health`。换通道：`openclaw update --channel beta` 或 `stable`。

🎯 **二、GLM-4.7 Flash（免费）** 模型 ID：`zai/glm-4.7-flash`，有免费额度。配 Key：`openclaw onboard --auth-choice zai-api-key` 或 `--zai-api-key "Key"`，可写进 ~/.openclaw/openclaw.json。设默认：`openclaw models set zai/glm-4.7-flash`。验证 `openclaw models list`。Flash 30B/200K，要更强用 `zai/glm-4.7`。

🔑 **三、Z.AI Key（免费领取）** z.ai/model-api 登录 → z.ai/manage-apikey/apikey-list 创建复制 Key，有免费额度，用完可 z.ai/manage-apikey/billing 充值。`openclaw onboard --auth-choice zai-api-key`。文档 docs.z.ai。

📝 `npm i -g openclaw@latest`、`openclaw models set zai/glm-4.7-flash`、`openclaw status`。openclaw.ai

#OpenClaw #GLM #免费大模型 #AI助手 #安装教程 #Mac
