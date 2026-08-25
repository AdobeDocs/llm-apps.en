---
title: Test your LLM App as a ChatGPT plugin
description: Create a ChatGPT plugin from your Adobe LLM Apps MCP server URL and test it in a conversation.
---

# Test Your LLM App as a [!DNL ChatGPT] Plugin {#test-in-chatgpt}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

After deployment, your LLM App exposes an MCP server URL. Add this URL to [!DNL ChatGPT] as a plugin, then test the generated actions and widgets.

This is the final verification step after building, customizing, or extending an app.

## Plan requirements

Developer mode is available on the web for Pro, Plus, Business, Enterprise, and Education accounts. Workspace administrators can restrict access.

## Enable developer mode

In [!DNL ChatGPT]:

1. Open **[!UICONTROL Settings] → [!UICONTROL Security and login]**.
2. Turn on **[!UICONTROL Developer mode]**.

The plus button on the Plugins page creates MCP-backed plugins only after developer mode is enabled. See [ChatGPT Developer mode](https://developers.openai.com/api/docs/guides/developer-mode).

## Copy the MCP server URL

In [!DNL LLM Apps]:

1. Open the App Detail page.
2. Find **[!UICONTROL Test the app]**.
3. Under **[!UICONTROL Staging environment]**, select **[!UICONTROL Copy URL]**.

## Create the plugin

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins).
2. On the **[!UICONTROL Plugins]** tab, select **+** beside the search field.

    ![ChatGPT — Plugins page](/help/assets/guide-onboarding-agent/chatgpt-plugins-page.png)

3. In **[!UICONTROL New Plugin]**, enter:
   - **[!UICONTROL Name]** — the plugin name.
   - **[!UICONTROL Description]** — optional.
   - **[!UICONTROL Connection]** — select **[!UICONTROL Server URL]** and paste the MCP server URL.
   - **[!UICONTROL Authentication]** — select **[!UICONTROL No Auth]**.

   >[!NOTE]
   >
   >**[!UICONTROL No Auth]** applies while every action on the app is public. If you have turned on end-user authentication, select **[!UICONTROL OAuth]** when every action is set to **[!UICONTROL Required]**, and **[!UICONTROL Mixed]** for any other combination — see [Authenticate end users with your own identity provider](/help/guides/authentication.md).

4. Select **[!UICONTROL I understand and want to continue]**.
5. Select **[!UICONTROL Create]**.

    ![ChatGPT — create a plugin with the MCP server URL](/help/assets/guide-onboarding-agent/chatgpt-new-plugin.png)

6. In the confirmation dialog, select **[!UICONTROL Connect]**.

    ![ChatGPT — connect the new plugin](/help/assets/guide-onboarding-agent/chatgpt-plugin-connect.png)

## Test the plugin

1. Start a new chat.
2. From the Plus menu, choose **[!UICONTROL Developer mode]** and select the plugin.
3. Ask a question that matches one of the generated actions. For example: *Show me some coffee.*

![ChatGPT — generated LLM App plugin response](/help/assets/guide-onboarding-agent/chatgpt-generated-app.png)

Verify that:

- [!DNL ChatGPT] invokes the expected action.
- The widget displays the expected sample data.
- The text response matches the widget.
- Widget controls work as expected.

## What's next

- [Customize the generated widgets](/help/guides/widgets.md).
- [Create an action from scratch](/help/guides/create-action.md).
