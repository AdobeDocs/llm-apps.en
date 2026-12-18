---
title: Bring your own Edge Delivery Services project
description: Connect an existing Adobe Edge Delivery Services project to an Adobe LLM Apps action.
hidefromtoc: true
---

# Bring your own EDS project {#bring-your-own-eds}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

Use this guide to connect a compatible existing Edge Delivery Services (EDS) project or to add a widget to an action you created yourself. An existing project is optional. If you use your own repositories, the default path starts with two empty repositories that the platform initializes when you [create the app](/help/guides/create-app.md#your-own-repositories).

If the platform created your widget automatically, follow [Customize a generated widget](/help/guides/widgets.md) instead. The generated project already includes the SDK files, block, content, and action configuration described here.

**In this guide:** Learn how to prepare your EDS project, install the SDK, and build and publish a widget. Then connect the widget to an action and test it in your deployed app.

## Before you begin

You need:

- An AEM boilerplate-compatible EDS repository with a configured content source, whose code reaches the site through [AEM Code Sync](https://github.com/apps/aem-code-sync) (GitHub) or through [!DNL Cloud Manager] with [Bring your own Git](https://www.aem.live/developer/byo-git) (other git providers).
- Permission to add dependencies and create blocks in that repository.
- Permission to configure response headers for the EDS site.
- An action in [!DNL LLM Apps] with a handler that returns `structuredContent`.
- For an app with your own repositories, [permission to change the app](/help/guides/permissions.md#own-repositories). If the app shows **[!UICONTROL Read only]**, see [Read-only apps](/help/guides/permissions.md#read-only).

When you link an existing repository, the platform checks for `scripts/aem.js`, `blocks/`, `styles/styles.css`, and `head.html`. The embed also imports `scripts/scripts.js` and calls its exported `decorateMain` function to prepare blocks. Keep the EDS block-loading contract intact. The required files alone do not confirm that a heavily customized project renders correctly.

## Install the LLM Apps SDK {#install-the-llm-apps-sdk}

From the EDS project root:

```bash
npm install @adobe/llmapps-sdk
```

The package's postinstall hook copies the widget entry point, bridge implementation, and supporting Adobe libraries into the project:

```text
scripts/
├── aem-embed.js
├── llmapps-sdk.js
├── alloy-base.min.js
└── alloy-standalone.min.js
```

The action's Script URL points to `scripts/aem-embed.js`, not `scripts/llmapps-sdk.js`. Verify that installation copied the SDK files, then commit and push them with the project. The hook overwrites the copied files when you install or update the SDK; do not customize the copied SDK files.

## Create the widget block

Create a block for the action:

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

Export the standard EDS `decorate` function with the connected bridge as its second argument:

```javascript
const PREVIEW_RESULT = {
  records: [{ id: 'P-100', name: 'Frescopa House Blend' }]
};

export default async function decorate(block, bridge) {
  if (bridge?.isConnected) {
    bridge.applyHostStyles();
  }

  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  const result = live ? await bridge.toolResult : null;
  const data = live ? result?.structuredContent : PREVIEW_RESULT;
  const records = Array.isArray(data?.records) ? data.records : [];

  if (result?.isError) {
    const message = document.createElement('p');
    message.textContent = 'Product search is unavailable. Try again later.';
    block.replaceChildren(message);
    bridge.autoResize(block);
    return;
  }

  const list = document.createElement('ul');
  records.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = String(product?.name ?? 'Product');
    list.append(item);
  });

  if (records.length === 0) {
    const item = document.createElement('li');
    item.textContent = 'No matching products were found.';
    list.append(item);
  }
  block.replaceChildren(list);

  if (bridge?.isConnected) {
    bridge.autoResize(block);
  }
}
```

Use DOM APIs that encode text values. Do not concatenate external data into HTML.

The example expects `structuredContent.records`. Match the property names and record fields returned by your handler. Check `bridge.isConnected`, not just whether a bridge exists: `toolResult` never resolves in standalone mode. In the LLM Apps preview, use the block's sample data when `bridge.hostContext.preview` indicates preview mode.

## Author and publish the widget page

Create one EDS page for the widget and add the block to that page. Publish the page.

The page URL becomes the action's Widget URL. For example, the default generated configuration uses the EDS preview origin:

```text
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

An EDS live origin such as `https://main--<repo>--<owner>.aem.live` also works when the page and assets are published there. Use the actual site origin; configured EDS sites can have site and organization names that differ from the GitHub repository and owner.

Verify that appending `.plain.html` to the Widget URL returns the page fragment, and that the page contains the `search-products` block. The page path does not need to match the action identifier, but a consistent convention makes the project easier to maintain.

## Configure CORS

The widget loads the EDS page, scripts, styles, blocks, and media across origins. Configure the header for the EDS site:

```json
{
  "/**": [
    {
      "key": "access-control-allow-origin",
      "value": "<allowed-host-origin>"
    }
  ]
}
```

Use the actual widget sandbox origin required by the supported LLM platform, not merely the chat website's origin. Verify CORS on the `.plain.html` response and on imported JavaScript, styles, fonts, and media.

The platform's automatic EDS setup configures `access-control-allow-origin: *` for public widget delivery and can replace a narrower existing value. Use that policy only for intentionally public resources without credentialed cross-origin requests and when your security requirements allow it. If you manage a restricted existing site, review its policy before connecting it; do not expose private site content to make a widget work.

For EDS configuration details, see the [Configuration Service](https://aem.live/docs/config-service-setup).

## Configure the action

In [!DNL LLM Apps], open the action and select **[!UICONTROL LLM Widget details]**. Under **[!UICONTROL Widget information]**, set **[!UICONTROL Widget type]** to **[!UICONTROL Edge Delivery Services block]**, then expand **[!UICONTROL Template URLs]**.

Enter:

- **[!UICONTROL Script URL]**

  ```text
  https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js
  ```

- **[!UICONTROL Widget URL]**

  ```text
  https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
  ```

Replace the examples with the same working site origin and page you verified above. Configure CSP domains and browser permissions using least privilege. The EDS origin must be allowed for both connections, such as the page-fragment fetch, and resources, such as block scripts and styles. Add other origins only when required by the widget.

Select **[!UICONTROL Save changes]**, then redeploy to the environment you are testing. Saved widget configuration does not update the running MCP server until deployment.

For field definitions, see [Action and widget fields](/help/reference/reference-docs.md).

## Test the integration

1. Preview the EDS page directly and verify its sample-data fallback.
2. Test the handler locally and compare its `structuredContent` with the shape expected by the block.
3. Deploy the handler and action metadata to Stage. EDS code and content publication is a separate step.
4. Invoke the action from a supported LLM platform. See [Test in ChatGPT](/help/guides/test-in-chatgpt.md) or [Test in Claude](/help/guides/test-in-claude.md).
5. Verify loading, success, empty, and error states.

If the page works directly but not in the LLM platform, check CORS, CSP, HTTPS URLs, and the `structuredContent` shape. See [Troubleshooting](/help/reference/troubleshooting.md).
