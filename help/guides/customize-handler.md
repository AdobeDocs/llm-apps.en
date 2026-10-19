---
title: Customize a generated action handler
description: Understand the Adobe LLM Apps handler contract, replace generated sample data, and keep handler output aligned with its widget.
---

# Customize a generated handler {#customize-generated-handler}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

The platform creates a working handler for every generated action. The handler initially returns sample data so you can test the complete experience.

Use this guide to understand the handler contract and replace the sample data with your APIs or data sources.

**In this guide:** You'll find the generated handler and replace its sample data with calls to your systems. You'll keep its response compatible with the widget, then test and deploy your changes.

## Find the generated handler

Open the handler repository connected during [infrastructure setup](/help/guides/create-app.md). If you use Adobe managed infrastructure, request code access before continuing.

```text
actions/
└── <action-slug>/
    ├── index.js
    └── data.json
```

The matching tests are stored separately:

```text
test/
└── actions/
    └── <action-slug>.test.js
```

Use the generated pull request to locate the exact files. The folder slug uses hyphens: an action with code identifier `search_products` is generated under `actions/search-products/`. The runtime recognizes this hyphenated form as well as a folder matching the identifier exactly.

Edit the generated `index.js` and any associated sample data. Do not change runtime files such as `entry.js`.

## Handler contract

Each handler exports one asynchronous function:

```javascript
module.exports = async (args, extra) => {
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

For an action with an input schema, the function receives an `args` object and an optional runtime context, `extra`, and returns a result object. Use `extra` for runtime helpers such as `getVariable(extra, 'PRODUCT_API_ORIGIN')`; app variables are not automatically exposed through `process.env`. See [Configure app variables and secrets](/help/guides/app-variables.md).

### Input: `args`

`args` contains the parameters defined for the action in [!DNL LLM Apps].

For an action with `category` and `query` parameters:

```javascript
module.exports = async ({ category = '', query = '' } = {}, extra) => {
  // Validate business rules before using the arguments.
};
```

With action metadata, the runtime converts the declared input schema into validation for supported rules, including required fields, primitive types, enums, and array items. This is not full JSON Schema validation: constraints such as string lengths, numeric ranges, and nested object properties must also be checked in the handler.

Local discovery without schema metadata is not equivalent to deployment: action arguments are not passed through in the normal `(args, extra)` form. Use direct handler tests or representative local `actions.json` metadata for meaningful argument testing. See [Local handler development and testing](/help/reference/development.md).

### Output: `content`

Always return `content`. It is an array of content parts read by the LLM platform and by hosts that do not display widgets.

```javascript
content: [
  {
    type: 'text',
    text: 'Found 3 products matching your search.'
  }
]
```

Keep this response concise. Do not include credentials, internal errors, or data the user is not authorized to see.

### Output: `structuredContent`

Return `structuredContent` when the action has a widget. It must be a plain object, not a bare array.

```javascript
structuredContent: {
  arguments: { query: 'coffee' },
  records: [
    {
      id: 'P-100',
      name: 'Frescopa House Blend',
      price: '$14.99'
    }
  ]
}
```

`structuredContent` is part of the MCP action result delivered to the host. Do not assume that it is hidden from the model or user. Return only authorized data required by the experience, never credentials or private server configuration.

For a text-only action, `structuredContent` can be omitted.

## The handler–widget contract

The handler and widget share one contract: the shape of `structuredContent`.

| Handler output | Purpose |
|---|---|
| `content` | Model-readable response and text-only fallback |
| `structuredContent` | Data delivered to the host and read by the widget through `bridge.toolResult` |

The widget reads the handler result from the LLM Apps SDK bridge:

```javascript
export default async function decorate(block, bridge) {
  if (!bridge?.isConnected || bridge.hostContext?.preview === true) {
    // Render the block's local preview data instead.
    return;
  }
  const result = await bridge.toolResult;
  const records = result?.structuredContent?.records ?? [];

  // Render records.
}
```

Current generated handlers use an object containing `arguments` and `records`. Check your generated files before editing: existing apps can have a different shape. Changing a field name or type can break the widget. Update the handler, widget, and tests together.

## Replace sample data

Generated handlers load representative records from `data.json`. Replace that data lookup with a server-side call to your system. This example uses a public HTTPS catalog API and reads its non-sensitive origin from an app variable; adapt the response validation to your API.

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  if (!normalizedQuery || normalizedQuery.length > 200) {
    return {
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { arguments: {}, records: [] },
      isError: true
    };
  }

  const knownArguments = { query };
  try {
    const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
    if (!apiOrigin) {
      throw new Error('Missing configuration');
    }
    const origin = new URL(apiOrigin);
    if (origin.protocol !== 'https:' || origin.username || origin.password) {
      throw new Error('Invalid API origin');
    }
    const url = new URL('/v1/products', origin);
    url.searchParams.set('query', normalizedQuery);

    const response = await fetch(url, {
      signal: AbortSignal.timeout(8000)
    });
    if (!response.ok) {
      throw new Error('Request failed');
    }
    const payload = await response.json();
    if (!payload || !Array.isArray(payload.products)
        || !payload.products.every((product) =>
          product
          && typeof product.id === 'string'
          && typeof product.name === 'string'
          && typeof product.price === 'string')) {
      throw new Error('Unexpected response');
    }

    const records = payload.products.map(({ id, name, price }) => ({
      id,
      name,
      price
    }));

    return {
      content: [
        { type: 'text', text: `Found ${records.length} matching products.` }
      ],
      structuredContent: { arguments: knownArguments, records }
    };
  } catch {
    return {
      content: [{ type: 'text', text: 'Product search is unavailable. Try again later.' }],
      structuredContent: { arguments: knownArguments, records: [] },
      isError: true
    };
  }
};
```

Keep protected network access in the handler. Never put API credentials in widget JavaScript or source control. For requests made on behalf of a signed-in user, see [Authenticate end users](/help/guides/authentication.md).

For non-sensitive settings your handler needs, such as a service URL, see [Configure app variables and secrets](/help/guides/app-variables.md). Variables are configured per environment and take effect on the next deployment. The current UI supports adding variables only; do not use them to store API credentials.

## Handle expected states

Preserve a predictable output shape for every result.

### Results found

```javascript
{
  content: [{ type: 'text', text: 'Found 3 products.' }],
  structuredContent: { arguments: { query: 'coffee' }, records: [...] }
}
```

### No results

```javascript
{
  content: [{ type: 'text', text: 'No matching products were found.' }],
  structuredContent: { arguments: { query: 'coffee' }, records: [] }
}
```

The widget can now render an empty state without guessing whether `records` exists.

For service failures, return a safe error result with `isError: true`, as in the example. Check `result.isError` in the widget so a failed request is not presented as a successful empty search. Do not expose stack traces, credentials, internal hosts, or upstream response bodies.

## Test the contract

Update the generated tests whenever the handler changes. Cover:

- Valid and invalid arguments.
- Results and no-results states.
- API failures and timeouts.
- Malformed API responses.
- `content` is always present.
- `structuredContent` is a plain object.
- The shape expected by the widget.

Run the repository's configured test suite:

```bash
npm test
```

If a generated test imports `node:test` rather than Jest, run it with `node --test test/actions/<action-slug>.test.js` and verify its import path resolves from `test/actions/`. Use the test runner appropriate to the file; the boilerplate's `npm test` command runs Jest.

For local MCP testing, see [Local handler development and testing](/help/reference/development.md).

## Deploy the change

1. Commit and push the handler changes.
2. If the data shape changed, update and push the widget.
3. [Deploy the app](/help/guides/deploy-your-app.md) to Stage.
4. Test in a supported LLM platform. See [Test in ChatGPT](/help/guides/test-in-chatgpt.md) or [Test in Claude](/help/guides/test-in-claude.md).
5. After Stage succeeds, deploy to Production.

Next, see [Customize a generated widget](/help/guides/widgets.md).
