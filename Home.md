# Magento 2 MCP Module

This wiki covers the [Model Context Protocol](https://modelcontextprotocol.io/specification/2025-06-18) server for Magento 2 — what it ships, how to install and configure it, how to connect AI clients, and how to extend it with your own tools.

For protocol-level detail and installation snippets, see the [project README](https://github.com/magebitcom/magento2-mcp-module#readme). The wiki goes deeper on individual tool surfaces and operational topics.

## Getting started

- [[1.-Setup]] — install the module, review the settings, and connect your first AI client (bearer token or OAuth 2.1). Start here.

## Tool catalogs

- [[System Tools|System-Tools]] — the 13 `system.*` tools shipped by the base module (stores, configuration, cache, indexer, notifications).
- [[CMS Tools|CMS-Tools]] — the 10 `cms.*` tools shipped by the `magento2-mcp-cms-tools` sub-module (CMS pages and blocks — read, search, create, update, delete).
