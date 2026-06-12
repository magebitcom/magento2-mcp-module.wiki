The [`magebitcom/magento2-mcp-google-analytics-tools`](https://github.com/magebitcom/magento2-mcp-google-analytics-tools) sub-module ships **7 Google Analytics 4 tools** that let an MCP-connected AI agent discover GA4 properties, run reports, and inspect schema metadata against your store's analytics property — straight from Claude Desktop, ChatGPT, Gemini, Claude Code, or the MCP Inspector.

It mirrors the official [`google-analytics-mcp`](https://github.com/googleanalytics/google-analytics-mcp) server, but is configured entirely through the Magento admin and authenticated with a connected Google account (OAuth) whose refresh token is stored **encrypted** in `core_config_data` — no service-account JSON file on disk.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-google-analytics-tools
bin/magento module:enable Magebit_McpGoogleAnalyticsTools
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

The module pulls in the official Google PHP SDKs (`google/analytics-data`, `google/analytics-admin`, `google/auth`); Composer resolves them automatically.

All Google Analytics tools are namespaced `google_analytics.*` and follow these conventions:

- **All seven tools are read-only.** There are no write tools in this pack, so the store-level *Allow Write Tools* gate and the per-token `allow_writes` flag don't apply here.
- Each tool is gated by its own admin-role ACL under `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_*` — note this pack uses a `tool_` prefix (not the `mcp_tool_` of the other packs).
- Every tool accepts an optional `property_id` argument. When omitted, the **Default GA4 Property ID** from admin config is used. Discover valid ids at runtime with `google_analytics.account.summaries`.
- Errors come back as a **soft error** (`isError: true` in the MCP response) with a human-readable message — the underlying `tools/call` JSON-RPC response still reports success. Common cases: not connected, missing `property_id` with no default configured, and Google API quota / permission failures (the original gRPC status is surfaced).
- Connecting and managing the Google account is itself gated by a separate admin ACL, `Magebit_McpGoogleAnalyticsTools::config` (*Google Analytics MCP Configuration*) — keep that scoped to people who should manage the connection.

## Tool catalog

| Tool | Mode | ACL |
|---|---|---|
| `google_analytics.account.summaries` | read | `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_account_summaries` |
| `google_analytics.property.get` | read | `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_property_get` |
| `google_analytics.property.google_ads_links` | read | `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_property_google_ads_links` |
| `google_analytics.property.custom_dimensions_and_metrics` | read | `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_property_custom_dimensions_and_metrics` |
| `google_analytics.report.run` | read | `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_report_run` |
| `google_analytics.report.run_realtime` | read | `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_report_run_realtime` |
| `google_analytics.report.run_funnel` | read | `Magebit_McpGoogleAnalyticsTools::tool_google_analytics_report_run_funnel` |

## Discovery

These three tools answer "what can I query, and where?" Run them first so a report call later uses real property ids, dimension names, and metric names.

### `google_analytics.account.summaries`

Lists every Google Analytics account and property visible to the connected Google account. **Use this first** to discover the numeric property ids the other tools need.

**Arguments**

None.

### `google_analytics.property.get`

Returns the GA4 Property resource — display name, currency code, time zone, industry category, service level, and so on.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `property_id` | string | no | Numeric GA4 property id. Falls back to the configured default. |

### `google_analytics.property.google_ads_links`

Lists the Google Ads accounts linked to a GA4 property.

**Arguments**

Same as `google_analytics.property.get`.

### `google_analytics.property.custom_dimensions_and_metrics`

Lists the custom dimensions and custom metrics defined on a property. Run this before a report to discover which `customEvent:*` / `customUser:*` fields are available.

**Arguments**

Same as `google_analytics.property.get`.

## Reports

### `google_analytics.report.run`

Runs a GA4 Data API **Core Report** (`runReport`) — the workhorse for historical analytics. Group by dimensions, aggregate metrics, filter, order, and convert revenue between currencies.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `property_id` | string | no | Numeric GA4 property id. Falls back to the configured default. |
| `date_ranges` | array | yes | One or more `{ start_date, end_date, name? }`. Dates are `YYYY-MM-DD` or relative (`today`, `yesterday`, `NdaysAgo`); `name` is echoed back as `dateRange` in each row. |
| `dimensions` | array | no | Each `{ name }` is a GA4 dimension API name (e.g. `country`, `deviceCategory`, `customEvent:plan`). |
| `metrics` | array | no | Each `{ name, expression? }` is a GA4 metric API name (e.g. `activeUsers`, `sessions`, `purchaseRevenue`); `expression` defines a derived metric. |
| `dimension_filter` | object | no | GA4 `FilterExpression` for dimensions (`filter` / `andGroup` / `orGroup` / `notExpression`). |
| `metric_filter` | object | no | GA4 `FilterExpression` for metrics. Same shape as `dimension_filter`. |
| `order_bys` | array | no | GA4 `OrderBy` entries (metric / dimension / pivot, plus `desc`). |
| `limit` | integer | no | Max rows. GA4 caps at 100,000. |
| `offset` | integer | no | Row offset for pagination. |
| `metric_aggregations` | array | no | Aggregations to compute alongside the rows (e.g. `TOTAL`, `MINIMUM`, `MAXIMUM`). |
| `currency_code` | string | no | ISO 4217 code to convert revenue metrics into. |
| `keep_empty_rows` | boolean | no | Return rows where every metric is zero. Defaults to false. |
| `return_property_quota` | boolean | no | Include the property's remaining quota in the response. |

### `google_analytics.report.run_realtime`

Runs a GA4 **Realtime Report** (`runRealtimeReport`) — events from the last 30 minutes. Use for "who's on the site right now" dashboards.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `property_id` | string | no | Numeric GA4 property id. Falls back to the configured default. |
| `dimensions` | array | no | Each `{ name }` is a realtime-eligible dimension (e.g. `country`, `deviceCategory`). |
| `metrics` | array | no | Each `{ name, expression? }` is a realtime-eligible metric (e.g. `activeUsers`, `screenPageViews`). |
| `dimension_filter` | object | no | GA4 `FilterExpression` for dimensions. Same shape as Core reports. |
| `metric_filter` | object | no | GA4 `FilterExpression` for metrics. |
| `order_bys` | array | no | GA4 `OrderBy` entries. |
| `limit` | integer | no | Max rows. |
| `metric_aggregations` | array | no | Aggregations to compute alongside the rows. |
| `minute_ranges` | array | no | Up to two `{ start_minutes_ago, end_minutes_ago, name? }` ranges to compare (each `0–29`; defaults to 29 → 0). Omit for the default last-30-minutes window. |
| `return_property_quota` | boolean | no | Include the property's remaining realtime quota. |

### `google_analytics.report.run_funnel`

Runs a GA4 **Funnel Report** (`runFunnelReport`, Data API `v1alpha`) — step-by-step conversion analysis.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `property_id` | string | no | Numeric GA4 property id. Falls back to the configured default. |
| `date_ranges` | array | yes | One or more `{ start_date, end_date, name? }`. |
| `funnel` | object | yes | Funnel definition. Must include `steps` (each step has `name`, `filterExpression`, and optionally `isDirectlyFollowedBy`). |
| `funnel_breakdown` | object | no | A `breakdownDimension` to break each step's users down by. |
| `funnel_next_action` | object | no | A `nextActionDimension` to compute the next dimension value after each step. |
| `funnel_visualization_type` | string | no | Defaults to `STANDARD_FUNNEL`. |
| `segments` | array | no | Segments to evaluate the funnel for, one result set each. |
| `dimension_filter` | object | no | GA4 `FilterExpression` applied to events before the funnel evaluates. |
| `limit` | integer | no | Max rows. |
| `return_property_quota` | boolean | no | Include the property's remaining quota. |

## Connecting a Google account

The tools act as a real Google user who already has access to your GA4 property — there is no service-account key file. Full step-by-step instructions (enabling the APIs, creating the OAuth client, registering the redirect URI, connecting) live in the [module README](https://github.com/magebitcom/magento2-mcp-google-analytics-tools#connect-a-google-account). In short:

1. In a Google Cloud project, enable the **Google Analytics Data API** and **Google Analytics Admin API**.
2. Create an **OAuth client ID** (*Web application*) under *APIs & Services → Credentials*.
3. Copy the *Authorized redirect URI* shown in *Stores → Configuration → Magebit → Google Analytics MCP → Google Connection* into the OAuth client. Google only accepts public HTTPS hosts (or `localhost`); on a non-public host, set **Redirect Base URL** to a public tunnel host (ngrok / cloudflared) and the displayed URI updates to match.
4. Set the OAuth consent screen *User type* to **Internal** so the client is restricted to your own Google Workspace organization.
5. Paste the client ID + secret into the admin config and *Save Config*.
6. Click **Connect with Google** and approve with an account that has at least **Viewer** access to the property. The status flips to "Connected as you@example.com".
7. *(Optional)* Set a **Default GA4 Property ID** so tool calls can omit `property_id`.

The refresh token is stored encrypted at rest; use **Disconnect** to revoke it from the store.

## Granting tool access

Tool calls go through the standard Magebit MCP token + ACL flow — see [[Setup]] for the full token + role explanation. In brief:

1. Edit the admin role that owns your MCP token under *System → Permissions → User Roles*.
2. Under *Role Resources → Stores → Settings → Configuration → Magebit → MCP → MCP Tools*, tick the Google Analytics tool ACLs you want this token to use (each tool has its own resource, e.g. *Tool: Run Google Analytics Report*).
3. Save. The next `tools/list` from that token will surface the newly-allowed tools.

## Quick example

A Core Report — top 10 countries by active users over the last 7 days:

```jsonc
// JSON-RPC body for POST /mcp
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "google_analytics.report.run",
    "arguments": {
      "date_ranges": [{ "start_date": "7daysAgo", "end_date": "today" }],
      "dimensions": [{ "name": "country" }],
      "metrics": [{ "name": "activeUsers" }, { "name": "sessions" }],
      "order_bys": [{ "metric": { "metric_name": "activeUsers" }, "desc": true }],
      "limit": 10
    }
  }
}
```
