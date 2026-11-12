The `magebitcom/magento2-mcp-customer-tools` sub-module ships **15 customer tools** that let an MCP-connected AI agent read, search, create, update, and delete Magento **customers**, **customer addresses**, and **customer groups** — plus three tools for **account management** (checking confirmation status, sending password-reset emails, resending confirmation emails). These are the same entities your team manages under **Customers** in the admin.

Install on top of the base `Magebit_Mcp` module:

```bash
composer require magebitcom/magento2-mcp-customer-tools
bin/magento module:enable Magebit_McpCustomerTools
bin/magento setup:upgrade
bin/magento cache:flush
```

All customer tools are namespaced `customer.*` and follow the same conventions:

- Each tool is gated by its own admin-role ACL under `Magebit_McpCustomerTools::tool_customer_*` — the admin role you give the token-issuing user must grant the tool's resource.
- Write tools require **both** `Allow Write Tools` (store config) **and** `allow_writes` on the token. See [[Setup]] for the full write-gate explanation.
- Every write advertises `requires_confirmation: true` (except `customer.account.resend_confirmation`, which is write-classified but does not prompt) so clients that support user confirmation (Claude Desktop, Claude Web) prompt the operator before running.
- Every write also enforces the **underlying** `Magento_Customer::*` admin ACL — so MCP can never do what the admin UI would forbid for the same role.
- Read responses are composed from field resolvers (`CustomerFieldResolverInterface` / `AddressFieldResolverInterface` / `GroupFieldResolverInterface`). Third-party modules can register their own resolvers to add fields to any response without forking the tool.
- **List-tool `filters` publish typed sub-schemas.** Every supported filter key advertises its own type and allowed values in the tool schema, so a connected AI sees what each filter expects rather than guessing at an untyped bag — which means fewer malformed calls and retries. Unknown keys are still accepted and handed to registered filter translators. This needs base module `Magebit_Mcp` **^1.1**, which recent versions of this pack require.

## Sample session — "how many registered customers do we have?"

The quickest kind of customer question — a count. The AI calls `customer.customer.list` with a one-row page so it can read `total_count` without paying to hydrate the whole roster.

![Sample MCP session — operator asks how many registered customers the store has; the AI calls customer.customer.list and reports 102 registered customers, offering to break the number down by group, signup date, or activity.](assets/customer-count-example.svg)

The same shape — `list` with a tight `page_size` and a relevant `filters` block — is how you'd ask "how many customers in the Wholesale group?", "how many signed up this month?", or "how many have placed at least one order?".

## Sample session — "what's the shipping address for cecile.kuhic@example.org?"

Address lookups are the everyday support workflow. The AI flags the request as personal data (so the operator can confirm a legitimate business reason), looks the customer up by email via `customer.customer.get`, and returns the address — but also points out that the account email and the address name don't match, which is the kind of mismatch an admin would otherwise miss.

![Sample MCP session — operator asks for the shipping address of a customer by email; the AI flags the request as personal data, calls customer.customer.get with email lookup, reports the on-file address registered as both default billing and shipping, and points out that the account email and address name do not match.](assets/customer-address-example.svg)

When `customer/account_share/scope` is per-website, add `website_id` to the lookup so the email resolves to the right customer record.

## Tool catalog

| Tool | Mode | ACL | Underlying ACL |
|---|---|---|---|
| `customer.customer.list` | read | `Magebit_McpCustomerTools::tool_customer_customer_list` | — |
| `customer.customer.get` | read | `Magebit_McpCustomerTools::tool_customer_customer_get` | — |
| `customer.customer.create` | **write** | `Magebit_McpCustomerTools::tool_customer_customer_create` | `Magento_Customer::manage` |
| `customer.customer.update` | **write** | `Magebit_McpCustomerTools::tool_customer_customer_update` | `Magento_Customer::manage` |
| `customer.customer.delete` | **write** | `Magebit_McpCustomerTools::tool_customer_customer_delete` | `Magento_Customer::delete` |
| `customer.address.list` | read | `Magebit_McpCustomerTools::tool_customer_address_list` | — |
| `customer.address.get` | read | `Magebit_McpCustomerTools::tool_customer_address_get` | — |
| `customer.address.create` | **write** | `Magebit_McpCustomerTools::tool_customer_address_create` | `Magento_Customer::manage` |
| `customer.address.update` | **write** | `Magebit_McpCustomerTools::tool_customer_address_update` | `Magento_Customer::manage` |
| `customer.address.delete` | **write** | `Magebit_McpCustomerTools::tool_customer_address_delete` | `Magento_Customer::manage` |
| `customer.group.list` | read | `Magebit_McpCustomerTools::tool_customer_group_list` | — |
| `customer.group.get` | read | `Magebit_McpCustomerTools::tool_customer_group_get` | — |
| `customer.account.confirmation_status` | read | `Magebit_McpCustomerTools::tool_customer_account_confirmation_status` | — |
| `customer.account.reset_password` | **write** | `Magebit_McpCustomerTools::tool_customer_account_reset_password` | `Magento_Customer::reset_password` |
| `customer.account.resend_confirmation` | **write** | `Magebit_McpCustomerTools::tool_customer_account_resend_confirmation` | `Magento_Customer::manage` |

## Customers

### `customer.customer.list`

Paginated search across customers. Returns rows composed from the same field resolvers as `customer.customer.get` but with a narrower default set (omits addresses to keep responses compact; adjust via `fields`/`exclude`). Wraps `CustomerRepositoryInterface::getList()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `email` (scalar / `*glob*` / array → IN), `firstname` (substring), `lastname` (substring), `group_id`, `website_id`, `store_id`, `created_at_from`, `created_at_to`, `updated_at_from`, `updated_at_to`, `dob_from`, `dob_to`. |
| `sort_by` | string | no | Sortable: `created_at`, `updated_at`, `id`, `email`, `firstname`, `lastname`. Default `created_at`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `desc`. |
| `page` | integer | no | Page number (min 1). |
| `page_size` | integer | no | Rows per page (min 1, max 100, default 25). |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Drop resolver keys. |

### `customer.customer.get`

Single customer by id or by email. Resolver set: identity, name, profile, scope, addresses, defaults, custom attributes, extension attributes, timestamps. Wraps `CustomerRepositoryInterface`.

When `customer/account_share/scope` is per-website, `website_id` scopes the email lookup; it is ignored when looking up by `id`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric customer id. |
| `email` | string | one-of | Customer email address. |
| `website_id` | integer | no | Scope for email lookup. Required when account share is per-website and the same email exists on multiple sites. |
| `fields` | array of string | no | Whitelist. |
| `exclude` | array of string | no | Drop (e.g. exclude `addresses` to skip the full address book). |

### `customer.customer.create`

Create a new customer account. Wraps `AccountManagementInterface::createAccount()` — runs validation, password hashing, welcome email, and group resolution.

Not `CustomerRepositoryInterface::save()` — only the account-management flow runs the full account-creation pipeline. Omitting `password` lets Magento generate one; the account is created but the customer must reset the password before they can sign in via the storefront.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `email` | string | yes | Valid email. Must be unique within the assigned website scope. |
| `firstname` | string | yes | First name. |
| `lastname` | string | yes | Last name. |
| `middlename` | string | no | Middle name. |
| `prefix` | string | no | Name prefix (Mr., Ms., Dr., …). |
| `suffix` | string | no | Name suffix (Jr., Sr., III, …). |
| `dob` | string | no | Date of birth (YYYY-MM-DD). |
| `gender` | integer | no | `1` Male, `2` Female, `3` Not Specified. |
| `taxvat` | string | no | Tax/VAT ID. |
| `group_id` | integer | no | Customer group id. Defaults to the store's configured default group. |
| `website_id` | integer | no | Account scope. Defaults to the default website. |
| `store_id` | integer | no | Store view id. Defaults to 0. |
| `created_in` | string | no | Admin area used for account creation. |
| `password` | string | no | Plain-text password. Omit to let Magento generate one. |

### `customer.customer.update`

PATCH-style update of a customer. Wraps `CustomerRepositoryInterface::save()`.

Password changes are out of scope — use `customer.account.reset_password`. Address updates are out of scope — use the `customer.address.*` tools. `new_email` rename invalidates existing password-reset links.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric customer id. |
| `email` | string | one-of | Existing email (lookup key). |
| `website_id` | integer | no | Scope for email lookup. Also accepted as a write-through when moving the customer to a new website. |
| `new_email` | string | no | Rename the email address. |
| `firstname`, `lastname`, `middlename`, `prefix`, `suffix` | string | no | Name fields. |
| `dob` | string | no | Date of birth (YYYY-MM-DD). |
| `gender` | integer | no | `1` Male, `2` Female, `3` Not Specified. |
| `taxvat` | string | no | Tax/VAT ID. |
| `group_id` | integer | no | Customer group id. |
| `store_id` | integer | no | Store view id. |
| `created_in` | string | no | Admin area. |

### `customer.customer.delete`

Delete a customer account. Cascades to addresses, carts, wishlists, and order-customer links. Wraps `CustomerRepositoryInterface::delete()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric customer id. |
| `email` | string | one-of | Customer email. |
| `website_id` | integer | no | Scope for email lookup. |

## Addresses

### `customer.address.list`

Paginated search across customer addresses. Full field-resolver set included on list rows (addresses are small). Wraps `AddressRepositoryInterface::getList()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `customer_id`, `country_id`, `region_id`, `postcode` (scalar or array → IN), `city` (substring), `telephone` (substring). |
| `sort_by` | string | no | Sortable: `id`, `customer_id`, `country_id`, `city`, `postcode`. Default `id`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | Page number (min 1). |
| `page_size` | integer | no | Rows per page (min 1, max 100, default 25). |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Drop resolver keys. |

### `customer.address.get`

Single address by id. Resolver set: identity, name, location, contact, flags. Wraps `AddressRepositoryInterface::getById()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | yes | Numeric address id. |
| `fields` | array of string | no | Whitelist. |
| `exclude` | array of string | no | Drop. |

### `customer.address.create`

Add a new address to a customer. Wraps `AddressRepositoryInterface::save()`.

Magento customer-address validation may reject posts missing `region_id` for countries that require state (e.g. United States).

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `customer_id` | integer | yes | Numeric customer id. |
| `firstname` | string | yes | First name. |
| `lastname` | string | yes | Last name. |
| `middlename` | string | no | Middle name. |
| `prefix` | string | no | Name prefix. |
| `suffix` | string | no | Name suffix. |
| `company` | string | no | Company name. |
| `street` | array of string | yes | Street lines, one per element. Minimum 1 item. |
| `city` | string | yes | City name. |
| `postcode` | string | yes | Postal code. |
| `country_id` | string | yes | ISO 3166-1 alpha-2 code (e.g. `US`, `GB`, `FR`). |
| `region_id` | integer | no | Numeric region id. Required for some countries (e.g. US states). |
| `region` | string | no | Region name (free-form). Used when `region_id` is not available. |
| `telephone` | string | yes | Phone number. |
| `fax` | string | no | Fax number. |
| `vat_id` | string | no | VAT ID. |
| `default_billing` | boolean | no | Set as customer's default billing address. |
| `default_shipping` | boolean | no | Set as customer's default shipping address. |

### `customer.address.update`

PATCH-style update of a customer address. Wraps `AddressRepositoryInterface::save()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | yes | Numeric address id. |
| `customer_id` | integer | no | Customer id (if changing the address's owner — rare). |
| `firstname`, `lastname`, `middlename`, `prefix`, `suffix` | string | no | Name fields. |
| `company` | string | no | Company name. |
| `street` | array of string | no | Street lines. Minimum 1 item if provided. |
| `city` | string | no | City name. |
| `postcode` | string | no | Postal code. |
| `country_id` | string | no | ISO 3166-1 alpha-2 code. |
| `region_id` | integer | no | Numeric region id. |
| `region` | string | no | Region name (free-form). |
| `telephone` | string | no | Phone number. |
| `fax` | string | no | Fax number. |
| `vat_id` | string | no | VAT ID. |
| `default_billing` | boolean | no | Set/unset as customer's default billing address. |
| `default_shipping` | boolean | no | Set/unset as customer's default shipping address. |

### `customer.address.delete`

Delete a customer address. Wraps `AddressRepositoryInterface::delete()`.

If the address was the default billing/shipping address, Magento clears the pointer on the customer automatically.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | yes | Numeric address id. |

## Groups

### `customer.group.list`

List customer groups. Resolver set: identity, tax. Wraps `GroupRepositoryInterface::getList()`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `filters` | object | no | Built-in keys: `code` (exact / `*glob*` / array → IN), `tax_class_id` (scalar or array → IN). |
| `sort_by` | string | no | Sortable: `id`, `code`, `tax_class_id`. Default `id`. |
| `sort_dir` | string | no | `asc` or `desc`. Default `asc`. |
| `page` | integer | no | Page number (min 1). |
| `page_size` | integer | no | Rows per page (min 1, max 100, default 25). |
| `fields` | array of string | no | Whitelist resolver keys. |
| `exclude` | array of string | no | Drop resolver keys. |

### `customer.group.get`

Single customer group by id. Resolver set: identity, tax. Wraps `GroupRepositoryInterface::getById()`.

Group `0` is the reserved "NOT LOGGED IN" group — accepted as a valid lookup.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | yes | Numeric group id (`0` for NOT LOGGED IN). |
| `fields` | array of string | no | Whitelist. |
| `exclude` | array of string | no | Drop. |

## Account management

### `customer.account.confirmation_status`

Check whether a customer account is confirmed, awaiting confirmation, or whether confirmation is disabled at store level. Wraps `AccountManagementInterface::getConfirmationStatus()`.

Returns one of `ACCOUNT_CONFIRMED`, `ACCOUNT_CONFIRMATION_REQUIRED`, or `ACCOUNT_CONFIRMATION_NOT_REQUIRED`.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | one-of | Numeric customer id. |
| `email` | string | one-of | Customer email. |
| `website_id` | integer | no | Scope for email lookup. |

### `customer.account.reset_password`

Send a password-reset email to the customer at `email`. The actual password change happens when the customer clicks the link in the email — same flow as the storefront "Forgot your password?" link. Wraps `AccountManagementInterface::initiatePasswordReset()`.

**Write tool.** Requires confirmation.

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `email` | string | yes | Customer email address. |
| `website_id` | integer | no | Required when `customer/account_share/scope` is per-website (Magento default) and the same email lives on multiple sites. Omit when scope is global. |

### `customer.account.resend_confirmation`

Re-send the account-confirmation email for an unconfirmed customer. Wraps `AccountManagementInterface::resendConfirmation()`.

Raises `InvalidTransitionException` if the account is already confirmed — the error bubbles through as a tool error.

**Write tool.** Does NOT require confirmation (write-classified but the operator is not prompted).

**Arguments**

| Name | Type | Required | Notes |
|---|---|---|---|
| `email` | string | yes | Unconfirmed customer email. |
| `website_id` | integer | no | Scope for email lookup. Omit when account share is global. |

## Extending

Read responses are not hard-coded — they're assembled by ordered field resolvers, and `list` filters are translated by registered `FilterTranslatorInterface`s.

To add a custom field (e.g. a loyalty-program tier) to every `customer.customer.get` response, register a `Magebit\McpCustomerTools\Api\CustomerFieldResolverInterface` in DI under the `CustomerGet` tool's `fieldResolvers` argument. To expose a new filter on `customer.customer.list`, register a `Magebit\McpCustomerTools\Api\CustomerFilterTranslatorInterface` under the `CustomerSearchCriteriaBuilder`'s `filterTranslators` array. The same hooks exist for addresses (`Magebit\McpCustomerTools\Api\AddressFieldResolverInterface` / `Magebit\McpCustomerTools\Api\AddressFilterTranslatorInterface`) and groups (`Magebit\McpCustomerTools\Api\GroupFieldResolverInterface` / `Magebit\McpCustomerTools\Api\GroupFilterTranslatorInterface`).

Filter translators are consulted in DI registration order; the first to claim a key (via `supports()`) shadows the built-in handler. See the sub-module's `docs/EXTENDING.md` for the full contract.
