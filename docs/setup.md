[Cliprise MCP](../README.md) / Setup

# Connect your assistant

Use one Cliprise connection in each assistant. Sign in with the Cliprise account that owns the files and credits you want to use. Your assistant opens the permission screen. You do not need to create an API key or open Cliprise Studio.

[Claude](#claude-web-and-desktop) · [ChatGPT](#chatgpt) · [Codex](#codex) · [Claude Code](#claude-code) · [Cursor](#cursor) · [VS Code](#vs-code) · [Gemini CLI](#gemini-cli) · [OpenClaw](#openclaw)

## Choose access

| What you want to do | Access to choose |
| --- | --- |
| Browse the catalog, look up a job or reopen a file | Read access |
| Check a live quote or create new media | Generation. Review the balance and optional spending limit. |
| Use an eligible private file as an input | Generation plus **Use private media for generation**. Choose the file for the request. |

If Cliprise is already in your settings, update that entry. A second entry can make it hard to tell which account or permission is in use. Keep the existing settings for other servers.

**Remote server** · Streamable HTTP · OAuth

```text
https://mcp.cliprise.app/mcp
```

## Claude web and Desktop

1. Open [Plugins](https://claude.ai/plugins). Choose **+ → Add custom connector**. If Cliprise already appears, open it and check the connection first.
2. Enter **Cliprise** and the remote server URL above. Choose **OAuth** and **Claude's OAuth client (CIMD)** if asked. Leave the client ID and secret blank.
3. Choose **Add** and then **Connect** if shown. Sign in to Cliprise. For text prompts, you can leave private reference access off.
4. To create media, review **Allow paid generation** and the optional per-request limit. Check your Cliprise account before approving.
5. In a private chat, choose **+ → Plugins → Cliprise**. Allow time for the tools to load. Try the [connection check](#check-your-connection).

If your plan has no available custom connector slot, check [Anthropic's current plan rules](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp). Adding an existing directory integration and registering a custom server are different actions.

## ChatGPT

Use an existing generation-enabled Cliprise connection where available. If your workspace supports a custom MCP server, add the remote server URL above and choose OAuth. Check whether the consent offers generation. An administrator may control which tools are available.

Cliprise submitted version 1.0.0 for review on 22 December 2026. A private connection was used for testing. Public directory availability is pending. If your account has no option to add a connector, you can use [Cliprise on the web](https://app.cliprise.app) or another supported client.

## Codex

1. In Codex settings, open [the configuration file](https://learn.chatgpt.com/docs/config-file/config-reference) and select `config.toml`.
2. Merge the [Cliprise TOML section](../generation/codex.toml) into your configuration. Keep a single `[mcp_servers.cliprise]` section.
3. Sign in through MCP settings or run [`codex mcp login cliprise`](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) in the CLI. Use the same profile when calling tools. Check that the consent names Codex and offers generation with standard Cliprise credits.
4. Start with the [connection check](#check-your-connection). If a previous connection uses API credits, review [how to switch balances](help.md#which-credits-will-i-use).

A read-only API grant stays read-only when it renews. To enable standard generation without altering an existing read profile, use a separate profile with the generation settings and give fresh consent.

## Claude Code

Run `claude --version` in the same terminal you use for the project. Claude Code 2.1.346 preserved the [configured OAuth scopes](https://code.claude.com/docs/en/mcp#restrict-oauth-scopes) in our Windows checks. Version 1.0.72 accepted the settings through `mcp add-json` but dropped the scopes. Use a version that preserves them.

### Generation in Claude Code

1. Merge the `cliprise` entry from [claude-code.json](../generation/claude-code.json) under `mcpServers` in your project's `.mcp.json`.
2. Open the project in Claude Code. Select Cliprise in `/mcp` or run [`claude mcp login cliprise`](https://code.claude.com/docs/en/mcp#authenticate-from-the-command-line) in the project terminal. Keep the terminal open until sign-in finishes.
3. Each collaborator signs in separately. Commit only the public configuration if your project shares settings. Keep tokens out of the repository.

### Read access in Claude Code

Merge just the `cliprise` entry below into the project's `.mcp.json`. Check the scopes during sign-in. If you only need read access, cancel any request that includes spending.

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

[Claude Code MCP guide](https://code.claude.com/docs/en/mcp)

## Cursor

1. Use [Install in Cursor](https://cursor.com/install-mcp?name=cliprise&config=eyJ1cmwiOiJodHRwczovL21jcC5jbGlwcmlzZS5hcHAvbWNwIiwiYXV0aCI6eyJDTElFTlRfSUQiOiJjbGlwcmlzZS1jdXJzb3IiLCJzY29wZXMiOlsiYmFsYW5jZTpyZWFkIiwibGlicmFyeTpyZWFkIiwiam9iczpyZWFkIiwicmVzdWx0czpyZWFkIiwib2ZmbGluZV9hY2Nlc3MiLCJxdW90ZXM6cmVhZCIsImpvYnM6Y3JlYXRlIl19fQ%3D%3D) for generation. To inspect or merge settings manually, choose [generation JSON](../generation/cursor.json) or [read-only JSON](../clients/cursor.json).
2. Review the HTTPS address and requested OAuth scopes. Keep the supplied public client ID.
3. Authenticate in the editor and run the [connection check](#check-your-connection).

If chat is unavailable, check your Cursor or Grok Build editor sign-in separately.

[Cursor install links](https://cursor.com/docs/mcp/install-links)

### Cursor on the web

The Cursor installation button opens the editor. Cloud Agents use a [separate sign-in](https://docs.grok.com/build/agents-window/mcp). In [Cursor Plugins](https://cursor.com/dashboard/plugins), choose **Create** → **Custom MCP** for your own account. If Cliprise is already listed, use that entry.

1. Choose **HTTP**, name the server `cliprise` and enter `https://mcp.cliprise.app/mcp`.
2. Set the OAuth client ID to `cliprise-cursor`. Leave the client secret and custom headers empty.
3. Open [your MCP servers](https://cursor.com/dashboard/plugins/mcp), select **Authenticate** and review the permissions. Cancel if spending is offered and you only want read access.
4. Check for **Connected** and make sure **cliprise** is selected in the agent's MCP menu. Check the available tools before requesting a quote.
5. Use **Ask** to check a price. Switch to **Agent** to create media. If the image does not appear in chat, request a private link to the completed job. Do not generate it again.

## VS Code

1. Use [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522cliprise%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.cliprise.app%252Fmcp%2522%252C%2522headers%2522%253A%257B%2522X-Cliprise-Capability%2522%253A%2522generation%2522%257D%257D) for generation. For manual setup, run **MCP: Open User Configuration** from the Command Palette.
2. Merge the Cliprise entry under `servers`. The [generation settings](../generation/vscode.json) include the `X-Cliprise-Capability` header. The [basic settings](../clients/vscode.json) let the editor discover scopes and **can also request generation**. If you only need read access and the screen offers spending, cancel.
3. Review the server, authenticate and select Cliprise in a chat that supports tools. The editor and Copilot may have separate access controls.
4. Check for a tool approval dialog when reading status or retrieving a result. If the job is processing, check its status again without submitting another request.

If vscode.dev reports **Failed to fetch**, open VS Code Desktop. Keep browser protections enabled. If the server is stopped, open [MCP: List Servers](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers), select **cliprise** and choose **Start Server**. Complete sign-in in the browser and confirm the server is running in the desktop app.

[VS Code MCP guide](https://code.visualstudio.com/api/extension-guides/ai/mcp)

## Gemini CLI

The [Cliprise listing in the Gemini CLI gallery](https://geminicli.com/extensions/?name=cliprisecliprise-mcp) provides a [read-only extension](../gemini-extension.json). For generation, switch configurations in this order.

1. If the read-only extension is enabled, run `gemini extensions disable cliprise`.
2. Merge the `cliprise` entry from [gemini.json](../generation/gemini.json) under `mcpServers` in `~/.gemini/settings.json`. Keep the other entries.
3. Restart Gemini CLI. Run `/mcp auth cliprise` and review the balance and permissions before you approve.

If Gemini CLI warns that `httpUrl` is deprecated, version 0.73.0 also accepts `"url": "https://mcp.cliprise.app/mcp", "type": "http"` in place of `"httpUrl": "https://mcp.cliprise.app/mcp"` inside the server entry. Keep `trust` set to `false` and preserve the OAuth fields. Both forms worked with the same read permissions. Leave working installations unchanged.

These steps apply to Gemini CLI. Availability in Gemini web or mobile apps has not been verified.

[Extension guide](https://geminicli.com/docs/extensions/reference/) · [MCP settings](https://geminicli.com/docs/tools/mcp-server/)

## OpenClaw

Use the examples in a **private, single-user environment**. A shared environment can give other people access to the signed-in account.

1. Choose [generation JSON](../generation/openclaw.json) or [read-only JSON](../clients/openclaw.json).
2. Merge the entry into `mcp.servers`. Keep the matching tool filter and OAuth settings together.
3. Run `openclaw mcp login cliprise` on the same computer as the browser. The example uses a local OAuth return on port 8989.
4. Verify the account on the consent screen and check your connection.

[OpenClaw transports and OAuth](https://docs.openclaw.ai/cli/mcp/transports)

## Check your connection

**Read access** · An empty History is a valid result on a new account.

> Show my recent Cliprise jobs. Do not start a job or display private URLs.

**Generation access** · The following request asks for a price only.

> Check my standard Cliprise balance and quote one square Z Image of a ceramic cup. Do not generate anything.

A quote alone creates no job. Your assistant’s own usage terms still apply. If the browser says **Connection unavailable**, [check your session](help.md#the-browser-says-connection-unavailable) before starting a new sign-in.

If the price is missing, [check your permissions](help.md#i-can-browse-but-i-cant-generate). If you approve a generation later, Cliprise will charge the eligible balance shown at authorization.

## Tested capabilities

| Client | Confirmed in a real session | Still to verify |
| --- | --- | --- |
| Claude web | OAuth, quote, image generation, standard credit charge, private download, Library and History | Video and speech generation |
| Claude Desktop on Windows | The web session's completed job and remaining balance | Starting a new job on Desktop |
| ChatGPT | Private image, video and voiceover generation with standard credits, playback after reopening | Public directory access |
| Codex CLI and Desktop | Both found the generation tools. The CLI generated a private image and retrieved the original twice. | Generating in the Desktop interface |
| Claude Code | Generated an image, reopened it and retrieved the full PNG through the native client. | Rendering in every terminal |
| Cursor | Web Agent generated an image in a conversation. Two result reads returned the same file size and checksum. The Windows editor discovered models. | Inline image display and generation from the Windows editor |
| VS Code Desktop | The editor’s native MCP tools created an image and returned the same preview twice. | Copilot Chat |
| Gemini CLI Core | Generated a private image and retrieved the original twice. | Gemini web and mobile apps |
| Standalone OpenClaw | Generated a private image and retrieved the original twice. | Other OpenClaw interfaces |

On 23 December 2026 we tested Codex CLI, Claude Code, Cursor Web, VS Code Desktop, Gemini CLI Core and standalone OpenClaw on Windows. Each quoted and charged 2 standard Cliprise credits for one square Z Image. Each job appeared in generation history and in **Library → Generations** in its originating client. The six original PNGs measured 1024 × 1024 pixels. A client can resize the preview. Use the private original for downloads.

The six profiles showed 40 models that work without reference media. The catalog covered 53 models and 71 operations. The other 31 operations require compatible media and permission to use it. A model can support multiple operations. Your available choices depend on your account, permissions and inputs.

Claude Code, Gemini CLI Core and standalone OpenClaw also reopened after the short access token expired without asking the user to sign in again. These checks cover one renewal interval. Full macOS, Linux and mobile coverage is pending.

[Try a creative brief](prompts.md) · [Troubleshooting](help.md) · [Developer reference](developers.md)
