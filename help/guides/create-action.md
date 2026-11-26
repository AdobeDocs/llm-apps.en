---
title: Create an action from scratch
description: Define an action in Adobe LLM Apps, then build its handler and EDS widget with an AI coding assistant or by hand, test it, and deploy it.
---

# Create an action from scratch {#create-action-from-scratch}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

>[!NOTE]
>
>This guide assumes basic familiarity with Adobe Edge Delivery Services (EDS). If you are new to EDS, first read the [EDS developer tutorial](https://www.aem.live/developer/tutorial) and [Exploring blocks](https://www.aem.live/docs/exploring-blocks) to learn the essentials — blocks, the `decorate` function, and the EDS project structure — before connecting a widget.

Add a capability that the platform did not create. Define the action in [!DNL LLM Apps], then build its handler and, if the action shows a visual result, its widget.

**In this guide:** Learn how to build a new action with an AI coding assistant, which writes and checks the handler and widget for you. The later sections explain each part in detail, for review or for building the action by hand.

For your first app, start with [Infrastructure setup](/help/guides/create-app.md), then [Create actions](/help/guides/creating-actions.md). The Create actions guide explains automatic generation from a website and manual creation.

## Before you begin

You need:

- An existing LLM App.
- Local clones of the app's handler repository and, if the action displays a widget, its EDS repository, with dependencies installed. If your app uses [!DNL LLM Apps] managed infrastructure, request code access first. See [Use [!DNL LLM Apps] managed infrastructure](/help/guides/create-app.md#adobe-managed-infrastructure).
- A clear API or data source for production results.
- Optional: an AI coding assistant that supports agent skills, such as [!DNL Claude Code], [!DNL GitHub Copilot], [!DNL Cursor], or [!DNL Codex].

## How an action fits together

An action has up to four parts, each in a different place:

| Part | Where it lives | What it does |
|---|---|---|
| Action metadata | [!DNL LLM Apps] UI | Name, code identifier, description, input parameters, and widget settings. The LLM platform uses the description to decide when to call the action. |
| Handler | Handler repository, `actions/<code-identifier>/index.js` | Runs when the LLM platform calls the action. Returns text in `content` and data for the widget in `structuredContent`. |
| Widget block | EDS repository, `blocks/<code-identifier>/` | Renders the handler's `structuredContent` inside the LLM platform. |
| Widget page | Your EDS content, published | A page that contains the block. Its URL is the action's **[!UICONTROL Widget URL]**. |

When a user's prompt matches the action, the LLM platform calls the handler. It then loads the widget page and passes the handler result to the block. A text-only action needs only the metadata and the handler.

## Build the action with an AI coding assistant {#build-with-ai}

Each handler repository includes an agent skill, `llm-apps-action-author`, in `.claude/skills/`. An agent skill is a set of instructions and scripts that an AI coding assistant loads for a matching task. Given the action's code identifier and input parameters, the skill directs the assistant to:

- Write the handler, its tests, and an example input.
- Write the EDS widget block so that it reads exactly the data the handler returns.
- Run the checks: tests, lint, and a contract check between the handler and the block.
- Tell you the remaining steps in [!DNL LLM Apps] and your EDS content, with the URLs filled in.

To build an action with an assistant:

1. Create the action in [!DNL LLM Apps] as described in [Create the action metadata](#create-the-action-metadata). Note its **[!UICONTROL Code identifier]** and input parameters. If you are not sure how to describe the action, ask the assistant for help with the description before you save.
1. Clone the handler repository and the EDS repository into the same parent folder:

   ```text
   my-app/        ← handler repository
   my-app-eds/    ← EDS repository
   ```

   The skill finds an EDS repository named like the handler repository with an `-eds` suffix. Otherwise, include the EDS repository path in your prompt.

1. Open the handler repository in your AI coding assistant. If the assistant does not load skills from `.claude/skills/` automatically, start your prompt with "Read `.claude/skills/llm-apps-action-author/SKILL.md` and follow it."
1. Enter a prompt that names the code identifier, the input parameters, whether the action has a widget, and what it should do. See the examples below.
1. Review the changes and the summary. Then complete the steps the assistant lists: push both repositories, [publish the widget page](#publish-the-widget-page), set the widget URLs, and [deploy and test](#deploy-and-test).

### Example prompts

Action with a widget that calls an API:

```text
I created the action search-products in LLM Apps. Its parameters are category
(string, optional) and query (string, optional). Implement the handler: call the
product API whose origin is in the PRODUCT_API_ORIGIN app variable and return the
matching products. Create its EDS widget block in ../my-app-eds that shows the
products as cards.
```

Placeholder action, to try the end-to-end flow first:

```text
I created the action savings-calculator with no parameters. Write a placeholder
handler and a static EDS widget block for it.
```

Text-only action:

```text
Implement the text-only action order-status. It takes order_id (string, required)
and returns the order status as text. It has no widget.
```

Action that does not exist yet:

```text
I want an action that compares two products side by side. Walk me through creating
it in LLM Apps, help me write its description, then implement it.
```

Change to an existing action:

```text
I added the parameter max_results (integer, optional) to search-products in
LLM Apps. Update the handler, tests, and widget block.
```

>[!IMPORTANT]
>
>Review generated code before you merge it, as you would review any contribution. The assistant creates a working, tested starting point; production behavior, such as error handling for your API and the final widget design, is your responsibility.

The rest of this guide explains each step in detail. Use it to review the assistant's work, or to build the action by hand.

## Plan the action

Design each action around one clear user task. Before opening the UI, define:

- **Intent** — what the user is trying to accomplish.
- **Description** — when to select the action.
- **Inputs** — the minimum information required from the user.
- **Result** — the text and structured data returned by the handler.
- **Behavior** — whether the action reads data, changes data, or calls external systems.
- **Widget** — whether the result needs a visual interface.

For example, use this plan for a **Search Products** action:

```text
Intent: Find products matching a category or search phrase
Inputs:
  category: optional string
  query: optional string
Result:
  content: text summary
  structuredContent: products and total count
Behavior: read-only, idempotent, open-world
Widget: product cards
```

Keep related but different tasks separate. Use separate actions for product search and product purchase because the tasks have different inputs, risks, and confirmation requirements.

## Create the action metadata {#create-the-action-metadata}

Open the app and select **[!UICONTROL Actions]**, then select **[!UICONTROL Create Action]**.

The **[!UICONTROL Create new action]** dialog has four tabs: **[!UICONTROL Action details]**, **[!UICONTROL LLM Widget details]**, **[!UICONTROL Application Insights]**, and **[!UICONTROL ChatGPT Extensions]**. The dialog opens on **[!UICONTROL Action details]**. The saved-action editor uses the same tabs.

The optional **[!UICONTROL ChatGPT Extensions]** settings let people open the app directly, use a custom file viewer, or find resources in the composer on supported clients. Configure these after the corresponding action and widget behavior is ready. See [Configure ChatGPT extensions](/help/guides/chatgpt-extensions.md).

### Enter the action information and input parameters

![Create new action — Action details with the action name, code identifier, description, and two input parameters](/help/assets/guide-create-action/action-basic-info.png)

Under **[!UICONTROL Action information]**, enter:

- **[!UICONTROL Action name]** — a short task name, such as *Search Products*.
- **[!UICONTROL Description]** — explain when to use the action and what it returns.

The dialog derives a **[!UICONTROL Code identifier]** from the name, such as `search-products`. The identifier is fixed after creation and must be unique within the app. Use the exact identifier for the handler folder.

A useful description is specific:

```text
Search the product catalog by category or keyword. Returns matching
products with their names, prices, categories, and image URLs.
```

Avoid vague descriptions such as *Gets product information*. The LLM platform uses the description to choose between actions.

Under **[!UICONTROL Input parameters]**, select **[!UICONTROL Add parameter]** once for each value the handler accepts. For each parameter, enter:

- **[!UICONTROL Parameter name]** — the key the handler receives.
- **[!UICONTROL Type]** — String, Number, Integer, Boolean, Object, or File.
- **[!UICONTROL Required]** — whether the action requires the value.
- **[!UICONTROL Description]** — how to extract the value.

For **Search Products**:

```text
category
  Type: String
  Required: No
  Description: Product category used to narrow the catalog.

query
  Type: String
  Required: No
  Description: Product name or search phrase.
```

Use stable parameter names. Changing a name also requires changing the handler and its tests.

### Configure the LLM settings

Expand **[!UICONTROL LLM settings]**. The section is collapsed by default.

![Create new action — LLM settings with annotations, OpenAI metadata status texts, and visibility](/help/assets/guide-create-action/action-llm-settings.png)

Under **[!UICONTROL Annotations]**, select only the hints that are true for the action:

- **[!UICONTROL Destructive hint]** — the action can delete or permanently change data.
- **[!UICONTROL Idempotent (same args = no extra effect)]** — repeating the same request has the same effect.
- **[!UICONTROL Open world hint]** — the action communicates with external systems.
- **[!UICONTROL Read only hint]** — the action does not change data.

For example, product search is normally read-only, idempotent, and open-world.

Under **[!UICONTROL OpenAI metadata]**, enter short messages shown while the action runs and after it completes, up to 64 characters each:

```text
Invoking status text: Searching products...
Invoked status text: Products found
```

Under **[!UICONTROL Visibility]**:

- **[!UICONTROL Expose to AI model]** lets the model select the action.
- **[!UICONTROL Show as widget in app surface]** displays the configured widget.

Visibility does not choose the widget type. For a text-only action, select **[!UICONTROL No interactive UI]** under **[!UICONTROL LLM Widget details]** > **[!UICONTROL Widget type]**.

### Configure Application Insights {#configure-analytics}

Open **[!UICONTROL Application Insights]**. **[!UICONTROL Collect user intent]** is selected by default: the LLM platform creates a short, anonymized summary of what the user was trying to accomplish when the action ran.

If you set up your own [!DNL Adobe Analytics] or [!DNL Customer Journey Analytics], the user intent is sent there too. See [Set up Adobe Analytics and Customer Journey Analytics](/help/guides/analytics-setup.md).

Review the instructions below the checkbox, which guide the summary. Limit them to non-sensitive, anonymized intent and describe your data collection in your privacy policy. The instructions accept up to 2,000 characters. Clear **[!UICONTROL Collect user intent]** to collect no summary.

![Create new action — Application Insights with Collect user intent and the default instructions](/help/assets/guide-create-action/action-analytics-user-intent.png)

For complete field definitions, see [Action and widget fields](/help/reference/reference-docs.md).

## Configure the widget

Open **[!UICONTROL LLM Widget details]**. For a text-only action, select **[!UICONTROL No interactive UI]** under **[!UICONTROL Widget type]** and skip the remaining widget settings.

![Create new action — LLM Widget details with Edge Delivery Services block selected and example template URLs](/help/assets/guide-create-action/widget-metadata.png)

Under **[!UICONTROL Widget information]**, configure:

- **[!UICONTROL Widget type]** — select **[!UICONTROL Edge Delivery Services block]** for an interactive widget.
- **[!UICONTROL Widget domain]** — the widget's sandbox origin. The UI identifies it as required for app submission and unique per app; it is not the same as the EDS page URL.
- **[!UICONTROL Widget description]** — what the model says after the widget renders, up to 512 characters.

The widget description differs from the action description:

- **Action description** helps the model decide when to invoke the action.
- **Widget description** maps to `_meta["openai/widgetDescription"]` and summarizes what the rendered component shows, reducing repeated narration.

[!DNL LLM Apps] applies the widget description as component metadata. Do not return the description from the handler.

Expand **[!UICONTROL Template URLs]** and enter:

- **[!UICONTROL Script URL]** — the EDS widget entry point.
- **[!UICONTROL Widget URL]** — the published EDS page for this action.

Typical URLs are:

```text
Script URL:
https://main--<repo>--<owner>.aem.live/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.live/<widget-page>
```

Under **[!UICONTROL CSP Configuration]**, add only the origins the widget needs for assets and network requests. A widget that loads external resources may not render if its CSP is incomplete.

![Create new action — CSP Configuration with resource, connect, frame, redirect, and base URI domain lists](/help/assets/guide-create-action/widget-csp.png)

If the widget page does not exist yet, leave the template URLs empty for now. Complete them after you [publish the widget page](#publish-the-widget-page).

## Save the action

Select **[!UICONTROL Create new action]**. The action appears on the Actions page with a **Not deployed** badge.

Saving creates the metadata, but the action still needs a handler.

When you reopen the saved action, the editor shows the same tabs. To save later edits, select **[!UICONTROL Save changes]**.

## Implement the handler

Clone the linked handler repository and install its dependencies:

```bash
npm install
```

Create:

```text
actions/
└── search-products/
    └── index.js
```

The folder name must match the action's code identifier shown in the action editor.

For the complete result contract and handler–widget relationship, see [Customize a generated handler](/help/guides/customize-handler.md).

### Handler contract

Export one asynchronous function:

```javascript
module.exports = async (args) => {
  return {
    content: [
      { type: 'text', text: 'Response for the LLM platform.' }
    ],
    structuredContent: {
      // Data for the widget.
    }
  };
};
```

The handler receives the parameters defined in the UI.

### Return `content`

The LLM platform reads `content` as the text fallback:

```javascript
content: [
  { type: 'text', text: 'Found 3 matching products.' }
]
```

Always return useful `content`, even when the action has a widget.

### Return `structuredContent`

The widget consumes `structuredContent` as a plain object:

```javascript
structuredContent: {
  products: [
    { id: 'P-100', name: 'Product A', price: '$20' }
  ],
  total: 1
}
```

The shape must match what the EDS block reads from `bridge.toolResult`.

### Connect an API

Keep API calls in the server-side handler. This example calls a public product API. Configure the API's HTTPS origin in an [app variable](/help/guides/app-variables.md) named `PRODUCT_API_ORIGIN`. The example accepts the `query` and `category` parameters defined above, requires at least one parameter, and does not require credentials.

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '', category = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  const normalizedCategory = typeof category === 'string' ? category.trim() : '';
  if (typeof query !== 'string' || typeof category !== 'string'
      || (!normalizedQuery && !normalizedCategory)
      || normalizedQuery.length > 200 || normalizedCategory.length > 100) {
    return {
      isError: true,
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { products: [], total: 0 }
    };
  }

  const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
  if (!apiOrigin) {
    throw new Error('Product API configuration is unavailable.');
  }

  const origin = new URL(apiOrigin);
  if (origin.protocol !== 'https:') {
    throw new Error('Product API configuration must use HTTPS.');
  }

  const url = new URL('/v1/products', origin);
  if (normalizedQuery) {
    url.searchParams.set('query', normalizedQuery);
  }
  if (normalizedCategory) {
    url.searchParams.set('category', normalizedCategory);
  }

  const response = await fetch(url, {
    signal: AbortSignal.timeout(8000)
  });

  if (!response.ok) {
    throw new Error('Product service request failed.');
  }

  const payload = await response.json();
  if (!payload || !Array.isArray(payload.products)
      || !payload.products.every((product) =>
        product
        && typeof product.id === 'string'
        && typeof product.name === 'string'
        && typeof product.price === 'string')) {
    throw new Error('Product service returned an unexpected response.');
  }

  const products = payload.products.map((product) => ({
    id: product.id,
    name: product.name,
    price: product.price
  }));

  return {
    content: [
      { type: 'text', text: `Found ${products.length} matching products.` }
    ],
    structuredContent: {
      products,
      total: products.length
    }
  };
};
```

Do not put API credentials in source code, action metadata, widget JavaScript, logs, or user-facing errors. The **[!UICONTROL Variables & Secrets]** UI currently supports only non-sensitive variables, not secrets. Do not store an API token in a variable. If your upstream API requires credentials, arrange an approved server-side credential mechanism before connecting it.

For production code, validate the complete upstream response before mapping approved fields into `structuredContent`.

## Add handler tests

Create the matching test:

```text
test/
└── actions/
    └── search-products.test.js
```

Test at least:

- Valid input.
- Missing or invalid input.
- Empty results.
- API timeout or failure.
- Malformed API data.
- The `structuredContent` shape expected by the widget.

Run:

```bash
npm test
```

For project layout and local MCP testing, see [Local handler development and testing](/help/reference/development.md).

## Test the action locally

Run:

```bash
npm run dev:local
```

Without a local `actions.json`, the server discovers the handler with minimal metadata and no input-schema validation.

Use MCP Inspector or `curl` to:

1. List the registered actions.
2. Call the new action with representative arguments.
3. Verify `content` and `structuredContent`.
4. Test invalid and empty requests.

## Build the widget block {#build-the-widget-block}

Skip this section for a text-only action.

The widget is an Edge Delivery Services block in the EDS repository. Name the block folder after the action's code identifier:

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

The widget page loads the block by this name, so the names must match exactly.

The block exports the standard EDS `decorate` function. In the LLM platform, the widget script `aem-embed.js` passes a bridge as the second argument, and the block reads the handler result from `bridge.toolResult`:

```javascript
// Sample data with the same shape as the handler's structuredContent.
const PREVIEW_RESULT = {
  products: [{ id: 'P-100', name: 'Product A', price: '$20' }],
  total: 1
};

function render(block, data, isError) {
  const products = Array.isArray(data?.products) ? data.products : [];
  if (isError || products.length === 0) {
    const message = document.createElement('p');
    message.textContent = isError ? 'Product search is unavailable.' : 'No matching products were found.';
    block.replaceChildren(message);
    return;
  }
  const list = document.createElement('ul');
  products.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = `${product.name} – ${product.price}`;
    list.append(item);
  });
  block.replaceChildren(list);
}

export default async function decorate(block, bridge) {
  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  if (!live) {
    render(block, PREVIEW_RESULT, false);
    return;
  }
  const result = await bridge.toolResult;
  render(block, result?.structuredContent, result?.isError);
  bridge.autoResize(block);
}
```

Follow these rules:

- Read the same property names that the handler returns in `structuredContent`. Here the handler returns `products` and `total`.
- Keep `PREVIEW_RESULT` in the same shape as the handler's real result. The preview shows it when no LLM platform is connected.
- Check `bridge?.isConnected` before using the bridge. A direct EDS page view has no connected bridge, and `toolResult` never resolves without one.
- Show empty and error states, not a blank widget.
- Render external values with safe DOM APIs such as `textContent`. Do not concatenate external data into HTML.
- Scope the block's CSS to the block class, for example `.search-products`.

To preview the block with its sample data, start the local EDS server in the EDS repository:

```bash
npx -y @adobe/aem-cli up
```

Then open `http://localhost:3000/tools/widget-preview.html?block=search-products`. Generated EDS projects include this preview page, which does not need a content page.

For the full bridge API, such as host styles, follow-up messages, and calling another action, see [Customize a generated widget](/help/guides/widgets.md).

## Publish the widget page {#publish-the-widget-page}

Skip this section for a text-only action.

1. Commit and push the block to the EDS repository. Merging to the `main` branch publishes the block code.
1. In your EDS content source, create a page for the widget. Generated actions use the path `/eds-widgets/<code-identifier>-demo`, for example `/eds-widgets/search-products-demo`.
1. Add one table to the page. Its single header cell is the block name, which is the code identifier:

   | search-products |
   |---|
   |   |

1. Preview and publish the page.
1. Verify that appending `.plain.html` to the page URL returns the page and that it contains the `search-products` block.

Then open the action in [!DNL LLM Apps] and select **[!UICONTROL LLM Widget details]**. Under **[!UICONTROL Template URLs]**, enter:

```text
Script URL:
https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

Use the origin where your EDS site serves the page. The EDS site name can differ from the GitHub repository and owner names. Add that origin to the **[!UICONTROL CSP Configuration]** connect and resource domains, plus any other origins the widget loads from. Select **[!UICONTROL Save changes]**.

The saved widget settings take effect at the next deployment.

## Deploy and test {#deploy-and-test}

1. Commit and push the handler changes. For a widget action, confirm that the block is merged and the widget page is published.
2. [Deploy the app](/help/guides/deploy-your-app.md) to Stage.
3. Test the app in [ChatGPT](/help/guides/test-in-chatgpt.md) or [Claude](/help/guides/test-in-claude.md).
4. Verify action selection with prompts that match the action and unrelated prompts that do not call for it.
5. After Stage succeeds, deploy to Production.

If metadata exists without a matching handler, deployment registers the action with a default stub. Add the handler before making the action available to users.
