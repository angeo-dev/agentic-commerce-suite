# Angeo Agentic Commerce Suite for Magento 2

[![Packagist Version](https://img.shields.io/packagist/v/angeo/agentic-commerce-suite)](https://packagist.org/packages/angeo/agentic-commerce-suite)
[![Downloads](https://img.shields.io/packagist/dt/angeo/agentic-commerce-suite)](https://packagist.org/packages/angeo/agentic-commerce-suite)
[![Magento](https://img.shields.io/badge/Magento-2.4.6%20%E2%80%93%202.4.9-f26322)](composer.json)
[![Hyvä](https://img.shields.io/badge/Hyv%C3%A4-compatible-0a7)](https://angeo.dev/modules/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**One `composer require` to make your store ready for AI agents.**

This is a Composer *metapackage*. It has no code of its own. It installs the
Angeo modules that work together, at versions tested together.

## What you get

| Layer | Module | What it does |
|---|---|---|
| Base | `angeo/module-ai-bots` | One list of AI crawlers and agents; checks IP lists and Web Bot Auth signatures |
| Discover | `angeo/module-llms-txt` | `llms.txt`, `llms-full.txt` (llms.txt spec v2) |
| Discover | `angeo/module-robots-txt-aeo` | AI-bot rules in `robots.txt`, Content-Usage signals, bot IP check |
| Understand | `angeo/module-rich-data` | Product, Offer, Breadcrumb, ItemList, return policy JSON-LD |
| Understand | `angeo/module-openai-product-feed` + `-api` | Product feed for ChatGPT shopping |
| Understand | `angeo/module-ai-description-updater` | AI-written product descriptions (needs your own OpenAI key) |
| Act | `angeo/module-ucp` + `angeo/module-ucp-catalog` | `/.well-known/ucp` profile and UCP catalog (Google AI Mode, Gemini) |
| Act | `angeo/module-ucp-checkout` | UCP checkout with live shipping rates, orders and webhooks; the buyer pays on your own checkout |
| Act | `angeo/module-ucp-checkout-mcp` | The same UCP checkout as MCP tools |
| Act | `angeo/module-mcp-server` | MCP server for Claude, ChatGPT, Gemini and custom agents |
| Act | `angeo/module-mcp-checkout` | Guest cart and pay-by-link checkout over MCP |
| Act | `angeo/module-webmcp` | WebMCP tools in the shopper's browser (Chrome) |
| Act | `angeo/module-mcp-reorder` | Signed-in customers reorder into their own cart over MCP |
| Check | `angeo/module-aeo-audit` | `bin/magento angeo:aeo:audit` — score your store |
| Check | `angeo/module-aeo-brand-visibility` | How AI assistants mention your brand (needs your own AI provider keys) |
| Measure | `angeo/module-agent-activity` | Which AI agents come, what they do, and which orders they bring |

## Install

```bash
composer require angeo/agentic-commerce-suite
bin/magento setup:upgrade
bin/magento cache:flush
bin/magento angeo:bots:refresh
```

Then check the result:

```bash
bin/magento angeo:aeo:audit
```

All settings live under **Stores → Configuration → Angeo**.

## Optional: AI assistant in the admin

`angeo/module-ai-assist` is not part of the suite. It adds an "Ask the AI
assistant" panel to the audit, brand visibility and agent activity pages. It
explains the charts and suggests fixes, but it never changes your store. It
calls Anthropic, OpenAI or Gemini with your own key, so install it only if you
want that:

```bash
composer require angeo/module-ai-assist
bin/magento setup:upgrade
```

## Want only some modules?

Install the modules you need one by one. For example:

```bash
composer require angeo/module-llms-txt angeo/module-rich-data
```

## Requirements

* Magento Open Source, Mage-OS or Adobe Commerce 2.4.6 – 2.4.9
* PHP 8.2 – 8.5 (some modules still support 8.1; the suite as a whole needs 8.2)
* Luma or Hyvä

## Upgrading from 1.x to 2.0

2.0 brings `angeo/module-llms-txt` 5.x, a security release with breaking
changes: generated files move from `pub/media` to `var/` and are served only
through the module, and B2B or restricted catalogs are no longer published by
default. Read [Upgrading to 5.0.0](https://github.com/angeo-dev/module-llms-txt#upgrading-to-500)
first. 2.0 also adds `angeo/module-ai-bots`.

## Versioning

The suite has its own version. A new suite version is released when a module
gets a new major version, or when we add or remove a module.
Minor and patch updates of modules come in automatically through `^` ranges.

## License

MIT. Made by [angeo.dev](https://angeo.dev).
