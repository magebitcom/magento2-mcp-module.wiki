# Setup

Three steps: **install**, **configure**, **connect** — steps 3 and 4 below are two alternative ways to do that last one. About 10 minutes start to finish.

**Not connecting?** Two browser-based tools diagnose it without a developer: the [Connection Checker](https://magebitcom.github.io/magento2-mcp-module/quick-setup/diagnose.html) probes your store's MCP endpoints and flags redirects, unreachable hosts and base-URL mismatches, and the [MCP Inspector guide](https://magebitcom.github.io/magento2-mcp-module/quick-setup/inspector.html) walks through verifying OAuth sign-in and bearer-token access end to end.

## 1. Install

Ask your developer to run:

```bash
composer require magebitcom/magento2-mcp-module
bin/magento module:enable Magebit_Mcp
bin/magento setup:upgrade
bin/magento cache:flush
```

Then install only the tool packs you need. See [[Home]] for the full list:

```bash
composer require magebitcom/magento2-mcp-order-tools
composer require magebitcom/magento2-mcp-catalog-tools
composer require magebitcom/magento2-mcp-inventory-tools
composer require magebitcom/magento2-mcp-customer-tools
composer require magebitcom/magento2-mcp-cms-tools
composer require magebitcom/magento2-mcp-marketing-tools
composer require magebitcom/magento2-mcp-report-tools
composer require magebitcom/magento2-mcp-tax-tools
composer require magebitcom/magento2-mcp-google-analytics-tools
```

After each one, your developer runs `bin/magento setup:upgrade` again.

`magento2-mcp-inventory-tools` is only for stores using **Multi-Source Inventory** — more than one warehouse. Skip it if you don't, and skip it entirely if MSI has been removed from the store. See [[Inventory Tools|Inventory-Tools]].

Stores on **Hyvä Commerce** can add `magebitcom/magento2-mcp-hyva-commerce-tools`. It is not in the suite. See [[Hyvä Commerce Tools|Hyva-Commerce-Tools]].

There is an eleventh pack, `magebitcom/magento2-mcp-db-tools`, which exposes read-only SQL against your database. It is deliberately left off this list: it grants bulk read access to store data and ships disabled. Read [[Database Tools|DB-Tools]] before deciding whether you want it at all.

## 2. Configure

Open **Stores → Configuration → Magebit → MCP Server**. Defaults are safe — you only need to touch a handful of fields.

### General

![General section](assets/admin-general.svg)

- **Enable MCP Server** — leave **Yes**. Use this as a kill-switch if you ever need to pause everything.
- **Server Name** — rename to something recognisable, e.g. *Acme Store — Production*.
- **Allow Write Tools** — ships as **Yes**. Switch it to **No** for now and flip it back once you've tested read-only. Nothing can change store data while this is off, whatever a token or OAuth client is allowed.
- **Max Request Body (KB)** — largest accepted request. Default `256`, clamped to `64`–`32768`. Leave it alone unless you upload product images through MCP: base64 encoding inflates a file by roughly a third, so an 8 MB photo needs about `11000`. **Your web server has its own limit too** — raise nginx `client_max_body_size` or Apache `LimitRequestBody` to match, or big uploads are rejected before Magento sees them. See [[Catalog Tools|Catalog-Tools]] for the image tools.

### Server Info *(optional)*

![Server Info section](assets/admin-server-info.svg)

Fill these in if you want a prettier name/icon in the AI agent's server picker. **Skip the whole section if you don't care** — defaults work fine.

### Security

![Security section](assets/admin-security.svg)

- **Allowed Origins** — defaults cover the major AI agents. Before going live, delete any lines for agents you won't use.

### Audit Log

![Audit Log section](assets/admin-audit-log.svg)

Default **90 days** is fine. Leave alone.

### Rate Limiting

![Rate Limiting section](assets/admin-rate-limiting.svg)

- **Enable Rate Limiting** — switch to **Yes** before going live.

### OAuth 2.1

![OAuth section](assets/admin-oauth.svg)

Leave the defaults. They're correct.

### MCP Configuration Writer *(leave off)*

Controls the one tool that can change store *settings* rather than store *data* — `system.config.set`. It ships **off**, with an **empty** list of writable paths, and both of those are deliberate: turning the tool on and choosing what it may change are two separate decisions.

Leave the whole section alone unless you have a specific setting you want an AI to be able to change. If you do, add that exact config path — no wildcards — to **Allowed Paths**. A protected set defined in code (admin, payment, base URLs, and the MCP module's own settings) is refused whatever you list here. See [[System Tools|System-Tools]] for the full gate list.

### Log Diagnostics *(optional)*

Controls which `var/log` files the `system.log.*` tools may read. Ships with Magento's own logs — `system.log`, `exception.log`, `debug.log`, `cron.log`. Nothing outside this list is readable.

Log lines routinely contain customer personal data and sometimes credentials, so treat adding a file here — and granting the log-tool permissions to a role — as a data-access decision.

**Hit Save Config.**

## 3. Connect with OAuth *(recommended)*

For hosted AI agents — Claude Web, ChatGPT, agent platforms. Operators sign in to Magento and tick what they're sharing, like *"Sign in with Google"*.

1. Go to **System → MCP → OAuth Clients** → **Add New Client**.
2. On the **Client Info** tab, fill in:
   - **Preset** — pick *Claude Web* to autofill Name and Redirect URIs. Pick *Custom* for anything else and fill the fields manually.
   - **Name** — e.g. *Claude Web*. Shown on the consent screen.
   - **Redirect URIs** — one URI per line. Must match exactly what the AI agent uses — no trailing slash. Examples:
     - **Claude Web:** `https://claude.ai/api/mcp/auth_callback` (provided by the Claude Web preset).
     - **ChatGPT:** ChatGPT generates a *per-app* callback URL like `https://chatgpt.com/connector/oauth/<random-id>`. Open the *New App* dialog in ChatGPT first, expand **Advanced OAuth settings**, copy the **Callback URL** value shown there, and paste it here. There is no static ChatGPT preset because the URL is unique per app.
3. Open the **Allowed Tools** tab. Tick the tools this client is allowed to invoke (or click **Allow All** for the full set). Nothing is ticked by default. Selecting any **write** tool here implicitly enables `mcp:write` for this client at runtime; selecting only read tools keeps it on `mcp:read`. The token-issuing admin's own role still constrains what they can actually approve at consent time.
4. Click **Save Client**. The next screen shows the **Client ID** and **Client Secret** — copy both into the AI agent's settings. The secret is shown only once; if you lose it, delete the client and create a new one.

That's it. Anyone with a Magento admin login can now click **Connect** in the AI agent, sign in, and tick which scopes they're granting. Each session shows up in **System → MCP → Connections** — revoke from there.

## 4. Connect with a bearer token *(for desktop and scripts)*

For Cursor, Claude Code, or custom scripts — anything that can't use OAuth.

1. Go to **System → MCP → Connections** → **New Connection**.
2. On the **Token Info** tab, fill in:
   - **Admin User** *(required)* — the token inherits this user's permissions. Best practice: a dedicated admin user with a tight role.
   - **Name** *(required)* — your label, e.g. *Cursor — laptop*.
   - **Expires At (UTC)** — optional. Leave blank for a non-expiring token.
   - **Allow Write Tools** — set to **Yes** to let the AI change data; leave **No** for read-only.
3. Click **Save**. The next screen shows the token *once* — copy it now.
4. In the AI client, paste:

| Setting | Value |
|---|---|
| Server URL | `https://<your-store>/mcp` |
| Authorization header | `Bearer <token>` |

Manage and revoke tokens from **System → MCP → Connections** at any time.

## Narrowing the tool surface *(any time after setup)*

**System → MCP → Tools** lists every registered tool with an Enable/Disable switch. It's the quickest way to shrink what's exposed without touching roles or tokens — turn off anything you don't want *any* client calling, regardless of who's connecting.

A disabled tool is invisible rather than forbidden: it drops out of the tool list a client fetches, and calling it returns the same "no such tool" error an invented name would. A client can't tell the difference between a tool that's switched off and one that was never installed.

> `bin/magento magebit:mcp:tools:list` deliberately keeps listing disabled tools. It reports what the installed modules register; the switch governs what the MCP endpoint serves.

## Who can administer what

The module splits its own admin surface into separate permissions, so the person who mints tokens doesn't have to be the person who reads the audit log:

| Permission | Covers |
|---|---|
| `Magebit_Mcp::mcp_tokens` | Create, list, revoke and delete bearer tokens |
| `Magebit_Mcp::mcp_oauth_clients` | Manage OAuth clients |
| `Magebit_Mcp::mcp_audit` | View the audit log |
| `Magebit_Mcp::mcp_tool_management` | Enable and disable individual tools (the page above) |
| `Magebit_Mcp::mcp_prompts` | Author and edit MCP prompts |
| `Magebit_Mcp::config` | Change settings under *Stores → Configuration → Magebit → MCP Server* |

Tool-management is deliberately separate from the per-tool permissions under `Magebit_Mcp::tools` — a role can decide which tools are available without being able to run any of them itself.

Each individual tool is also gated by its own permission. Restrict admins to the subset they should be able to drive, and remember that the sub-module packs bring their own resources (`Magebit_McpOrderTools::*`, `Magebit_McpDbTools::*`, and so on). Run `bin/magento magebit:mcp:tools:validate-acl` after installing a pack to confirm every tool's permission resolves.
