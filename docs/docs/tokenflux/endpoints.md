# API 端点

大多数客户端在配置时需要填写 API 地址（Base URL）。TokenFlux 按协议格式提供三个入口。

## 协议入口

| 协议格式       | Base URL                   | 典型请求路径                                    |
| -------------- | -------------------------- | ----------------------------------------------- |
| OpenAI 格式    | `https://tokenflux.dev/v1` | `POST /chat/completions` 或 `POST /responses`   |
| Anthropic 格式 | `https://tokenflux.dev`    | `POST /v1/messages`                             |
| Gemini 格式    | `https://tokenflux.dev`    | `POST /v1beta/models/<模型 ID>:generateContent` |

OpenAI 格式和 Anthropic 格式的端点可在 [API 密钥页面](https://tokenflux.dev/keys) 顶部一键复制：

<div style="text-align: center;">
  <img src="/images/quickstart/api-endpoints.png" alt="API 密钥页面顶部的端点区域，可一键复制 OpenAI 格式和 Anthropic 格式端点" />
</div>

## 该选哪个格式

格式由客户端决定，分组必须支持同一格式。

| 格式                       | 适用客户端                                                                      |
| -------------------------- | ------------------------------------------------------------------------------- |
| OpenAI 格式（`/v1` 结尾）  | OpenCode、DeepSeek Harness（选择 OpenAI 协议时），以及标注「OpenAI 兼容」的工具 |
| Anthropic 格式（无 `/v1`） | `Claude Code` 等原生走 Anthropic 协议的客户端                                   |
| Gemini 格式                | 使用 Google 原生协议的客户端和 SDK，模型 ID 写在请求路径里                      |

客户端配置项写 `ANTHROPIC_BASE_URL` 的用 Anthropic 格式，写 `OPENAI_BASE_URL` 的用 OpenAI 格式。`Base URL` 是通用字段名，不能据此判断协议，应先确认所选供应商类型。具体填法各接入教程里都有写明。

OpenAI 格式包含 Chat Completions 和 Responses 等不同接口；例如 Codex 使用 Responses。Base URL 相同不代表模型支持所有接口，需确认分组和模型支持客户端实际发送的请求。完整测试请求见 [排障](/docs/troubleshooting#发送最小推理请求)。

生图超时可尝试 [流式生图](/docs/tokenflux/image-streaming)。

## 认证

API Key 通过请求头传递，多数客户端会自动处理。

| 入口                        | 支持的认证方式                                                             |
| --------------------------- | -------------------------------------------------------------------------- |
| OpenAI 格式、Anthropic 格式 | `Authorization: Bearer <Key>`、`x-api-key: <Key>`、`x-goog-api-key: <Key>` |
| Gemini 格式                 | 以上三种，另支持查询参数 `?key=<Key>`                                      |

OpenAI 格式和 Anthropic 格式不接受通过查询参数传 Key，会返回 400。Gemini 格式的 `?api_key=` 同样已废弃，请使用 `?key=` 或请求头。

使用[复合 Key](/docs/tokenflux/composite-key) 时，模型 ID 需要带前缀，Gemini 格式的前缀写在路径中。

## DeepSeek 独立工具

`DeepSeek` 分组除对话模型外，还提供 5 个独立的工具接口。这些接口不接收 `model` 参数，因此**只能使用绑定了 `DeepSeek` 分组的普通 API Key**（不支持[复合 Key](/docs/tokenflux/composite-key)），认证头与上方 OpenAI / Anthropic 格式一致。

使用 `https://tokenflux.dev` 时请求 `/v1/tools/...`；若配置了带 `/v1` 的地址 `https://tokenflux.dev/v1`，对应路径为 `/tools/...`。

| 工具              | 请求路径                | 请求格式              | 必填参数与说明                                                              |
| ----------------- | ----------------------- | --------------------- | --------------------------------------------------------------------------- |
| `deepseek-search` | `POST /v1/tools/search` | `application/json`    | `query`（搜索关键词）；返回 JSON 搜索结果                                   |
| `deepseek-fetch`  | `POST /v1/tools/fetch`  | `application/json`    | `url`（目标网页地址）；返回抓取后的 JSON / Markdown 内容                    |
| `deepseek-ocr`    | `POST /v1/tools/ocr`    | `multipart/form-data` | `file`（文档或图片，可选 `purpose` 字段）；返回 JSON（含 `page_count`）     |
| `deepseek-tts`    | `POST /v1/tools/tts`    | `application/json`    | `text`（合成文本，可配合 `voice_id`）；直接返回音频字节流（如 `audio/wav`） |
| `deepseek-asr`    | `POST /v1/tools/asr`    | `multipart/form-data` | `file`（音频文件）；返回 JSON（含 `duration_ms`）                           |

`OCR` 与 `ASR` 的 multipart 请求体总大小上限为 104 MiB。上表中的工具名称用于[模型广场](https://tokenflux.dev/models)计价展示与[使用记录](https://tokenflux.dev/usage)统计，调用时不需要在请求体中填写 `model`。

```bash
# JSON 请求示例（Search）
curl -X POST 'https://tokenflux.dev/v1/tools/search' \
  -H 'Authorization: Bearer <Key>' \
  -H 'Content-Type: application/json' \
  -d '{"query": "TokenFlux"}'

# Multipart 文件上传示例（OCR）
curl -X POST 'https://tokenflux.dev/v1/tools/ocr' \
  -H 'Authorization: Bearer <Key>' \
  -F 'file=@document.pdf'
```

**与聊天内置搜索的区别**：`POST /v1/tools/search`（以及配套抓取网页的 `POST /v1/tools/fetch`）是独立的纯工具接口，直接返回搜索或抓取结果，不经过对话模型推理；而在对话接口（`/v1/responses`、`/v1/chat/completions`、`/v1/messages`）中通过模型工具调用触发的联网搜索，或搭配对话模型（如 `deepseek-flash`、`deepseek-v4-pro`）使用的 `/v1/alpha/search`，属于模型推理流程中的搜索能力，需要指定对话模型并按对应链路计费。

## 相关入口

- [查询用量 API](/docs/api/usage)
- [创建 API Key](/docs/tokenflux/create-apikey) — 先拿到密钥
- [快速开始](/docs/quickstart) — 按客户端选择接入方式
- [排障](/docs/troubleshooting) — 连不上或配置无效时的排查顺序
- [错误码](/docs/errors) — 认证与请求错误的完整清单
