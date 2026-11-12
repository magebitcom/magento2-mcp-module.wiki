The `magebitcom/magento2-mcp-cms-tools` sub-module ships **10 CMS tools** that let an MCP-connected AI agent read, search, create, update, and delete Magento **CMS pages** and **CMS blocks** — the same entities your team manages under **Content → Elements** in the admin.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-cms-tools
bin/magento module:enable Magebit_McpCmsTools
bin/magento setup:upgrade
bin/magento cache:flush
```

All CMS tools are namespaced `cms.*` and follow the same conventions:

- Each tool is gated by its own admin-role ACL under `Magebit_McpCmsTools::tool_cms_*` — the admin role you give the token-issuing user must grant the tool's resource.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]] for the full write-gate explanation.
- Every write advertises `requires_confirmation: true`, so clients that support user confirmation (Claude Desktop, Claude Web) prompt the operator before running.
- Every write also enforces the **underlying** `Magento_Cms::*` admin ACL — so MCP can never do what the admin UI would forbid for the same role.
- Read responses are composed from field resolvers (`PageFieldResolverInterface` / `BlockFieldResolverInterface`). Third-party modules can register their own resolvers to add fields to any response without forking the tool.
- **List-tool `filters` publish typed sub-schemas.** Every supported filter key advertises its own type and allowed values in the tool schema, so a connected AI sees what each filter expects rather than guessing at an untyped bag — which means fewer malformed calls and retries. Unknown keys are still accepted and handed to registered filter translators. This needs base module `Magebit_Mcp` **^1.1**, which recent versions of this pack require.

## Promo example — "create a sale banner and put it on the home page"

A store owner asks the AI to spin up a promotional block and embed it on the homepage. The AI inspects the existing page so the new block fits, drafts the HTML, creates the block once confirmed, and rewrites the homepage to include it.

![Sample MCP session — operator asks the AI to create a promotional CMS block for a bag sale and embed it on the homepage; the AI calls cms.page.get to inspect the current homepage, cms.block.create to add a new "bag_sale_promo" block, then cms.page.update to embed the block via a CMS Static Block widget directive.](assets/cms-block-promo-example.svg)

End result, live on the storefront:

![Storefront homepage after the AI agent ran — the new "Bag Sale" banner sits below the product grid as a wide dark-to-gold gradient card with "LIMITED TIME OFFER" eyebrow text, a large "The Bag Sale" headline, supporting copy "Save on every bag in store — Totes, backpacks, crossbody, weekenders — all included", and a white "SHOP THE SALE" CTA button.](assets/cms-block-promo-result-example.png)

Three tool calls, one confirmation, no admin login. Take the banner down the same way — `cms.page.update` to strip the widget directive, or `cms.block.update` with `is_active: false` to keep the embed but blank the block.

## Tool catalog

| Tool | Mode | ACL | Underlying ACL |
|---|---|---|---|
| `cms.page.list` | read | `Magebit_McpCmsTools::tool_cms_page_list` | — |
| `cms.page.get` | read | `Magebit_McpCmsTools::tool_cms_page_get` | — |
| `cms.page.create` | **write** | `Magebit_McpCmsTools::tool_cms_page_create` | `Magento_Cms::save` |
| `cms.page.update` | **write** | `Magebit_McpCmsTools::tool_cms_page_update` | `Magento_Cms::save` |
| `cms.page.delete` | **write** | `Magebit_McpCmsTools::tool_cms_page_delete` | `Magento_Cms::page_delete` |
| `cms.block.list` | read | `Magebit_McpCmsTools::tool_cms_block_list` | — |
| `cms.block.get` | read | `Magebit_McpCmsTools::tool_cms_block_get` | — |
| `cms.block.create` | **write** | `Magebit_McpCmsTools::tool_cms_block_create` | `Magento_Cms::block` |
| `cms.block.update` | **write** | `Magebit_McpCmsTools::tool_cms_block_update` | `Magento_Cms::block` |
| `cms.block.delete` | **write** | `Magebit_McpCmsTools::tool_cms_block_delete` | `Magento_Cms::block` |

## Identifier lookups and store scope

Every per-entity tool (`get`, `update`, `delete`) accepts either:

- `id` — the numeric primary key (`cms_page.page_id` / `cms_block.block_id`), or
- `identifier` — the admin URL key (e.g. `home`, `bag_sale_promo`).

Identifier lookups need a store scope:

- Omit `store_id` → defaults to the current store. For pages and blocks created from the admin UI with **Store View = All Store Views**, pass `store_id: 0` explicitly.
- Pass `store_id: <N>` → resolve under store view `N`. Pages or blocks assigned only to other store views are invisible by design.

## Pages

### `cms.page.list`

Paginated search across CMS pages. Returns one row per page with the resolver-projected fields.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `identifier` (scalar / `*glob*` / array → IN), `title` (substring), `is_active` (bool), `store_id` (scalar or array), `website_id` (expanded to its store-view ids), `created_at_from`, `created_at_to`, `update_time_from`, `update_time_to`. |
| `sort_by` | string | no | Sortable fields published by the search builder. Default `update_time`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `desc`. |
| `page` | integer | no | Page number (min 1). |
| `page_size` | integer | no | Rows per page (min 1), capped by the search builder's max page size. |
| `fields` | array of string | no | Whitelist resolver keys to include in each row. |
| `exclude` | array of string | no | Drop resolver keys from each row. Exclude `content` on large listings — page bodies dominate the payload. |

### `cms.page.get`

Single CMS page by id or identifier, projected through the page field-resolver pipeline.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `cms_page.page_id`. |
| `identifier` | string | one-of | CMS page identifier (URL key), e.g. `home`. Provide either `id` *or* `identifier`. |
| `store_id` | integer | no | Store scope for identifier lookup. Defaults to the current store; pass `0` for "All Store Views". |
| `fields` | array of string | no | Whitelist resolver keys to include. |
| `exclude` | array of string | no | Resolver keys to drop. |

### `cms.page.create`

Create a CMS page. Wraps `PageRepositoryInterface::save()` on a fresh page model.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `identifier` | string | yes | URL key — must be unique within the assigned store scope. |
| `title` | string | yes | Page title. |
| `content` | string | no | Page body. Magento widget directives (`{{widget …}}`) and CMS shortcuts are honoured at render time. |
| `content_heading` | string | no | H1 above the body. |
| `meta_title` | string | no | `<title>` tag override. |
| `meta_keywords` | string | no | Comma-separated meta keywords. |
| `meta_description` | string | no | Meta description. |
| `page_layout` | string | no | Layout key, e.g. `1column`, `2columns-left`, `empty`. |
| `layout_update_xml` | string | no | Custom layout update XML. |
| `custom_theme` | string | no | Theme override (`<vendor>/<theme>`). |
| `custom_root_template` | string | no | Custom root-template handle for the override window. |
| `custom_layout_update_xml` | string | no | Custom layout update XML for the override window. |
| `custom_theme_from` | string | no | Start date for the theme override (YYYY-MM-DD). |
| `custom_theme_to` | string | no | End date for the theme override (YYYY-MM-DD). |
| `is_active` | boolean | no | Defaults to enabled when omitted. |
| `sort_order` | integer | no | Sort index used by CMS hierarchy modules. |
| `stores` | array of int | no | Store view ids. `[0]` = All Store Views. Defaults to `[0]` when omitted. |

### `cms.page.update`

PATCH a CMS page — only the fields you pass are applied. Wraps `PageRepositoryInterface::save()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `cms_page.page_id`. |
| `identifier` | string | one-of | Existing identifier to look up. Use with `store_id` when the page is scoped to a specific store view. |
| `store_id` | integer | no | Store scope for identifier lookup. |
| `new_identifier` | string | no | Rename the identifier. Use with care — URLs pointing to the old slug will 404. |
| `title`, `content`, `content_heading`, `meta_*`, `page_layout`, `layout_update_xml`, `custom_*`, `is_active`, `sort_order`, `stores` | various | no | Same shape as `cms.page.create`. Omit any field you don't want to change. |

### `cms.page.delete`

Delete a CMS page. Wraps `PageRepositoryInterface::delete()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `cms_page.page_id`. |
| `identifier` | string | one-of | Identifier of the page to delete. |
| `store_id` | integer | no | Store scope for identifier lookup. |

## Blocks

### `cms.block.list`

Paginated search across CMS blocks. Same filter vocabulary as `cms.page.list`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `identifier` (scalar / `*glob*` / array → IN), `title` (substring), `is_active` (bool), `store_id`, `website_id` (expanded to its store-view ids), `created_at_from`, `created_at_to`, `update_time_from`, `update_time_to`. |
| `sort_by` | string | no | Sortable fields published by the search builder. Default `update_time`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `desc`. |
| `page` | integer | no | Page number (min 1). |
| `page_size` | integer | no | Rows per page (min 1), capped by the search builder's max page size. |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Resolver keys to drop. |

### `cms.block.get`

Single CMS block by id or identifier, projected through the block field-resolver pipeline.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `cms_block.block_id`. |
| `identifier` | string | one-of | CMS block identifier, e.g. `footer_links_block`. |
| `store_id` | integer | no | Store scope for identifier lookup. |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Resolver keys to drop. |

### `cms.block.create`

Create a CMS block. Wraps `BlockRepositoryInterface::save()` on a fresh block model.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `identifier` | string | yes | URL key — must be unique within the assigned store scope. |
| `title` | string | yes | Admin-facing block title. |
| `content` | string | no | Block body. Widget directives are honoured. |
| `is_active` | boolean | no | Defaults to enabled when omitted. |
| `stores` | array of int | no | Store view ids. `[0]` = All Store Views. Defaults to `[0]` when omitted. |

### `cms.block.update`

PATCH a CMS block. Wraps `BlockRepositoryInterface::save()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `cms_block.block_id`. |
| `identifier` | string | one-of | Existing identifier to look up. |
| `store_id` | integer | no | Store scope for identifier lookup. |
| `new_identifier` | string | no | Rename the identifier — any widget directive that embeds the block by `block_id` (numeric id) keeps working, but directives that reference the identifier need updating. |
| `title`, `content`, `is_active`, `stores` | various | no | Same shape as `cms.block.create`. Omit any field you don't want to change. |

### `cms.block.delete`

Delete a CMS block. Wraps `BlockRepositoryInterface::delete()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric `cms_block.block_id`. |
| `identifier` | string | one-of | Identifier of the block to delete. |
| `store_id` | integer | no | Store scope for identifier lookup. |

## Extending

Read responses are not hard-coded — they're assembled by ordered field resolvers, and `list` filters are translated by registered `FilterTranslatorInterface`s. To add a custom field (e.g. an enterprise-only revision number) to every `cms.page.get` response, register a `PageFieldResolverInterface` in DI; to expose a new filter on `cms.page.list`, register a `PageFilterTranslatorInterface`. The same hooks exist for blocks. See the sub-module's `docs/EXTENDING.md` for the full contract.
