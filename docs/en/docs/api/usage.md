# Query Usage

`GET /v1/usage` returns the current API key's quota, billing source, and usage statistics. Team keys use the Owner's billing source.

## Request

```bash
curl --get 'https://tokenflux.dev/v1/usage' \
  --header 'Authorization: Bearer <API_KEY>' \
  --data-urlencode 'days=7' \
  --data-urlencode 'timezone=Asia/Shanghai'
```

For other authentication methods, see [API Endpoints](/en/docs/tokenflux/endpoints#authentication).

### Query Parameters (All Optional)

| Parameter    | Type    | Default                    | Description                                                                                                         |
| ------------ | ------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `days`       | integer | `30`                       | Days for `daily_usage`, from 1 to 90, including today                                                               |
| `start_date` | string  | Current time minus 30 days | Inclusive start of `model_stats`                                                                                    |
| `end_date`   | string  | Current time               | Exclusive end of `model_stats`; a date-only value includes that day                                                 |
| `timezone`   | string  | Server timezone            | IANA timezone for daily query boundaries and dates without offsets; invalid values fall back to the server timezone |

Dates accept `YYYY-MM-DD`, RFC3339, `YYYY-MM-DDTHH:mm[:ss]`, and `YYYY-MM-DD HH:mm[:ss]`. Explicit offsets take precedence; invalid dates retain their defaults.

`usage.today` uses the server timezone. `timezone` affects query boundaries and date parsing, without rebucketing statistics.

## Response

HTTP 200, with fields at the top level. Example:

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

| Field               | Type    | Description                                                                                                                                                                                                               |
| ------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mode`              | string  | `quota_limited` when the key has a total quota or rolling limit; otherwise `unrestricted`                                                                                                                                 |
| `isValid`           | boolean | Equals `billing.available` in `unrestricted` mode; in `quota_limited` mode, `active`, `quota_exhausted`, and `expired` statuses all produce `true`                                                                        |
| `status`            | string  | Key status; `quota_limited` only                                                                                                                                                                                          |
| `planName`          | string  | Plan name or `钱包余额` (wallet balance); `unrestricted` only                                                                                                                                                             |
| `remaining`         | number  | In `quota_limited` mode, remaining key quota; omitted if only rolling limits exist. In `unrestricted` mode, remaining subscription quota or wallet balance. Unlimited subscriptions return `-1`; balances may be negative |
| `unit`              | string  | Amount display unit; omitted for keys with only rolling limits, so read `billing.unit`                                                                                                                                    |
| `balance`           | number  | Payer's balance; wallet source only                                                                                                                                                                                       |
| `billing`           | object  | Billing source; always present                                                                                                                                                                                            |
| `quota`             | object  | Present when the key's total quota is greater than 0; contains `limit`, `used`, `remaining`, and `unit`                                                                                                                   |
| `rate_limits`       | array   | Present when rolling limits are configured and their query succeeds                                                                                                                                                       |
| `expires_at`        | string  | Key expiry, RFC3339; only in `quota_limited` mode with an expiry configured                                                                                                                                               |
| `days_until_expiry` | integer | Key's remaining days; returned alongside `expires_at`                                                                                                                                                                     |

Expired keys and keys with exhausted quotas can still query usage. `isValid=true` does not guarantee spending availability.

### `billing`

| Field                        | Type            | Description                                                                                                       |
| ---------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------- |
| `mode`                       | string          | `auto`: usable subscription first, wallet fallback; `subscription`: selected subscription; `balance`: wallet only |
| `source`                     | string          | `subscription` or `balance`                                                                                       |
| `preferred_subscription_id`  | integer \| null | Subscription ID selected on the key                                                                               |
| `available`                  | boolean         | Whether the source is available; wallet availability requires a positive balance                                  |
| `unit`                       | string          | Amount display unit                                                                                               |
| `remaining`                  | number          | Remaining amount in the source; omitted when no subscription snapshot is available                                |
| `balance`                    | number          | Wallet source only                                                                                                |
| `subscription_id`, `plan_id` | integer         | Present with a subscription snapshot                                                                              |
| `plan_name`                  | string          | Present with plan information                                                                                     |

Subscription sources omit wallet balance; wallet sources omit subscriptions. An invalid selected subscription retains the subscription source with `available=false`. If its snapshot cannot be read, `subscription` contains only `id` and `available:false`.

### `subscription`

| Field                                                      | Type           | Description                                                                                           |
| ---------------------------------------------------------- | -------------- | ----------------------------------------------------------------------------------------------------- |
| `id`, `plan_id`                                            | integer        | Subscription and plan IDs                                                                             |
| `daily_usage_usd`, `weekly_usage_usd`, `monthly_usage_usd` | number         | Daily, weekly, and monthly usage                                                                      |
| `daily_limit_usd`, `weekly_limit_usd`, `monthly_limit_usd` | number \| null | Daily, weekly, and monthly limits; `null` or a value no greater than 0 means that period is unlimited |
| `weekly_window_start`                                      | string \| null | Weekly window start, RFC3339                                                                          |
| `expires_at`                                               | string         | Subscription expiry, RFC3339                                                                          |
| `status`                                                   | string         | Subscription status                                                                                   |

`*_usd` names are retained API fields. Display amounts using `unit`; see [Billing](/en/docs/tokenflux/billing).

### `rate_limits[]`

| Field                        | Type           | Description                                                                      |
| ---------------------------- | -------------- | -------------------------------------------------------------------------------- |
| `window`                     | string         | `5h`, `1d`, or `7d`; configured windows only                                     |
| `limit`, `used`, `remaining` | number         | Spending limit, effective usage, and remaining amount; remaining is clamped to 0 |
| `window_start`               | string \| null | Window start, RFC3339                                                            |
| `reset_at`                   | string         | Reset time, RFC3339; present only for a started, unexpired window                |

## Usage Statistics

Failed statistics queries omit the corresponding fields. Empty `model_stats` is omitted; empty `daily_usage` returns `[]`, without filling dates that have no usage.

### `usage`

`today` summarizes today's usage; `total` summarizes all-time usage:

| Field                                        | Type    | Description                                  |
| -------------------------------------------- | ------- | -------------------------------------------- |
| `requests`                                   | integer | Request count                                |
| `input_tokens`, `output_tokens`              | integer | Input and output token counts                |
| `cache_creation_tokens`, `cache_read_tokens` | integer | Cache creation and read token counts         |
| `total_tokens`                               | integer | Sum of input, output, and cache token counts |
| `cost`, `actual_cost`                        | number  | Standard cost and actual charge              |

`usage` also contains `average_duration_ms` (all-time average duration in milliseconds), `rpm`, and `tpm` (average requests and tokens per minute over the last 5 minutes, as integers).

### `daily_usage[]` and `model_stats[]`

Shared fields: `requests`, `input_tokens`, `output_tokens`, `cache_read_tokens`, `total_tokens`, `cost`, and `actual_cost`.

| Field        | `daily_usage[]`         | `model_stats[]`                   |
| ------------ | ----------------------- | --------------------------------- |
| Grouping     | `date`, as `YYYY-MM-DD` | `model`, the requested model name |
| Cache writes | `cache_write_tokens`    | `cache_creation_tokens`           |
| Account cost | Absent                  | `account_cost`                    |

## Errors

Invalid `days` returns 400:

```json
{
  "type": "error",
  "error": { "type": "invalid_request_error", "message": "Invalid days, allowed range is 1-90" }
}
```

Failure to retrieve the billing source returns 500 with `error.type=api_error`. Authentication errors use top-level `code` and `message`, for example:

```json
{ "code": "INVALID_API_KEY", "message": "Invalid API key" }
```

For authentication and permission errors, see [Error Codes](/en/docs/errors).
