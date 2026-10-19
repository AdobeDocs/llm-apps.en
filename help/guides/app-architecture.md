---
title: How an app is wired together
description: Learn how action metadata, handler code, and widgets work together when you build and run an LLM app.
---

# How an app is wired together {#app-architecture}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta. 
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

An **LLM App** exposes actions through the **Model Context Protocol (MCP)**. A supported LLM platform discovers the actions, invokes a handler when needed, and can display an interactive widget with the result. Actions can also return text without a widget.

**In this guide:** Learn how action metadata, handler code, and separately hosted widgets work together. Use this model when you customize a handler or widget and deploy the app.

## Infrastructure and action creation

During [infrastructure setup](/help/guides/create-app.md), **Adobe managed infrastructure** is the recommended option for the fastest trial setup. Select **[!UICONTROL Let us handle it]** to use this option. Adobe creates and hosts the repositories; code access is available on request.

For your own infrastructure, start with two empty repositories: one for handlers and one for Edge Delivery Services (EDS) widgets. The platform initializes them with the appropriate boilerplates. Compatible existing projects are an optional alternative, not a prerequisite.

Infrastructure setup does not generate actions. Afterward, select **[!UICONTROL Build actions automatically]** and **[!UICONTROL Build my actions]** on the app page, or create actions yourself. See [Create actions](/help/guides/creating-actions.md).

## What you configure and deploy

| Surface | What it contains | How it is used |
|---|---|---|
| **Action metadata in LLM Apps** | Code identifier, description, input parameters, annotations, visibility, and widget configuration | Deployment writes the metadata into `actions.json` in the handler build. |
| **Handler repository** | Server-side functions under `actions/`, supporting data, and tests | Webpack bundles the handlers and metadata into the MCP server deployed to Adobe I/O Runtime. |
| **EDS repository** | Widget blocks, styles, page content, and SDK scripts | The host loads the widget from its configured HTTPS URLs. EDS content remains separately hosted; the platform does not bundle it into the handler deployment. |

The action's immutable **code identifier**, not its display name, identifies the action in MCP calls and links it to handler code. For example, `search_products` can resolve to `actions/search_products/index.js`; generated code uses the hyphenated folder `actions/search-products/index.js`, which the runtime also recognizes.

An EDS block typically lives under `blocks/search-products/`. The page URL is a separate setting and does not have to match the action identifier. Automatically generated widgets use a page such as `/eds-widgets/search-products-demo`. Use the actual **[!UICONTROL Script URL]** and **[!UICONTROL Widget URL]** configured for your action.

>[!NOTE]
>
>When metadata defines an action but no matching handler exists, the runtime registers a default handler with empty text and an empty data object. An action's presence in the action list does not confirm that its business logic is implemented.

## What happens when an action runs

1. The LLM platform discovers actions through MCP `tools/list`, including their names, descriptions, and input schemas. Discovery does not have to happen for every user message.
2. When an action is needed, the platform sends a `tools/call` request using its code identifier and arguments.
3. The server validates the supported input-schema rules and invokes the matching handler on Adobe I/O Runtime.
4. The handler returns `content` and, when needed, `structuredContent`. `content` provides a model-readable response; `structuredContent` provides an object the widget can render. Both fields are part of the action result. Do not include secrets in either field.
5. For an EDS widget, the host loads the widget resource. Its `scripts/aem-embed.js` entry point fetches the configured EDS page's `.plain.html` content and loads the scripts, styles, and blocks.
6. The SDK calls the block's `decorate(block, bridge)` function. The block reads `await bridge.toolResult` and renders the result's `structuredContent`.

The [`@adobe/llmapps-sdk`](https://www.npmjs.com/package/@adobe/llmapps-sdk) bridge uses the MCP Apps protocol to connect a widget to its host. Widget rendering and interactive capabilities depend on the supported LLM platform; an MCP connection alone does not guarantee widget support.

## Summary

Action metadata defines the capability, the handler implements its server-side behavior, and the separately hosted widget displays its result. Keep the metadata, handler, and widget contracts aligned when you change the app.

Generated handlers use representative data, not a production integration. Before going live, [customize the handler](/help/guides/customize-handler.md), [customize the widget](/help/guides/widgets.md), and [deploy and test](/help/guides/deploy-your-app.md) the complete experience.
