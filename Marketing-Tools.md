The `magebitcom/magento2-mcp-marketing-tools` sub-module ships **13 marketing tools** that let an MCP-connected AI agent read and manage Magento **catalog price rules** (storefront-side product discounts), **cart price rules** (basket-side promotions), and the **coupon codes** attached to cart rules — the same entities your team manages under **Marketing → Promotions** in the admin.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-marketing-tools
bin/magento module:enable Magebit_McpMarketingTools
bin/magento setup:upgrade
bin/magento cache:flush
```

All marketing tools are namespaced `marketing.*` and follow the same conventions:

- Each tool is gated by its own admin-role ACL under `Magebit_McpMarketingTools::tool_marketing_*` — the admin role you give the token-issuing user must grant the tool's resource.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]] for the full write-gate explanation.
- Destructive writes (`delete`, `apply_all`, `coupon.generate`) advertise `requires_confirmation: true`. The idempotent `set_active` toggles do not require confirmation — they're considered safe-to-replay.
- Every write also enforces the **underlying** admin ACL: catalog-rule writes assert `Magento_CatalogRule::promo_catalog`; cart-rule and coupon writes assert `Magento_SalesRule::quote`.
- Read responses are composed from field resolvers (`CatalogRuleFieldResolverInterface` / `CartRuleFieldResolverInterface` / `CouponFieldResolverInterface`). Third-party modules can register their own resolvers to add fields to any response without forking the tool.
- **List-tool `filters` publish typed sub-schemas.** Every supported filter key advertises its own type and allowed values in the tool schema, so a connected AI sees what each filter expects rather than guessing at an untyped bag — which means fewer malformed calls and retries. Unknown keys are still accepted and handed to registered filter translators. This needs base module `Magebit_Mcp` **^1.1**, which recent versions of this pack require.

## Sample session — "what sales rules do we currently have active?"

A store owner asks the AI to pull the currently-running promotions. The AI lists active cart price rules, summarising each by name, discount mechanic, coupon requirement, and usage so far.

![Sample MCP session — operator asks what sales rules are currently active; the AI calls marketing.cart_rule.list and reports four active cart price rules including buy-X-get-Y, free shipping, percentage off, and a coupon-gated discount.](assets/cart-rules-list-example.svg)

One tool call, no writes — and the same shape works for `marketing.catalog_rule.list` if you want product-level discounts instead of cart-level.

## Tool catalog

| Tool | Mode | ACL | Underlying ACL |
|---|---|---|---|
| `marketing.catalog_rule.list` | read | `Magebit_McpMarketingTools::tool_marketing_catalog_rule_list` | — |
| `marketing.catalog_rule.get` | read | `Magebit_McpMarketingTools::tool_marketing_catalog_rule_get` | — |
| `marketing.catalog_rule.delete` | **write** | `Magebit_McpMarketingTools::tool_marketing_catalog_rule_delete` | `Magento_CatalogRule::promo_catalog` |
| `marketing.catalog_rule.set_active` | **write** | `Magebit_McpMarketingTools::tool_marketing_catalog_rule_set_active` | `Magento_CatalogRule::promo_catalog` |
| `marketing.catalog_rule.apply_all` | **write** | `Magebit_McpMarketingTools::tool_marketing_catalog_rule_apply_all` | `Magento_CatalogRule::promo_catalog` |
| `marketing.cart_rule.list` | read | `Magebit_McpMarketingTools::tool_marketing_cart_rule_list` | — |
| `marketing.cart_rule.get` | read | `Magebit_McpMarketingTools::tool_marketing_cart_rule_get` | — |
| `marketing.cart_rule.delete` | **write** | `Magebit_McpMarketingTools::tool_marketing_cart_rule_delete` | `Magento_SalesRule::quote` |
| `marketing.cart_rule.set_active` | **write** | `Magebit_McpMarketingTools::tool_marketing_cart_rule_set_active` | `Magento_SalesRule::quote` |
| `marketing.cart_rule.coupon.list` | read | `Magebit_McpMarketingTools::tool_marketing_cart_rule_coupon_list` | — |
| `marketing.cart_rule.coupon.get` | read | `Magebit_McpMarketingTools::tool_marketing_cart_rule_coupon_get` | — |
| `marketing.cart_rule.coupon.generate` | **write** | `Magebit_McpMarketingTools::tool_marketing_cart_rule_coupon_generate` | `Magento_SalesRule::quote` |
| `marketing.cart_rule.coupon.delete` | **write** | `Magebit_McpMarketingTools::tool_marketing_cart_rule_coupon_delete` | `Magento_SalesRule::quote` |

## Catalog price rules

### `marketing.catalog_rule.list`

Paginated search across catalog price rules. Each row composed from `CatalogRuleFieldResolverInterface` array. Wraps the catalog-rule admin grid collection (no API `getList()` exists).

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `name` (substring), `is_active` (bool), `customer_group_id` (int), `website_id` (scalar or array), `from_date_after` (ISO date), `to_date_before` (ISO date). |
| `sort_by` | string | no | Sortable: `sort_order`, `name`, `rule_id`, `is_active`, `from_date`, `to_date`. Default `sort_order`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 200. Default 50. |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Drop resolver keys. |

### `marketing.catalog_rule.get`

Single catalog rule by `rule_id`. Resolver set includes the full serialised condition tree as nested JSON. Wraps a catalog-rule collection lookup by id.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Numeric `catalogrule.rule_id` (≥ 1). |
| `fields` | array of string | no | Whitelist. |
| `exclude` | array of string | no | Drop. |

### `marketing.catalog_rule.delete`

Delete a catalog rule. Wraps `CatalogRuleRepositoryInterface::delete()`.

**Write tool.** Requires confirmation.

Storefront prices are recomputed when the `catalogrule_rule` indexer next runs, or immediately via `marketing.catalog_rule.apply_all`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Numeric `catalogrule.rule_id` to delete (≥ 1). |

### `marketing.catalog_rule.set_active`

Enable or disable a catalog rule by id. Wraps `CatalogRuleRepositoryInterface::save()`.

**Write tool.** Does NOT require confirmation (idempotent toggle).

Saving invalidates the `catalogrule_rule` indexer; storefront prices update on the next cron run or via `marketing.catalog_rule.apply_all`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Numeric `catalogrule.rule_id` (≥ 1). |
| `is_active` | boolean | yes | `true` to enable, `false` to disable. |

### `marketing.catalog_rule.apply_all`

Trigger the catalog-rule index rebuild so storefront prices reflect the current rules. Wraps `Magento\CatalogRule\Model\Rule\Job::applyAll()`.

**Write tool.** Requires confirmation.

Invalidates the `catalogrule_rule` indexer; the rebuild walks every catalog-rule × product × store combination and rewrites the `catalogrule_product_*` aggregation tables. On realtime mode the rebuild runs immediately and can take minutes on large catalogs — run off-peak. On schedule mode it runs on the next cron pass.

**Arguments**

None.

## Cart price rules

### `marketing.cart_rule.list`

Paginated search across cart price rules. Composed from `CartRuleFieldResolverInterface` array. Wraps `RuleRepositoryInterface::getList()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `name` (substring), `is_active` (bool), `coupon_type` (`NO_COUPON`, `SPECIFIC_COUPON`, `AUTO`), `customer_group_id` (int), `website_id` (scalar or array), `from_date_after` (ISO date), `to_date_before` (ISO date). |
| `sort_by` | string | no | Sortable: `sort_order`, `name`, `rule_id`, `is_active`, `from_date`, `to_date`. Default `sort_order`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 200. Default 50. |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Drop resolver keys. |

### `marketing.cart_rule.get`

Single cart rule by `rule_id`. Resolver set includes both the cart/customer `condition` tree AND the product-applicability `action_condition` tree as serialised nested JSON, plus per-store labels. Wraps `RuleRepositoryInterface::getById()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Numeric `salesrule.rule_id` (≥ 1). |
| `fields` | array of string | no | Whitelist. |
| `exclude` | array of string | no | Drop. |

### `marketing.cart_rule.delete`

Delete a cart rule by id. Wraps `RuleRepositoryInterface::deleteById()`.

**Write tool.** Requires confirmation.

Cascade-deletes the rule's coupons via foreign key. Existing orders that previously used a coupon under this rule are unaffected.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Numeric `salesrule.rule_id` to delete (≥ 1). |

### `marketing.cart_rule.set_active`

Enable or disable a cart rule. Wraps `RuleRepositoryInterface::save()`.

**Write tool.** Does NOT require confirmation (idempotent toggle).

Disabling immediately stops the rule from applying to new carts; existing orders are unaffected.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Numeric `salesrule.rule_id` (≥ 1). |
| `is_active` | boolean | yes | `true` to enable, `false` to disable. |

## Coupons

### `marketing.cart_rule.coupon.list`

Paginated search across coupons attached to cart rules. Composed from `CouponFieldResolverInterface` array. Wraps `CouponRepositoryInterface::getList()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `rule_id` (scalar or array — scopes to one rule or many), `code` (substring), `type` (`MANUAL` or `GENERATED`), `is_primary` (bool), `created_after` (ISO date). |
| `sort_by` | string | no | Sortable: `created_at`, `code`, `times_used`, `usage_limit`, `expiration_date`. Default `created_at`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `desc`. |
| `page` | integer | no | 1-based. Default 1. |
| `page_size` | integer | no | Capped at 500. Default 100. |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Drop resolver keys. |

### `marketing.cart_rule.coupon.get`

Single coupon by `coupon_id`. Wraps `CouponRepositoryInterface::getById()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `coupon_id` | integer | yes | Numeric `salesrule_coupon.coupon_id` (≥ 1). |
| `fields` | array of string | no | Whitelist. |
| `exclude` | array of string | no | Drop. |

### `marketing.cart_rule.coupon.generate`

Auto-generate one or more unique coupon codes under a cart rule. Wraps `CouponManagementInterface::generate()`.

**Write tool.** Requires confirmation.

The cart rule must have `coupon_type = SPECIFIC_COUPON` AND `use_auto_generation = true`, otherwise Magento rejects the call. Returns the generated codes in the response so the operator can hand them out.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Cart-rule id to generate codes under (≥ 1). |
| `quantity` | integer | yes | Number of unique codes to generate (1–1000). |
| `length` | integer | no | Code length excluding prefix/suffix (6–32, default 12). |
| `format` | string | no | Code alphabet: `ALPHANUMERIC`, `ALPHABETICAL`, or `NUMERIC`. Default `ALPHANUMERIC`. |
| `prefix` | string | no | Fixed prefix prepended to every code (max 32 chars). |
| `suffix` | string | no | Fixed suffix appended to every code (max 32 chars). |
| `delimiter_at_every` | integer | no | Insert delimiter every N characters (1–16). |
| `delimiter` | string | no | Delimiter string (only used if `delimiter_at_every` is set, max 4 chars). |

### `marketing.cart_rule.coupon.delete`

Bulk-delete coupons by id or by code. Wraps `CouponManagementInterface::deleteByIds()` / `deleteByCodes()`.

**Write tool.** Requires confirmation.

Exactly one of `coupon_ids` or `codes` — the two are mutually exclusive. Returns `failed_items[]` (deletion failed) and `missing_items[]` (id/code not found) so partial bulk-deletes are visible. Existing orders that previously used a deleted code are unaffected.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `coupon_ids` | array of integer | one-of | Numeric coupon ids to delete. |
| `codes` | array of string | one-of | Coupon codes to delete. |
| `ignore_invalid_coupons` | boolean | no | Skip rather than fail on invalid coupons. Default `true`. |

## Extending

Read responses are not hard-coded — they're assembled by ordered field resolvers, and `list` filters are translated by registered `FilterTranslatorInterface`s.

To add a custom field (e.g. an external campaign id) to every `marketing.catalog_rule.get` response, register a `Magebit\McpMarketingTools\Api\CatalogRuleFieldResolverInterface` in DI under the catalog-rule tool's `fieldResolvers` argument. To expose a new filter on `marketing.catalog_rule.list`, register a `Magebit\McpMarketingTools\Api\CatalogRuleFilterTranslatorInterface` under the list tool's `filterTranslators` argument — note that catalog-rule filters operate on the raw admin grid `Collection`, while cart-rule and coupon translators operate on a `SearchCriteriaBuilder`. The same hooks exist for cart rules (`Magebit\McpMarketingTools\Api\CartRuleFieldResolverInterface` / `Magebit\McpMarketingTools\Api\CartRuleFilterTranslatorInterface`) and coupons (`Magebit\McpMarketingTools\Api\CouponFieldResolverInterface` / `Magebit\McpMarketingTools\Api\CouponFilterTranslatorInterface`).

See the sub-module's `docs/EXTENDING.md` for the full contract.
