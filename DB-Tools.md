The `magebitcom/magento2-mcp-db-tools` sub-module ships **one tool**, `db.query`, which runs a single guarded read-only `SELECT` against your store's database and returns the rows as JSON.

It is the only tool in the catalog we'd ask you to read a warning about before installing.

## ⚠️ Read this before you enable it

**This module gives an AI client bulk read access to your production database. Use it at your own risk.**

- A read-only query is still **data extraction**. The guard bounds the *shape* of a query and the *tables* it may name. It cannot make the data behind those tables less sensitive.
- **Any table you allowlist becomes readable in bulk**, up to the row cap, in any shape the guard accepts. Allowlist `sales_order` and the token holder can read every customer name, email, and phone number in the store.
- Credentials, sessions, and config secrets are permanently out of reach — see [The protected set](#1-the-protected-set--vetoes-everything). **Customer personal data is not.** It lives in ordinary columns on the tables people most want to query. Under GDPR-style regimes, allowlisting those tables is a **processing decision**, not a convenience one.
- Every query is recorded in the audit log, so whoever can read that can see what was asked of the database.
- The guard is a hand-written SQL parser. It is heavily tested, but it is not the database's own parser. Treat `db.query` as a privileged capability, not a safe default.

**Grant the `Magebit_McpDbTools::tool_db_query` ACL only to roles you'd trust with direct database read access**, and grant `Magebit_McpDbTools::config` — which is what lets someone turn this on and choose the tables — with the same care.

**If you don't want raw SQL exposed over MCP, don't install this module.** Prefer the domain tool packs — [[Order Tools|Order-Tools]], [[Catalog Tools|Catalog-Tools]], [[Customer Tools|Customer-Tools]], [[Report Tools|Report-Tools]]: same data, a narrow ACL per tool, fixed response fields, and named arguments instead of an opaque SQL string. Reach for `db.query` only when a question genuinely can't be answered any other way.

**It is not a way around those packs.** `db.query` requires the same admin resources the domain tools require: every table a statement names must be mapped to the admin ACL resource that reads it, and the caller's role must hold all of them. Raw SQL therefore reads exactly what its holder could already reach in the admin UI — no more — and an unmapped table is refused rather than waved through.

## Install

```bash
composer require magebitcom/magento2-mcp-db-tools
bin/magento module:enable Magebit_McpDbTools
bin/magento setup:upgrade
bin/magento cache:flush
```

**Installing changes nothing on its own.** The tool ships **disabled**, with an **empty** table allowlist and an **empty** permission map. Even once switched on it refuses every query — `SELECT 1` included — until an administrator lists the tables it may read. Enabling the tool and deciding what it may see are two separate, deliberate acts.

## What ships

| | |
|---|---|
| Tool | `db.query` — "Run Read-Only SQL Query" |
| Mode | **read** — so the `Allow Write Tools` switch and a token's `allow_writes` flag do **not** gate it |
| ACL | `Magebit_McpDbTools::tool_db_query` (its own, separate from every other MCP tool) |
| Config | **Stores → Configuration → Magebit → MCP Server - Database Reader** |
| Config ACL | `Magebit_McpDbTools::config` (separate from `Magebit_Mcp::config`) |
| Shipped state | disabled, empty allowlist, empty permission map |

Because this is a *read* tool, the two write gates that protect the rest of the MCP surface don't apply to it. Its own `enabled` flag, its own ACL resource, and the admin resource each named table maps to are the whole gate.

## The gates

Four things must line up before a query runs.

1. **The tool is enabled** — *Enable Read-Only SQL Tool* = Yes. While off, every call is refused with a message naming the setting, and no database connection is even opened.
2. **The calling token's admin role holds `Magebit_McpDbTools::tool_db_query`.** Without it: `-32004 FORBIDDEN`. The resource appears under **System → Permissions → User Roles → MCP → MCP Tools**.
3. **The admin ACL resource each named table takes to read**, from the **Table Permission Map**. The tool reads the tables out of the statement and demands every resource they map to — so a role that can't open orders in the admin can't read `sales_order` over SQL either. **A table with no line in the map is refused outright**, naming the table and the setting. A missing line fails closed rather than skipping the check. The map ships empty, which means an allowlisted table isn't readable until it's mapped too.
4. **Optionally, per-token tool scoping** — the cheapest way to keep SQL access on a dedicated token rather than the one an agent uses for everything else:

```bash
bin/magento magebit:mcp:token:create --admin-user=<user> --name='<label>' --scope=db.query
```

A token created with `--scope` may call only the tools it names; one created without may call anything its admin role allows.

**Who may enable it.** The config lives in its own section behind its own ACL resource, `Magebit_McpDbTools::config` — separate from `Magebit_Mcp::config`, which covers the rest of the MCP server. Reaching general MCP configuration does **not** let someone switch raw SQL on or edit the allowlist. That's grantable to a different, and usually narrower, set of roles than those who may *use* the tool.

## The access model

Three layers, every one run on every query. None can short-circuit another.

### 1. The protected set — vetoes everything

Names refused wherever they appear, **including when an administrator explicitly allowlists them** — listing one is a configuration error the tool reports rather than ignores. This is the one part of the model that admin access cannot weaken: it lives in code, so changing it takes filesystem write access plus a DI recompile.

Matched **widely** — exactly, behind your table prefix, and as a run of underscore-delimited words inside a longer name, so wrappers like `custom_admin_user_map` are caught too:

| Name | Holds |
|---|---|
| `admin_user`, `admin_passwords` | Admin accounts, password hashes, password history |
| `admin_user_session`, `admin_user_expiration` | Live admin sessions, account expiry |
| `oauth_token`, `oauth_consumer`, `oauth_token_request_log` | Magento web-API OAuth credentials |
| `magebit_mcp_token` | MCP bearer-token hashes |
| `magebit_mcp_oauth_client`, `magebit_mcp_oauth_auth_code`, `magebit_mcp_oauth_refresh_token` | MCP OAuth credentials |
| `magebit_mcp_oauth_authorize_handoff` | In-flight authorizations (redirect URI, state, PKCE challenge) |
| `magebit_mcp_audit_log` | This tool's own trail |
| `persistent_session` | "Remember me" session keys |
| `admin_adobe_ims_webapi` | Adobe IMS API credentials |
| `password_reset_request_event` | Password-reset throttling records |
| `tfa_user_config` | Admin two-factor secrets |
| `core_config_data` | Encrypted payment-gateway credentials and API keys |

Matched **exactly, or behind the table prefix**, and nothing wider — word-run matching on single common words would refuse ordinary columns like `customer_entity.session_cutoff`:

| Name | Holds |
|---|---|
| `session` | Database-backed sessions — everything needed to hijack one |
| `cache`, `cache_tag` | Database cache backend (config cache with decrypted values, rendered HTML) |

Matched by **strict equality only** — server-owned names that wider matching would over-deny: `mysql`, `information_schema`, `performance_schema`, `sys`, `processlist`, `innodb_trx`, `user_privileges`.

You can **add** to the set via **Additional Denied Tables**, matched widely like the first group. Entries there only ever remove access.

### 2. The table allowlist — empty by default

One bare table name per line; blank and `#` lines ignored. With a table prefix, list names **without** it.

- **Empty refuses every query**, `SELECT 1` included. That's the shipped default.
- Only identifiers in **table positions** need an entry — after `FROM`, after a `JOIN`, after a comma continuing a table list, as a `DESCRIBE`/`EXPLAIN` target. Alias, derived-table, column and CTE names need none.
- Matching is **exact, or exact behind the table prefix** — never the wide word-run match. An allowed `customer_entity` does not admit `customer_entity_backup`; an allowed `user` does not admit `admin_user`.
- A malformed entry — dotted, quoted, spaced, wildcarded, non-ASCII — refuses **every** query with a message naming the offending line, so a typo reads as "fix line 4", not "the tool is broken". Entries are also validated when you save the config, so most typos are caught in the admin rather than at query time.

It's an allowlist rather than a denylist because a denylist defaults to *readable* for every table a future module adds.

### 3. The column deny-list — runs on every statement

Independent of table resolution: no table allowlist can protect `customer_entity.password_hash` or the `cc_*` columns, which sit on tables a useful allowlist contains. A query naming any of these **anywhere** — select list, `WHERE`, `JOIN`, alias — is refused:

| Term | Catches |
|---|---|
| `password_hash`, `password` | Customer and admin password material |
| `rp_token`, `rp_token_created_at` | Password-reset tokens |
| `token`, `secret`, `api_key`, `authentication_string` | Credential columns generally, third-party ones included |
| `session_id`, `session_data` | Session-hijacking material on any table |
| `cc` | **Every `cc_*` column** on order and quote payments — around 30, not just the encrypted ones. Last four + brand + expiry joined to a name is PCI cardholder data. |
| `cc_number_enc`, `cc_cid_enc`, `cc_owner` | Subsets of the above, kept so refusals name the most sensitive columns precisely |
| `confirmation`, `subscriber_confirm_code` | Account-activation keys — possession of one *is* a login |
| `link_hash` | The capability token in a shareable download URL |
| `additional_information` | Serialized gateway payloads, which can carry a masked card number, expiry, BIN and AVS/CVV results |
| `x_forwarded_for` | Customer IP addresses on orders |

Matching is wide on purpose, so there is **known fail-closed collateral damage**: you can't join on the audit log's `admin_user_id`; a project table whose name contains a denied word run (`token_registry`, `secret_ledger`) is unreachable; `session_id` is refused on any table; and because `confirmation` is denied, *"how many customers haven't confirmed yet?"* is unanswerable here. A bearer credential is worth more than that query.

## Choosing an allowlist

A starting point to paste and **trim**. This is not a claim that exposing these is safe — review every line against your own data-protection obligations and delete what you don't actively need:

```
catalog_product_entity
catalog_product_entity_varchar
catalog_product_entity_int
catalog_product_entity_decimal
catalog_category_entity
catalog_category_product
cataloginventory_stock_item
eav_attribute
eav_entity_type
store
store_website
store_group
cms_page
cms_block
sales_order
sales_order_item
sales_order_status_history
```

**Be clear-eyed about what the useful tables contain.** The last three lines, and the tables operators most often add next, are personal data:

| Table | Personal data it carries |
|---|---|
| `sales_order` | Customer name, email, telephone, totals |
| `sales_order_address` | Full billing and shipping addresses |
| `sales_order_item`, `sales_order_status_history` | Purchase history, operator comments |
| `customer_entity` | Email, name, date of birth, tax/VAT number |
| `customer_address_entity` | Home addresses and telephone numbers |
| `quote`, `quote_address`, `quote_item` | The same for abandoned carts — often people who never ordered |
| `newsletter_subscriber` | Email addresses and consent state |

Order and quote payment tables are a special case: you can list them and get the method, amounts and foreign keys, but every `cc_*` column and `additional_information` are refused — so most payment-analytics questions stay unanswerable. That's deliberate.

Start with the narrowest list that answers the questions you actually have, and add to it when a refusal proves you need more.

## What the guard refuses

Refusals arrive as `-32011 TOOL_EXECUTION_FAILED` with a message naming what was refused and, for configuration problems, the setting to change. An AI client normally self-corrects in one retry.

**Statement shape**

- **One statement only.** A `;` anywhere but the very end is refused — `SELECT 1; DROP TABLE x` never reaches the database.
- **Leading keyword allowlist:** `SELECT`, `WITH`, `SHOW`, `DESCRIBE`, `DESC`, `EXPLAIN`. Checked as a whole token, so `SEL/**/ECT` is refused rather than reassembled. A leading `(` is refused.
- **Mutating and side-effecting keywords** anywhere: the DML/DDL set, `SET`, `LOCK`, `CALL`, `LOAD`, `PREPARE`, `FLUSH`, `KILL`, `INTO`/`OUTFILE`/`DUMPFILE`, `LOAD_FILE`, `SLEEP`, `BENCHMARK`, the lock and replication-wait families.
- **Table-value constructors** (`TABLE t`, `VALUES ROW(…)`) and **sequence forms** (`NEXT VALUE FOR s`) anywhere, including as a `UNION` branch.
- **Session and system variables** (`@name`, `@@name`, `@x := …`). An `@` inside a literal is fine, so `email LIKE '%@example.com'` works.
- **Executable comments** (`/*! … */`, `/*+ … */`, MariaDB's `/*M! … */`) — the server executes them while a naive scanner reads them as comments.
- **Control characters**, unterminated comments, string literals and quoted identifiers.

**Columns, literals, functions**

- **No `*` anywhere except `COUNT(*)`.** One auditable rule instead of a grammar, with a real cost: it also refuses **arithmetic multiplication**, so `SUM(qty * price)` won't run. Return the columns and multiply client-side.
- **Single quotes only.** `"…"` is refused because its meaning depends on `sql_mode`.
- **No backslashes inside a literal.** Double a quote (`'O''Brien'`) and use `ESCAPE` for a literal `_`/`%` (`LIKE 'a!_b' ESCAPE '!'`).
- **Built-in read-only functions only** — roughly 200. This is the only rule that can stop a stored function or UDF, whose name the operator picks.
- **`GROUP_CONCAT`, `JSON_ARRAYAGG`, `JSON_OBJECTAGG` are refused** though read-only: they collapse a column into one value bounded only by the server's packet limit, defeating the row cap.
- Duplicate column names collapse in the response — alias them.

**`SHOW` forms**

Accepted: `TABLES`, `COLUMNS`, `FIELDS`, `INDEX`, `INDEXES`, `KEYS`, `DATABASES`, `SCHEMAS`, `ENGINES`, `CHARACTER`, `CHARSET`, `COLLATION`, `VARIABLES`, `STATUS`, `WARNINGS`, `ERRORS`. Forms taking a table target go through the allowlist. Everything else is refused, including `TRIGGERS` and `EVENTS` (they embed statement bodies), `TABLE STATUS`, `PLUGINS`, `PRIVILEGES` and the replication-status forms.

Two honest caveats: `SHOW TABLES` / `SHOW DATABASES` still **enumerate names outside the allowlist** — the one place the allowlist isn't the whole story — and `SHOW VARIABLES` / `SHOW STATUS` expose server paths and tuning. Neither returns table data.

**Table-name placeholders**

Write `{{sales_order}}` and the real prefixed name is substituted before validation, so a client never has to guess your table prefix. The substitution is textual and unconditional — it rewrites `{{…}}` inside string literals too, and any brace that isn't part of a resolved placeholder is a hard refusal.

## Caps and bounds

| Bound | Value | What it bounds |
|---|---|---|
| Query length | max 8000 characters | The work the validator can be made to do |
| Row cap | *Default Row Limit*, ceiling *Maximum Row Limit* | Rows returned |
| Response payload | ~1 MiB of serialised JSON | Bytes returned, and PHP memory during the read |
| Statement timeout | *Statement Timeout (seconds)* | Server-side work per query |

A `SELECT`/`WITH` with no `LIMIT` gets one appended. **A `LIMIT` above the ceiling is refused with the ceiling in the message, never silently clamped** — clamping would let a client believe it had seen every matching row. `SHOW`/`DESCRIBE`/`EXPLAIN` get no `LIMIT`; the byte cap is their only bound.

**The row cap does not bound bytes.** One row of concatenated `TEXT` columns can be megabytes, which is what the payload cap is for. Rows are streamed one at a time and the read stops the moment the budget would be exceeded, so an oversized result set is trimmed rather than materialised.

**The statement timeout is the only bound on query *work*.** The guard bounds shape and tables, not cost — an unindexed join over an allowlisted table is limited by the timeout and nothing else. **If the timeout cannot be applied, the query is refused rather than run untimed.** There is no override.

## Deployment caveats

Read these before enabling the tool on a shared or proxied database connection.

- **A connection proxy that swallows `SET SESSION` breaks the tool, by design.** ProxySQL, MaxScale-style multiplexers and some managed-database front ends drop session `SET` statements. If every query is refused with a message about `max_execution_time` / `max_statement_time`, that's why. There's no escape hatch — give the tool a connection where session variables can be set, or leave it disabled.
- **Persistent connections.** The session timeout and `sql_mode` pin are read back before they're applied and restored on every exit path, so a connection that outlives the request is handed on as it arrived. Two windows remain: anything else running on the same connection *during* the call sees the tool's settings, and Magento's reconnect-retry restores nothing because it bypasses both guards to begin with.
- **Magento's reconnect-retry bypasses both session guards.** On a dropped connection Magento re-runs the statement on a fresh one carrying neither the timeout nor the `sql_mode` pin, and that attempt runs buffered, so the memory bound is lost for it.

## Tool reference

### `db.query`

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `query` | string | yes | Up to 8000 characters, one read-only statement. `{{table_name}}` is substituted with the real prefixed name. |
| `limit` | integer | no | 1 … *Maximum Row Limit*. Used **only** when the statement carries no `LIMIT`; the statement's own always wins. |

`limit`'s maximum is baked into the schema when the client fetches the tool list, so lowering *Maximum Row Limit* afterwards may leave a cached client offering a maximum the guard now refuses. The refusal names the real ceiling and self-corrects in one call.

**Response**

```json
{
  "columns": ["entity_id", "status"],
  "rows": [{"entity_id": "1", "status": "complete"}],
  "row_count": 1,
  "limit_applied": 100,
  "truncated": false,
  "executed_sql": "SELECT entity_id, status FROM sales_order LIMIT 100"
}
```

- `columns` — keys of the first row; `[]` on an empty result set. Use `DESCRIBE` if you need names regardless.
- `limit_applied` — the cap in force; `null` for `SHOW`/`DESCRIBE`/`EXPLAIN`.
- `truncated` — the row cap was reached or the payload was trimmed. Narrow the query rather than paging blindly.
- `executed_sql` — the normalised string that actually ran: comments stripped, whitespace collapsed, `LIMIT` appended. What was validated is what executed.

Errors about the statement itself — unknown column, missing table, hit the time limit — are surfaced with the driver's message, since those are actionable. Connection-level failures are **not** echoed (they name the server and its credentials); the caller gets a generic message and the real one goes to `var/log/magebit_mcp.log`.

## Audit trail

Every call writes one row to the MCP audit log, carrying a summary of the executed SQL (truncated to 1000 characters) plus the row count. Two consequences to plan for:

1. **The audit log inherits the sensitivity of the queries run.** Whoever holds `Magebit_Mcp::mcp_audit` can see what was asked of the database. Include it in your retention policy — the audit retention setting governs the purge cron.
2. **The tool cannot read its own trail.** The audit table is protected, so allowlisting it is a configuration error. Use the admin audit-log grid.

**Left readable on purpose.** The MCP prompt table (operator-authored workflow text, legitimate to audit) and `queue_message` (a real debugging target) are *not* protected. Be careful with the latter: `queue_message.body` is a serialised consumer payload, and some consumers embed customer data or credentials. Check what your consumers put there before allowlisting it, and use **Additional Denied Tables** to block it again if you'd rather not think about it.

## Configuration reference

**Stores → Configuration → Magebit → MCP Server - Database Reader**, gated by `Magebit_McpDbTools::config`.

| Field | Default | Purpose |
|---|---|---|
| Enable Read-Only SQL Tool | `No` | Master switch. Off means `db.query` never runs and no connection is opened. |
| Default Row Limit | `100` | Row cap when a call requests none. Clamped to the ceiling. Accepts `1`–`100000`. |
| Maximum Row Limit | `1000` | Hard ceiling — the bulk-extraction brake. Raising it raises how much one call can pull out. Accepts `1`–`100000`. |
| Statement Timeout (seconds) | `10` | Server-side time budget per query, and the only bound on query work. Accepts `1`–`3600`. |
| Allowed Tables | *(empty)* | The only tables the tool may read, one bare name per line. Empty refuses every query. Validated on save. |
| Additional Denied Tables | *(empty)* | Names protected on top of the allowlist, matched widely. Can only remove access. |
| Table Permission Map | *(empty)* | The admin ACL resource each table takes to read, one `table:Vendor_Module::resource` per line. Every allowlisted table needs one — this is a second list to fill in alongside the allowlist. A line whose resource isn't a valid resource id is ignored, and therefore refuses too. |

Blank or non-positive numeric values fall back to the defaults, so a cleared field can never widen a cap.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Every query refused, message names the allowed-tables setting | The allowlist is empty (the default) or one line is malformed. Fix the named line. |
| "…is permanently protected and can never be read" | The allowlist names something in the protected set. Remove that line. |
| Every query refused, message names `max_execution_time` / `max_statement_time` | The connection can't accept `SET SESSION` — usually a DB proxy. See [Deployment caveats](#deployment-caveats). |
| `-32004 FORBIDDEN` | The token's admin role lacks `Magebit_McpDbTools::tool_db_query`, or one of the resources the named tables map to, or the token was scoped without `db.query`. |
| "These tables have no admin ACL mapping" | A named table has no line in the Table Permission Map. Add one, or drop the table from the allowlist. |
| A refusal naming a table the query never mentioned | Wide protected/column matching fired on an identifier containing a protected word run — `admin_user_id`, `session_id`, a table called `token_registry`. Fail-closed by design. |
| `SUM(qty * price)` refused | The no-`*` rule. Return `qty` and `price` and multiply client-side. |
| A column exists but is refused | The column deny-list. Select only what you need. |

`var/log/magebit_mcp.log` carries anything the tool couldn't do quietly: a lost `sql_mode` pin, a failed buffering switch, a withheld driver message, and a `critical` line when no statement timeout could be applied.
