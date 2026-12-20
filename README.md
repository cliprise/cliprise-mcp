# Cliprise

Create images and videos in an AI assistant with your [Cliprise](https://www.cliprise.app) account. Check current prices, find a compatible model and retrieve your private results from the same conversation.

**Server** / `https://mcp.cliprise.app/mcp`

**Transport** / Streamable HTTP with OAuth

## Connect your account

1. Choose **Read access** to explore the catalog and retrieve results, or **Generation** to create media using your API credits.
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

In ChatGPT, use the generation-enabled Cliprise connection where available. If your workspace supports custom MCP servers, add the server URL above and choose OAuth. Check that the consent includes generation. Availability depends on your client, plan and workspace. Directory approval is pending submission.

### Try it

- **Get a price** / "Quote a portrait photo of a ceramic vase in soft daylight. Do not start a job."
- **Create a video** / "Use Cliprise to create a cinematic shot of a red sports car on the Monaco waterfront at sunrise. Use a text-to-video model. Return the private video here."
- **Recover a result** / "Find my last completed video in Cliprise History and retrieve it without starting another job."

A quote checks the current API price. For edits, quoting may copy the selected image into your private Cliprise files. If a submission has an unknown outcome, check its status before issuing another request. A client may show a private download link when inline playback is unavailable.

### Spending and privacy

Generation uses API credits only. An available-balance approval can spend credits you add later, subject to your optional limit and the operations available to your account. An approved request can spend credits without another Cliprise prompt. Existing fixed approvals keep their limits. Connecting does not purchase credits or enable automatic purchases.

The assistant receives the results you request. Use a private conversation for private media. Revoke a connection in Connected apps if you no longer want it to access your account.

## Read access

Start with the server URL or choose a read-only configuration for [Cursor](clients/cursor.json), [VS Code](clients/vscode.json), [OpenClaw](clients/openclaw.json) or [Gemini CLI](gemini-extension.json). The Gemini extension requests read access by default. In Claude web or Desktop, use **Connectors > Add custom connector** where available and review the permissions offered.

## Compatibility

- **ChatGPT and Codex** / Image and video generation and private retrieval have been demonstrated. ChatGPT playback was verified in a private connection.
- **Claude Code, Gemini CLI, VS Code, Cursor and OpenClaw** / Read operations were tested on Windows. The six generation configurations above passed isolated authorization checks. Paid generation has not been verified in each client.
- **Claude web, Claude Desktop, macOS, Linux and mobile** / Direct end-to-end testing is pending.

## Publisher

Cliprise is operated by SaasAppify LLC. Contact [support@cliprise.app](mailto:support@cliprise.app) for help.

[Website](https://www.cliprise.app) / [GitHub](https://github.com/cliprise) / [Privacy](https://www.cliprise.app/privacy) / [Terms](https://www.cliprise.app/terms)
