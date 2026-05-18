---
title: Core Concepts
description: Understand the building blocks of Adobe LLM Apps — apps, actions, widgets, and the deployment model.
---

# Core Concepts

This page explains the building blocks of LLM Apps. Understanding these concepts helps you navigate the guides and make informed design decisions.

## Apps

An **app** is the top-level container for your brand's AI experience. It maps one-to-one to a project in Adobe Developer Console and groups together all the actions, widgets, and deployment configuration for a single use case.

When you create an app, the platform:

1. Creates a Developer Console project with an Adobe I/O Runtime namespace.
2. Links the GitHub repository you select to the project.
3. Gives you a dedicated deployment pipeline and MCP server URL.

An app can contain multiple actions, but it always deploys as a single unit — one MCP server bundle on Adobe I/O Runtime.

## Actions

An **action** is a single capability your app exposes. When a user asks an LLM platform (such as ChatGPT or Claude) a question related to your brand, the LLM platform selects the right action, passes the user's parameters to it, and returns the result.

For example, an e-commerce brand's app might have actions like:

- **search-products** — search the product catalog by keyword
- **get-product-details** — return detailed information for a specific product
- **find-where-to-buy** — locate a retailer near the user

Every action has two halves:

| Half | Where it lives | What it contains |
|------|---------------|-----------------|
| **Metadata** | LLM Apps UI | Name, description, input schema, widget settings, CSP |
| **Handler** | GitHub repository | A JavaScript function at `actions/<name>/index.js` |

You define the metadata in the UI and write the handler in code. At deploy time, the pipeline merges both into a single MCP server. You never hand-edit metadata in your repository, and you never register a tool in code.

### Handler return shape

Every handler returns an object with up to three keys:

- **`content`** (required) — an array of text parts sent to the LLM. This is what the LLM platform reads to formulate its response.
- **`structuredContent`** — a plain object sent to the widget. It has zero token cost and is consumed by the EDS block to render a rich UI.
- **`_meta`** — additional metadata such as `openai/widgetDescription`, which tells the LLM platform how to present the widget.

## Widgets (EDS)

A **widget** is the visual response an action renders inside the LLM platform — a product carousel, a store locator map, a detail card. Widgets are HTML pages hosted on an **Edge Delivery Services (EDS)** site and loaded by the LLM platform.

The data flow:

1. The LLM platform invokes your action handler on Adobe I/O Runtime.
2. The handler returns `content` (for the LLM) and `structuredContent` (for the widget).
3. The LLM platform loads the widget, which runs `aem-embed.js` from your EDS site.
4. `aem-embed.js` fetches the EDS page, loads the matching block, and passes `structuredContent` to the block's `decorate` function via a bridge object.
5. The block renders the visual UI.

Widgets live in a **separate repository** from the handler code. This keeps the widget front-end (HTML/CSS/JS served by EDS) decoupled from the server-side handler logic (Node.js deployed to I/O Runtime).

For EDS widget setup — including EDS project setup, the block contract, and the bridge API — see [Guide: Set Up the Widget (EDS)](/help/guides/widgets.md).

## Runtime and deployment

Your handler code runs on **Adobe I/O Runtime**, Adobe's serverless platform. You never build or deploy manually. When you click **Deploy** in the LLM Apps UI, the pipeline:

1. Fetches the latest action metadata from the API and writes `actions.json`.
1. Clones your linked GitHub repository.
1. Runs `npm install` and webpack to produce a single `dist/index.js` bundle.
1. Deploys the bundle to your app's I/O Runtime namespace.

The deployed MCP server automatically handles MCP protocol communication, action discovery and registration, request routing to the correct handler, and widget resolution.

Your day-to-day workflow:

| Step | What you do |
|------|------------|
| Write or edit handler | `actions/<name>/index.js` |
| Push code | `git push` |
| Deploy | App Detail page → **Deploy** |
| Test | LLM platform or MCP Inspector |

## Next steps

- [Guide: Create an App](/help/guides/create-app.md)
- [Guide: Create an Action](/help/guides/create-action.md)
- [Guide: Write the Action Handler](/help/guides/write-action-handler.md)
