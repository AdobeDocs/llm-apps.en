---
title: Test in ChatGPT
description: Learn how to add your deployed Adobe LLM App to ChatGPT and test it in a real conversation.
---

# Test in [!DNL ChatGPT]

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta. 
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

>[!NOTE]
>
>This guide uses [!DNL ChatGPT] as an example. The general steps — registering an MCP server URL and testing in a conversation — apply to other LLM platforms as well, though the setup flow and UI will vary.

After a successful deployment with [!DNL Adobe LLM Apps], your app is running on [!DNL Adobe I/O Runtime] and exposes an MCP server URL. This guide shows you how to add it to [!DNL ChatGPT] and test it in a real conversation.

## Plan requirements

Adding custom developer apps to [!DNL ChatGPT] is governed by OpenAI's subscription tiers — this is not an [!DNL LLM Apps] limitation, but rather how OpenAI currently manages access to custom MCP apps.

| [!DNL ChatGPT] Plan | Custom MCP apps |
|--------------|-----------------|
| Free | Not available |
| Go | Not available |
| Plus | Not available |
| Pro | Available |
| Business | Available |
| Enterprise / Edu | Available |

>[!NOTE]
>
>If you are on a Free, Go, or Plus plan, you **will not be able to add your deployed app** to [!DNL ChatGPT]. Upgrade to **Pro** or ask your organization's admin to enable it on a **Business** or **Enterprise** workspace.

## Enable developer mode

To add a custom MCP app, you must have **developer mode** enabled in your [!DNL ChatGPT] account. Follow
the steps below to verify and enable it.

### Open Settings

Click your profile avatar in the bottom-left corner, then click **[!UICONTROL Settings]**.

![ChatGPT — Settings menu](/help/assets/guide-test-chatgpt/chatgpt-settings-menu.png)

### Navigate to Apps

In the Settings dialog, select **[!UICONTROL Apps]** in the left sidebar. Click **[!UICONTROL Advanced settings]** at the bottom.

![ChatGPT — Apps settings](/help/assets/guide-test-chatgpt/chatgpt-apps-settings.png)

### Turn on Developer mode

Make sure the **[!UICONTROL Developer mode]** toggle is on (blue). This allows you to register custom, unverified MCP server URLs.

>[!NOTE]
>
>Developer mode is labeled *Elevated Risk* because it permits apps that have not been reviewed by OpenAI. [!DNL ChatGPT] automatically disables Memory for conversations that use developer mode apps.

![ChatGPT — Developer mode enabled](/help/assets/guide-test-chatgpt/chatgpt-developer-mode.png)

## Add your app to [!DNL ChatGPT]

### Copy the MCP server URL

Go to the **App Detail** page in [!DNL LLM Apps] and locate the **[!UICONTROL Test the app]** section. Copy either the **Staging** or **Production** URL — it looks like:

```
https://<namespace>.adobeioruntime.net/api/v1/web/llm-apps/mcp
```

### Open the Apps page

In [!DNL ChatGPT], go to **[!UICONTROL Settings] → [!UICONTROL Apps]**.

![ChatGPT — Apps page](/help/assets/guide-test-chatgpt/chatgpt-apps-page.png)

### Create a new app

Click **[!UICONTROL Create app]** in the Advanced settings row.

![ChatGPT — Create app dialog](/help/assets/guide-test-chatgpt/chatgpt-create-app.png)

Fill in the following:

| Field | Value |
|-------|-------|
| **Icon** | Optional — upload a 128x128 PNG (max 10 KB) |
| **Name** | A display name for your app (for example, *My Brand App*) |
| **Description** | A short description of what the app does |
| **MCP Server URL** | Paste the URL from [!DNL LLM Apps] |
| **[!UICONTROL Authentication]** | Select *No Auth* |

Check **I understand and want to continue** checkbox — this acknowledges that the MCP server
has not been reviewed by OpenAI — and click **Create**.

### Verify the app is enabled

After creation, your app appears under **[!UICONTROL Enabled apps]** with a **[!UICONTROL DEV]** badge, confirming it is active.

>[!NOTE]
>
>Your app also appears under **Drafts** — these are private apps you have created in developer mode that are only visible to your account.

Your app is now ready to use in [!DNL ChatGPT] conversations.

![ChatGPT — app enabled](/help/assets/guide-test-chatgpt/chatgpt-app-enabled.png)

## Test in a conversation

Once the app is enabled, start a new conversation in [!DNL ChatGPT]. Before asking a question, attach your app using one of two methods.

### Option 1 — Select from the menu

Click the **+** button in the chat input, then **More** to expand the full list of available tools. Select your app from the list to attach it to the current conversation.

![ChatGPT — select app from menu](/help/assets/guide-test-chatgpt/chatgpt-select-app.png)

### Option 2 — Use @mention

Type **@** in the chat input and select your app from the dropdown. This attaches the app inline and you can continue typing your question in the same message.

>[!NOTE]
>
>Using **@mention** a second time on the same app will deselect it and remove it from the conversation.

![ChatGPT — @mention the app](/help/assets/guide-test-chatgpt/chatgpt-mention-app.png)

Once selected, the app is attached inline and you can type your question in the same message:

![ChatGPT — app attached via @mention](/help/assets/guide-test-chatgpt/chatgpt-mention.png)

### See the result

Once the app is attached, type a question aligned to one of your configured actions — for example, *"Show me your products."* [!DNL ChatGPT] matches it to the relevant action, extracts the input parameters, calls your handler on [!DNL Adobe I/O Runtime], and renders the result:

![ChatGPT — action result](/help/assets/guide-test-chatgpt/chatgpt-response.png)

The response includes:

- **The EDS widget** — a rich UI component with images, ratings, and action buttons.
- **The text response** — below the widget, [!DNL ChatGPT] uses the `content` returned by your handler
to formulate a natural language summary of the results.
- **Status indicator** — the *Invoked status text* you configured in the Create Action dialog.

## What's next

- **Add more actions** — define additional actions in the UI, write their handlers, and redeploy.
- **Deploy to Production** — if you tested on Stage, deploy to Production for the live experience.
- **Share with your team** — use **Copy URL** on the App Detail page to share the MCP server URL with teammates.

