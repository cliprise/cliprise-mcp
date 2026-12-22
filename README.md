# Cliprise

Explore image, video and voiceover options in an AI assistant with your [Cliprise](https://www.cliprise.app) account. Check current prices, find a compatible model and retrieve your private results from the same conversation.

**Server** / `https://mcp.cliprise.app/mcp`

**Transport** / Streamable HTTP with OAuth

## Connect your account

1. Choose **Read access** to explore the catalog and retrieve results, or **Generation** to create media using your Cliprise credits.
2. Add one Cliprise configuration to your client. Merge the Cliprise entry into your settings and keep any unrelated servers.
3. Sign in to Cliprise from your client. Check the requesting app, account and permissions. If you want generation, review the spending permission and set an optional maximum per request. Choose **Allow access and spending** only if you agree.
4. Ask "Which Cliprise models can my account run? Do not create a job." On a generation connection, look for `list_account_models` in the tool activity.

Never paste a password, API key, authorization link or private result URL into chat. You can review or revoke access in [Connected apps](https://mcp.cliprise.app/agent/connections).

## Generation

These settings request generation permission. A previous read-only connection keeps its permissions. Authenticate the new configuration through your client to give fresh consent. Keep your client's tool approvals enabled.

| Client | Configuration | Where to use it |
| --- | --- | --- |
| Codex | [TOML](generation/codex.toml) | In MCP settings, open `config.toml` and add the Cliprise server section. |
| Claude Code | [JSON](generation/claude-code.json) | Merge the server into your project's `.mcp.json`. Open `/mcp` to authenticate. Each collaborator signs in separately. |
| Cursor | [JSON](generation/cursor.json) | Merge into your MCP settings. Review the server in the editor and authenticate. |
| VS Code | [JSON](generation/vscode.json) | Run **MCP: Open User Configuration** and merge the server entry. The header requests the generation option at login. |
| Gemini CLI | [JSON](generation/gemini.json) | Add to user settings with the read-only extension disabled. Run `/mcp auth cliprise`. |
| OpenClaw | [JSON](generation/openclaw.json) | Merge into your private, single-user configuration. Run `openclaw mcp login cliprise` on the same computer as the browser. The example uses a local OAuth return on port 8989. |

In ChatGPT, use the generation-enabled Cliprise connection where available. If your workspace supports custom MCP servers, add the server URL above and choose OAuth. Check that the consent includes generation. Availability depends on your client, plan and workspace. The directory application is still in draft.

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

Start with the server URL or choose a read-only configuration for [Cursor](clients/cursor.json), [VS Code](clients/vscode.json), [OpenClaw](clients/openclaw.json) or [Gemini CLI](gemini-extension.json). The Gemini extension requests read access by default. In Claude web or Desktop, use **Connectors > Add custom connector** where available and review the permissions offered.

## Compatibility

- **ChatGPT and Codex** / Private connections have generated images and videos using API credits. In ChatGPT, subscription credits also covered an image, a video and a voiceover. All three previews worked after reopening the conversation. Codex verified the video receipt and found the same job in History and the private Library.
- **Claude Code, Gemini CLI, VS Code, Cursor and OpenClaw** / Read operations were tested on Windows. The six generation configurations above passed isolated authorization checks. Paid generation has not been verified in each client.
- **Claude web, Claude Desktop, macOS, Linux and mobile** / Direct end-to-end testing is pending.

## Publisher

Cliprise is operated by SaasAppify LLC. Contact [support@cliprise.app](mailto:support@cliprise.app) for help.

[Website](https://www.cliprise.app) / [GitHub](https://github.com/cliprise) / [Privacy](https://www.cliprise.app/privacy) / [Terms](https://www.cliprise.app/terms)
