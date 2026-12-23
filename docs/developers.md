[Cliprise MCP](../README.md) / Developers

# Integrate the hosted Cliprise server

Connect an MCP client to the hosted service. This repository contains client configurations and guides. Cliprise runs the server and handles sign-in.

| Connection | Value |
| --- | --- |
| Endpoint | `https://mcp.cliprise.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth with individual user consent |
| Registry identifier | `app.cliprise/cliprise` |
| Manifest | [server.json](../server.json) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/app.cliprise%2Fcliprise/versions/1.0.1) |

## Pick a client configuration

| Client | Read access | Request generation |
| --- | --- | --- |
| Claude web and Desktop | [Consent settings](setup.md#claude-web-and-desktop) | [Consent settings](setup.md#claude-web-and-desktop) |
| ChatGPT | [Workspace availability](setup.md#chatgpt) | [Workspace availability](setup.md#chatgpt) |
| Codex | No separate example | [config.toml](../generation/codex.toml) |
| Claude Code | [Read scopes](setup.md#read-access-in-claude-code) | [.mcp.json](../generation/claude-code.json) |
| Cursor | [JSON](../clients/cursor.json) | [JSON](../generation/cursor.json) |
| VS Code | [Basic configuration](../clients/vscode.json) may request spending | [JSON](../generation/vscode.json) |
| Gemini CLI | [Extension](../gemini-extension.json) | [Settings](../generation/gemini.json) |
| OpenClaw | [JSON](../clients/openclaw.json) | [JSON](../generation/openclaw.json) |

Merge only the Cliprise server entry. Preserve the client-specific transport, scope format and consent settings. Do not put credentials in configuration files. For a client you do not see here, verify support for remote MCP, OAuth and a compatible client registration before relying on it.

## Discover capabilities in the signed-in session

Read the tools and input schemas returned by the server for the current connection. The set can differ by client, account, permission and operation. If a capability is missing, explain what is unavailable and stop that action.

| User intent | Tools to look for | How to use the result |
| --- | --- | --- |
| Explore the catalog | `search_models`, `recommend_model`, `get_model_schema` | Compare operations and supported parameters. |
| Find an eligible model | `list_account_models`, `recommend_account_model` | Restrict execution choices to the account's available operations. |
| Check standard credits | `get_cliprise_balance` | Show the balance relevant to the selected authorization. |
| Price a request | `quote_generation` | Quote the exact inputs. Refresh after changing a file or parameter. |
| Start a job | `generate` | Submit once for the user's authorized request. Retain the job reference privately. |
| Follow a job | `get_job_status`, `list_my_generations` | Reconcile an unknown outcome before considering another submission. |
| Open a result | `get_job_result` | Request the original or a fresh private link for the same completed job. |

### Pricing and access

A catalog estimate from `estimate_cost` is useful for planning. Use the live generation quote for an executable request. Keep standard credits separate from legacy API tools such as `get_api_balance`. Do not switch to a different wallet when an authorization fails.

Several examples request `quotes:read` and `jobs:create` for generation. VS Code can discover generation scopes even without the capability header. Review the consent screen and cancel if you only need read access and spending is requested. Granting access still requires the user's consent. Do not infer spending permission from an installed configuration.

### A safe first check

1. Connect the client, complete OAuth and inspect the available tools.
2. With read access, list recent jobs. Handle an empty history.
3. With generation permission, request the price of one square image. Stop before submission.
4. Open an existing completed job in that same account. Verify a client can display the result or a private link.
5. Keep tokens, authorization URLs, private results and prompt content out of logs, issue reports and shared examples.

[Client setup](setup.md) · [Credits and consent](help.md) · [Report a problem privately](https://www.cliprise.app/contact)
