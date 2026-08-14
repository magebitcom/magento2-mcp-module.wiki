The `magebitcom/magento2-mcp-inventory-tools` sub-module ships **22 inventory tools** that let an MCP-connected AI agent read and manage Magento's **Multi-Source Inventory (MSI)** — the warehouses and stores that hold stock, the stock groups that decide which of them serve which website, per-source quantities, and what a customer can actually buy right now.

This is the module you want if your store has more than one place stock lives. If MSI is switched off, stock is a single number per product and `catalog.product.stock.set` in [[Catalog Tools|Catalog-Tools]] covers it — see [Which stock tool should I use?](#which-stock-tool-should-i-use) below.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-inventory-tools
bin/magento module:enable Magebit_McpInventoryTools
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

**Requirements.** Base module `Magebit_Mcp` **^1.1**, plus `Magebit_McpCatalogTools` **^1.2** — Composer pulls the catalog pack in automatically, because this module plugs two things into it (the `salable_qty` slice on product reads, and the multi-source warning on `catalog.product.stock.set`). Magento's MSI packages ship with Magento Open Source 2.3 and newer. **Don't enable this module on a store where MSI has been removed** — the tools have nothing to talk to.

All inventory tools are namespaced `inventory.*` and follow the same conventions:

- Each tool is gated by its own admin-role ACL under `Magebit_McpInventoryTools::tool_inventory_*`.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]] for the full write-gate explanation.
- Every write advertises `requires_confirmation: true`, so clients that support user confirmation (Claude Desktop, Claude Web) prompt the operator before running.
- Every write also enforces the **underlying** `Magento_InventoryApi::*` admin ACL — so MCP can never do what the admin UI would forbid for the same role.

## Three words that get mixed up

Almost every inventory mistake comes from confusing these, so it's worth two minutes:

| Term | What it is |
|---|---|
| **Source** | A physical place stock sits — a warehouse, a retail store, a drop-shipper. Identified by a `source_code` like `default` or `warehouse_riga`. |
| **Stock** | A *group* of sources, pointed at one or more websites. A website sells from exactly one stock. This is what decides "which warehouses serve this storefront". |
| **Source item** | How much of one product is at one source. This is the row you edit day to day. |

A source on its own sells nothing. It has to be linked into a stock, and that stock has to be assigned to a website, before any of its quantity reaches a customer.

## On-hand vs salable — "why is the number lower than the warehouse says?"

Two different quantities, and the difference trips people up constantly:

- **On-hand** (`inventory.source_item.list`) — what is physically on the shelf at a source.
- **Salable** (`inventory.salable_qty.get`) — what a customer can still add to a cart. This is on-hand **minus reservations**: stock promised to orders that have been placed but not yet shipped.

The `reserved` field in the salable response is the gap between the two. If a store owner asks why the site says 3 left when the warehouse has 10, `reserved: 7` is the answer.

## Which stock tool should I use?

| Your store | Use | Why |
|---|---|---|
| MSI enabled (one or many sources) | `inventory.source_item.set` | Writes a named source, which is the real inventory record. |
| MSI removed from the codebase | `catalog.product.stock.set` ([[Catalog Tools|Catalog-Tools]]) | Legacy single-stock tables are the whole inventory model there. |

A legacy write on a multi-source store silently lands on the **default source only**, quietly under-counting every other warehouse. With this module installed, `catalog.product.stock.set` detects that and attaches a warning to every result row telling the agent to use `inventory.source_item.set` instead. Without this module, the catalog pack assumes single-source and stays quiet.

## Tool catalog

| Tool | Mode | ACL | Underlying ACL |
|---|---|---|---|
| `inventory.source.list` | read | `Magebit_McpInventoryTools::tool_inventory_source_list` | — |
| `inventory.source.get` | read | `Magebit_McpInventoryTools::tool_inventory_source_get` | — |
| `inventory.stock.list` | read | `Magebit_McpInventoryTools::tool_inventory_stock_list` | — |
| `inventory.stock.get` | read | `Magebit_McpInventoryTools::tool_inventory_stock_get` | — |
| `inventory.source_item.list` | read | `Magebit_McpInventoryTools::tool_inventory_source_item_list` | — |
| `inventory.salable_qty.get` | read | `Magebit_McpInventoryTools::tool_inventory_salable_qty_get` | — |
| `inventory.stock_item_configuration.get` | read | `Magebit_McpInventoryTools::tool_inventory_stock_item_configuration_get` | — |
| `inventory.source.create` | **write** | `Magebit_McpInventoryTools::tool_inventory_source_create` | `Magento_InventoryApi::source_edit` |
| `inventory.source.update` | **write** | `Magebit_McpInventoryTools::tool_inventory_source_update` | `Magento_InventoryApi::source_edit` |
| `inventory.stock.create` | **write** | `Magebit_McpInventoryTools::tool_inventory_stock_create` | `Magento_InventoryApi::stock_edit` |
| `inventory.stock.update` | **write** | `Magebit_McpInventoryTools::tool_inventory_stock_update` | `Magento_InventoryApi::stock_edit` |
| `inventory.stock.delete` | **write** | `Magebit_McpInventoryTools::tool_inventory_stock_delete` | `Magento_InventoryApi::stock_delete` |
| `inventory.stock.assign_sources` | **write** | `Magebit_McpInventoryTools::tool_inventory_stock_assign_sources` | `Magento_InventoryApi::stock_source_link` |
| `inventory.stock.unassign_sources` | **write** | `Magebit_McpInventoryTools::tool_inventory_stock_unassign_sources` | `Magento_InventoryApi::stock_source_link` |
| `inventory.stock.set_sales_channels` | **write** | `Magebit_McpInventoryTools::tool_inventory_stock_set_sales_channels` | `Magento_InventoryApi::stock_edit` |
| `inventory.source_item.set` | **write** | `Magebit_McpInventoryTools::tool_inventory_source_item_set` | `Magento_InventoryApi::stock_source_item_assign` |
| `inventory.source_item.delete` | **write** | `Magebit_McpInventoryTools::tool_inventory_source_item_delete` | `Magento_InventoryApi::stock_source_item_assign` |
| `inventory.stock_item_configuration.set` | **write** | `Magebit_McpInventoryTools::tool_inventory_stock_item_configuration_set` | `Magento_Catalog::products` |
| `inventory.bulk.source_assign` | **write** | `Magebit_McpInventoryTools::tool_inventory_bulk_source_assign` | `Magento_InventoryApi::stock_source_item_assign` |
| `inventory.bulk.source_unassign` | **write** | `Magebit_McpInventoryTools::tool_inventory_bulk_source_unassign` | `Magento_InventoryApi::stock_source_item_assign` |
| `inventory.bulk.transfer` | **write** | `Magebit_McpInventoryTools::tool_inventory_bulk_transfer` | `Magento_InventoryApi::stock_source_item_assign` |
| `inventory.bulk.partial_transfer` | **write** | `Magebit_McpInventoryTools::tool_inventory_bulk_partial_transfer` | `Magento_InventoryApi::stock_source_item_assign` |

## Sources

### `inventory.source.list`

Paginated list of inventory sources — the physical locations that hold stock. This is how an agent discovers valid `source_code` values before writing anything.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `enabled` | boolean | no | Filter by enabled flag. Omit to return both enabled and retired sources. |
| `country_id` | string | no | Two-letter country code, e.g. `LV`. |
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `200`. |

### `inventory.source.get`

One source by `source_code`, with its address and contact details.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `source_code` | string | yes | Unique source code, e.g. `default`, `warehouse_riga`. |

### `inventory.source.create`

Create a source. A new source holds no stock and serves no website until you link it into a stock with `inventory.stock.assign_sources`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `source_code` | string | yes | Unique code. Letters, digits, underscore and hyphen only (`^[A-Za-z0-9_-]+$`), max 255. |
| `name` | string | yes | Display name. |
| `country_id` | string | yes | Two-letter country code. |
| `enabled` | boolean | no | Defaults to `true`. |
| `description` | string | no | Free text. |
| `region_id` | integer | no | Magento directory region id, for countries with predefined regions. |
| `region` | string | no | Free-text region, for countries without predefined regions. |
| `city`, `street`, `postcode` | string | no | Address fields. |
| `contact_name`, `email`, `phone`, `fax` | string | no | Contact details. |
| `latitude` | number | no | `-90` to `90`. |
| `longitude` | number | no | `-180` to `180`. |

### `inventory.source.update`

PATCH a source by `source_code` — only the fields you pass are changed.

**Magento has no source delete.** To retire a warehouse, pass `enabled: false`. That stops it contributing stock to any website while keeping its history intact.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `source_code` | string | yes | Source to update. |
| `enabled` | boolean | no | Set `false` to retire the source. |
| `name`, `description`, `country_id`, `region_id`, `region`, `city`, `street`, `postcode`, `contact_name`, `email`, `phone`, `fax`, `latitude`, `longitude` | various | no | Same shape as `inventory.source.create`. Omit anything you don't want to change. |

## Stocks

### `inventory.stock.list`

Paginated list of stocks. Each row includes the sources linked to it (with their shipping priorities) and the websites it serves — so one call answers "which warehouses serve which storefront".

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `200`. |

### `inventory.stock.get`

One stock with its linked sources and assigned sales channels.

Three ways to address it: by `stock_id`, by `website_code` (resolves to whichever stock serves that website), or with neither argument, which returns the default stock.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `stock_id` | integer | no | Numeric stock id. |
| `website_code` | string | no | Website code; resolves to the stock serving it. |

### `inventory.stock.create`

Create a stock. It sells nothing until you link sources (`inventory.stock.assign_sources`) *and* assign websites (`inventory.stock.set_sales_channels`).

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Display name, e.g. `EU Stock`. |

### `inventory.stock.update`

Rename a stock. That's all this tool does — source links and website assignments are managed by the three tools below.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `stock_id` | integer | yes | Stock to update. |
| `name` | string | yes | New display name. |

### `inventory.stock.delete`

Permanently delete a stock.

Two things it refuses, both deliberately: the **default stock** cannot be deleted, and neither can a stock that **still has websites assigned**. Move those websites to another stock first — otherwise the storefront loses all availability.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `stock_id` | integer | yes | Stock to delete. |

### `inventory.stock.assign_sources`

Link sources to a stock so their quantities count toward it.

`priority` is the order Magento prefers sources when working out where to ship from — **lower runs first**. Re-assigning a source that is already linked just updates its priority.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `stock_id` | integer | yes | Stock to link sources to. |
| `sources` | array of object | yes | 1–100 entries. Each: `source_code` (string, required), `priority` (integer ≥ 1, defaults to `1`). |

### `inventory.stock.unassign_sources`

Unlink sources from a stock. Their quantities stop counting toward it, which **lowers salable quantity on every website that stock serves**.

The source items and their quantities are untouched — this changes which stock sees them, not the stock itself.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `stock_id` | integer | yes | Stock to unlink sources from. |
| `source_codes` | array of string | yes | 1–100 unique source codes. |

### `inventory.stock.set_sales_channels`

Assign websites to a stock.

**This replaces the whole set, it does not add to it.** Any website not in `website_codes` is removed from this stock. Pass the full intended list every time — if an agent passes only the website it wants to add, every other website is dropped and the storefronts they serve can stop showing products as available. An empty array unassigns every website from the stock.

To move a website onto a different stock, call this tool on the *destination* stock with that website included in the list.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `stock_id` | integer | yes | Stock to assign websites to. |
| `website_codes` | array of string | yes | The **full** list of website codes this stock should serve, max 100. An empty array unassigns every website. |

## Source items — the day-to-day quantity tools

### `inventory.source_item.list`

Per-source quantities: how much of each SKU sits at each source.

This is **on-hand** quantity. For what a customer can actually buy, use `inventory.salable_qty.get`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `sku` | array of string | no | Up to `200` unique SKUs, resolved in one query. |
| `source_code` | string | no | Limit to a single source. |
| `status` | integer | no | `1` in stock, `0` out of stock. |
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `500`. |

### `inventory.source_item.set`

**The main inventory write.** Sets on-hand quantity and stock status for up to **500** (SKU, source) pairs in one batched save, and reports per-item saved / skipped so one bad SKU doesn't sink the batch.

**Composite products are skipped**, with an explanation in the result. Configurable, bundle and grouped products have no source items of their own — their availability is derived from their children. Set quantities on the child SKUs instead.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `items` | array of object | yes | 1–500 entries. Each: `sku` (string, required), `source_code` (string, required), `quantity` (number, required), `status` (integer `0`/`1`, defaults to `1` when quantity is above zero). |

### `inventory.source_item.delete`

Unassign (SKU, source) pairs, so a product is no longer stocked at that source.

**This is not the same as setting quantity to zero.** The row is removed and the source stops contributing to salable quantity at all. Pairs that don't exist are reported as skipped rather than failing the batch.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `items` | array of object | yes | 1–500 entries. Each: `sku` (string, required), `source_code` (string, required). |

## Salable quantity

### `inventory.salable_qty.get`

What a customer can actually buy right now, for up to **100** SKUs. Returns salable quantity, `is_salable`, and `reserved` — the quantity held by placed-but-unshipped orders, which explains any gap against the source quantities.

Scope it with `stock_id` or `website_code`; with neither, it evaluates against the default stock.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `sku` | array of string | yes | 1–100 unique SKUs. |
| `stock_id` | integer | no | Stock to evaluate against. |
| `website_code` | string | no | Website code; resolves to the stock serving it. |

### The `salable_qty` slice on product reads

Installing this module also bolts a `salable_qty` slice onto `catalog.product.get` and `catalog.product.list` in [[Catalog Tools|Catalog-Tools]]. The catalog pack's own `stock` slice reports legacy on-hand quantity; this one reports what MSI will actually sell, plus the reservation delta.

It costs a lookup per product, so drop it on large listings with `exclude: ["salable_qty"]`.

## Stock settings per product

### `inventory.stock_item_configuration.get`

The stock settings for one SKU in one stock — backorders, minimum quantity, low-stock threshold, sale quantity limits, and whether Magento tracks quantity at all.

Each `use_config_*` flag tells you whether the value is **inherited from the global configuration** or set on the product itself. That's usually the answer to "I changed this setting and nothing happened".

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `sku` | string | yes | Product SKU. |
| `stock_id` | integer | no | Stock to read against. |
| `website_code` | string | no | Website code; resolves to the stock serving it. |

### `inventory.stock_item_configuration.set`

PATCH those settings — only the fields you pass are changed.

**Setting any value stops that field inheriting the global default**, which is what makes the change actually take effect. To hand a field back to the global setting, pass its matching `use_config_*` field as `true`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `sku` | string | yes | Product SKU. |
| `stock_id` | integer | no | Stock to write against. |
| `website_code` | string | no | Website code; resolves to the stock serving it. |
| `manage_stock` | boolean | no | Whether Magento tracks quantity for this product. |
| `backorders` | integer | no | `0` none, `1` allow, `2` allow and notify. |
| `min_qty` | number | no | Quantity at which the product goes out of stock. |
| `min_sale_qty` | number | no | Minimum quantity per order. |
| `max_sale_qty` | number | no | Maximum quantity per order. |
| `notify_stock_qty` | number | no | Low-stock notification threshold. |
| `qty_increments` | number | no | Product must be bought in multiples of this. |
| `enable_qty_increments` | boolean | no | Whether quantity increments apply. |
| `use_config_manage_stock`, `use_config_backorders`, `use_config_min_qty`, `use_config_min_sale_qty`, `use_config_max_sale_qty`, `use_config_notify_stock_qty`, `use_config_qty_increments`, `use_config_enable_qty_inc` | boolean | no | Pass `true` to hand the matching field back to the global configuration. |

Note the last flag is `use_config_enable_qty_inc`, not `..._enable_qty_increments` — that shortened name is Magento's, not a typo here.

## Bulk tools

These four move thousands of rows in one call, with **no per-item reporting**. Each has its own ACL, so a role that manages day-to-day quantities can be given `inventory.source_item.set` while these stay withheld. That's worth doing.

Lists are capped at **1000 SKUs** and **50 sources** per call.

### `inventory.bulk.source_assign`

Assign every listed SKU to every listed source, creating source items with **zero quantity** where they don't exist. This is the "stand up a new warehouse" tool — set the real quantities afterwards with `inventory.source_item.set`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `skus` | array of string | yes | 1–1000 unique SKUs. |
| `source_codes` | array of string | yes | 1–50 unique source codes. |

### `inventory.bulk.source_unassign`

Remove every listed SKU from every listed source.

**Destructive, with no undo.** The source items are deleted along with their quantities, and salable quantity drops on every website the affected stocks serve. To *move* stock rather than destroy it, use `inventory.bulk.transfer`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `skus` | array of string | yes | 1–1000 unique SKUs. |
| `source_codes` | array of string | yes | 1–50 unique source codes. |

### `inventory.bulk.transfer`

Move the **full** quantity of every listed SKU from one source to another. Quantities are added at the destination and zeroed at the origin.

`unassign_from_origin: true` also deletes the origin source items — the "closing this warehouse" option. Not reversible. For partial quantities use `inventory.bulk.partial_transfer`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `skus` | array of string | yes | 1–1000 unique SKUs. |
| `origin_source_code` | string | yes | Source to move stock out of. |
| `destination_source_code` | string | yes | Source to move stock into. |
| `unassign_from_origin` | boolean | no | Also delete the origin source items. Defaults to `false`. |

### `inventory.bulk.partial_transfer`

Move a specified quantity per SKU — a rebalance rather than a full move. The origin keeps the remainder and stays assigned.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `origin_source_code` | string | yes | Source to move stock out of. |
| `destination_source_code` | string | yes | Source to move stock into. |
| `items` | array of object | yes | 1–1000 entries. Each: `sku` (string, required), `qty` (number, greater than `0`, required). |

## Common tasks

**"Why can't customers buy this, the warehouse has stock?"**
`inventory.salable_qty.get` for the SKU → check `reserved` (unshipped orders holding it) and `is_salable`. If salable looks right but the product still won't sell, `inventory.stock_item_configuration.get` shows whether `min_qty` or `manage_stock` is blocking it.

**"Which warehouse serves our German site?"**
`inventory.stock.get` with `website_code: "de_website"` → the response lists the stock's linked sources and their priorities.

**Opening a new warehouse.**
`inventory.source.create` → `inventory.stock.assign_sources` (link it to the stock that serves the relevant websites, with a priority) → `inventory.bulk.source_assign` (create the zero-quantity rows) → `inventory.source_item.set` (put the real numbers in).

**Closing a warehouse.**
`inventory.bulk.transfer` with `unassign_from_origin: true` to move everything out → `inventory.stock.unassign_sources` to unlink it → `inventory.source.update` with `enabled: false` to retire it. There is no source delete.

## ACL

Every tool has its own resource under **System → Permissions → User Roles → Resources → Magebit MCP → Tools**, named `Magebit_McpInventoryTools::tool_<tool_name_with_underscores>`. The admin role of the token-issuing user must grant the tool's resource.

Write tools additionally check the matching Magento admin resource (`Magento_InventoryApi::source_edit`, `::stock_edit`, `::stock_delete`, `::stock_source_link`, `::stock_source_item_assign`), so MCP can never perform an inventory change the admin UI would refuse for that same role.

## Extending

The `salable_qty` slice is registered as a `Magebit\McpCatalogTools\Api\ProductFieldResolverInterface`, and the multi-source detection behind the catalog pack's warning is a DI preference for `Magebit\McpCatalogTools\Api\SingleSourceModeCheckerInterface`. Both are replaceable without forking a tool. See the sub-module's [`docs/EXTENDING.md`](https://github.com/magebitcom/magento2-mcp-inventory-tools/blob/master/docs/EXTENDING.md) for the full contract.
