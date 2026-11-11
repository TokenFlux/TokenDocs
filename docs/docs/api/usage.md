# 查询用量

`GET /v1/usage` 返回当前 API Key 的额度、结算来源和用量统计。团队 Key 使用 Owner 的资金来源。

## 请求

```bash
curl --get 'https://tokenflux.dev/v1/usage' \
  --header 'Authorization: Bearer <API_KEY>' \
  --data-urlencode 'days=7' \
  --data-urlencode 'timezone=Asia/Shanghai'
```

其他认证方式见 [API 端点](/docs/tokenflux/endpoints#认证)。

### 查询参数（均可选）

| 参数         | 类型    | 默认值           | 说明                                                                  |
| ------------ | ------- | ---------------- | --------------------------------------------------------------------- |
| `days`       | integer | `30`             | `daily_usage` 的天数，1–90，包含今天                                  |
| `start_date` | string  | 当前时间减 30 天 | `model_stats` 起点，含该时刻                                          |
| `end_date`   | string  | 当前时间         | `model_stats` 终点，不含该时刻；日期值包含当天                        |
| `timezone`   | string  | 服务端时区       | IANA 时区，用于每日查询边界和无偏移日期的解析；无效值回退到服务端时区 |

日期支持 `YYYY-MM-DD`、RFC3339、`YYYY-MM-DDTHH:mm[:ss]` 和 `YYYY-MM-DD HH:mm[:ss]`。带偏移量时按该偏移解析；无效日期沿用默认值。

`usage.today` 按服务端时区计算。`timezone` 只调整查询边界和日期解析，不重新划分统计分桶。

## 响应

HTTP 200，字段位于顶层。示例：

```json
{
  "mode": "quota_limited",
  "isValid": true,
  "status": "active",
  "remaining": 7,
  "unit": "🍥",
  "quota": { "limit": 10, "used": 3, "remaining": 7, "unit": "🍥" },
  "balance": 12.5,
  "billing": {
    "mode": "auto",
    "source": "balance",
    "preferred_subscription_id": null,
    "available": true,
    "unit": "🍥",
    "balance": 12.5,
    "remaining": 12.5
  }
}
```

| 字段                | 类型    | 说明                                                                                                                                  |
| ------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `mode`              | string  | Key 有总额度或滚动限额时为 `quota_limited`，否则为 `unrestricted`                                                                     |
| `isValid`           | boolean | `unrestricted` 时等于 `billing.available`；`quota_limited` 时，状态为 `active`、`quota_exhausted`、`expired` 均为 `true`              |
| `status`            | string  | Key 状态，仅 `quota_limited` 返回                                                                                                     |
| `planName`          | string  | 套餐名或 `钱包余额`，仅 `unrestricted` 返回                                                                                           |
| `remaining`         | number  | `quota_limited` 时为 Key 总额度剩余值，仅有滚动限额时省略；`unrestricted` 时为订阅剩余额度或钱包余额。订阅无限额为 `-1`，余额可为负数 |
| `unit`              | string  | 金额显示单位；仅有滚动限额时省略，读取 `billing.unit`                                                                                 |
| `balance`           | number  | 付款主体余额，仅钱包来源返回                                                                                                          |
| `billing`           | object  | 结算来源，始终返回                                                                                                                    |
| `quota`             | object  | Key 总额度大于 0 时返回，含 `limit`、`used`、`remaining`、`unit`                                                                      |
| `rate_limits`       | array   | 已配置滚动限额且查询成功时返回                                                                                                        |
| `expires_at`        | string  | Key 到期时间，RFC3339；仅 `quota_limited` 且设置了到期时间时返回                                                                      |
| `days_until_expiry` | integer | Key 剩余天数，与 `expires_at` 一起返回                                                                                                |

过期或额度耗尽的 Key 仍可查询，`isValid=true` 不保证可消费。

### `billing`

| 字段                         | 类型            | 说明                                                                          |
| ---------------------------- | --------------- | ----------------------------------------------------------------------------- |
| `mode`                       | string          | `auto`：可用订阅优先，余额兜底；`subscription`：指定订阅；`balance`：只用余额 |
| `source`                     | string          | `subscription` 或 `balance`                                                   |
| `preferred_subscription_id`  | integer \| null | Key 指定的订阅 ID                                                             |
| `available`                  | boolean         | 资金来源是否可用；钱包按余额大于 0 判断                                       |
| `unit`                       | string          | 金额显示单位                                                                  |
| `remaining`                  | number          | 所选来源剩余值；无订阅快照时省略                                              |
| `balance`                    | number          | 仅钱包来源返回                                                                |
| `subscription_id`、`plan_id` | integer         | 有订阅快照时返回                                                              |
| `plan_name`                  | string          | 有套餐信息时返回                                                              |

订阅来源不返回余额，钱包来源不返回订阅。指定订阅失效时仍为订阅来源，`available=false`；无法读取快照时，`subscription` 仅含 `id` 和 `available:false`。

### `subscription`

| 字段                                                       | 类型           | 说明                                               |
| ---------------------------------------------------------- | -------------- | -------------------------------------------------- |
| `id`、`plan_id`                                            | integer        | 订阅、套餐 ID                                      |
| `daily_usage_usd`、`weekly_usage_usd`、`monthly_usage_usd` | number         | 日、周、月已用额度                                 |
| `daily_limit_usd`、`weekly_limit_usd`、`monthly_limit_usd` | number \| null | 日、周、月上限；`null` 或不大于 0 表示该周期不限额 |
| `weekly_window_start`                                      | string \| null | 周窗口起点，RFC3339                                |
| `expires_at`                                               | string         | 订阅到期时间，RFC3339                              |
| `status`                                                   | string         | 订阅状态                                           |

`*_usd` 为保留字段名，金额按 `unit` 显示，见 [计费说明](/docs/tokenflux/billing)。

### `rate_limits[]`

| 字段                         | 类型           | 说明                                             |
| ---------------------------- | -------------- | ------------------------------------------------ |
| `window`                     | string         | `5h`、`1d` 或 `7d`，仅含已配置窗口               |
| `limit`、`used`、`remaining` | number         | 消费额度上限、有效用量、剩余额度；剩余值最低为 0 |
| `window_start`               | string \| null | 窗口起点，RFC3339                                |
| `reset_at`                   | string         | 重置时间，RFC3339；仅窗口已启动且未过期时返回    |

## 用量统计

统计失败时省略对应字段；`model_stats` 无记录时省略，`daily_usage` 无记录时返回 `[]`，不补齐空日期。

### `usage`

`today` 为今日汇总，`total` 为累计汇总：

| 字段                                         | 类型    | 说明                          |
| -------------------------------------------- | ------- | ----------------------------- |
| `requests`                                   | integer | 请求数                        |
| `input_tokens`、`output_tokens`              | integer | 输入、输出 Token 数           |
| `cache_creation_tokens`、`cache_read_tokens` | integer | 缓存创建、读取 Token 数       |
| `total_tokens`                               | integer | 输入、输出、缓存 Token 数之和 |
| `cost`、`actual_cost`                        | number  | 标准计费、实际扣费            |

`usage` 另含 `average_duration_ms`（累计平均耗时，毫秒）、`rpm`、`tpm`（最近 5 分钟的平均每分钟请求数、Token 数，整数）。

### `daily_usage[]`、`model_stats[]`

共有字段：`requests`、`input_tokens`、`output_tokens`、`cache_read_tokens`、`total_tokens`、`cost`、`actual_cost`。

| 字段     | `daily_usage[]`      | `model_stats[]`         |
| -------- | -------------------- | ----------------------- |
| 分组     | `date`，`YYYY-MM-DD` | `model`，请求模型名     |
| 缓存写入 | `cache_write_tokens` | `cache_creation_tokens` |
| 账号成本 | 无                   | `account_cost`          |

## 错误

`days` 非法返回 400：

```json
{
  "type": "error",
  "error": { "type": "invalid_request_error", "message": "Invalid days, allowed range is 1-90" }
}
```

获取结算来源失败返回 500，`error.type=api_error`。认证错误使用顶层 `code`、`message`，例如：

```json
{ "code": "INVALID_API_KEY", "message": "Invalid API key" }
```

认证与权限错误见 [错误码](/docs/errors)。
