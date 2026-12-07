# Fast Mode

Fast mode requests a higher-priority capacity tier upstream, which means shorter queuing and faster responses. You can force it on directly at the API key level, with no client-side changes.

For clients without a built-in Fast toggle (such as Codex Desktop), setting the key policy to force Fast on applies automatically.

::: warning Costs are subject to model display
Fast mode uses the upstream priority pricing tier. Specific charges are subject to the current display on the [Models](https://tokenflux.dev/models) page; you can also query `fast_*` pricing for each model via the public API [https://tokenflux.dev/api/v1/marketplace/models](https://tokenflux.dev/api/v1/marketplace/models). Make sure it aligns with your business expectations before enabling it.
:::

## How to Set It

1. Open the [API keys page](https://tokenflux.dev/keys).
2. Create a new key, or click `Edit` on an existing one.
3. Find `Fast mode policy` and pick an option.
4. Save.

<div style="text-align: center;">
  <img src="/images/fast-mode/policy-select.png" alt="Fast mode policy dropdown in the TokenFlux key form, with follow request, force Fast on, and force Fast off options" />
</div>

## Policy Options

| Option                     | Behavior                                                                                                  |
| -------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Follow request` (default) | Uses the tier requested by the client, subject to group and global policies                               |
| `Force Fast on`            | Enables the Fast tier on supported requests, subject to group and global policies                         |
| `Force Ultrafast on`       | Requests the Ultrafast tier on OpenAI models with Ultrafast pricing, subject to group and global policies |
| `Force Fast off`           | Strips Fast and Ultrafast flags sent by the client                                                        |

Even when a key is set to `Follow request`, requests remain subject to **group and global policies**: a group can restrict which Fast / Ultra Fast tiers are permitted, force acceleration on (such as forcing Ultrafast), or turn acceleration off altogether. When a requested or key-forced tier is disallowed by group or global rules, the gateway **downgrades** it (for example from Ultrafast to Fast or standard), **strips** it, or **rejects** the request.

`Force Fast off` removes only Fast and Ultrafast flags. It leaves other priority settings such as `flex`, `auto`, `default`, and `scale` untouched.

## Scope

The setting applies to all requests made with this key, including regular chat completions, Responses, and Anthropic format.

Changes take effect **immediately**. Even on long-lived WebSocket connections, the new policy is picked up on the next turn - no reconnect or client restart needed.

## When Force On Does Not Apply

`Force Fast on` and `Force Ultrafast on` have prerequisites. When a prerequisite is not met, they are usually **silently skipped** (sent in regular mode); if blocked by a group or global rule, the request is rejected:

- The key is not currently routed to an OpenAI or Anthropic account (`Force Ultrafast on` applies only to OpenAI accounts)
- The Anthropic account uses Bedrock, Vertex, or OAuth credentials (only API key credentials are supported)
- The current model does not support the requested accelerated tier or lacks pricing for it
- The group or platform global policy restricts Fast / Ultra Fast (group and global rules take precedence over per-key settings and may downgrade, strip, or reject disallowed tiers)

## Related Links

- [Create API Key](/en/docs/tokenflux/create-apikey) - how keys are created
- [Codex Guide](/en/docs/agents/codex) - Codex integration setup
- [Billing](/en/docs/tokenflux/billing) - billing unit and group multipliers
