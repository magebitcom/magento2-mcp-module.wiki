The base `Magebit_Mcp` module ships **19 system tools** that let an MCP-connected AI agent inspect and operate the Magento store itself — the connected identity, stores and websites, system configuration values, cache types, indexers, scheduled jobs, log files, and the admin notification inbox. They are available the moment the module is installed; no extra sub-module required.

All system tools are namespaced `system.*` and follow the same conventions:

- Every tool is gated by its own admin-role ACL under `Magebit_Mcp::tools` — the same admin role you give the token-issuing user must grant the tool's resource.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]] for the full write-gate explanation.
- Write tools advertise `requires_confirmation: true`, so clients that support user confirmation (Claude Desktop, Claude Web) prompt the operator before running.
- Tools that wrap an existing admin-UI capability (cache, indexer, notification list, config write) also enforce the **underlying** admin ACL — so MCP can never do what the admin UI would forbid for that same role.
- Any tool can be switched off individually under **System → MCP → Tools**. A disabled tool is indistinguishable on the wire from one that never existed: it drops out of the tool list, and calling it returns the same `TOOL_NOT_FOUND` error an unregistered name would. See [[Setup]].

| Tool | Mode | ACL | Underlying ACL |
|---|---|---|---|
| `system.whoami` | read | `Magebit_Mcp::tool_system_whoami` | — |
| `system.store.list` | read | `Magebit_Mcp::tool_system_store_list` | — |
| `system.store.info` | read | `Magebit_Mcp::tool_system_store_info` | — |
| `system.config.get` | read | `Magebit_Mcp::tool_system_config_get` | — |
| `system.config.set` | **write** | `Magebit_Mcp::tool_system_config_set` | resolved from the target section |
| `system.cache.list` | read | `Magebit_Mcp::tool_system_cache_list` | `Magento_Backend::cache` |
| `system.cache.clean` | **write** | `Magebit_Mcp::tool_system_cache_clean` | `Magento_Backend::cache` |
| `system.cache.flush` | **write** | `Magebit_Mcp::tool_system_cache_flush` | `Magento_Backend::cache` |
| `system.cache.enable` | **write** | `Magebit_Mcp::tool_system_cache_enable` | `Magento_Backend::cache` |
| `system.cache.disable` | **write** | `Magebit_Mcp::tool_system_cache_disable` | `Magento_Backend::cache` |
| `system.index.list` | read | `Magebit_Mcp::tool_system_index_list` | `Magento_Indexer::index` |
| `system.index.reindex` | **write** | `Magebit_Mcp::tool_system_index_reindex` | `Magento_Indexer::index` |
| `system.index.reset` | **write** | `Magebit_Mcp::tool_system_index_reset` | `Magento_Indexer::invalidate` |
| `system.index.set_mode` | **write** | `Magebit_Mcp::tool_system_index_set_mode` | `Magento_Indexer::changeMode` |
| `system.cron.status` | read | `Magebit_Mcp::tool_system_cron_status` | — |
| `system.log.list` | read | `Magebit_Mcp::tool_system_log_list` | — |
| `system.log.tail` | read | `Magebit_Mcp::tool_system_log_tail` | — |
| `system.log.grep` | read | `Magebit_Mcp::tool_system_log_grep` | — |
| `system.notification.list` | read | `Magebit_Mcp::tool_system_notification_list` | `Magento_AdminNotification::show_list` |

## Identity

### `system.whoami`

Report the admin identity behind the current connection — who the token belongs to, what it may do, and which store it defaults to. Takes no arguments.

Useful as an AI agent's first call in a session: it tells the agent whether it's holding a read-only or write-capable connection before it tries anything, and gives it a name to use when it reports back.

## Stores

### `system.store.list`

Enumerate every website, store group, and store view on the Magento instance. Use the returned ids to scope other tools — for example, filter `sales.order.list` by `store_id`. The admin-scope id `0` is excluded.

![Sample MCP session — operator asks to list all stores and websites; the AI calls system.store.list and reports a single-website setup with one base website, one main store group, and one default store view.](assets/store-list-example.svg)

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `include_inactive` | boolean | no | Include disabled store views in the response. Defaults to false. |
| `website_id` | array of int | no | Narrow the tree to one or more website ids. |

### `system.store.info`

Return the general-settings profile for a single store view: name, base URLs (secure/unsecure, media, static), locale, timezone, currencies, and the merchant contact block (phone, address, hours, VAT number).

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `store_id` | integer | one-of | Numeric store-view id. |
| `store_code` | string | one-of | Store-view code, e.g. `default`. Provide either `store_id` *or* `store_code`. |

## Configuration

### `system.config.get`

Fetch a single Magento system-configuration value by its slash-separated path (e.g. `general/store_information/name`, `web/secure/base_url`). Optionally scope the read to a specific website or store.

Encrypted / password-backed fields are refused with a `FORBIDDEN_FIELD` marker — the value never leaves the database in cleartext through MCP.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `path` | string | yes | Slash-separated config path. |
| `scope` | string | no | One of `default`, `websites`, `stores`. Defaults to `default`. |
| `scope_code` | string | no | Website code (for `websites`) or store code (for `stores`). |

**Reading is a wider surface than writing.** `system.config.get` returns the *effective* value, merged from module defaults — so a path with no database row still reports a value. Reading the same path straight from the database, or with `bin/magento config:show`, returns nothing. That difference is expected and does not mean the setting is unset.

### `system.config.set`

Write a single system-configuration value. This is the only tool that can change how the store behaves without touching the catalog, so it is gated more tightly than anything else in the module — and it is **off by default**.

**Write tool.** Requires confirmation.

Beyond the usual two write layers, four extra gates apply:

| Gate | Where | Effect |
|---|---|---|
| **Enable Configuration Writing** | *Stores → Configuration → Magebit → MCP Configuration Writer* | Off by default. Off means every call is refused. |
| **Allowed Paths** | same section | Exact paths, one per line, no wildcards. **Empty refuses every write** — enabling the tool and choosing what it may change are two separate decisions. |
| **Protected set** | code, not admin config | Refused whatever the allowlist says: `admin/*`, `payment/*`, `web/secure/*`, `web/unsecure/*`, `system/*`, `dev/*`, `oauth/*`, and the MCP module's own `magebit_mcp/*`. That last one matters — without it the tool would be a one-call privilege escalation, able to add paths to its own allowlist or flip `Allow Write Tools`. |
| **Section ACL** | the target section's own admin resource | The admin role behind the token must also hold the permission guarding that section in the admin UI. A section declaring no resource is refused outright. |

The write goes through Magento's own admin save path, so the field's backend model, validation, and cache invalidation run exactly as they would in *Stores → Configuration*. The result and the audit row both carry the **previous value**, which is the only undo trail a config change gets.

**Not everything is writable, by design.** A stock install declares roughly 11,000 config paths, and these gates refuse the great majority of them whatever the allowlist says — most aren't declared as editable fields, or store their value elsewhere, or are a password, an obscured value, or a file upload. Allowlisting such a path does not help; the refusal isn't the allowlist's. The most common surprise is the `design/*` family (`design/head/default_title` and friends): those live under **Content → Design → Configuration**, not in the system-configuration structure, so they're refused as undeclared. Use the admin UI for them.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `path` | string | yes | Slash-separated config path (`section/group/field`). |
| `value` | string | yes | New value. Booleans are `0` / `1`; the field's backend model coerces and validates. |
| `scope` | string | no | One of `default`, `websites`, `stores`. Defaults to `default`. |
| `scope_code` | string | no | Website code (for `websites`) or store code (for `stores`). |

## Cache

### `system.cache.list`

Enumerate every Magento cache type with its enabled status and invalidated flag. Mirror of `bin/magento cache:status`.

![Sample MCP session — operator asks for the current cache status; the AI calls system.cache.list and reports 14 enabled cache types, one disabled (graphql_query_resolver_result), and offers to turn it on.](assets/cache-status-example.svg)

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `cache_type` | array of string | no | Narrow to specific cache type ids, e.g. `["config", "full_page"]`. |

### `system.cache.clean`

Invalidate cached data for the given cache types — mirror of `bin/magento cache:clean`. Light operation: clears only Magento-tagged entries.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `cache_type` | array of string | one-of | Cache type ids to clean. |
| `all` | boolean | one-of | `true` to clean all cache types. Provide either `cache_type` *or* `all`. |

### `system.cache.flush`

Physically clear the storage backend behind the given cache types — mirror of `bin/magento cache:flush`. Heavier than clean: wipes the underlying Redis / file storage, not just the Magento-tagged entries. Affects any other application sharing the same cache backend.

**Write tool.** Requires confirmation.

![Sample MCP session — operator asks to flush full page cache; the AI calls system.cache.flush and confirms the full_page cache has been flushed, warning that the next page requests will be slightly slower until the cache warms back up.](assets/cache-flush-example.svg)

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `cache_type` | array of string | one-of | Cache type ids to flush. |
| `all` | boolean | one-of | `true` to flush all cache types. |

### `system.cache.enable`

Enable the given cache types — mirror of `bin/magento cache:enable`. Returns the subset whose state actually changed.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `cache_type` | array of string | one-of | Cache type ids to enable. |
| `all` | boolean | one-of | `true` to enable all cache types. |

### `system.cache.disable`

Disable the given cache types — mirror of `bin/magento cache:disable`. Returns the subset whose state actually changed.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `cache_type` | array of string | one-of | Cache type ids to disable. |
| `all` | boolean | one-of | `true` to disable all cache types. |

## Indexer

### `system.index.list`

Enumerate every Magento indexer with its status (`valid` / `invalid` / `working` / `suspended`), mode (`realtime` / `scheduled`), and last-updated timestamp. Mirror of `bin/magento indexer:status`.

![Sample MCP session — operator asks for the current indexer status; the AI calls system.index.list and reports all 14 indexers as valid and running in scheduled mode.](assets/indexer-status-example.svg)

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `indexer_id` | array of string | no | Narrow to specific indexer ids, e.g. `["catalog_product_price"]`. |

### `system.index.reindex`

Run a full reindex for the given indexers — mirror of `bin/magento indexer:reindex`. Heavy operation; can take minutes on large catalogs. Each indexer is wrapped in try/catch — a partial failure is reported per id rather than aborting the whole call.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `indexer_id` | array of string | one-of | Indexer ids to reindex. |
| `all` | boolean | one-of | `true` to reindex every indexer. |

### `system.index.reset`

Invalidate the given indexers so the next cron run rebuilds them — mirror of `bin/magento indexer:reset`. Cheap operation: it just flips the state row to `invalid`. Per-indexer exceptions are reported in the result body.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `indexer_id` | array of string | one-of | Indexer ids to reset. |
| `all` | boolean | one-of | `true` to reset every indexer. |

### `system.index.set_mode`

Switch the given indexers between `realtime` (update on save) and `scheduled` (update by cron) — mirror of `bin/magento indexer:set-mode`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `mode` | string | yes | `realtime` or `scheduled`. |
| `indexer_id` | array of string | one-of | Indexer ids to switch. |
| `all` | boolean | one-of | `true` to switch every indexer. |

## Scheduled jobs

### `system.cron.status`

Diagnose Magento's scheduled jobs (cron). This is the tool for *"why didn't that happen automatically?"* — prices or stock not updating, emails not sending, reports or currency rates stale, indexes never refreshing.

Reports whether cron is running at all (`alive`), and per job: when it last succeeded, when it last failed and why, how many runs are queued (`pending`) or in flight (`running`), and whether a run is hung (`stuck`). All timestamps are ISO-8601 UTC.

> **Read this before concluding a job never ran.** Magento deletes its own schedule history very aggressively — successful runs survive only about **60 minutes** by default, and upcoming runs are created only minutes in advance. So `no_run_history: true` and `last_success_at: null` mean *"no rows survive for this job right now"*, **not** that the job never ran or that its schedule is missing. For any job running less often than that retention window — hourly, nightly, weekly — this is the normal healthy state for most of the day.
>
> The real failure signals are `stuck`, a non-null `last_error_at`, and a growing `pending` count. If `alive` is true, cron itself is running.

`alive` is always measured across every job, even when `group` or `job_code` narrows the report. Raising `stuck_threshold_minutes` past a group's retention window cannot widen the evidence, because the older success rows have already been deleted.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `group` | string | no | Only report jobs in this crontab group, e.g. `default`, `index`, `consumers`. Omit for every group. |
| `job_code` | string | no | Only report this single job, e.g. `indexer_reindex_all_invalid`. |
| `stuck_threshold_minutes` | integer | no | A run still `running` for longer than this is reported as `stuck`. Default `60`. |
| `history_limit` | integer | no | Recent runs to list per job. Default `5`; `0` skips the history query entirely. |

## Logs

The three `system.log.*` tools let an AI read `var/log` without shell access — enough to answer *"what's the actual error?"* instead of guessing from symptoms.

> **Log lines routinely contain customer personal data, tokens, and credentials.** Grant these ACLs to admin roles accordingly — they are read-only, but they are not low-sensitivity.

Two boundaries apply to all three:

- **An operator allowlist.** Only files named under *Stores → Configuration → Magebit → MCP Server* may be read. Ships with `system.log`, `exception.log`, `debug.log`, `cron.log`; rotated copies (`system.log.1`) follow their base name. Anything else is an explicit operator decision.
- **Basename only, `.log` only.** No directories, no paths, no traversal. Every read is bounded by line and match caps plus a total byte budget, and never loads a whole file.

### `system.log.list`

List the readable log files with their sizes and last-modified times. Takes no arguments. Call this first — the other two tools want a name exactly as reported here.

### `system.log.tail`

Return the last lines of a log file. The fastest way to see what just broke.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `file` | string | yes | Log file name exactly as reported by `system.log.list`, e.g. `exception.log`. A plain file name — no directories. |
| `lines` | integer | no | Trailing lines to return, `1`–`2000`. Default `200`. |

### `system.log.grep`

Search a log file for literal text.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `file` | string | yes | Log file name exactly as reported by `system.log.list`. |
| `contains` | string | yes | Literal text to find, at least 2 characters. **Not** a regular expression and **not** a wildcard pattern. |
| `case_sensitive` | boolean | no | Match letter case exactly. Defaults to `false`. |
| `max_matches` | integer | no | Stop after this many matching lines, `1`–`1000`. Default `100`. |
| `context_lines` | integer | no | Lines of surrounding context on each side of a match, `0`–`5`. Default `0`. |

## Notifications

### `system.notification.list`

List admin-inbox notifications, newest first. Defaults to **unread** items only — pass `include_read: true` for the full set. Soft-removed items are always excluded.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `severity` | array of int | no | Filter by severity: `1=critical`, `2=major`, `3=minor`, `4=notice`. |
| `include_read` | boolean | no | Include items the admin has already marked read. Defaults to false. |
| `limit` | integer | no | Maximum number of items to return. |

## Shipped prompts that drive these tools

The base module also ships a handful of **MCP prompts** (`/`-menu workflows in Claude Desktop / Claude Web) built on top of these tools — they're the easiest way to demo the surface to a store owner:

- **`system.health_check`** — "Is my store healthy?". Walks `system.cache.list`, `system.index.list`, `system.notification.list`. Read-only.
- **`system.refresh_after_edit`** — "I just made changes — make them visible". Calls `system.cache.flush` then `system.index.reindex` per stale indexer. Write-gated.
- **`system.list_stores`** — "Show me my stores". Calls `system.store.list`. Read-only.
- **`system.find_setting`** — "Find a setting". Maps a natural-language `query` argument to a config path, then calls `system.config.get`. Read-only.

You can also author your own prompts from the admin under **System → MCP → Prompts** (gated by `Magebit_Mcp::mcp_prompts`). For the shipped prompt sources and the `PromptInterface` contract, see [`Prompt/System/`](https://github.com/magebitcom/magento2-mcp-module/tree/master/Prompt/System) and [`docs/EXTENDING.md`](https://github.com/magebitcom/magento2-mcp-module/blob/master/docs/EXTENDING.md) in the module repo.
