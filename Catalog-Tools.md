The `magebitcom/magento2-mcp-catalog-tools` sub-module ships **10 catalog tools** that let an MCP-connected AI agent read, search, create, update, and delete Magento **products** and **categories** — the same entities your team manages under **Catalog → Products** and **Catalog → Categories** in the admin.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-catalog-tools
bin/magento module:enable Magebit_McpCatalogTools
bin/magento setup:upgrade
bin/magento cache:flush
```

All catalog tools are namespaced `catalog.*` and follow the same conventions:

- Each tool is gated by its own admin-role ACL under `Magebit_McpCatalogTools::tool_catalog_*` — the admin role you give the token-issuing user must grant the tool's resource.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]] for the full write-gate explanation.
- Every write advertises `requires_confirmation: true`, so clients that support user confirmation (Claude Desktop, Claude Web) prompt the operator before running.
- Every write also enforces the **underlying** `Magento_Catalog::*` admin ACL — so MCP can never do what the admin UI would forbid for the same role.
- Read responses are composed from field resolvers (`ProductFieldResolverInterface` / `CategoryFieldResolverInterface`) and `list` filters are translated by registered filter translators. Both are pluggable — third-party modules can register their own without forking the tool.
- **List-tool `filters` publish typed sub-schemas.** Every supported filter key advertises its own type and allowed values in the tool schema, so a connected AI sees what each filter expects rather than guessing at an untyped bag — which means fewer malformed calls and retries. Unknown keys are still accepted and handed to registered filter translators. This needs base module `Magebit_Mcp` **^1.1**, which recent versions of this pack require.
- **Writes save at global/default scope**, matching Magento's REST `/all/V1/products` behaviour. Pass `store_code` (products) or `store_id` (categories) only when you deliberately want a store-view override. See [Scope: which store view a write lands on](#scope-which-store-view-a-write-lands-on).

## Scope: which store view a write lands on

This is the one behaviour worth reading before you let an AI change catalog data.

`catalog.product.create` / `catalog.product.update` and `catalog.category.create` / `catalog.category.update` **save attribute values at global/default scope.** That is almost always what you want: it updates the value every store view inherits.

To write a deliberate store-view override instead:

- `catalog.product.update` — pass `store_code` (a store view code; `"all"` or omitted means global).
- `catalog.category.update` — pass `store_id` (an integer store-view id).

Categories are always *created* at global scope; there is no store-scoped `catalog.category.create`.

Two consequences to know about:

- **Earlier versions of these tools could silently write store-view override rows** instead of updating the default value. Those overrides are not repaired automatically. If a value looks like it isn't taking effect, reapply it at global scope (or at the correct store view) to clean it up.
- **A pre-existing override still masks a new global value on read.** `catalog.product.get` reads the resolved store view, so writing a global value and reading it back can still show the old override. That's Magento's scope resolution working as designed, not a failed write.

## Tool catalog

| Tool | Mode | ACL | Underlying ACL |
|---|---|---|---|
| `catalog.product.list` | read | `Magebit_McpCatalogTools::tool_catalog_product_list` | — |
| `catalog.product.get` | read | `Magebit_McpCatalogTools::tool_catalog_product_get` | — |
| `catalog.product.create` | **write** | `Magebit_McpCatalogTools::tool_catalog_product_create` | `Magento_Catalog::products` |
| `catalog.product.update` | **write** | `Magebit_McpCatalogTools::tool_catalog_product_update` | `Magento_Catalog::products` |
| `catalog.product.delete` | **write** | `Magebit_McpCatalogTools::tool_catalog_product_delete` | `Magento_Catalog::products` |
| `catalog.category.list` | read | `Magebit_McpCatalogTools::tool_catalog_category_list` | — |
| `catalog.category.get` | read | `Magebit_McpCatalogTools::tool_catalog_category_get` | — |
| `catalog.category.create` | **write** | `Magebit_McpCatalogTools::tool_catalog_category_create` | `Magento_Catalog::categories` |
| `catalog.category.update` | **write** | `Magebit_McpCatalogTools::tool_catalog_category_update` | `Magento_Catalog::categories` |
| `catalog.category.delete` | **write** | `Magebit_McpCatalogTools::tool_catalog_category_delete` | `Magento_Catalog::categories` |

## Products

### `catalog.product.list`

Paginated search across catalog products. Each row is composed from the same `ProductFieldResolverInterface` array as `catalog.product.get`. Wraps `ProductRepositoryInterface::getList()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `sku` (scalar / `*glob*` / array → IN), `name` (substring), `status` (bool), `visibility` / `type_id` / `attribute_set_id` (scalar or array), `price_from` / `price_to`, `qty_from` / `qty_to`, `category_id` (scalar or array), `website_id` (scalar or array), `created_at_from` / `created_at_to`, `updated_at_from` / `updated_at_to`, `has_special_price` (bool). Custom keys are delegated to registered `ProductFilterTranslatorInterface[]`. |
| `sort_by` | string | no | Sortable: `entity_id`, `sku`, `name`, `price`, `created_at`, `updated_at`. Default `entity_id`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `desc`. |
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `100`. Default `25`. |
| `fields` | array of string | no | Whitelist resolver keys to include in each row. |
| `exclude` | array of string | no | Drop resolver keys from each row. Exclude `custom_attributes` and `media` on large listings. |

`has_special_price` is **presence-only** — it tells you a special price is set, not that it's currently active. It does not evaluate the `special_from_date` / `special_to_date` window, so a product whose sale ended last month still matches.

### `catalog.product.get`

Single catalog product by `id` or `sku`, projected through the product field-resolver pipeline. Wraps `ProductRepositoryInterface` via `EntityFinder::productFrom()`.

Supports both numeric id and SKU lookup. Values are read at the resolved store view, so a store-view override row will mask the global value — see [Scope](#scope-which-store-view-a-write-lands-on).

The default response covers identity, state, pricing, tier prices, stock, categories (ids + names), websites, media gallery, links, configurable / bundle option metadata, custom attributes, and timestamps. Two slices are worth knowing by name:

- **`variants`** — for configurable products, the id, sku, name, price, special_price and status of each child. This is the slice that answers "which sizes of this shirt are disabled?" without a second lookup per child.
- **`type_options`** — the configurable/bundle option *structure* (which attributes or bundle selections define the variants).

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `catalog_product_entity.entity_id`. |
| `sku` | string | one-of | Product SKU. Provide either `id` *or* `sku`. |
| `fields` | array of string | no | Whitelist resolver keys to include. |
| `exclude` | array of string | no | Resolver keys to drop. Drop `variants` and `media` when you only need the parent's own data. |

### `catalog.product.create`

Create a new catalog product. Wraps `ProductRepositoryInterface::save()` via `ProductInterfaceFactory`.

Scalar attributes like `description`, `url_key`, `tax_class_id`, `meta_*`, `special_price`, `cost`, `country_of_manufacture` are accepted at the top level via `ProductFieldApplier::scalarCustomAttributes()`. `custom_attributes` accepts any EAV `attribute_code => value` map (scalar or null values only).

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `sku` | string | yes | Must be unique globally. |
| `name` | string | yes | Display name. |
| `price` | number | yes | Base price. |
| `attribute_set_id` | integer | yes | Valid attribute set id for the type. |
| `type_id` | string | yes | e.g. `simple`, `configurable`, `bundle`. |
| `status` | integer | yes | `1` enabled, `2` disabled. |
| `visibility` | integer | yes | `1` not visible, `2` catalog only, `3` search only, `4` catalog and search. |
| `weight` | number | no | Required for physical products. |
| `url_key` | string | no | SEO slug. |
| `tax_class_id` | integer | no | Defaults to `0`. |
| `description` | string | no | Full description. |
| `short_description` | string | no | Brief summary. |
| `meta_title` | string | no | SEO `<title>` override. |
| `meta_keywords` | string | no | SEO meta keywords. |
| `meta_description` | string | no | SEO meta description. |
| `website_ids` | array of integer | no | Website ids the product is assigned to. |
| `category_ids` | array of integer | no | Category ids the product belongs to. |
| `custom_attributes` | object | no | `attribute_code => value` map for EAV attributes not in the top-level schema. Values scalar or null. |

### `catalog.product.update`

PATCH a catalog product — only the fields you pass are applied. Wraps `ProductRepositoryInterface::save()`.

Omitting `website_ids` or `category_ids` keeps existing assignments (non-destructive). `new_sku` renames the SKU, but URLs pointing to the old SKU will 404.

Saves at global/default scope unless you pass `store_code` — see [Scope](#scope-which-store-view-a-write-lands-on).

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `catalog_product_entity.entity_id`. |
| `sku` | string | one-of | Existing SKU to locate. Use `new_sku` to rename. |
| `new_sku` | string | no | Rename the SKU. |
| `store_code` | string | no | Store view code for a deliberate store-view override. `"all"` or omitted saves at global scope. |
| `name`, `price`, `attribute_set_id`, `type_id`, `status`, `visibility`, `weight`, `url_key`, `tax_class_id`, `description`, `short_description`, `meta_*` | various | no | Same shape as `catalog.product.create`. Omit any field you don't want to change. |
| `website_ids` | array of integer | no | Existing assignments preserved if omitted. |
| `category_ids` | array of integer | no | Existing assignments preserved if omitted. |
| `custom_attributes` | object | no | Only supplied attributes are updated. |

### `catalog.product.delete`

Delete a catalog product. Wraps `ProductRepositoryInterface::delete()` inside `SecureAreaScope::run()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `catalog_product_entity.entity_id`. |
| `sku` | string | one-of | Product SKU. |

## Categories

### `catalog.category.list`

Paginated search across catalog categories. Each row is composed from the `CategoryFieldResolverInterface` array. Wraps `CategoryListInterface::getList()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `name` (substring), `is_active` (bool), `include_in_menu` (bool), `parent_id` (scalar or array), `level_from` / `level_to`. Custom keys are delegated to registered `CategoryFilterTranslatorInterface[]`. |
| `sort_by` | string | no | Sortable: `entity_id`, `name`, `level`, `position`, `parent_id`, `created_at`, `updated_at`. Default `level`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | 1-based. Default `1`. |
| `page_size` | integer | no | Capped at `100`. Default `25`. |
| `fields` | array of string | no | Whitelist resolver keys to include in each row. |
| `exclude` | array of string | no | Omit `products` on large category trees — each row carries every assigned product id. |

### `catalog.category.get`

Single category by numeric id, projected through the category field-resolver pipeline. Wraps `CategoryRepositoryInterface` via `EntityFinder::categoryFrom()`.

Categories are id-only — there is no identifier lookup like products, though `category_id` is accepted as an alias for `id`. `store_id` controls scope for store-scoped attribute reads (e.g. `display_mode`, `page_layout`).

**Without a `store_id` the tool reads at true admin/default scope.** One consequence: the `products` slice lists **every** product assigned to the category, not a store-view-filtered subset. Pass `exclude: ["products"]` if you don't need it — on a root category that list is large.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | yes | Numeric `catalog_category_entity.entity_id`. `category_id` works as an alias. |
| `store_id` | integer | no | Store scope for store-scoped attributes (e.g. `display_mode`, `page_layout`). Defaults to admin scope. |
| `fields` | array of string | no | Whitelist resolver keys to include. |
| `exclude` | array of string | no | Resolver keys to drop. `products` may be sizeable for root categories. |

### `catalog.category.create`

Create a new category. Wraps `CategoryRepositoryInterface::save()` via `CategoryInterfaceFactory`.

`parent_id` is required (root category id = `2` on vanilla Magento). Scalar attributes like `description`, `url_key`, `image`, `display_mode`, `page_layout`, `meta_*`, `is_anchor` are accepted at the top level via `CategoryFieldApplier::scalarCustomAttributes()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Display name. |
| `parent_id` | integer | yes | Parent category id. Discover root ids via `catalog.category.list` with `filters: {level_to: 1}`. |
| `is_active` | boolean | no | Defaults to enabled. |
| `include_in_menu` | boolean | no | Show in storefront navigation. Defaults to `false`. |
| `position` | integer | no | Sort order among siblings. Defaults to `0`. |
| `url_key` | string | no | Auto-generated from name if omitted. |
| `description` | string | no | Category page body. |
| `image` | string | no | Media path (e.g. `/c/a/t/category.jpg`). |
| `display_mode` | string | no | `PRODUCTS`, `CMS_PAGE`, or `PRODUCTS_AND_PAGE`. |
| `page_layout` | string | no | Layout key (e.g. `1column`, `2columns-left`). |
| `meta_title` | string | no | SEO `<title>` override. |
| `meta_keywords` | string | no | SEO meta keywords. |
| `meta_description` | string | no | SEO meta description. |
| `is_anchor` | boolean | no | Anchor categories include descendant products in filter facets. |
| `custom_attributes` | object | no | `attribute_code => value` for EAV attributes. Scalar or null values. |

### `catalog.category.update`

PATCH a category — only the fields you pass are applied. Wraps `CategoryRepositoryInterface::save()` and `CategoryManagementInterface::move()`.

Changing `parent_id` triggers `CategoryManagementInterface::move()`, which rebuilds the tree (path, level, child counts). `after_id` controls sibling placement only when `parent_id` is also provided.

Saves at global/default scope unless you pass `store_id` — see [Scope](#scope-which-store-view-a-write-lands-on).

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | yes | Numeric `catalog_category_entity.entity_id`. |
| `store_id` | integer | no | Store view id for a deliberate store-view override. Omitted saves at global scope. |
| `name` | string | no | Display name. |
| `parent_id` | integer | no | Move target in the tree. Triggers full tree rebuild. |
| `after_id` | integer | no | Place the category immediately after this sibling id at the destination. Only honoured when `parent_id` is also provided. |
| `is_active` | boolean | no | Enable/disable. |
| `include_in_menu` | boolean | no | Show in storefront navigation. |
| `position` | integer | no | Sort order among siblings. |
| `url_key`, `description`, `image`, `display_mode`, `page_layout`, `meta_*`, `is_anchor` | various | no | Same shape as `catalog.category.create`. |
| `custom_attributes` | object | no | Only supplied attributes are updated. |

### `catalog.category.delete`

Delete a category. Wraps `CategoryRepositoryInterface::delete()` inside `SecureAreaScope::run()`.

Deletion **cascades to every descendant category** — Magento forbids partial subtree deletion. Non-reversible.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | yes | Numeric `catalog_category_entity.entity_id`. |

## Extending

Read responses are not hard-coded — they're assembled by ordered field resolvers, and `list` filters are translated by registered `FilterTranslatorInterface`s. To add a custom field (e.g. an inventory-management timestamp) to every `catalog.product.get` response, register a `Magebit\McpCatalogTools\Api\ProductFieldResolverInterface` in DI under the tool's `fieldResolvers` argument. To expose a new filter on `catalog.product.list`, register a `Magebit\McpCatalogTools\Api\ProductFilterTranslatorInterface` under the list tool's `filterTranslators` argument. The same hooks exist for categories via `Magebit\McpCatalogTools\Api\CategoryFieldResolverInterface` and `Magebit\McpCatalogTools\Api\CategoryFilterTranslatorInterface`. For create/update, `Magebit\McpCatalogTools\Model\ProductFieldApplier` and `Magebit\McpCatalogTools\Model\CategoryFieldApplier` can be preferenced to extend the set of top-level scalar fields accepted by the create/update schemas — override `scalarCustomAttributes()` to add new attribute codes to the accepted list. See the sub-module's `docs/EXTENDING.md` for the full contract.
