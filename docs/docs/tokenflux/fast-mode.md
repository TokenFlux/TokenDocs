# Fast 模式

Fast 模式向上游请求更高优先级的算力通道，排队更短、响应更快。可以直接在 API Key 上强制开启，客户端无需额外配置。

Codex 桌面端界面未提供 Fast 开关，将 Key 的策略设为强制开启即可生效。

::: warning 费用按模型展示为准
Fast 模式走上游的高优先级定价。具体费用以[模型广场](https://tokenflux.dev/models)当前展示为准；也可通过公开 API [https://tokenflux.dev/api/v1/marketplace/models](https://tokenflux.dev/api/v1/marketplace/models) 查询各模型的 `fast_*` 价格。开启前请确认符合业务预期。
:::

## 设置方式

1. 打开 [API 密钥页面](https://tokenflux.dev/keys)。
2. 创建新密钥，或点击已有密钥的 `编辑`。
3. 找到 `Fast 模式策略`，选择需要的选项。
4. 保存。

<div style="text-align: center;">
  <img src="/images/fast-mode/policy-select.png" alt="TokenFlux 密钥表单中的 Fast 模式策略下拉菜单，包含跟随请求、强制开启 Fast、强制关闭 Fast 三个选项" />
</div>

## 策略选项

| 选项                 | 行为                                                                  |
| -------------------- | --------------------------------------------------------------------- |
| `跟随请求`（默认）   | 按客户端请求中的档位处理，仍受分组和全局策略限制                      |
| `强制开启 Fast`      | 为支持 Fast 的请求开启 Fast 档位，仍受分组和全局策略限制              |
| `强制开启 Ultrafast` | 为有 Ultrafast 定价的 OpenAI 模型请求该档位，同样受分组和全局策略限制 |
| `强制关闭 Fast`      | 移除客户端已带的 Fast 与 Ultrafast 标记                               |

即使 Key 选了 `跟随请求`，请求也仍受**分组和全局策略**限制：分组可限制允许使用的 Fast / Ultra Fast 档位，也可以单独配置强制开启（如强制 Ultrafast）或强制关闭加速；当客户端请求或 Key 选择的档位不被分组或全局规则允许时，网关会执行**降级**（如从 Ultrafast 降为常规 Fast 或标准模式）、**移除**或**拒绝**。

`强制关闭 Fast` 只移除 Fast 与 Ultrafast，不影响 `flex`、`auto`、`default`、`scale` 等其他优先级设置。

## 生效范围

设置对该密钥的所有请求生效，包括普通对话补全、Responses 和 Anthropic 格式请求。

改动**立即生效**。即使是 WebSocket 长连接，也会在下一轮对话时读取新策略，不需要重连或重启客户端。

## 强制开启不生效的情况

`强制开启 Fast` / `强制开启 Ultrafast` 有前置条件。不满足前置条件时通常会**静默跳过**（按常规模式发送）；若命中分组或全局规则的阻断策略，则会直接拒绝请求：

- 密钥当前命中的不是 OpenAI 或 Anthropic 平台的账号（`强制开启 Ultrafast` 仅适用于 OpenAI 账号）
- Anthropic 账号使用的是 Bedrock、Vertex 或 OAuth 凭据（只有 API Key 凭据支持）
- 当前模型不支持对应加速档位或未配置对应定价
- 所属分组或平台全局策略限制了 Fast / Ultra Fast（分组与全局策略高于单个密钥设置，可能执行降级、移除或拒绝，无法绕过）

## 相关入口

- [创建 API Key](/docs/tokenflux/create-apikey) — 密钥的创建流程
- [Codex 使用指南](/docs/agents/codex) — Codex 接入配置
- [计费说明](/docs/tokenflux/billing) — 了解计费单位和分组倍率
