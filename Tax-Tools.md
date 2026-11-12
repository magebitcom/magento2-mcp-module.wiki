The `magebitcom/magento2-mcp-tax-tools` sub-module ships **18 tools** that let an MCP-connected AI agent read and change your **tax setup** — tax rates, tax rules, tax classes — plus Magento's **currency directory** (exchange rates and the currencies your store displays). These are the entities your team manages under **Stores → Tax Rules**, **Stores → Tax Zones and Rates**, and **Stores → Currency Rates**.

> The module is named "tax", but the currency tools live here too. If you came looking for exchange rates, you're in the right place.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-tax-tools
bin/magento module:enable Magebit_McpTaxTools
bin/magento setup:upgrade
bin/magento cache:flush
```

Tools are namespaced `tax.*` and `directory.currency.*`, and follow the same conventions as the rest of the catalog:

- Each tool is gated by its own admin-role ACL under `Magebit_McpTaxTools::tool_*` — the admin role you give the token-issuing user must grant the tool's resource.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]] for the full write-gate explanation.
- **Every** tool here — reads included — also enforces an **underlying** admin ACL (`Magento_Tax::manage_tax` or `Magento_CurrencySymbol::currency_rates`). So an MCP-only role that was granted the tool resource by accident still can't use it without the matching admin-UI permission.
- Destructive and high-impact writes advertise `requires_confirmation: true`, so clients that support user confirmation (Claude Desktop, Claude Web) prompt the operator first.
- Read responses are composed from field resolvers (`RateFieldResolverInterface` / `RuleFieldResolverInterface` / `TaxClassFieldResolverInterface`), so third-party modules — an EU VAT / OSS-IOSS extension, say — can add fields without forking the tool.

## Tool catalog

| Tool | Mode | Confirm? | ACL | Underlying ACL |
|---|---|---|---|---|
| `tax.class.list` | read | no | `Magebit_McpTaxTools::tool_tax_class_list` | `Magento_Tax::manage_tax` |
| `tax.class.get` | read | no | `Magebit_McpTaxTools::tool_tax_class_get` | `Magento_Tax::manage_tax` |
| `tax.class.create` | **write** | no | `Magebit_McpTaxTools::tool_tax_class_create` | `Magento_Tax::manage_tax` |
| `tax.class.update` | **write** | no | `Magebit_McpTaxTools::tool_tax_class_update` | `Magento_Tax::manage_tax` |
| `tax.class.delete` | **write** | **yes** | `Magebit_McpTaxTools::tool_tax_class_delete` | `Magento_Tax::manage_tax` |
| `tax.rate.list` | read | no | `Magebit_McpTaxTools::tool_tax_rate_list` | `Magento_Tax::manage_tax` |
| `tax.rate.get` | read | no | `Magebit_McpTaxTools::tool_tax_rate_get` | `Magento_Tax::manage_tax` |
| `tax.rate.create` | **write** | no | `Magebit_McpTaxTools::tool_tax_rate_create` | `Magento_Tax::manage_tax` |
| `tax.rate.update` | **write** | no | `Magebit_McpTaxTools::tool_tax_rate_update` | `Magento_Tax::manage_tax` |
| `tax.rate.delete` | **write** | **yes** | `Magebit_McpTaxTools::tool_tax_rate_delete` | `Magento_Tax::manage_tax` |
| `tax.rule.list` | read | no | `Magebit_McpTaxTools::tool_tax_rule_list` | `Magento_Tax::manage_tax` |
| `tax.rule.get` | read | no | `Magebit_McpTaxTools::tool_tax_rule_get` | `Magento_Tax::manage_tax` |
| `tax.rule.create` | **write** | no | `Magebit_McpTaxTools::tool_tax_rule_create` | `Magento_Tax::manage_tax` |
| `tax.rule.update` | **write** | no | `Magebit_McpTaxTools::tool_tax_rule_update` | `Magento_Tax::manage_tax` |
| `tax.rule.delete` | **write** | **yes** | `Magebit_McpTaxTools::tool_tax_rule_delete` | `Magento_Tax::manage_tax` |
| `directory.currency.info` | read | no | `Magebit_McpTaxTools::tool_directory_currency_info` | `Magento_CurrencySymbol::currency_rates` |
| `directory.currency.rate.set` | **write** | **yes** | `Magebit_McpTaxTools::tool_directory_currency_rate_set` | `Magento_CurrencySymbol::currency_rates` |
| `directory.currency.rate.import` | **write** | **yes** | `Magebit_McpTaxTools::tool_directory_currency_rate_import` | `Magento_CurrencySymbol::currency_rates` |

Both currency-rate writes require confirmation even though neither deletes anything. A wrong exchange rate mis-prices **every order placed in that currency** until someone notices, so the module treats them as consequential rather than routine.

## How the three pieces fit together

Magento's tax setup is three separate things that only produce tax when all three line up:

- A **tax class** labels *what* is being taxed (a product class like *Taxable Goods*, or a customer class like *Retail Customer*).
- A **tax rate** is a percentage tied to a place (country, region, postcode) — e.g. `DE-19` at 19%.
- A **tax rule** wires them together: "apply these rates to these product classes for these customer classes."

A rate with no rule pointing at it is configured but never charged. That failure mode is the reason for the audit walkthrough below.

## Auditing a tax setup

A rate that exists is not necessarily a rate that gets charged, and a rule that looks right can still point at the wrong classes. Work in this order:

1. **`tax.class.list`** — enumerate the product and customer tax classes that exist, so the `class_id` values used everywhere else mean something.
2. **`tax.rate.list`** — check each row's `linked_rules.orphaned` flag. **`orphaned: true` means no tax rule references that rate**: it is fully configured — country, region, percentage — and never applied to a single order. This is invisible in the admin *Tax Zones and Rates* grid, which only shows that the rate exists.
3. **`tax.rule.list`** — for each rule, read the resolved `rates` and `classes` slices. `rates` expands the rule's rate ids into full descriptors (country, region, postcode, percentage) instead of leaving you to cross-reference ids by hand; `classes` resolves the customer/product class ids into `{id, name}` pairs, so you can see at a glance whether the rule is scoped to the classes it should be.

## Tax classes

### `tax.class.list`

Paginated search across product and customer tax classes.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Typed keys: `class_id` (int or array), `class_name` (exact / `*glob*` / array), `class_type` (`PRODUCT` or `CUSTOMER`, or array). Array values become `IN`. |
| `sort_by` | string | no | Sortable: `class_id`, `class_name`, `class_type`. Default `class_id`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `100`. Default `25`. |
| `fields` | array of string | no | Whitelist resolver keys to include in each row. |
| `exclude` | array of string | no | Drop resolver keys from each row. |

### `tax.class.get`

Single tax class by id.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `class_id` | integer | yes | Tax class id. |
| `fields` | array of string | no | Whitelist resolver keys to include. |
| `exclude` | array of string | no | Resolver keys to drop. |

### `tax.class.create`

Create a product or customer tax class.

**Write tool.**

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `class_name` | string | yes | Display name, e.g. *Reduced Rate*. |
| `class_type` | string | yes | `PRODUCT` for product classes, `CUSTOMER` for customer-group classes. |

### `tax.class.update`

Rename a tax class. The class *type* is fixed at creation and cannot be changed.

**Write tool.**

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `class_id` | integer | yes | Tax class id. |
| `class_name` | string | yes | New display name. |

### `tax.class.delete`

Permanently delete a tax class.

**Write tool.** Requires confirmation. Products and customer groups assigned to the class lose that assignment — check `tax.rule.list` for rules referencing it first.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `class_id` | integer | yes | Tax class id. |

## Tax rates

### `tax.rate.list`

Paginated search across configured tax rates. Each row carries a `linked_rules` slice — including the `orphaned` flag described in [Auditing a tax setup](#auditing-a-tax-setup).

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Typed keys: `tax_calculation_rate_id` (int or array), `code` (exact / `*glob*` / array), `tax_country_id` (two-letter code, e.g. `DE`), `tax_region_id` (int; `0` = all regions), `tax_postcode` (pattern; `*` = all), `rate` (number). Array values become `IN`. |
| `sort_by` | string | no | Sortable: `tax_calculation_rate_id`, `code`, `tax_country_id`, `tax_region_id`, `tax_postcode`, `rate`. Default `tax_calculation_rate_id`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `100`. Default `25`. |
| `fields` | array of string | no | Whitelist resolver keys to include in each row. |
| `exclude` | array of string | no | Drop resolver keys from each row. |

### `tax.rate.get`

Single tax rate by id.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rate_id` | integer | yes | Tax rate id. |
| `fields` | array of string | no | Whitelist resolver keys to include. |
| `exclude` | array of string | no | Resolver keys to drop. |

### `tax.rate.create`

Create a tax rate.

**Write tool.** A new rate charges nothing until a tax rule references it — follow up with `tax.rule.create` or `tax.rule.update`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `code` | string | yes | Unique rate code, e.g. `DE-19`. |
| `tax_country_id` | string | yes | Two-letter ISO country code. |
| `rate` | number | yes | Percentage — `19` means 19%, not `0.19`. |
| `tax_region_id` | integer | no | Region id. `0` or omitted means all regions. |
| `tax_postcode` | string | no | Postcode pattern. `*` means all postcodes. |
| `zip_is_range` | boolean | no | Treat the postcode scope as a numeric range. |
| `zip_from` | integer | no | Range start. Required when `zip_is_range` is true, rejected otherwise. |
| `zip_to` | integer | no | Range end. Required when `zip_is_range` is true, rejected otherwise. |

### `tax.rate.update`

PATCH a tax rate — only the fields you pass are applied.

**Write tool.**

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rate_id` | integer | yes | Tax rate id. |
| `code`, `tax_country_id`, `rate`, `tax_region_id`, `tax_postcode`, `zip_is_range`, `zip_from`, `zip_to` | various | no | Same shape as `tax.rate.create`. Omit any field you don't want to change. |

### `tax.rate.delete`

Permanently delete a tax rate.

**Write tool.** Requires confirmation. Rules referencing the rate simply stop applying it — check `tax.rate.get` for its `linked_rules` first.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rate_id` | integer | yes | Tax rate id. |

## Tax rules

### `tax.rule.list`

Paginated search across tax rules. Each row resolves its rate ids into full rate descriptors (`rates`) and its class ids into `{id, name}` pairs (`classes`).

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Typed keys: `tax_calculation_rule_id` (int or array), `code` (exact / `*glob*` / array), `priority` (int), `position` (int). Array values become `IN`. |
| `sort_by` | string | no | Sortable: `tax_calculation_rule_id`, `code`, `priority`, `position`. Default `tax_calculation_rule_id`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `100`. Default `25`. |
| `fields` | array of string | no | Whitelist resolver keys to include in each row. |
| `exclude` | array of string | no | Drop resolver keys from each row. |

### `tax.rule.get`

Single tax rule by id, with the same resolved `rates` and `classes` slices as the list rows.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Tax rule id. |
| `fields` | array of string | no | Whitelist resolver keys to include. |
| `exclude` | array of string | no | Resolver keys to drop. |

### `tax.rule.create`

Create a tax rule wiring rates to customer and product tax classes.

**Write tool.** All three id arrays are required — a rule with no rates or no classes taxes nothing. Get the class ids from `tax.class.list` and the rate ids from `tax.rate.list`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `code` | string | yes | Unique rule code. |
| `tax_rate_ids` | array of integer | yes | Ids of the tax rates this rule applies. |
| `customer_tax_class_ids` | array of integer | yes | Customer tax class ids — see `tax.class.list`. |
| `product_tax_class_ids` | array of integer | yes | Product tax class ids — see `tax.class.list`. |
| `priority` | integer | no | Rules sharing a priority are **summed**; higher priorities **compound** on top of lower ones. Defaults to 0. |
| `position` | integer | no | Sort position in the admin grid. Display only. Defaults to 0. |
| `calculate_subtotal` | boolean | no | Calculate off the subtotal rather than per line. |

### `tax.rule.update`

PATCH a tax rule — only the fields you pass are applied. Passing `tax_rate_ids`, `customer_tax_class_ids` or `product_tax_class_ids` **replaces** that list rather than adding to it.

**Write tool.**

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Tax rule id. |
| `code`, `tax_rate_ids`, `customer_tax_class_ids`, `product_tax_class_ids`, `priority`, `position`, `calculate_subtotal` | various | no | Same shape as `tax.rule.create`. Omit any field you don't want to change. |

### `tax.rule.delete`

Permanently delete a tax rule. The rates and classes it referenced survive — but stop being applied together.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | integer | yes | Tax rule id. |

## Currency

### `directory.currency.info`

Report the store's base currency, default display currency, and the currencies it allows — with their symbols and current exchange rates. Takes no arguments.

**Only currencies the store allows for display are reported.** A rate can be present and correct in the database and still never appear here, because the currency itself isn't enabled under `currency/options/allow`. If a currency is missing from the output, check that setting with `system.config.get` before assuming the rate is gone.

### `directory.currency.rate.set`

Set exchange rates manually, from a base currency to one or more targets.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `currency_from` | string | yes | Source currency code — normally your base currency. Three letters. |
| `rates` | object | yes | Target currency code → rate, e.g. `{"EUR": 0.91, "GBP": 0.78}`. |

### `directory.currency.rate.import`

Fetch rates from the configured import service (the same one the `currency_rates_update` cron job and the admin *Import* button use) and optionally save them.

**Write tool.** Requires confirmation.

**Never saves a partial fetch.** If the service returns any warning, or any fetched rate is missing, zero, or non-numeric, the tool reports the full result — warnings included, and which rates are invalid — and **writes nothing** (`partial: true`, `saved: false`). A partial result is surfaced for you to act on rather than quietly persisted next to the good rates. A fetch that yields no usable rate at all is reported the same way rather than raised as an error.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `service` | string | no | Import service code. Defaults to the configured `currency/import/service`. |
| `save` | boolean | no | Persist the fetched rates. Defaults to `true` — set `false` to preview without writing. |

## What these tools can't tell you

- **When exchange rates were last refreshed.** Magento's rate table has exactly three columns — from, to, rate — and the admin Currency Rates grid shows no timestamp either. Nothing records when a rate was written, so no tool here can report it. Use `system.cron.status` with `job_code=currency_rates_update` to check whether the scheduled import is actually running. See [[System Tools|System-Tools]].
- **Tax configuration settings** — calculation basis, whether catalog prices include tax, the default customer/product tax classes, price display settings. Those are `tax/*` config values, not entities: read them with `system.config.get`. Most have **no database row** because the store runs on the shipped default, so querying the database or `bin/magento config:show` returns nothing even though the setting is fully in effect — only `system.config.get` merges the default with any override.

## Extending

Read responses are assembled by ordered field resolvers. To add a field to every `tax.rate.get` response, register a `RateFieldResolverInterface` in DI under the tool's resolver argument; the same hook exists for rules (`RuleFieldResolverInterface`) and classes (`TaxClassFieldResolverInterface`). `ResolverPipeline` enforces unique resolver keys, so a duplicate key is a hard error rather than a silent overwrite.

Note that the list tools here **do not** use a filter-translator DI array like the catalog and sales modules do — extending their filters goes through the search builders instead. See the sub-module's [`docs/EXTENDING.md`](https://github.com/magebitcom/magento2-mcp-tax-tools/blob/master/docs/EXTENDING.md) for that path, and for a worked example of how a third-party EU VAT / OSS-IOSS module would extend this one.
