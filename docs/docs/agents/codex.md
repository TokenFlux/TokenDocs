---
verifiedAt: '2026-12-16'
verifiedWith: 'macOS 27.3（arm64），桌面 App 26.1212.41730。通过图形界面添加并切换至 TokenFlux，使用环境变量认证，gpt-6.2-astra 经 Responses 返回测试回复。'
---

# Codex 使用指南

`Codex` 是一款专为代码生成、修改和审查设计的 AI Agent 工具。

2026-10-11 也使用 Codex CLI `0.162.1` 验证过普通 Key 的 Responses 请求。测试使用手动供应商配置和 `CODEX_API_KEY`，模型为 ChatGPT 分组的 `gpt-6.2-astra`，已核对使用记录。

## 安装

根据使用习惯选择安装方式。

<DocsTabs default-tab="app">
  <DocsTab title="Codex App" name="app">

`Codex App` 适合使用图形界面的用户。

按系统选择对应安装包：

- [Codex App for Windows](https://get.microsoft.com/installer/download/9PLM9XGG6VKS?cid=website_cta_psi)
- [Codex App for macOS (Apple Silicon)](https://persistent.oaistatic.com/codex-app-prod/Codex.dmg)
- [Codex App for macOS (Intel)](https://persistent.oaistatic.com/codex-app-prod/Codex-latest-x64.dmg)
- [Linux 桌面版安装指南（预览版）](https://learn.chatgpt.com/docs/linux/linux-app)

下载完成后，按照系统提示完成安装并启动即可。

  </DocsTab>

  <DocsTab title="Codex CLI" name="cli">

推荐在终端中使用 `Codex CLI`。

安装方式：

```bash
npm install -g @openai/codex
```

验证安装：

```bash
codex --help
```

命令能正常输出帮助信息即表示安装成功。

  </DocsTab>

  <DocsTab title="npx 直接调用" name="npx">

无需全局安装，可直接使用 `npx` 按需调用 `Codex`。

```bash
npx @openai/codex
```

第一次运行时，`npx` 会自动下载并执行 `Codex`。适合以下场景：

- 不想改动全局环境
- 在某台机器上按需运行一次
- 验证 CLI 是否满足需求

如果使用频率较高，建议全局安装以加快启动速度。

  </DocsTab>
</DocsTabs>

## 导入

安装完成后，任选一种方式将 `Codex` 接入 `TokenFlux`。

<DocsTabs default-tab="cc-switch-setup">
  <DocsTab title="使用 CC-Switch" name="cc-switch-setup">

1. [安装 CC-Switch](/docs/agents/cc-switch#安装说明)并[创建 API Key](/docs/tokenflux/create-apikey)。
2. 在密钥列表打开该 Key 的“更多”，选择“导入到 CCS”，选择 **Codex** 和要使用的模型，在 CC-Switch 中确认导入。详细步骤见 [添加供应商](/docs/agents/cc-switch#添加供应商)。
3. 在 CC-Switch 的 **Codex** 页面切换至刚导入的 TokenFlux 供应商，然后重启 Codex CLI 或桌面 App。

  </DocsTab>

  <DocsTab title="Codex App 图形配置" name="app-setup">

先[创建 API Key](/docs/tokenflux/create-apikey)，分组选包含目标模型且支持 Responses 接口的分组。截图来自 macOS。若设置中找不到 **Model Providers**，可使用「手动填写」配置。

**添加自定义提供商**

打开 App 的设置，在 **Coding** 下点 **Model Providers**（①），再点 **Add**（②），选择 **Gateway or custom provider**（③）。

<div style="text-align: center;">
  <img src="/images/codex/01-add-provider.png" width="960" alt="依次圈出 Model Providers、Add 和 Gateway or custom provider" />
</div>

打开 **Authentication** 的下拉菜单（④），选择 **Environment variable**（⑤）。

<div style="text-align: center;">
  <img src="/images/codex/02-authentication.png" width="555" alt="认证下拉菜单及 Environment variable 选项已圈出" />
</div>

**填写并保存**

1. **Name** 填 `TokenFlux`。
2. **Base URL** 填 `https://tokenflux.dev/v1`。
3. **API key environment variable** 填变量名 `TOKENFLUX_API_KEY`。
4. 要立即切换至 TokenFlux，打开 **Set as current provider**。也可保持关闭，稍后再切换。
5. 点 **Save**。

<div style="text-align: center;">
  <img src="/images/codex/03-provider-configuration.png" width="620" alt="已填写的 TokenFlux 表单，按编号圈出名称、地址、环境变量名、当前提供商开关和保存按钮" />
</div>

**让 App 读取 API Key**

完全退出 App（macOS 按 `⌘Q`），再按系统操作。

**Windows**

1. 在开始菜单搜索并打开「编辑帐户的环境变量」。
2. 在「用户变量」下点「新建」，变量名填 `TOKENFLUX_API_KEY`，变量值粘贴实际的 Key，依次点「确定」保存并关闭窗口。
3. 从开始菜单重新打开 App。如果仍提示缺少环境变量，注销 Windows 后重新登录，再打开 App。

**macOS**

在终端的 `zsh` 中运行以下命令。在提示处粘贴 Key 并按回车，输入时终端会隐藏 Key。

```zsh
(
  read -rs 'tokenflux_key?TokenFlux API Key: ' &&
    [[ -n "$tokenflux_key" ]] &&
    printf '\n' &&
    open -b com.openai.codex --env "TOKENFLUX_API_KEY=$tokenflux_key"
)
```

**Linux**

安装桌面预览版后，在 `bash` 中运行以下命令。按提示粘贴 Key 并按回车。

```bash
(
  IFS= read -rs -p 'TokenFlux API Key: ' tokenflux_key &&
    [[ -n "$tokenflux_key" ]] &&
    printf '\n' &&
    TOKENFLUX_API_KEY="$tokenflux_key" chatgpt
)
```

macOS 和 Linux 上的命令只给本次启动的 App 提供 Key。完全退出后，重新运行对应命令。

**切换并验证**

如果保存时没有打开 **Set as current provider**，回到 **Model Providers**，点 **TokenFlux** 右侧的 **…**（①），选 **Switch provider**（②）。

<div style="text-align: center;">
  <img src="/images/codex/04-switch-provider.png" width="370" alt="圈出提供商右侧的更多按钮及 Switch provider 选项" />
</div>

点 **New chat**。在输入框右下角点当前模型（①），再点弹窗里的模型名（②），打开 **Select model** 列表。选择 Key 所属分组支持的模型，实测示例选 **6.2 Astra**（③）。

<div style="text-align: center;">
  <img src="/images/codex/05-model-menu.png" width="610" alt="圈出输入框的当前模型按钮，以及弹窗中展开模型列表的入口" />
</div>

<div style="text-align: center;">
  <img src="/images/codex/06-select-model.png" width="530" alt="在 Select model 列表中圈出 6.2 Astra" />
</div>

发送 `只回复 OK`。收到回复即可确认连接成功。

  </DocsTab>

  <DocsTab title="手动填写" name="manual-setup">

**第一步：确认配置目录**

`Codex` 的本地配置目录为：

- Windows：`%userprofile%\.codex`
- macOS / Linux：`~/.codex`

Codex CLI 与官方 IDE 扩展共享 `config.toml` 配置层。通过 Zed 的 Codex 外部 Agent 使用时，配置读取方式取决于所安装的集成版本。

建议先启动一次 `Codex` 或 `Codex App`，让程序自动初始化配置目录。

**第二步：写入 `config.toml`**

模型可选择 `gpt-6.2-astra` 或 `gpt-6.2-sol`，以 Key 所属分组支持的模型为准。下面以 `gpt-6.2-astra` 为例。

在配置目录中创建或编辑 `config.toml`，确保以下内容位于文件开头：

```toml
model_provider = "tokenflux"
model = "gpt-6.2-astra"
review_model = "gpt-6.2-astra"
model_reasoning_effort = "xhigh"

[model_providers.tokenflux]
name = "OpenAI"
base_url = "https://tokenflux.dev/v1"
wire_api = "responses"
requires_openai_auth = true
```

**第三步：写入 `auth.json`**

在同一目录中创建或编辑 `auth.json`：

```json
{
  "OPENAI_API_KEY": "YOUR_TOKENFLUX_API_KEY"
}
```

将 `YOUR_TOKENFLUX_API_KEY` 替换为实际的 API Key。

**WebSocket 版本（可选）**

如需使用 WebSocket 协议，将 `supports_websockets = true` 合并到现有的 `[model_providers.tokenflux]` 表中，并在 `[features]` 中开启 `responses_websockets_v2`。下面展示合并后的供应商配置；同一张表在文件中只保留一份。

```toml
[model_providers.tokenflux]
name = "OpenAI"
base_url = "https://tokenflux.dev/v1"
wire_api = "responses"
requires_openai_auth = true
supports_websockets = true

[features]
responses_websockets_v2 = true
```

**沙箱网络访问（可选）**

使用 `workspace-write` 沙箱且需要让其中运行的命令联网时，在 `config.toml` 的 `[sandbox_workspace_write]` 表中设置：

```toml
[sandbox_workspace_write]
network_access = true
```

该设置控制沙箱内命令的网络访问，不控制 Codex 自身连接模型 API。其他沙箱模式和网络设置见 [官方配置参考](https://developers.openai.com/codex/config-reference)。

  </DocsTab>
</DocsTabs>

## 远程压缩

`Codex` 会在长对话接近上下文上限时压缩历史。压缩方式取决于客户端版本、供应商能力配置和服务端支持。

本页保留 `name = "OpenAI"` 以兼容已有配置。部分版本会据此选择默认能力；当前版本也支持显式配置供应商能力，不能仅凭显示名判断是否使用远程压缩。远程压缩协议也随版本变化，例如 0.162 系列包含通过 Responses 请求发送 `compaction_trigger` 的实现。

遇到压缩失败时，请记录 Codex 版本、分组、模型和完整报错，按 [排障](/docs/troubleshooting#怎么反馈) 反馈。供应商能力字段见 [官方配置参考](https://developers.openai.com/codex/config-reference)。

<!--
## 1M 上下文窗口

`ChatGPT` 分组已全面支持 100 万上下文，推荐开启。

### 安装 Skill

克隆到 `Codex` 的用户 Skill 目录：

```bash
git clone https://github.com/smartcmd/codex-context-window.git ~/.codex/skills/codex-context-window
```

也可以把下面这段直接发给 `Codex`，让它自己完成安装和配置：

```text
安装这个 Skill：https://github.com/smartcmd/codex-context-window

然后将 gpt-6.2-astra 的上下文窗口调整为 1M，自动压缩阈值设置为 900k。
```

### 配置模型

新开一个任务让 `Codex` 发现 Skill，然后发送：

```text
将 gpt-6.2-astra 的上下文窗口调整为 1M，自动压缩阈值设置为 900k。
```

Skill 会依次确认目标模型、原始窗口大小、有效窗口比例和自动压缩策略，确认后才写入配置。有效比例保持默认的 `95%` 即可（1M 原始窗口对应可用上下文为 `950000` token，状态栏显示折算后的数值）。配置完成后重启 `Codex`。

### 确认是否生效

- `Codex App`：在 **设置 → 常规 → 编辑器** 中开启 **显示上下文窗口使用情况**，新开一条消息即可看到窗口大小。
- `Codex CLI`：输入 `/status`，在输出中查看 **Context window**。

-->

## codex-auto-review

本站 GPT 分组当前默认将 `codex-auto-review` 重定向到 `gpt-6.2-sol`。

如需使用其他模型，可以在 [API 密钥页面](https://tokenflux.dev/keys) 设置该 Key 的模型重定向。目标模型须在所选分组中可用，价格可在 [模型广场](https://tokenflux.dev/models) 查看。
