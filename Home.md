# Magento 2 MCP Module

This wiki covers the [Model Context Protocol](https://modelcontextprotocol.io/specification/2025-06-18) server for Magento 2 — what it ships, how to install and configure it, how to connect AI clients, and how to extend it with your own tools.

For protocol-level detail and installation snippets, see the [project README](https://github.com/magebitcom/magento2-mcp-module#readme). The wiki goes deeper on individual tool surfaces and operational topics.

## Getting started

- [Quick Setup](https://magebit.com/magento-mcp) — interactive, step-by-step wizard. Pick your AI client and copy/paste your way through install + connect. The fastest path if you just want it working.
- [[Setup]] — the long-form setup reference. Walks through every admin setting, the OAuth and bearer-token flows, and the trade-offs between them. Read this once you've got something connected, or if you need the detail.

## Tool catalogs

- [[System Tools|System-Tools]] — the 19 `system.*` tools shipped by the base module (identity, stores, configuration read/write, cache, indexer, scheduled jobs, logs, notifications).
- [[Catalog Tools|Catalog-Tools]] — the 14 `catalog.*` tools shipped by the `magento2-mcp-catalog-tools` sub-module (products and categories — read, search, create, update, delete — plus legacy stock levels and product images).
- [[Inventory Tools|Inventory-Tools]] — the 22 `inventory.*` tools shipped by the `magento2-mcp-inventory-tools` sub-module (Multi-Source Inventory: warehouses, stocks, per-source quantities, salable quantity, bulk stock moves). **Use this instead of the catalog stock tool if your store has more than one warehouse.**
- [[CMS Tools|CMS-Tools]] — the 10 `cms.*` tools shipped by the `magento2-mcp-cms-tools` sub-module (CMS pages and blocks — read, search, create, update, delete).
- [[Customer Tools|Customer-Tools]] — the 15 `customer.*` tools shipped by the `magento2-mcp-customer-tools` sub-module (customers, addresses, groups, and account management).
- [[Marketing Tools|Marketing-Tools]] — the 13 `marketing.*` tools shipped by the `magento2-mcp-marketing-tools` sub-module (catalog price rules, cart price rules, coupons).
- [[Order Tools|Order-Tools]] — the 19 `sales.*` tools shipped by the `magento2-mcp-order-tools` sub-module (orders, line items, invoices, shipments, credit memos, comments, payments).
- [[Tax Tools|Tax-Tools]] — the 18 `tax.*` and `directory.currency.*` tools shipped by the `magento2-mcp-tax-tools` sub-module (tax rates, rules, classes, and currency exchange rates).
- [[Report Tools|Report-Tools]] — the 25 `reports.*` tools shipped by the `magento2-mcp-report-tools` sub-module (cart, marketing, review, sales, customer, product, dashboard, and statistics refresh).
- [[Google Analytics Tools|Google-Analytics-Tools]] — the 7 `google_analytics.*` tools shipped by the `magento2-mcp-google-analytics-tools` sub-module (GA4 property discovery, Core / Realtime / Funnel reports — read-only, OAuth-connected).
- [[Hyvä Commerce Tools|Hyva-Commerce-Tools]] — the 128 `hyva_*` tools of `magento2-mcp-hyva-commerce-tools` for Hyvä CMS, Menu Builder, Media, Form Builder, email templates, Store Credit and Linked Products. Needs Hyvä Commerce.
- [[Database Tools|DB-Tools]] — the single `db.query` tool shipped by the `magento2-mcp-db-tools` sub-module (guarded read-only SQL). **Read the warning on that page before installing** — it grants bulk database read access and ships disabled for that reason.
