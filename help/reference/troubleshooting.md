---
title: Troubleshooting for Adobe LLM Apps
description: Solutions for common issues when building, deploying, and testing Adobe LLM Apps.
---

# Troubleshooting {#troubleshooting}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta. 
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

This provides troubleshooting information when working with [!DNL Adobe LLM Apps].

## Common issues

| Symptom | Possible cause | What to try |
|---------|----------------|-------------|
| App does not appear in the LLM platform | Your LLM platform subscription does not support custom MCP apps, or developer mode is not enabled | Verify your plan supports custom MCP apps. Enable developer mode in **Settings → Apps → Advanced settings** |
| "Failed to connect" error in the LLM platform | The MCP server URL is incorrect or the deployment failed | Double-check the URL from the App Detail page. Check the deployment history for failures |
| Action is not invoked | The LLM platform could not match the user's question to your action | Use `@YourApp` to explicitly invoke it. Improve the action description to help the model match intent |
| Widget does not render | EDS widget URLs or CSP domains are misconfigured | Verify the Script URL and Widget embed URL in the Create Action dialog. Check that CSP resource and connect domains include your EDS origin |
| Empty or error response | The handler has a bug or is missing | Test locally with `npm start` first. See [Local development](/help/reference/development.md#local-development) |
| Widget loads but shows no data | The `structuredContent` shape does not match what the block expects | Log `bridge.toolResult` in your block's `decorate` function and compare with the handler output |
| Deployment fails at "Clone and build" | `npm install` or webpack build error in your repository | Run `npm install && npm run build` locally to reproduce the error |
| Deployment fails at "Gather credentials" | Repository not linked or Developer Console project misconfigured | Verify the repository is linked on the App Detail settings page |
| CORS error when loading widget | EDS site is missing `access-control-allow-origin` headers | Configure CORS headers via `admin.hlx.page` |
| HTTP Headers Editor returns `404 Error updating config: config not found` when saving CORS headers | The site config is missing a `headers` section | See [Initialize the EDS site config headers section](#initialize-the-eds-site-config-headers-section) below |
| Widget renders in preview but not in the LLM platform | The block falls back to sample data in preview mode but fails with live data | Test with real `structuredContent` by using the MCP Inspector or curl |

## Initialize the EDS site config headers section

If the HTTP Headers Editor returns `404 Error updating config: config not found`, the site config is missing a `headers` section. Fix it manually:

1. Go to [tools.aem.live/tools/headers-edit/index.html](https://tools.aem.live/tools/headers-edit/index.html), enter your org and site, and click **[!UICONTROL Fetch]**.
2. Open browser DevTools (Network tab) and copy the value of the `x-auth-token` header from the Fetch request.
3. Retrieve the current site config:

   ```bash
   curl -H "x-auth-token: $TOKEN" \
     https://admin.hlx.page/config/<your-github-org>/sites/<your-eds-repo>.json > config.json
   ```

4. Open `config.json` and add `"headers": {}` to the JSON object.
5. POST the updated config back:

   ```bash
   curl -X POST \
     -H "x-auth-token: $TOKEN" \
     -H "Content-Type: application/json" \
     -d @config.json \
     "https://admin.hlx.page/config/<your-github-org>/sites/<your-eds-repo>.json"
   ```

6. Reload the Headers Editor and save the `Access-Control-Allow-Origin` header normally.

