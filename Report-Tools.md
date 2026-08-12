The `magebitcom/magento2-mcp-report-tools` sub-module ships **25 report tools** that let an MCP-connected AI agent read every report Magento exposes under **Reports** in the admin — shopping cart activity, marketing (search terms, newsletter problems), reviews, aggregated sales (orders, tax, invoiced, shipping, refunds, coupons), customer activity, product activity (viewed, bestsellers, low stock, ordered, downloads), the admin dashboard summary, and the statistics-refresh jobs that keep the aggregated tables current.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-report-tools
bin/magento module:enable Magebit_McpReportTools
bin/magento setup:upgrade
bin/magento cache:flush
```

All report tools are namespaced `reports.*` and follow the same conventions:

- Each tool is gated by its own admin-role ACL under `Magebit_McpReportTools::mcp_tool_reports_*` — note the extra `mcp_` segment vs the other tool packs.
- The two write tools (`reports.statistics.refresh_recent`, `reports.statistics.refresh_lifetime`) require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token, and advertise `requires_confirmation: true`. See [[Setup]] for the full write-gate explanation.
- Every tool also enforces the **underlying** `Magento_Reports::*` admin ACL — refresh tools assert `Magento_Reports::statistics` — so MCP can never do what the admin UI would forbid for the same role.
- All list/report tools share a common paging shape — `page` (1-based) and `page_size` capped at **500**, default **100**. This is wider than the other tool packs because report rows are usually narrower than full entities.
- **Every date argument is strict `YYYY-MM-DD`.** Anything else — including US-style `07/27/2026` or any other locale format — is rejected with a validation error rather than mis-parsed into the wrong range. Some tools previously accepted locale formats and silently read the wrong window; that's now a hard error instead. Dates are evaluated as store-timezone calendar days.
- These tools do NOT expose `fields` / `exclude` projection — every available column from the underlying Magento report collection is returned. The other tool packs (CMS, Catalog, Customer, Marketing, Order) DO offer projection; this one does not.
- Numeric values come through typed (int/float, not strings) — `RowSerializer::normalise()` coerces numeric strings on the way out.

## Tool catalog

| Tool | Mode | ACL | Underlying ACL |
|---|---|---|---|
| `reports.cart.products` | read | `Magebit_McpReportTools::mcp_tool_reports_cart_products` | `Magento_Reports::report_shopcart_product` |
| `reports.cart.abandoned` | read | `Magebit_McpReportTools::mcp_tool_reports_cart_abandoned` | `Magento_Reports::report_shopcart_abandoned` |
| `reports.marketing.search_terms` | read | `Magebit_McpReportTools::mcp_tool_reports_marketing_search_terms` | `Magento_Search::search` |
| `reports.marketing.newsletter_problems` | read | `Magebit_McpReportTools::mcp_tool_reports_marketing_newsletter_problems` | `Magento_Newsletter::problem_report` |
| `reports.reviews.by_product` | read | `Magebit_McpReportTools::mcp_tool_reports_reviews_by_product` | `Magento_Reports::review_product_report` |
| `reports.reviews.by_customer` | read | `Magebit_McpReportTools::mcp_tool_reports_reviews_by_customer` | `Magento_Reports::review_customer_report` |
| `reports.sales.orders` | read | `Magebit_McpReportTools::mcp_tool_reports_sales_orders` | `Magento_Reports::salesroot_sales` |
| `reports.sales.tax` | read | `Magebit_McpReportTools::mcp_tool_reports_sales_tax` | `Magento_Reports::tax` |
| `reports.sales.invoiced` | read | `Magebit_McpReportTools::mcp_tool_reports_sales_invoiced` | `Magento_Reports::invoiced` |
| `reports.sales.shipping` | read | `Magebit_McpReportTools::mcp_tool_reports_sales_shipping` | `Magento_Reports::shipping` |
| `reports.sales.refunds` | read | `Magebit_McpReportTools::mcp_tool_reports_sales_refunds` | `Magento_Reports::refunded` |
| `reports.sales.coupons` | read | `Magebit_McpReportTools::mcp_tool_reports_sales_coupons` | `Magento_Reports::coupons` |
| `reports.customers.orders` | read | `Magebit_McpReportTools::mcp_tool_reports_customers_orders` | `Magento_Reports::customers_orders` |
| `reports.customers.totals` | read | `Magebit_McpReportTools::mcp_tool_reports_customers_totals` | `Magento_Reports::totals` |
| `reports.customers.new` | read | `Magebit_McpReportTools::mcp_tool_reports_customers_new` | `Magento_Reports::accounts` |
| `reports.customers.online` | read | `Magebit_McpReportTools::mcp_tool_reports_customers_online` | `Magento_Customer::online` |
| `reports.products.viewed` | read | `Magebit_McpReportTools::mcp_tool_reports_products_viewed` | `Magento_Reports::product_viewed` |
| `reports.products.bestsellers` | read | `Magebit_McpReportTools::mcp_tool_reports_products_bestsellers` | `Magento_Reports::bestsellers` |
| `reports.products.low_stock` | read | `Magebit_McpReportTools::mcp_tool_reports_products_low_stock` | `Magento_Reports::product_lowstock` |
| `reports.products.ordered` | read | `Magebit_McpReportTools::mcp_tool_reports_products_ordered` | `Magento_Reports::product_sold` |
| `reports.products.downloads` | read | `Magebit_McpReportTools::mcp_tool_reports_products_downloads` | `Magento_Reports::product_downloads` |
| `reports.dashboard.summary` | read | `Magebit_McpReportTools::mcp_tool_reports_dashboard_summary` | `Magento_Backend::dashboard` |
| `reports.statistics.status` | read | `Magebit_McpReportTools::mcp_tool_reports_statistics_status` | `Magento_Reports::statistics` |
| `reports.statistics.refresh_recent` | **write** | `Magebit_McpReportTools::mcp_tool_reports_statistics_refresh_recent` | `Magento_Reports::statistics` |
| `reports.statistics.refresh_lifetime` | **write** | `Magebit_McpReportTools::mcp_tool_reports_statistics_refresh_lifetime` | `Magento_Reports::statistics` |

## Shopping cart reports

### `reports.cart.products`

Products currently in open carts, ranked by order count + cart count. Mirrors admin *Reports → Shopping Cart → Products in Carts*. Live query against `quote_item`. Wraps `Magento\Reports\Model\ResourceModel\Quote\Item\CollectionFactory`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `store_id` | array of int | no | Store-view ids to scope to. Omit for all stores. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.cart.abandoned`

Carts that started checkout but were never converted. Includes customer email/name, item count, subtotal, created_at, updated_at. Mirrors *Reports → Shopping Cart → Abandoned Carts*. Wraps `Magento\Reports\Model\ResourceModel\Quote\CollectionFactory`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `from` | string | no | Lower bound on last-updated date (`YYYY-MM-DD`), as a store-timezone calendar day. |
| `to` | string | no | Upper bound on last-updated date (`YYYY-MM-DD`). |
| `store_id` | array of int | no | Store-view ids. Omit for all stores. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

Three things changed here recently, and all are worth knowing:

- **`from` / `to` are new**, and filter on `updated_at` — the cart's last activity, not when it was created. This is what makes "abandoned carts from last week" answerable in one call.
- **`page_size` is now actually enforced.** Earlier versions could return the entire unbounded result set, so a store with a large abandoned-cart table may see this tool return far fewer rows than it used to. Page through it rather than assuming the first response is everything.
- **`remote_ip` is no longer returned.** Customer IP addresses were dropped from the response.

## Marketing reports

### `reports.marketing.search_terms`

Storefront search queries ranked by popularity with result count. Mirrors *Reports → Marketing → Search Terms*. Useful for finding zero-result queries and high-volume terms. Wraps `Magento\Search\Model\ResourceModel\Query\CollectionFactory`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `store_id` | integer | no | Store-view id. Omit for all stores. |
| `query_prefix` | string | no | Case-insensitive prefix match on `query_text` (min 1 char). |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.marketing.newsletter_problems`

Newsletter queue problem reports (bounces, send failures). Returns subscriber email, queue id, subject, error code, error text. Mirrors *Reports → Marketing → Newsletter Problem Reports*. Wraps `Magento\Newsletter\Model\ResourceModel\Problem\CollectionFactory`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

## Review reports

### `reports.reviews.by_product`

Products ranked by review count with average rating. Mirrors *Reports → Reviews → By Products*. Live query against `review` + `rating_option_vote_aggregated`. Wraps `Magento\Reports\Model\ResourceModel\Review\Product\CollectionFactory`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.reviews.by_customer`

Customers ranked by number of reviews posted. Mirrors *Reports → Reviews → By Customers*. Wraps `Magento\Reports\Model\ResourceModel\Review\Customer\CollectionFactory`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

## Sales aggregation reports

All six sales aggregation tools share the same argument shape (below) and all read **pre-aggregated** tables. If numbers look stale, run `reports.statistics.refresh_recent` with the matching `report_codes` first. Dates are parsed in the store timezone and validated as `YYYY-MM-DD`.

**Shared arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `from` | string | yes | Start date (`YYYY-MM-DD`). |
| `to` | string | yes | End date (`YYYY-MM-DD`). |
| `period` | string | no | Bucket size: `day`, `month`, or `year`. Default `day`. |
| `store_id` | integer | no | Limit to one store-view id. Omit for all stores. |
| `order_statuses` | array of string | no | Restrict to given order statuses (e.g. `["complete", "processing"]`). Not all sales tools honour this filter. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.sales.orders`

Order sales aggregated per period — order count, items sold, revenue, profit, tax, shipping, discount, cancellations, refunded. Reads `sales_order_aggregated_created` / `_updated`. Wraps `Magento\Sales\Model\ResourceModel\Report\Order\CollectionFactory`. Aggregation code: `sales`.

### `reports.sales.tax`

Tax collected aggregated per period and tax rate — tax name, percent, amount, base amount, order count. Reads `tax_order_aggregated_created`. Wraps `Magento\Tax\Model\ResourceModel\Report\CollectionFactory`. Aggregation code: `tax`.

### `reports.sales.invoiced`

Invoicing activity aggregated per period by **invoice date** — invoiced orders, invoiced total, invoiced total paid, invoiced total not paid. Reads `sales_invoiced_aggregated`. Wraps `Magento\Sales\Model\ResourceModel\Report\Invoiced\Collection\InvoicedFactory`. Aggregation code: `invoiced`.

### `reports.sales.shipping`

Shipping revenue aggregated per period, carrier, and method — order count, total shipping, total shipping actual. Date axis is the **shipment date**. Reads `sales_shipping_aggregated`. Wraps `Magento\Sales\Model\ResourceModel\Report\Shipping\Collection\ShipmentFactory`. Aggregation code: `shipping`.

### `reports.sales.refunds`

Refund activity aggregated per period — refunded orders, online vs offline refund totals. Date axis is the **refund date**. Reads `sales_refunded_aggregated`. Wraps `Magento\Sales\Model\ResourceModel\Report\Refunded\Collection\RefundedFactory`. Aggregation code: `refunded`.

### `reports.sales.coupons`

Coupon / sales-rule usage aggregated per period — coupon code, rule name, uses, subtotal, discount, total, revenue. Reads `salesrule_coupon_aggregated`. Wraps `Magento\SalesRule\Model\ResourceModel\Report\CollectionFactory`. Aggregation code: `coupons`.

## Customer reports

### `reports.customers.orders`

Customers ranked by order count in a date range. Mirrors *Reports → Customers → Order Count*. Live query against `sales_order` — no aggregation refresh needed.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `from` | string | yes | Start date (`YYYY-MM-DD`). |
| `to` | string | yes | End date (`YYYY-MM-DD`). |
| `store_id` | integer | no | Store-view id. Omit for all stores. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.customers.totals`

Customers ranked by total amount spent in a date range. Mirrors *Reports → Customers → Order Total*. Live query against `sales_order` — no aggregation refresh needed.

**Arguments**

Same as `reports.customers.orders`.

### `reports.customers.new`

Count of newly registered customer accounts per period in the given date range. Mirrors *Reports → Customers → New*. Live query against `customer_entity` — no aggregation refresh needed.

**Arguments**

Same as `reports.customers.orders`.

### `reports.customers.online`

Live snapshot of visitors currently on the site — `visitor_id`, customer identity when logged in (email, firstname, lastname), `visitor_type` (`customer` or `visitor`), `last_visit_at`, `last_url`. Useful for "who's shopping right now".

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `visitor_type` | string | no | `customer` or `visitor`. Omit for both. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

## Product reports

### `reports.products.viewed`

Most-viewed products in a date range, aggregated per period. Returns `product_id`, `product_name`, `product_price`, `views_num`. Reads `report_viewed_product_aggregated_*` — if stale, refresh with `report_codes=["viewed"]`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `from` | string | yes | Start date (`YYYY-MM-DD`). |
| `to` | string | yes | End date (`YYYY-MM-DD`). |
| `period` | string | no | Bucket size: `day`, `month`, `year`. Default `day`. |
| `store_id` | integer | no | Store-view id. Omit for all stores. |
| `order_statuses` | array of string | no | Restrict to given order statuses. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.products.bestsellers`

Bestselling products by quantity ordered, aggregated per period. Returns `product_id`, `product_name`, `product_price`, `qty_ordered`. Reads `sales_bestsellers_aggregated_*` — if stale, refresh with `report_codes=["bestsellers"]`.

**Arguments**

Same as `reports.products.viewed`.

### `reports.products.low_stock`

Products at or below their notify-stock threshold (configured per product or globally). Live query — no aggregation refresh needed.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `store_id` | integer | no | Store-view id. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.products.ordered`

Quantity ordered per product in a date range (excludes cancelled orders). Mirrors *Reports → Products → Ordered*. Live query against `sales_order_item` + `sales_order` — no aggregation refresh needed.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `from` | string | yes | Start date (`YYYY-MM-DD`). |
| `to` | string | yes | End date (`YYYY-MM-DD`). |
| `store_id` | integer | no | Store-view id. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

### `reports.products.downloads`

Downloadable product links ranked by purchases and downloads. Mirrors *Reports → Products → Downloads*. Live query against `downloadable_link_purchased_item`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |

## Dashboard

### `reports.dashboard.summary`

One-call roll-up mirroring the admin Dashboard screen. Returns: lifetime totals (lifetime sales, average order amount), period totals (revenue / tax / shipping / quantity for the requested period), recent orders, top search terms, and top bestsellers. Lifetime and period totals read pre-aggregated `sales_order_aggregated_created` — run `reports.statistics.refresh_recent` if stale. Bestseller and search data are live-computed.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `store_id` | integer | no | Store-view id. Omit for all stores. |
| `period_from` | string | no | Period start (`YYYY-MM-DD`). Defaults to 30 days ago. |
| `period_to` | string | no | Period end (`YYYY-MM-DD`). Defaults to today. |
| `recent_orders_limit` | integer | no | Recent orders to return (default 5, max 20). |
| `top_search_terms_limit` | integer | no | Top search terms (default 5, max 50). |
| `top_bestsellers_limit` | integer | no | Top bestsellers (default 5, max 50). |

## Statistics refresh

### `reports.statistics.status`

Read the last-refresh timestamp per registered aggregation code. Use before deciding whether to run a refresh.

Returns an array where each entry has: `code` (aggregation code), `flag_code` (internal Magento flag), `resource_class` (FQCN of the resource model), `last_update` (ISO timestamp or `null`), `state` (internal flag state), `refreshed` (boolean — has it ever been refreshed?).

**Arguments**

None.

### `reports.statistics.refresh_recent`

Aggregate report statistics for the last 25 hours (default) or an explicit `from` / `to` window. Mirrors *Reports → Statistics → Refresh Statistics for Last Day*.

**Write tool.** Requires confirmation.

Avoid during peak checkout traffic — aggregation competes with order-path writes on the same sales tables and briefly locks the `report_flag` row. Per-code failures are reported individually and do not abort the rest.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `report_codes` | array of string | no | Report codes to refresh. Use `["ALL"]` for every registered aggregation. Valid codes: `sales`, `tax`, `shipping`, `invoiced`, `refunded`, `coupons`, `bestsellers`, `viewed`. |
| `from` | string | no | Override lower bound as ISO-8601 date/time (e.g. `2026-04-01` or `2026-04-01T00:00:00`). Defaults to 25 hours before "now" in store timezone. |
| `to` | string | no | Override upper bound as ISO-8601 date/time. Defaults to "now". |

### `reports.statistics.refresh_lifetime`

Re-aggregate every row in the source sales tables since store opening, for each requested code. Mirrors *Reports → Statistics → Refresh Lifetime Statistics*.

**Write tool.** Requires confirmation.

Heavy operation — on stores with 500k+ orders, can take 5–30 minutes and elevate DB load noticeably. Strongly recommended off-peak. Per-code failures are reported individually and do not abort the rest.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `report_codes` | array of string | no | Report codes to refresh. Use `["ALL"]` or a subset. |

## Extending

Unlike the other tool packs, the report pack does NOT expose field-resolver or filter-translator extension interfaces — report rows are returned as-is from the underlying Magento collections (numeric strings coerced to int/float by `RowSerializer::normalise()`).

The pluggable surface is the `AggregationRegistry` at `Magebit\McpReportTools\Model\AggregationRegistry`, which maps aggregation codes to their resource-model factories and Magento `Flag` codes. To support a custom report type in the statistics-refresh tools, register your factory in DI under the `AggregationRegistry::$aggregatorFactories` array with your code and factory FQCN.

The built-in codes are `sales`, `tax`, `shipping`, `invoiced`, `refunded`, `coupons`, `bestsellers`, `viewed`.
