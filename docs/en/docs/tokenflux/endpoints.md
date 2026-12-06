# API Endpoints

Most clients need an API address (base URL) during setup. TokenFlux exposes three entry points, one per protocol format.

## Protocol Entry Points

| Protocol format  | Base URL                   | Typical request path                             |
| ---------------- | -------------------------- | ------------------------------------------------ |
| OpenAI format    | `https://tokenflux.dev/v1` | `POST /chat/completions` or `POST /responses`    |
| Anthropic format | `https://tokenflux.dev`    | `POST /v1/messages`                              |
| Gemini format    | `https://tokenflux.dev`    | `POST /v1beta/models/<model-id>:generateContent` |

The OpenAI and Anthropic endpoints can be copied from the top of the [API keys page](https://tokenflux.dev/keys):

<div style="text-align: center;">
  <img src="/images/quickstart/api-endpoints.png" alt="Endpoint section at the top of the API keys page with one-click copy for the OpenAI and Anthropic format endpoints" />
</div>

## Which Format to Use

The client dictates the format, and the group must support that same format.

| Format                          | Clients                                                                                       |
| ------------------------------- | --------------------------------------------------------------------------------------------- |
| OpenAI format (ends with `/v1`) | OpenCode, DeepSeek Harness with an OpenAI protocol, and anything labelled "OpenAI compatible" |
| Anthropic format (no `/v1`)     | `Claude Code` and other clients speaking the Anthropic protocol natively                      |
| Gemini format                   | Clients and SDKs on Google's native protocol, where the model ID goes in the request path     |

If the client's setting is named `ANTHROPIC_BASE_URL`, use the Anthropic format. If it is `OPENAI_BASE_URL`, use the OpenAI format. `Base URL` is a generic field name and does not identify a protocol; check the selected provider type first. Each integration guide states the exact value.

The OpenAI format includes distinct APIs such as Chat Completions and Responses; Codex uses Responses, for example. Sharing a base URL does not mean a model supports every API. Check that the group and model support the requests your client sends. Complete test requests are in [Troubleshooting](/en/docs/troubleshooting#send-a-minimal-inference-request).

For image request timeouts, try [Streaming Images](/en/docs/tokenflux/image-streaming).

## Authentication

The API key is sent in a request header, which most clients handle automatically.

| Entry point                     | Accepted credentials                                                       |
| ------------------------------- | -------------------------------------------------------------------------- |
| OpenAI format, Anthropic format | `Authorization: Bearer <key>`, `x-api-key: <key>`, `x-goog-api-key: <key>` |
| Gemini format                   | All of the above, plus the query parameter `?key=<key>`                    |

The OpenAI and Anthropic formats do not accept a key in the query string and return 400. On the Gemini format, `?api_key=` is deprecated; use `?key=` or a header.

With a [composite key](/en/docs/tokenflux/composite-key), the model ID needs a prefix; on the Gemini format the prefix goes in the path.

## DeepSeek Standalone Tools

Besides chat models, the `DeepSeek` group provides five standalone tool endpoints. These endpoints accept no `model` parameter, so **you must use a regular API key bound to the `DeepSeek` group** ([composite keys](/en/docs/tokenflux/composite-key) are not supported). Authentication uses the same headers as the OpenAI and Anthropic formats above.

Send requests to `/v1/tools/...` with `https://tokenflux.dev`, or `/tools/...` if your base URL already ends with `/v1` (`https://tokenflux.dev/v1`).

| Tool              | Request path            | Content type          | Required fields and output                                                              |
| ----------------- | ----------------------- | --------------------- | --------------------------------------------------------------------------------------- |
| `deepseek-search` | `POST /v1/tools/search` | `application/json`    | `query` (search query); returns JSON search results                                     |
| `deepseek-fetch`  | `POST /v1/tools/fetch`  | `application/json`    | `url` (target URL); returns fetched JSON / Markdown content                             |
| `deepseek-ocr`    | `POST /v1/tools/ocr`    | `multipart/form-data` | `file` (document or image, optional `purpose`); returns JSON (includes `page_count`)    |
| `deepseek-tts`    | `POST /v1/tools/tts`    | `application/json`    | `text` (text to synthesize, e.g. with `voice_id`); returns raw audio (e.g. `audio/wav`) |
| `deepseek-asr`    | `POST /v1/tools/asr`    | `multipart/form-data` | `file` (audio file); returns JSON (includes `duration_ms`)                              |

The total multipart request body limit for `OCR` and `ASR` is 104 MiB. Tool names such as `deepseek-search` are used for pricing in the [model marketplace](https://tokenflux.dev/models) and entries in [usage logs](https://tokenflux.dev/usage); do not pass a `model` field in the request body.

```bash
# JSON request example (Search)
curl -X POST 'https://tokenflux.dev/v1/tools/search' \
  -H 'Authorization: Bearer <Key>' \
  -H 'Content-Type: application/json' \
  -d '{"query": "TokenFlux"}'

# Multipart upload example (OCR)
curl -X POST 'https://tokenflux.dev/v1/tools/ocr' \
  -H 'Authorization: Bearer <Key>' \
  -F 'file=@document.pdf'
```

**Difference from chat built-in search**: `POST /v1/tools/search` (along with `POST /v1/tools/fetch` for webpage fetching) is a standalone tool API that returns search or fetch results directly without running a chat model. By contrast, web search triggered inside chat endpoints (`/v1/responses`, `/v1/chat/completions`, `/v1/messages`) or `/v1/alpha/search` paired with a chat model (such as `deepseek-flash` or `deepseek-v4-pro`) runs as part of model inference, requires a chat `model` ID, and is billed under that workflow.

## Related Pages

- [Usage API](/en/docs/api/usage)
- [Create API Key](/en/docs/tokenflux/create-apikey) - get a key first
- [Quickstart](/en/docs/quickstart) - pick an integration path by client
- [Troubleshooting](/en/docs/troubleshooting) - what to check when a client cannot connect
- [Error Codes](/en/docs/errors) - the full list of authentication and request errors
