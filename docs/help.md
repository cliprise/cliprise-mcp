[Cliprise MCP](../README.md) / Help

# Credits, privacy and troubleshooting

[Permissions](#i-can-browse-but-i-cant-generate) · [Credits](#which-credits-will-i-use) · [Private files](#how-do-i-use-a-reference-file) · [Job status](#my-request-timed-out) · [Support](#contact-cliprise)

## The client says connected but shows no tools

Open the assistant's tool picker, enable Cliprise in the current conversation and let the tools load. In Claude, choose **+ → Plugins → Cliprise**. Check for duplicate configurations and confirm that the assistant or workspace permits external tools.

A browser visit to the server URL is not a sign-in flow. Start inside the [client](setup.md), select Cliprise and follow the OAuth prompt.

## The browser says Connection unavailable

Keep your terminal open while you sign in. Return to the client and check whether it already shows Cliprise as connected. If it does, ask to read the current balance. If it still needs authentication, start a fresh sign-in from the same client and profile. Use the new browser tab and the same Cliprise account. Do not reuse a previous authorization link.

If tool discovery stops after reconnecting, check the connection again with a read-only request. Never repeat a generation to test connectivity.

## I can browse but I can't generate

A read-only connection can find existing work without permission to spend. To create new media, use the [generation setup](setup.md), sign in again and review the spending permission. Refreshing the list of tools keeps your original consent.

If you still cannot create, check the selected account, eligible balance, per-request limit and model inputs. Ask which models support the operation on your account. A catalog entry alone does not guarantee that the model can run with your settings.

## Which credits will I use?

| Balance | What to check |
| --- | --- |
| Standard Cliprise credits | Your consent screen shows whether eligible subscription credits, purchased packs or both are available. Daily free credits are excluded. |
| Earlier API credit authorization | This continues to use its original API balance and limits. It will not switch balances automatically. |

To use standard credits on an older API connection, reconnect from the generation configuration and review the new permission. This does not convert your existing API credits.

A catalog estimate helps compare models. Request a current quote for the exact operation, duration, output size and reference files before asking for a generation. If you change an input, ask for a new quote.

## Can I set a spending limit?

Review the optional maximum per request during consent. A per-request maximum limits an individual request. Multiple requests can still spend more in total.

An available-balance authorization can cover credits added later. Authorized jobs can start without another Cliprise confirmation. Your assistant may also require tool approval. A connection does not buy credits or enable automatic purchases.

To stop future access, revoke the connection in [Connected apps](https://mcp.cliprise.app/agent/connections). Check History separately for work already submitted.

## How do I use a reference file?

Text prompts do not require private reference access. When you need it, reconnect and review **Use private media for generation**. Choose the specific eligible file in Cliprise.

- **Image or video edits** · Choose a supported result generated in your Cliprise account.
- **Motion control or audio-to-video** · Choose the image first, then confirm the eligible video or audio upload and its measured duration.
- **Changed file** · Select it again and request a new price.

Your assistant receives the results you request. Use a private conversation and avoid sharing signed links, files or sensitive prompts.

## My request timed out

Check the existing job before sending anything else. A second request could create a second charge.

> Find the latest Cliprise job for my brief. Report its status and recorded charge, if available. Do not resubmit it.

If the job failed, inspect the recorded charge and any returned credits. If the outcome remains uncertain, contact support before trying again.

## My download expired or the preview is missing

Open the link while signed in to the Cliprise account that created the job. Some clients offer a private link instead of inline playback. If the link expires, request the original again.

> Find my latest completed Cliprise video in History. Return a fresh private download link for that job. Do not generate another video.

You can also find completed work under **Generations** in your private Library. For a PNG, choose **Download PNG** in the viewer.

## Contact Cliprise

[Contact support](https://www.cliprise.app/contact) or email [support@cliprise.app](mailto:support@cliprise.app). Include the client, operating system, approximate time and time zone, and the step that failed. Remove account details from screenshots.

Keep passwords, keys, authorization codes and private result links out of support messages and public GitHub issues.

[Privacy](https://www.cliprise.app/privacy) · [Terms](https://www.cliprise.app/terms) · [Manage access](https://mcp.cliprise.app/agent/connections)
