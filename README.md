# Cliprise

Explore image, video and voiceover options in an AI assistant with your [Cliprise](https://www.cliprise.app) account. Check current prices, find a compatible model and retrieve your private results from the same conversation.

**Server** / `https://mcp.cliprise.app/mcp`

**Transport** / Streamable HTTP with OAuth

## Connect your account

1. Choose **Read access** to explore the catalog and retrieve results, or **Generation** to create media using your Cliprise credits.
2. Add one Cliprise configuration to your client. Merge the Cliprise entry into your settings and keep any unrelated servers.
3. Sign in to Cliprise from your client. Check the requesting app, account and permissions. If you want generation, review the spending permission and set an optional maximum per request. Choose **Allow access and spending** only if you agree.
4. For read access, ask "Show my Cliprise History without starting a job." For generation, ask "Which Cliprise models can my account run? Do not create a job." Look for `list_account_models` in the tool activity.

Never paste a password, API key, authorization link or private result URL into chat. You can review or revoke access in [Connected apps](https://mcp.cliprise.app/agent/connections).

## Generation

These settings request permission to check prices and generate media with eligible standard Cliprise credits. A previous read-only connection keeps its permissions. Authenticate the new configuration through your client to give fresh consent. Keep your client's tool approvals enabled.

| Client | Configuration | Where to use it |
| --- | --- | --- |
| Codex | [TOML](generation/codex.toml) | In MCP settings, open `config.toml` and add the Cliprise server section. |
| Claude Code | [JSON](generation/claude-code.json) | Merge the server into your project's `.mcp.json`. Use `/mcp` in Claude Code or run [`claude mcp login cliprise`](https://code.claude.com/docs/en/mcp#authenticate-from-the-command-line) in the project terminal. Each collaborator signs in separately. |
| Cursor | [Install in Cursor](https://cursor.com/install-mcp?name=cliprise&config=eyJ1cmwiOiJodHRwczovL21jcC5jbGlwcmlzZS5hcHAvbWNwIiwiYXV0aCI6eyJDTElFTlRfSUQiOiJjbGlwcmlzZS1jdXJzb3IiLCJzY29wZXMiOlsiYmFsYW5jZTpyZWFkIiwibGlicmFyeTpyZWFkIiwiam9iczpyZWFkIiwicmVzdWx0czpyZWFkIiwib2ZmbGluZV9hY2Nlc3MiLCJxdW90ZXM6cmVhZCIsImpvYnM6Y3JlYXRlIl19fQ%3D%3D) / [JSON](generation/cursor.json) | Review the server and OAuth scopes in the editor, then authenticate. |
| VS Code | [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522cliprise%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.cliprise.app%252Fmcp%2522%252C%2522headers%2522%253A%257B%2522X-Cliprise-Capability%2522%253A%2522generation%2522%257D%257D) / [JSON](generation/vscode.json) | Review the editor configuration. For manual setup, run **MCP: Open User Configuration**. Keep the header that requests the generation option at login. |
| Gemini CLI | [JSON](generation/gemini.json) | Follow the [Gemini CLI setup](#gemini-cli) to opt in separately. |
| OpenClaw | [JSON](generation/openclaw.json) | Merge into your private, single-user configuration. For [standalone sign-in](https://docs.openclaw.ai/cli/mcp/transports), run `openclaw mcp login cliprise` on the same computer as the browser. The example uses a local OAuth return on port 8989. |

Review the server settings before installing. If you already have a Cliprise entry, compare it with the JSON first. See the [Cursor install guide](https://cursor.com/docs/mcp/install-links) or [VS Code install guide](https://code.visualstudio.com/api/extension-guides/ai/mcp) for details.

In ChatGPT, use the generation-enabled Cliprise connection where available. If your workspace supports custom MCP servers, add the server URL above and choose OAuth. Check that the consent includes generation. Availability depends on your client, plan and workspace. Cliprise 1.0.0 was submitted to the ChatGPT directory on 22 December 2026. It is in review and has not been published.

### Cursor on the web

The install button above opens the editor. Cloud Agents use a [separate sign-in](https://docs.grok.com/build/agents-window/mcp). In [Cursor Plugins](https://cursor.com/dashboard/plugins), choose **Create** → **Custom MCP** for your own account. If Cliprise is already listed, use that entry.

1. Choose **HTTP**, name the server `cliprise` and enter `https://mcp.cliprise.app/mcp`.
2. Set the OAuth client ID to `cliprise-cursor`. Leave the client secret and custom headers empty.
3. Open [your MCP servers](https://cursor.com/dashboard/plugins/mcp), select **Authenticate** and review the permissions. Cancel if spending is offered and you only want read access.
4. Check for **Connected** and make sure **cliprise** is selected in the agent's MCP menu. Check the available tools before requesting a quote.

### VS Code Desktop

The VS Code button uses a browser redirect to open the desktop app. If the editor at vscode.dev reports **Failed to fetch**, open VS Code Desktop and use the settings above. Keep browser protections enabled. Finish Cliprise sign-in in the browser, then check **MCP: List Servers** in the desktop app. Copilot Chat has its own sign-in.

### Check your permissions

Keep the terminal open until the client confirms sign-in. If the browser says **Connection unavailable**, check the connection in the client first. If it still needs authentication, start a fresh sign-in from the same client and profile. Use the new browser tab and the same Cliprise account.

Look for `get_cliprise_balance` and `quote_generation` to check standard credit prices. If Codex or another client offers only `get_api_balance` and catalog tools, that connection can read API credits but cannot submit a job. A quoted price applies to one request. Review the separate spending limit when granting access.

To check the connection without spending Cliprise credits, ask “Check my standard balance and quote one square Z Image of a ceramic cup. Do not generate anything.” A quote alone creates no job. Your assistant's own usage terms still apply.

### Try it

- **Get a price** / "Quote a portrait photo of a ceramic vase in soft daylight. Do not start a job."
- **Create a video** / "Use Cliprise to create a cinematic shot of a red sports car on the Monaco waterfront at sunrise. Use a text-to-video model. Return the private video here."
- **Play a saved voiceover** / "Find my latest completed voiceover and retrieve the MP3 without creating a job."
- **Recover a result** / "Find my last completed video in Cliprise History and retrieve it without starting another job."

A quote checks the current Cliprise price. Start with text. Use reference files only for operations explicitly offered by your connection. If a submission has an unknown outcome, check its status before issuing another request. A client may show a private download link when inline playback is unavailable.

### Spending and privacy

Check the balance named on your consent screen. An available-balance approval can spend credits you add later, subject to your optional limit and the operations available to your account. An approved request can spend credits without another Cliprise prompt. Existing fixed approvals keep their limits. Connecting does not purchase credits or enable automatic purchases.

The assistant receives the results you request. Use a private conversation for private media. Revoke a connection in Connected apps if you no longer want it to access your account.

## Existing connections

To authorize standard Cliprise credits, connect again from your client and review the new permission. Use `get_cliprise_balance` to see the eligible amount. Check whether your connection includes subscription credits only or also supports credit packs. Daily free credits are excluded. Existing API permissions and balances stay separate. There is no conversion or automatic fallback. Check the account and optional per-request limit before allowing spending. Your assistant may still ask for confirmation.

For an existing result, use History or ask for Generations in your private Library. Open the download while signed in to the same account. If the link expires, ask for a fresh link to the same job. You do not need to generate it again.

## Select private media

Keep your existing subscription connection for text prompts. If an operation needs private files and your connection lacks permission, reconnect and select “Use private media for generation”. You choose which files to use.

For supported edits, choose an eligible image or video you generated in Cliprise. For motion control or audio-to-video, choose an image first, then check the latest eligible video or audio upload and its measured duration. Ask for a price before submitting. If the file changes, select it again and request a new price. Available operations depend on your account, files and optional spending limit.

## Read access

For read access, use the [Cursor](clients/cursor.json), [OpenClaw](clients/openclaw.json) or [Gemini CLI](gemini-extension.json) read profile. Review the permissions at sign-in. If the screen offers spending and you only want to read, cancel.

The [basic VS Code settings](clients/vscode.json) let the editor discover permissions. **VS Code can request generation even with the basic settings.** If the server is stopped, open [MCP: List Servers](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers), select **cliprise** and choose **Start Server**. If prompted, review the account and permissions before continuing. Signing in to an editor or Copilot is separate from authorizing Cliprise.

Use OpenClaw on a private, single-user installation. A shared Gateway can expose the connected account to other users. For Cursor or Grok Build, check the editor sign-in separately if chat is unavailable.

### Claude Code

Run `claude --version` in the same terminal you use for the project. Claude Code 2.1.346 preserved the [configured OAuth scopes](https://code.claude.com/docs/en/mcp#restrict-oauth-scopes) in our Windows checks. Version 1.0.72 accepted the settings through `mcp add-json` but dropped the scopes. Use a version that preserves them. For read access, set the Cliprise entry in `.mcp.json` as follows.

```json
{
  "mcpServers": {
    "cliprise": {
      "type": "http",
      "url": "https://mcp.cliprise.app/mcp",
      "oauth": {
        "scopes": "balance:read library:read jobs:read results:read offline_access"
      }
    }
  }
}
```

For spending access, use the [generation profile](generation/claude-code.json) instead. Open `/mcp` to authenticate and review the permissions. Each collaborator needs a separate Cliprise login.

### Claude web and Desktop

[Claude Free](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) allows one custom connector. If Cliprise is already listed, open it to check the connection.

1. Open [Plugins](https://claude.ai/plugins). Choose **Add custom connector** from the **+** menu.
2. Enter `https://mcp.cliprise.app/mcp` and set the name to **Cliprise**. Choose **OAuth** and **Claude's OAuth client (CIMD)** if prompted. Leave the client ID and secret fields blank.
3. Choose **Add**. If prompted, select **Connect**. Sign in to Cliprise and review the permissions. Enable Cliprise in the chat's connector menu if needed.

To generate from text, review **Allow paid generation** and set a per-request limit if you want one. Leave private media access off unless you need reference files. An existing read-only connection needs fresh consent for spending. Refreshing the tools alone keeps the original permissions.

If Claude says Cliprise is connected but cannot find its tools, open **+ → Plugins** in the chat and select **Cliprise**. Wait for the tools to load. Try “Check my standard Cliprise credits and the price of one square Z Image. Do not generate anything.” Review the quote before asking Claude to proceed.

Open the private result link while signed in to the same Cliprise account. Choose **Download PNG** for an image delivered in that format. If the link expires, ask Claude to retrieve the same job again without generating another image.

### Gemini CLI

The [Cliprise listing in the Gemini CLI gallery](https://geminicli.com/extensions/?name=cliprisecliprise-mcp) describes the [read-only extension](gemini-extension.json). To opt in to generation with standard Cliprise credits, use the separate [generation settings](generation/gemini.json).

1. If the read-only extension is enabled, run `gemini extensions disable cliprise` in your terminal.
2. Merge the `cliprise` entry into `mcpServers` in `~/.gemini/settings.json`. Preserve the other entries.
3. Restart Gemini CLI and run `/mcp auth cliprise`. Check that the consent page offers generation and review your spending limit before approving.

If Gemini CLI warns that `httpUrl` is deprecated, version 0.73.0 also accepts `"url": "https://mcp.cliprise.app/mcp", "type": "http"` in place of `"httpUrl": "https://mcp.cliprise.app/mcp"` inside the server entry. Keep `trust` set to `false` and preserve the OAuth fields. Both forms worked with the same read permissions. Leave working installations unchanged.

See Google's [Gemini CLI extension guide](https://geminicli.com/docs/extensions/reference/) and [MCP settings](https://geminicli.com/docs/tools/mcp-server/). These instructions apply to Gemini CLI. They do not establish support in the Gemini web or mobile apps.

## Compatibility

- **ChatGPT and Codex** / Private connections have generated images and videos using API credits. In ChatGPT, subscription credits also covered an image, a video and a voiceover. All three previews worked after reopening the conversation. Codex verified the video receipt and found the same job in History and the private Library.
- **Codex CLI, Claude Code, Gemini CLI Core, VS Code Desktop, Cursor Web and standalone OpenClaw** / All six returned a live price for Z Image using standard Cliprise credits. These checks stopped at the quote. They did not test paid generation or media delivery.
- **Claude Free** / Claude on the web quoted and generated a private image with standard credits. We verified the PNG download, History and Library. Claude Desktop on Windows used the same connection to confirm the completed job and remaining balance.
- **macOS, Linux and mobile** / Direct end-to-end testing is pending.

## Publisher

Cliprise is operated by SaasAppify LLC. Contact [support@cliprise.app](mailto:support@cliprise.app) for help.

[Website](https://www.cliprise.app) / [GitHub](https://github.com/cliprise) / [Privacy](https://www.cliprise.app/privacy) / [Terms](https://www.cliprise.app/terms)
