# Setup

Four steps: **install**, **configure**, **connect**. About 10 minutes start to finish.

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
composer require magebitcom/magento2-mcp-customer-tools
composer require magebitcom/magento2-mcp-cms-tools
composer require magebitcom/magento2-mcp-marketing-tools
composer require magebitcom/magento2-mcp-report-tools
```

After each one, your developer runs `bin/magento setup:upgrade` again.

## 2. Configure

Open **Stores → Configuration → Magebit → MCP Server**. Defaults are safe — you only need to touch a handful of fields.

### General

![General section](assets/admin-general.svg)

- **Enable MCP Server** — leave **Yes**. Use this as a kill-switch if you ever need to pause everything.
- **Server Name** — rename to something recognisable, e.g. *Acme Store — Production*.
- **Allow Write Tools** — leave **No** for now. Flip on later, once you've tested read-only.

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

**Hit Save Config.**

## 3. Connect with OAuth *(recommended)*

For hosted AI agents — Claude Web, ChatGPT, agent platforms. Operators sign in to Magento and tick what they're sharing, like *"Sign in with Google"*.

1. Go to **System → MCP → OAuth Clients** → **Add Client**.
2. Fill in:
   - **Client Name** — e.g. *Claude Web*. Shown on the consent screen.
   - **Redirect URI** — copy this from the AI agent's docs. (For Claude: `https://claude.ai/api/mcp/auth_callback`. For ChatGPT: `https://chatgpt.com/connector_platform_oauth_redirect`.)
   - **Allowed Scopes** — tick **`mcp:read`**. Add **`mcp:write`** only if you want this agent to be able to change data.
3. **Save**. The page now shows a **Client ID** and **Client Secret** — copy both into the AI agent's settings. The secret is shown only once.

That's it. Anyone with a Magento admin login can now click **Connect Magento** in the AI agent, sign in, and tick which scopes they're granting. Each session shows up in **System → MCP → Connections** — revoke from there.

## 4. Connect with a bearer token *(for desktop and scripts)*

For Cursor, Claude Code, or custom scripts — anything that can't use OAuth.

1. Go to **System → MCP → Connections** → **Create Connection**.
2. Fill in:
   - **Name** — your label, e.g. *Claude Desktop — laptop*.
   - **Admin User** — the AI inherits this user's permissions. Best practice: a dedicated admin user with a tight role.
   - **Allow write tools** — leave **off** for read-only.
   - **Expires** — optional.
3. **Save**. The token shows once — copy it now.
4. In the AI client, paste:

| Setting | Value |
|---|---|
| Server URL | `https://<your-store>/mcp` |
| Authorization header | `Bearer <token>` |

Manage and revoke tokens from **System → MCP → Connections** at any time.
