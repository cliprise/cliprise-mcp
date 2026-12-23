[![Cliprise MCP — Create images, video and voiceovers in your chat](assets/cliprise-mcp.jpg)](https://www.cliprise.app)

# Cliprise MCP

Turn a brief into a product photo, a video clip or a voiceover in your AI assistant. Compare models, check the price in Cliprise credits and open the finished file in the same conversation.

**[Connect your assistant](#connect-your-account)** · [Try a prompt](#try-it) · [See what works](#compatibility) · [Explore Cliprise](https://www.cliprise.app) · [Get help](docs/help.md)

## Connect your account

1. **Pick your assistant** below. If it asks for a remote MCP URL, copy the address in the box.
2. **Sign in to Cliprise** and check the account and permissions. You can browse first or authorize generation with eligible standard credits.
3. **Start a new chat** and try the first prompt below. It checks your connection without creating a job.

```text
https://mcp.cliprise.app/mcp
```

> Use Cliprise to find an image model for a square product photo. Show me the options without generating anything.

### Generation

| Assistant | Get connected |
| --- | --- |
| **Claude web & Desktop** | [Open Plugins](https://claude.ai/plugins) · [Follow the three steps](#claude-web-and-desktop) |
| **ChatGPT** | [Connect in a supported workspace](docs/setup.md#chatgpt) · [Availability](#compatibility) |
| **Codex** | [Setup guide](docs/setup.md#codex) · [TOML](generation/codex.toml) |
| **Claude Code** | [Setup guide](#claude-code) · [JSON](generation/claude-code.json) |
| **Cursor** | [Web](#cursor-on-the-web) · [Install in Cursor](https://cursor.com/install-mcp?name=cliprise&config=eyJ1cmwiOiJodHRwczovL21jcC5jbGlwcmlzZS5hcHAvbWNwIiwiYXV0aCI6eyJDTElFTlRfSUQiOiJjbGlwcmlzZS1jdXJzb3IiLCJzY29wZXMiOlsiYmFsYW5jZTpyZWFkIiwibGlicmFyeTpyZWFkIiwiam9iczpyZWFkIiwicmVzdWx0czpyZWFkIiwib2ZmbGluZV9hY2Nlc3MiLCJxdW90ZXM6cmVhZCIsImpvYnM6Y3JlYXRlIl19fQ%3D%3D) · [Manual setup](docs/setup.md#cursor) |
| **VS Code & Copilot** | [Desktop setup](#vs-code-desktop) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522cliprise%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.cliprise.app%252Fmcp%2522%252C%2522headers%2522%253A%257B%2522X-Cliprise-Capability%2522%253A%2522generation%2522%257D%257D) · [Manual setup](docs/setup.md#vs-code) |
| **Gemini CLI** | [Switch to generation](#gemini-cli) · [JSON](generation/gemini.json) |
| **OpenClaw** | [Private setup](docs/setup.md#openclaw) · [JSON](generation/openclaw.json) |

### Claude web and Desktop

1. Open [Plugins](https://claude.ai/plugins) and select **+ → Add custom connector**. If Cliprise is already there, open it.
2. Name it **Cliprise** and paste the URL above. If prompted, choose **OAuth → Claude's OAuth client (CIMD)**. Leave the client ID and secret blank.
3. Select **Add**, then **Connect** if prompted. Sign in, review **Allow paid generation** and choose an optional per-request limit. In the chat, select **+ → Plugins → Cliprise** if the tools are missing.

[Claude plan and connector availability](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) · [Fix a connection](docs/help.md#i-can-browse-but-i-cant-generate)

### Read access

Use a read profile to find past results without authorizing new jobs. Choose [Cursor](clients/cursor.json), [Claude Code](docs/setup.md#read-access-in-claude-code), [OpenClaw](clients/openclaw.json) or [Gemini CLI](gemini-extension.json). Cancel if the consent screen offers spending and you only want read access.

### Cursor on the web

The installation button opens the editor. For Cloud Agents, open [Cursor Plugins](https://cursor.com/dashboard/plugins) and choose **Create → Custom MCP**. Use **HTTP**, the server URL above and the public client ID `cliprise-cursor`. Leave the secret and custom headers empty. [Finish web sign-in](docs/setup.md#cursor-on-the-web).

### VS Code Desktop

**Even the [basic settings](clients/vscode.json) can request generation.** Check the permissions at sign-in. If the browser reports **Failed to fetch**, open the desktop app and choose **MCP: List Servers → cliprise → Start Server**. Leave browser protections enabled. [VS Code setup](docs/setup.md#vs-code).

### Check your permissions

Keep your terminal open until sign-in finishes. If you see **Connection unavailable**, [check the client first](docs/help.md#the-browser-says-connection-unavailable).

A connection with `get_cliprise_balance` and `quote_generation` can check standard credit prices. If only API balance and catalog tools appear, [sign in with the generation settings](docs/setup.md#choose-access) before requesting new media. A quote is the price for one request. Your spending authorization is separate.

### Claude Code

Check `claude --version` before connecting. Some older releases drop the requested permissions. Choose [read access](docs/setup.md#read-access-in-claude-code) or [generation](docs/setup.md#claude-code), then authenticate with `/mcp` or run [`claude mcp login cliprise`](https://code.claude.com/docs/en/mcp#authenticate-from-the-command-line) in the project terminal.

### Gemini CLI

The [Cliprise listing in the Gemini CLI gallery](https://geminicli.com/extensions/?name=cliprisecliprise-mcp) covers read access. To create media, switch to the [generation configuration](docs/setup.md#gemini-cli) and approve spending in Cliprise.

## Try it

**One travel campaign, three creative briefs.** These examples use artwork from the Cliprise gallery. Adapt a prompt to your brand or try a [different creative workflow](docs/prompts.md).

![Three travel concepts from the Cliprise gallery. A snowy chalet, a traveler crossing sand dunes and a tropical beach.](assets/travel-brief.jpg)

| Brief | Copy into your assistant |
| --- | --- |
| **01 · Image** | Quote one square photo of an alpine cabin at dawn. Warm light in the windows, fresh snow, room for a headline. Wait for me to approve the price. |
| **02 · Video** | Find a text-to-video model for a slow tracking shot behind a traveler crossing dunes at sunset. Show the available durations and prices first. |
| **03 · Voiceover** | Quote a warm English voiceover for this line. “When the road ends, the island begins.” Wait for my approval. |

When you are ready to spend credits, ask for **one** result using the quoted settings. You can follow the job in History and retrieve the private original later.

## Spending and privacy

- **Check the balance you authorize.** Eligible subscription credits and credit packs depend on your account and consent. Daily free credits are excluded. Existing API credits stay separate.
- **You control spending.** Once authorized, a generation can spend credits without another Cliprise prompt. An available-balance approval can include future credits. Your client may ask for confirmation.
- **Keep files private.** Use a private conversation and open result links with the same Cliprise account.

[Manage connected apps](https://mcp.cliprise.app/agent/connections) · [Credits and consent](docs/help.md#which-credits-will-i-use) · [Pricing](https://www.cliprise.app/pricing)

<details>
<summary><strong>Existing connections and private files</strong></summary>

### Existing connections

Switching from read access or an earlier API connection to standard generation requires fresh consent. Updating the tools alone keeps the existing grant. [Check which balance is active](docs/help.md#which-credits-will-i-use).

### Select private media

For supported edits, enable **Use private media for generation** and select the file you want to use. For text prompts, leave that permission off. [How to choose a reference](docs/help.md#how-do-i-use-a-reference-file).

</details>

## Compatibility

The Cliprise catalog covered **53 models and 71 operations** in December 2026. The models you can run depend on your account and inputs. Ask for the current list in your chat.

| Client | Verified use |
| --- | --- |
| Claude web | Quoted and generated a photo with standard credits. Confirmed the private PNG download, History and Library. |
| Claude Desktop on Windows | Opened the same job and checked the remaining balance. |
| ChatGPT | A private integration generated an image, a video and a voiceover with standard credits. All three reopened in chat. The public listing is under review. |
| Codex CLI | Generated and reopened a private PNG. Codex Desktop also discovered the generation tools. |
| Cursor Web | Agent mode generated a private image in chat. The result was available through the tool. Inline display varies. |
| VS Code Desktop | Generated an image through the editor’s MCP tools and reopened the preview. Copilot Chat was not tested. |
| Claude Code, Gemini CLI Core and standalone OpenClaw | Each generated a private PNG and retrieved the same result twice. |

On 23 December 2026 each of these six clients created one square Z Image for **2 standard Cliprise credits**. Each job appeared in the account’s generation history and in the connected client’s **Library → Generations**. Ask for the current price before you create yours.

See [client testing and limitations](docs/setup.md#tested-capabilities) for details. Inline playback depends on the client. A private download link may appear instead.

## Publisher

[Browse models](https://www.cliprise.app/models) · [Creative workflows](https://github.com/cliprise/cliprise-ai-workflows) · [Developer reference](docs/developers.md) · [Releases](https://github.com/cliprise/cliprise-mcp/releases)

[Cliprise](https://github.com/cliprise) is operated by **SaasAppify LLC**. [Support](mailto:support@cliprise.app) · [Privacy](https://www.cliprise.app/privacy) · [Terms](https://www.cliprise.app/terms)
