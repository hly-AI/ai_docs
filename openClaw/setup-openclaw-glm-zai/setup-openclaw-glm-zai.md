---
summary: "OpenClaw 安装更新与 GLM/Z.AI 配置常见问题汇总"
read_when:
  - 安装或更新 OpenClaw
  - 配置 GLM-4.7 / GLM-4.7 Flash
  - 获取 Z.AI API Key
title: "OpenClaw 安装更新与 GLM/Z.AI 配置指南"
---

# OpenClaw 安装更新与 GLM/Z.AI 配置指南

本文档整理安装更新 OpenClaw、配置 GLM 模型及获取 Z.AI API Key 的常见问题与操作步骤。若你是**第一次安装**，建议先看 [第一次安装指南](/help/first-time-install)。

---

## 一、如何安装与更新 OpenClaw

### 推荐：使用官网安装脚本升级

在终端执行（会检测已有安装并就地升级）：

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

- 若不想再次运行引导向导，可加 `--no-onboard`：
  ```bash
  curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard
  ```
- 若你是**从源码（git）安装**的，可用：
  ```bash
  curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method git --no-onboard
  ```
  脚本只会在工作区干净时执行 `git pull --rebase`。

### 全局安装（npm / pnpm）

若当初使用 npm 或 pnpm 全局安装，可直接升级：

```bash
npm i -g openclaw@latest
```

或：

```bash
pnpm add -g openclaw@latest
```

### 升级后建议

```bash
openclaw doctor
openclaw gateway restart   # 若网关在运行
openclaw health
```

切换更新通道：`openclaw update --channel beta`（beta）；`openclaw update --channel stable`（稳定版）。

更多说明见 [Updating](/install/updating)。

---

## 二、如何让 OpenClaw 使用 GLM-4.7 Flash

智谱 / Z.AI 的 Flash 版本模型 ID 为 **`glm-4.7-flash`**。在 OpenClaw 中通过 **Z.AI** 使用，写作 **`zai/glm-4.7-flash`**。

### 1. 配置 Z.AI API Key（若尚未配置）

```bash
openclaw onboard --auth-choice zai-api-key
```

或非交互方式：

```bash
openclaw onboard --zai-api-key "你的Z.AI_API_KEY"
```

也可在 `~/.openclaw/openclaw.json` 中配置 `env.ZAI_API_KEY`，或设置环境变量 `ZAI_API_KEY`。

### 2. 将默认模型设为 GLM-4.7 Flash

**方式 A：使用 CLI**

```bash
openclaw models set zai/glm-4.7-flash
```

**方式 B：编辑配置文件**

编辑 `~/.openclaw/openclaw.json`，例如：

```json5
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-4.7-flash"
      },
      "models": {
        "zai/glm-4.7-flash": { "alias": "GLM-4.7 Flash" }
      }
    }
  }
}
```

### 3. 验证

```bash
openclaw models list
```

确认默认或列表中为 `zai/glm-4.7-flash` 后即可正常使用。

**说明**：GLM-4.7 Flash 为轻量 30B 级版本，上下文 200K，适合对延迟和成本敏感的场景；需要更强推理时可使用 `zai/glm-4.7`。

更多见 [GLM Models](/providers/glm)、[Z.AI](/providers/zai)。

---

## 三、Z.AI API Key 从哪里获取

`openclaw onboard --auth-choice zai-api-key` 使用的 Key 来自 **Z.AI 开放平台**。

### 获取步骤

1. **打开 Z.AI 开放平台**
   - 官网：**https://z.ai**
   - 模型 API / 开放平台：**https://z.ai/model-api**
   - 在此注册或登录账号。

2. **进入 API Key 管理页**
   - 直接打开：**https://z.ai/manage-apikey/apikey-list**
   - 或在站内找到「API 密钥 / API Keys / 密钥管理」等入口。

3. **创建并复制 Key**
   - 在页面中创建新的 API 密钥。
   - 复制生成的 Key（格式可能为 `{API Key ID}.{secret}` 或类似 `sk-...`），勿泄露或提交到代码库。

4. **（如需）充值**
   - 若提示余额不足，可前往 **https://z.ai/manage-apikey/billing** 充值。

### 在 OpenClaw 中使用

拿到 Key 后执行：

```bash
openclaw onboard --auth-choice zai-api-key
```

按提示粘贴 Key；或非交互：

```bash
openclaw onboard --zai-api-key "你复制的API_Key"
```

官方开发文档：**https://docs.z.ai**（可查 API 用法与计费）。

---

## 四、项目内版本与插件同步（维护者参考）

若在仓库内将 CHANGELOG 已更新为新版本（如 2026.1.31），而 `package.json` 仍为旧版本，可：

1. 将根目录 `package.json` 的 `version` 改为与 CHANGELOG 顶部一致。
2. 执行扩展版本同步：
   ```bash
   pnpm plugins:sync
   ```
   或：`npx tsx scripts/sync-plugin-versions.ts`

详见 [Release Checklist](/reference/RELEASING)。

---

## 相关文档

- [Updating](/install/updating) — 更新与回滚
- [GLM Models](/providers/glm) — GLM 模型概览
- [Z.AI](/providers/zai) — Z.AI 配置说明
- [Configuration](/gateway/configuration) — 完整配置参考
- [FAQ](/help/faq) — 常见问题
