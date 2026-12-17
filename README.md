# Cliprise

Use [Cliprise](https://www.cliprise.app) in a compatible AI assistant to compare models, check API credits, browse your Library and retrieve private results.

## Connect

1. Add a remote MCP server in your assistant. Choose **Streamable HTTP** and **OAuth**.
2. Enter `https://mcp.cliprise.app/mcp` and select **Connect**.
3. Sign in to Cliprise. Review the requesting app, account and permissions. Select **Allow access** to continue.
4. Return to your assistant and ask “How many Cliprise API credits do I have?”

You can review permissions or disconnect an app in [Connected apps](https://mcp.cliprise.app/agent/connections). Never share passwords, API keys or private result links in chat.

## What this connection allows

Standard discovery starts with read access. The files in this repository do not request spending rights. The root Gemini CLI manifest and the example configurations for Cursor, VS Code and OpenClaw use the same Cliprise service. Only use OpenClaw in your own single-user environment. Client availability depends on your platform and workspace.

Compatible clients can also offer generation through a separate permission. Check the per-request and total limits before granting access. Approved requests may spend API credits without an additional Cliprise prompt. A catalog estimate is for planning. Ask for a current quote before creating media. If a submission has an unknown outcome, check its status before taking any further action.

## Publisher

Cliprise is operated by SaasAppify LLC. For help, contact [support@cliprise.app](mailto:support@cliprise.app).

[Website](https://www.cliprise.app) · [GitHub](https://github.com/cliprise) · [Privacy](https://www.cliprise.app/privacy) · [Terms](https://www.cliprise.app/terms)
