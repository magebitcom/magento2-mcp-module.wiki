The [`magebitcom/magento2-mcp-hyva-commerce-tools`](https://github.com/magebitcom/magento2-mcp-hyva-commerce-tools) sub-module ships **128 Hyvä Commerce tools** (version 0.2.0) for Hyvä CMS pages and blocks, Menu Builder, Media Gallery, Form Builder, email and newsletter templates, Store Credit and Linked Products. It also adds three MCP prompts and seven Admin Dashboard widgets.

**Needs Hyvä Commerce 1.4** and `Magebit_Mcp` **^1.3**. Not part of the suite meta-package. The full reference is in the module's [README](https://github.com/magebitcom/magento2-mcp-hyva-commerce-tools#readme).

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-hyva-commerce-tools
bin/magento module:enable Magebit_McpHyvaCommerceTools
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

All Hyvä Commerce tools are namespaced `hyva_cms.*`, `hyva_menu.*`, `hyva_media.*`, `hyva_form.*`, `hyva_email.*`, `hyva_store_credit.*`, `hyva_linked.*`, `hyva_merch.*`, `hyva_ai.*`, `hyva_admin_perm.*`, `hyva_dashboard.*` and `hyva_commerce.*`, and follow these conventions:

- Names on the wire use underscores (`hyva_cms_page_get`); `tools/call` also accepts the dotted form (`hyva_cms.page.get`).
- A tool is listed only for roles that hold the resource in the **Listed with** column. Tools that take an `entity_type` also check the matching Hyvä verb for that content type.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]].
- **Content writes are drafts.** Only the publish tools and scheduled releases make content live.
- Changes that would alter the live storefront return a preview first and need `"confirm": true`. Deleting something still in use also needs `"force": true`.
- A role restricted by Hyvä Advanced Admin Permissions is held to its websites and store views; the module applies that restriction itself.

## Optional Hyvä modules

Only the Hyvä CMS and Admin Dashboard packages are required. The other Hyvä modules are detected at runtime, and what an agent sees depends on which are present:

| Hyvä module missing or disabled | Effect |
|---|---|
| Menu Builder, Media Optimization, Media Gallery, Form Builder, Email Templates, Store Credit, Linked Products, AI Worker | Their tools are hidden from `tools/list`, and a call to a hidden tool is refused by the core with `-32004`. The status tools stay listed. |
| Category Merchandiser, CMS AI Translations, Advanced Admin Permissions, the AI providers, the Tailwind compiler | Their tools stay listed and answer "not installed" per call. |

Call `hyva_commerce_audit_overview`, `hyva_menu_status` or `hyva_media_status` first to see what the store supports. `hyva_commerce_audit_overview` lists every module.

## Tool catalog

**Mode** is `read` or `write`. **Listed with** is the Hyvä or Magento resource the admin role needs to see and call the tool; `-` means none. "The verb on any type" means the role needs that Hyvä verb on at least one content type.

### Hyvä CMS — 32 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_cms_block_create` | **write** | `Hyva_Cms::block_save` | Create Hyvä CMS Block |
| `hyva_cms_block_delete` | **write** | `Hyva_Cms::block_delete` + `Magento_Cms::block` | Delete Hyvä CMS Block (own resource *Delete CMS Blocks via MCP*; confirm-gated) |
| `hyva_cms_block_get` | read | `Hyva_Cms::block_view` | Get Hyvä CMS Block |
| `hyva_cms_block_list` | read | `Hyva_Cms::block_view` | List Hyvä CMS Blocks |
| `hyva_cms_block_update` | **write** | `Hyva_Cms::block_save` | Update Hyvä CMS Block |
| `hyva_cms_component_list` | read | `Hyva_Cms::cms` | List Hyvä CMS Components |
| `hyva_cms_component_schema` | read | `Hyva_Cms::cms` | Get Hyvä CMS Component Schema |
| `hyva_cms_component_validate` | read | the verb on any type | Validate Hyvä CMS Components |
| `hyva_cms_draft_create` | **write** | the verb on any type | Create Hyvä CMS Draft |
| `hyva_cms_draft_update` | **write** | the verb on any type | Update Hyvä CMS Draft |
| `hyva_cms_export` | read | the verb on any type | Export Hyvä CMS Content |
| `hyva_cms_import` | **write** | the verb on any type | Import Hyvä CMS Content |
| `hyva_cms_migration_analyze` | read | the verb on pages or blocks | Analyze Legacy CMS Content |
| `hyva_cms_migration_convert_to_draft` | **write** | the verb on pages or blocks | Convert Legacy CMS Content to Draft |
| `hyva_cms_migration_scan` | read | the verb on pages or blocks | Scan Legacy CMS Content (at most `limit` items, default 50, max 500; summary.total counts all) |
| `hyva_cms_page_create` | **write** | `Hyva_Cms::page_save` | Create Hyvä CMS Page |
| `hyva_cms_page_delete` | **write** | `Hyva_Cms::page_delete` + `Magento_Cms::page_delete` | Delete Hyvä CMS Page (own resource *Delete CMS Pages via MCP*; confirm-gated) |
| `hyva_cms_page_get` | read | `Hyva_Cms::page_view` | Get Hyvä CMS Page |
| `hyva_cms_page_list` | read | `Hyva_Cms::page_view` | List Hyvä CMS Pages |
| `hyva_cms_page_update` | **write** | `Hyva_Cms::page_save` | Update Hyvä CMS Page |
| `hyva_cms_permission_check` | read | `-` | Check Hyvä CMS Permissions |
| `hyva_cms_preview` | read | the verb on any type | Preview Hyvä CMS Content |
| `hyva_cms_publish` | **write** | the verb on any type | Publish Hyvä CMS Content |
| `hyva_cms_schedule_cancel` | **write** | the verbs on any type | Cancel Hyvä CMS Schedule |
| `hyva_cms_schedule_create` | **write** | the verbs on any type | Schedule Hyvä CMS Content |
| `hyva_cms_schedule_detect_conflicts` | read | the verbs on any type | Detect Hyvä CMS Schedule Conflicts |
| `hyva_cms_schedule_list` | read | the verbs on any type | List Hyvä CMS Schedules |
| `hyva_cms_tailwind_status` | read | `Magento_Config::config_system` | Hyvä CMS Tailwind Status (compiler daemon health, strategy, `reason`; hint per strategy) |
| `hyva_cms_translation_run` | **write** | the verb on any type | Run Hyvä CMS AI Translation |
| `hyva_cms_translation_status` | read | the verb on any type | Hyvä CMS Translation Status |
| `hyva_cms_version_list` | read | the verb on any type | List Hyvä CMS Versions |
| `hyva_cms_version_restore` | **write** | the verb on any type | Restore Hyvä CMS Version |

### Hyvä Menu Builder (optional) — 21 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_menu_audit_all` | read | `Hyva_MenuBuilder::menu_view` | Audit All Hyvä Menus |
| `hyva_menu_category_import` | **write** | `Hyva_MenuBuilder::menu_save` | Import Categories into Hyvä Menu |
| `hyva_menu_category_sync_preview` | read | `Hyva_MenuBuilder::menu_view` | Preview Category Import into Hyvä Menu |
| `hyva_menu_create` | **write** | `Hyva_MenuBuilder::menu_save` | Create Hyvä Menu (confirm-gated when `is_active=true`) |
| `hyva_menu_delete` | **write** | `Hyva_MenuBuilder::menu_delete` | Delete Hyvä Menu (own resource *Delete Hyvä Menus via MCP*; confirm-gated) |
| `hyva_menu_find_usage` | read | `Hyva_MenuBuilder::menu_view` | Find Hyvä Menu Usage |
| `hyva_menu_get` | read | `Hyva_MenuBuilder::menu_view` | Get Hyvä Menu |
| `hyva_menu_item_add` | **write** | `Hyva_MenuBuilder::menu_save` | Add Hyvä Menu Item |
| `hyva_menu_item_remove` | **write** | `Hyva_MenuBuilder::menu_save` | Remove Hyvä Menu Item |
| `hyva_menu_item_update` | **write** | `Hyva_MenuBuilder::menu_save` | Update Hyvä Menu Item |
| `hyva_menu_list` | read | `Hyva_MenuBuilder::menu_view` | List Hyvä Menus |
| `hyva_menu_preview` | read | `Hyva_MenuBuilder::menu_view` | Preview Hyvä Menu |
| `hyva_menu_publish` | **write** | `Hyva_MenuBuilder::menu_publish` | Publish Hyvä Menu |
| `hyva_menu_render_check` | read | `Hyva_MenuBuilder::menu_view` | Check Hyvä Menu Rendering |
| `hyva_menu_schedule_cancel` | **write** | `Hyva_MenuBuilder::menu_schedule_cancel` + `menu_view` | Cancel Hyvä Menu Schedule |
| `hyva_menu_schedule_create` | **write** | `Hyva_MenuBuilder::menu_schedule_save` + `menu_view` | Schedule Hyvä Menu |
| `hyva_menu_status` | read | `Hyva_Cms::cms` | Menu Builder Status |
| `hyva_menu_update` | **write** | `Hyva_MenuBuilder::menu_save` | Update Hyvä Menu |
| `hyva_menu_validate` | read | `Hyva_MenuBuilder::menu_view` | Validate Hyvä Menu |
| `hyva_menu_version_list` | read | `Hyva_MenuBuilder::menu_version_history` | List Hyvä Menu Versions |
| `hyva_menu_version_restore` | **write** | `Hyva_MenuBuilder::menu_save` + `menu_version_history` | Restore Hyvä Menu Version |

### Hyvä Media (optimization tools need Hyva_MediaOptimization) — 24 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_media_asset_move` | **write** | `Hyva_MediaGallery::asset_save` | Move Media Gallery Assets |
| `hyva_media_asset_resolve` | read | `Hyva_MediaGallery::asset_view` | Resolve Media Gallery Asset |
| `hyva_media_asset_search` | read | `Hyva_MediaGallery::asset_view` | Search Media Gallery Assets |
| `hyva_media_asset_trash` | **write** | `Hyva_MediaGallery::asset_delete` | Trash Media Gallery Assets |
| `hyva_media_audit_all` | read | `Hyva_MediaGallery::asset_view` | Audit Storefront Media |
| `hyva_media_audit_cms` | read | `Hyva_MediaGallery::asset_view` | Audit Hyvä CMS Media |
| `hyva_media_audit_literal_urls` | read | `Hyva_MediaGallery::asset_view` | Audit Literal Media URLs |
| `hyva_media_audit_menu` | read | `Hyva_MediaGallery::asset_view` | Audit Menu Media |
| `hyva_media_folder_create` | **write** | `Hyva_MediaGallery::folder_save` | Create Media Gallery Folder |
| `hyva_media_image_find_usage` | read | `Hyva_MediaGallery::asset_view` | Find Media Image Usage |
| `hyva_media_image_get` | read | `Hyva_MediaGallery::asset_view` | Get Media Image |
| `hyva_media_image_list` | read | `Hyva_MediaGallery::asset_view` | List Media Images |
| `hyva_media_image_replace` | **write** | `Hyva_MediaGallery::asset_view` + save on any type | Replace Media Image |
| `hyva_media_image_update_alt` | **write** | `Hyva_MediaGallery::asset_view` + save on any type | Update Media Image Alt Text |
| `hyva_media_image_validate` | read | `Hyva_MediaGallery::asset_view` | Validate Media Image |
| `hyva_media_optimization_clear` | **write** | `Hyva_MediaGallery::asset_save` | Clear Optimized Images |
| `hyva_media_optimization_config_get` | read | `Magento_Cms::config_cms` | Get Media Optimization Config |
| `hyva_media_optimization_config_validate` | read | `Magento_Cms::config_cms` | Validate Media Optimization Config |
| `hyva_media_optimization_preview_picture` | read | `Hyva_MediaGallery::asset_view` | Preview Responsive Picture |
| `hyva_media_optimization_status` | read | `Hyva_MediaGallery::asset_view` | Media Optimization Status for Image |
| `hyva_media_status` | read | `Hyva_MediaGallery::asset_view` (`Hyva_Cms::cms` without Media Gallery) | Media Optimization Status |
| `hyva_media_sync_status` | read | `Hyva_MediaGallery::asset_view` | Media Gallery Sync Status |
| `hyva_media_trash_list` | read | `Hyva_MediaGallery::asset_view` | List Media Gallery Trash |
| `hyva_media_trash_restore` | **write** | `Hyva_MediaGallery::asset_delete` | Restore Media Gallery Trash |

### Hyvä Form Builder — 9 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_form_delivery_audit` | read | `Hyva_FormBuilder::form_view` | Audit Hyvä Form Delivery |
| `hyva_form_form_create` | **write** | `Hyva_FormBuilder::form_save` | Create Hyvä Form |
| `hyva_form_form_get` | read | `Hyva_FormBuilder::form_view` | Get Hyvä Form |
| `hyva_form_form_list` | read | `Hyva_FormBuilder::form_view` | List Hyvä Forms |
| `hyva_form_form_publish` | **write** | `Hyva_FormBuilder::form_publish` | Publish Hyvä Form |
| `hyva_form_form_update_draft` | **write** | `Hyva_FormBuilder::form_save` | Update Hyvä Form Draft |
| `hyva_form_form_validate` | read | `Hyva_FormBuilder::form_view` | Validate Hyvä Form |
| `hyva_form_version_list` | read | `Hyva_FormBuilder::form_version_history` | List Hyvä Form Versions |
| `hyva_form_version_restore` | **write** | `Hyva_FormBuilder::form_save` | Restore Hyvä Form Version |

### Hyvä Email & Newsletter Templates — 16 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_email_audit_coverage` | read | `Hyva_EmailTemplates::email_template_view` | Audit Hyvä Email Coverage |
| `hyva_email_newsletter_create_draft` | **write** | `Hyva_EmailTemplates::newsletter_template_save` | Create Hyvä Newsletter Template |
| `hyva_email_newsletter_delete` | **write** | `Magento_Newsletter::template` | Delete Hyvä Newsletter Template (own resource *Delete Newsletter Templates via MCP*; confirm-gated) |
| `hyva_email_newsletter_get` | read | `Hyva_EmailTemplates::newsletter_template_view` | Get Hyvä Newsletter Template |
| `hyva_email_newsletter_list` | read | `Hyva_EmailTemplates::newsletter_template_view` | List Hyvä Newsletter Templates |
| `hyva_email_newsletter_preview` | read | `Hyva_EmailTemplates::newsletter_template_view` | Preview Hyvä Newsletter Template |
| `hyva_email_newsletter_publish` | **write** | `Hyva_EmailTemplates::newsletter_template_publish` | Publish Hyvä Newsletter Template |
| `hyva_email_newsletter_update_draft` | **write** | `Hyva_EmailTemplates::newsletter_template_save` | Update Hyvä Newsletter Template Draft |
| `hyva_email_template_create_draft` | **write** | `Hyva_EmailTemplates::email_template_save` | Create Hyvä Email Template |
| `hyva_email_template_delete` | **write** | `Hyva_EmailTemplates::email_template_delete` + `Magento_Email::template` | Delete Hyvä Email Template (own resource *Delete Email Templates via MCP*; confirm-gated) |
| `hyva_email_template_get` | read | `Hyva_EmailTemplates::email_template_view` | Get Hyvä Email Template |
| `hyva_email_template_list` | read | `Hyva_EmailTemplates::email_template_view` | List Hyvä Email Templates |
| `hyva_email_template_preview` | read | `Hyva_EmailTemplates::email_template_view` | Preview Hyvä Email Template |
| `hyva_email_template_publish` | **write** | `Hyva_EmailTemplates::email_template_publish` | Publish Hyvä Email Template |
| `hyva_email_template_send_test` | **write** | `Hyva_EmailTemplates::email_template_save` | Send Hyvä Email Template Test (an outbound write: needs Save draft, although the Hyvä admin button needs only View) |
| `hyva_email_template_update_draft` | **write** | `Hyva_EmailTemplates::email_template_save` | Update Hyvä Email Template Draft |

### Hyvä Store Credit — 5 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_store_credit_balance_credit` | **write** | `Hyva_StoreCredit::balance_adjust` | Credit Store Credit |
| `hyva_store_credit_balance_debit` | **write** | `Hyva_StoreCredit::balance_adjust` | Debit Store Credit |
| `hyva_store_credit_balance_get` | read | `Hyva_StoreCredit::balance_view` | Get Store Credit Balance |
| `hyva_store_credit_history_list` | read | `Hyva_StoreCredit::balance_view` | List Store Credit History |
| `hyva_store_credit_status` | read | `Hyva_StoreCredit::balance_view` | Hyvä Store Credit Status |

### Hyvä Linked Products — 4 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_linked_group_get` | read | `Hyva_LinkedProducts::group_view` | Get Linked Product Group |
| `hyva_linked_group_list` | read | `Hyva_LinkedProducts::group_view` | List Linked Product Groups |
| `hyva_linked_group_save` | **write** | `Hyva_LinkedProducts::group_save` | Save Linked Product Group |
| `hyva_linked_group_validate` | read | `Hyva_LinkedProducts::group_view` | Validate Linked Product Group |

### Hyvä Category Merchandiser — 2 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_merch_category_positions_get` | read | `Magento_Catalog::categories` | Get Category Product Order |
| `hyva_merch_category_positions_set` | **write** | `Magento_Catalog::categories` | Reorder Category Products |

### Hyvä AI (monitoring) — 6 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_ai_error_list` | read | `Hyva_AiWorker::jobs` | List Hyvä AI Worker Errors |
| `hyva_ai_job_get` | read | `Hyva_AiWorker::manage` | Get Hyvä AI Worker Job |
| `hyva_ai_job_list` | read | `Hyva_AiWorker::manage` | List Hyvä AI Worker Jobs |
| `hyva_ai_provider_status` | read | `Hyva_Ai::config` | Hyvä AI Provider Status (providers configured or not, CMS translation readiness; API keys never shown) |
| `hyva_ai_usage_summary` | read | `Hyva_AiWorker::jobs` | Hyvä AI Worker Token Usage |
| `hyva_ai_worker_status` | read | `Hyva_AiWorker::config` | Hyvä AI Worker Status |

### Hyvä Advanced Admin Permissions (read only) — 2 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_admin_perm_audit_list` | read | `Hyva_AdvancedAdminPermissions::audit` | List Admin Role Assignment Audit |
| `hyva_admin_perm_effective_get` | read | `Magento_User::acl_users` | Get Effective Admin Permissions |

### Audits and dashboard — 7 tools

| Tool | Mode | Listed with | What it does |
|---|---|---|---|
| `hyva_commerce_audit_cms` | read | the verb on any type | Audit Hyvä CMS Content |
| `hyva_commerce_audit_media` | read | `Hyva_MediaGallery::asset_view` | Audit Hyvä Commerce Media |
| `hyva_commerce_audit_menu` | read | `Hyva_MenuBuilder::menu_view` | Audit Hyvä Commerce Menus (accepts `max_kb` and `limit`) |
| `hyva_commerce_audit_overview` | read | `-` | Audit Hyvä Commerce Installation |
| `hyva_dashboard_view_list` | read | `Hyva_AdminDashboardFramework::dashboard` | List Hyvä Dashboard Views |
| `hyva_dashboard_widget_list` | read | `Hyva_AdminDashboardFramework::dashboard` | List Hyvä Dashboard Widgets |
| `hyva_dashboard_widget_refresh` | **write** | `Hyva_AdminDashboardFramework::dashboard` | Refresh Dashboard Widget Data |

## Prompts

| Prompt | Writes | What it does |
|---|---|---|
| `hyva_cms.landing_page_draft` | yes | Builds a campaign landing page as a draft from a short brief, validates it and returns the preview link. |
| `hyva_menu.health_check` | no | Checks every menu for broken links, disabled targets and empty sections, in plain language. |
| `hyva_media.audit_report` | no | Reports heavy images, missing alt text, missing files and WebP/AVIF setup. |

## Dashboard widgets

The seven widgets sit in the category **Magebit / AI / MCP** of the Hyvä Admin Dashboard. Each one has its own ACL resource under *Dashboard → Magebit / AI / MCP Widgets* and caches its data for 300 seconds. The module's README lists them in full.
