---
verifiedAt: '2026-12-16'
verifiedWith: 'macOS 27.3 (arm64), desktop app 26.1212.41730. Added and switched to TokenFlux in the app, authenticated via an environment variable, and received a Responses reply from gpt-6.2-astra.'
---

# Codex Guide

`Codex` is an AI Agent tool designed for code generation, modification, and review.

The October 11, 2026 test also verified a regular-key Responses request in Codex CLI `0.162.1`. It used a manually configured provider, `CODEX_API_KEY`, and `gpt-6.2-astra` in the ChatGPT group. The request was confirmed in the usage logs.

## Installation

Choose an installation method based on your workflow.

<DocsTabs default-tab="app">
  <DocsTab title="Codex App" name="app">

`Codex App` is suitable for users who prefer a graphical interface.

Choose the installer for your system:

- [Codex App for Windows](https://get.microsoft.com/installer/download/9PLM9XGG6VKS?cid=website_cta_psi)
- [Codex App for macOS (Apple Silicon)](https://persistent.oaistatic.com/codex-app-prod/Codex.dmg)
- [Codex App for macOS (Intel)](https://persistent.oaistatic.com/codex-app-prod/Codex-latest-x64.dmg)
- [Linux desktop installation guide (preview)](https://learn.chatgpt.com/docs/linux/linux-app)

After downloading, follow the system prompts to install and launch it.

  </DocsTab>

  <DocsTab title="Codex CLI" name="cli">

`Codex CLI` is recommended for terminal usage.

Installation:

```bash
npm install -g @openai/codex
```

Verify installation:

```bash
codex --help
```

If the command prints help information, installation succeeded.

  </DocsTab>

  <DocsTab title="Run with npx" name="npx">

Without global installation, you can run `Codex` on demand with `npx`.

```bash
npx @openai/codex
```

On first run, `npx` downloads and executes `Codex` automatically. This is useful when:

- You do not want to modify the global environment.
- You only need to run it once on a machine.
- You want to test whether the CLI meets your needs.

If you use it frequently later, global installation is recommended for faster startup.

  </DocsTab>
</DocsTabs>

## Connect to TokenFlux

After installation, choose one of the following methods to connect `Codex` to `TokenFlux`.

<DocsTabs default-tab="cc-switch-setup">
  <DocsTab title="Use CC-Switch" name="cc-switch-setup">

1. [Install CC-Switch](/en/docs/agents/cc-switch#installation) and [create an API key](/en/docs/tokenflux/create-apikey).
2. In the key list, open **More** for that key and choose **Import to CCS**. Select **Codex** and your model, then confirm the import in CC-Switch. For details, see [Add a Provider](/en/docs/agents/cc-switch#add-a-provider).
3. On the **Codex** page in CC-Switch, switch to the imported TokenFlux provider, then restart Codex CLI or the desktop app.

  </DocsTab>

  <DocsTab title="Codex App Setup" name="app-setup">

[Create an API key](/en/docs/tokenflux/create-apikey) in a group that offers your model and supports the Responses API. The screenshots show macOS. If **Model Providers** is missing from Settings, use the Manual Setup tab.

**Add a custom provider**

Open the app settings. Under **Coding**, click **Model Providers** (1), click **Add** (2), and select **Gateway or custom provider** (3).

<div style="text-align: center;">
  <img src="/images/codex/01-add-provider.png" width="960" alt="Model Providers, Add, and Gateway or custom provider marked in order" />
</div>

Open the **Authentication** dropdown (4) and select **Environment variable** (5).

<div style="text-align: center;">
  <img src="/images/codex/02-authentication.png" width="555" alt="Authentication dropdown and Environment variable option marked" />
</div>

**Fill in and save the provider**

1. Enter `TokenFlux` for **Name**.
2. Enter `https://tokenflux.dev/v1` for **Base URL**.
3. Enter the variable name `TOKENFLUX_API_KEY` for **API key environment variable**.
4. Enable **Set as current provider** to switch to TokenFlux immediately. You can also leave it off and switch later.
5. Click **Save**.

<div style="text-align: center;">
  <img src="/images/codex/03-provider-configuration.png" width="620" alt="Completed TokenFlux form with the name, URL, environment variable name, current provider toggle, and Save button marked" />
</div>

**Launch the app with your API key**

Quit the app completely (`⌘Q` on macOS), then follow the instructions for your operating system.

**Windows**

1. In the Start menu, search for and open **Edit environment variables for your account**.
2. Under **User variables**, click **New**. Enter `TOKENFLUX_API_KEY` as the variable name and paste your API key as the value. Click **OK** in both dialogs to save.
3. Reopen the app from the Start menu. If it still reports a missing environment variable, sign out of Windows, sign back in, and reopen the app.

**macOS**

Run this command in `zsh`. Paste your key at the prompt and press Enter. The terminal hides the key as you enter it.

```zsh
(
  read -rs 'tokenflux_key?TokenFlux API Key: ' &&
    [[ -n "$tokenflux_key" ]] &&
    printf '\n' &&
    open -b com.openai.codex --env "TOKENFLUX_API_KEY=$tokenflux_key"
)
```

**Linux**

After installing the desktop preview, run this command in `bash`. Paste your key at the prompt and press Enter.

```bash
(
  IFS= read -rs -p 'TokenFlux API Key: ' tokenflux_key &&
    [[ -n "$tokenflux_key" ]] &&
    printf '\n' &&
    TOKENFLUX_API_KEY="$tokenflux_key" chatgpt
)
```

The macOS and Linux commands supply the key for a single app launch. Run the command again after quitting the app.

**Switch providers and test the connection**

If you left **Set as current provider** off, return to **Model Providers**, click **…** next to **TokenFlux** (1), and select **Switch provider** (2).

<div style="text-align: center;">
  <img src="/images/codex/04-switch-provider.png" width="370" alt="Provider menu button and Switch provider option marked" />
</div>

Click **New chat**. Click the current model at the bottom right of the composer (1), then click the model name in the popover (2) to open **Select model**. Choose a model available to your key’s group. This example uses **6.2 Astra** (3).

<div style="text-align: center;">
  <img src="/images/codex/05-model-menu.png" width="610" alt="Current model button and popover control for opening the model list marked" />
</div>

<div style="text-align: center;">
  <img src="/images/codex/06-select-model.png" width="530" alt="6.2 Astra marked in the Select model list" />
</div>

Send `Reply with OK`. A reply confirms the connection.

  </DocsTab>

  <DocsTab title="Manual Setup" name="manual-setup">

**Step 1: Locate the config directory**

The local config directory for `Codex` is:

- Windows: `%userprofile%\.codex`
- macOS / Linux: `~/.codex`

Codex CLI and official IDE extensions share the `config.toml` configuration layer. When using Codex via Zed's external Agent, configuration loading depends on the installed integration version.

Start `Codex` or `Codex App` once first so it can initialize the config directory automatically.

**Step 2: Write `config.toml`**

Use `gpt-6.2-astra` or `gpt-6.2-sol`, depending on the models supported by your key’s group. The example below uses `gpt-6.2-astra`.

Create or edit `config.toml` in the config directory, and make sure the following content is near the top of the file:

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

**Step 3: Write `auth.json`**

Create or edit `auth.json` in the same directory:

```json
{
  "OPENAI_API_KEY": "YOUR_TOKENFLUX_API_KEY"
}
```

Replace `YOUR_TOKENFLUX_API_KEY` with your actual API key.

**WebSocket version (optional)**

To use WebSocket, merge `supports_websockets = true` into the existing `[model_providers.tokenflux]` table and enable `responses_websockets_v2` under `[features]`. The following shows the merged provider configuration; keep only one copy of each table in the file.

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

**Sandbox network access (optional)**

If you use the `workspace-write` sandbox and need commands inside it to access the network, set the following in the `[sandbox_workspace_write]` table in `config.toml`:

```toml
[sandbox_workspace_write]
network_access = true
```

This controls network access for sandboxed commands, not Codex's own connection to the model API. See the [official configuration reference](https://developers.openai.com/codex/config-reference) for other sandbox modes and network settings.

  </DocsTab>
</DocsTabs>

## About Remote Compaction

`Codex` compacts conversation history when a long session approaches the context limit. The compaction method depends on the client version, provider capability settings, and server support.

This guide retains `name = "OpenAI"` for compatibility with existing configurations. Some versions use that name to select default capabilities; current versions also support explicit provider capability settings, so the display name alone does not determine whether compaction is remote. The remote protocol also changes between versions: the 0.162 series includes an implementation that sends `compaction_trigger` through Responses requests.

If compaction fails, record the Codex version, group, model, and full error, then follow [How to Report a Problem](/en/docs/troubleshooting#how-to-report-a-problem). Provider capability fields are listed in the [official configuration reference](https://developers.openai.com/codex/config-reference).

<!--
## 1M Context Window

The `ChatGPT` groups now fully support a one-million-token context, and enabling it is recommended.

### Install the Skill

Clone it into the `Codex` user skill directory:

```bash
git clone https://github.com/smartcmd/codex-context-window.git ~/.codex/skills/codex-context-window
```

You can also send the following to `Codex` and let it handle installation and configuration:

```text
Install this skill: https://github.com/smartcmd/codex-context-window

Then set the context window of gpt-6.2-astra to 1M, with the auto-compaction threshold at 900k.
```

### Configure the Models

Start a new task so `Codex` discovers the skill, then send:

```text
Set the context window of gpt-6.2-astra to 1M, with the auto-compaction threshold at 900k.
```

The skill confirms the target models, raw window size, effective-window percentage, and auto-compaction policy before writing anything. Leave the effective percentage at its default of `95%` (a 1M raw window gives `950000` usable tokens, matching the status bar display). Restart `Codex` once it is done.

### Verify It Took Effect

- `Codex App`: enable **Show context window usage** under **Settings → General → Editor**, then start a new message to see the window size.
- `Codex CLI`: run `/status` and check the **Context window** field.

-->

## About codex-auto-review

GPT groups on this site currently redirect `codex-auto-review` to `gpt-6.2-sol` by default.

To use another model, configure a model redirect for your key on the [API keys page](https://tokenflux.dev/keys). The target model must be available in the selected group; check its price in the [model marketplace](https://tokenflux.dev/models).
