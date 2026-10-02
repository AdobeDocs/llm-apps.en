---
title: Test your LLM App as a Claude connector
description: Create a Claude connector from your Adobe LLM Apps MCP server URL and test it in a conversation.
---

# Test Your LLM App as a [!DNL Claude] Connector {#test-in-claude}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

After deployment, your LLM App exposes an MCP server URL. Add this URL to [!DNL Claude] as a custom connector, then test the generated actions and widgets.

This is the final verification step after building, customizing, or extending an app.

This guide assumes the app's actions are public. If the app has end-user authentication enabled, [!DNL Claude] asks you to sign in with the app's identity provider before you can use the connector, and no tools are listed until you do. See [Authenticate end users with your own identity provider](/help/guides/authentication.md).

## Plan requirements

Custom connectors using remote MCP are available on [!DNL Claude], [!DNL Claude] Desktop, and Cowork for Free, Pro, Max, Team, and Enterprise plans. Free plan accounts are limited to one custom connector. For Team and Enterprise organizations, an Owner or Primary Owner must enable connectors before other members can use them.

## Copy the MCP server URL

In [!DNL LLM Apps]:

1. Open the App Detail page.
2. Find **[!UICONTROL Test the app]**.
3. Under **[!UICONTROL Staging environment]**, select **[!UICONTROL Copy URL]**.

## Add the custom connector

1. Open [claude.ai/new?modal=add-custom-connector](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors). This opens the **[!UICONTROL Add custom connector]** dialog directly.
2. Enter:
   - **[!UICONTROL Name]** — the connector name.
   - **[!UICONTROL Remote MCP server URL]** — the MCP server URL you copied.
3. Select **[!UICONTROL Add]**.

   ![Claude — Add custom connector dialog](/help/assets/guide-test-claude/claude-add-custom-connector.png)

>[!NOTE]
>
>Only use connectors from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won't change.

## Allow the generated tools

Each generated action is listed under **[!UICONTROL Tool permissions]** on the connector page. By default, new tools are set to **[!UICONTROL Needs approval]**, which prompts you to approve every call during testing.

Set each tool — or the whole **[!UICONTROL Interactive tools]** group — to **[!UICONTROL Always allow]** so testing is not interrupted by approval prompts.

![Claude — set tool permissions to Always allow](/help/assets/guide-test-claude/claude-tool-permissions.png)

## Test the connector

1. Start a new chat.
2. Select **+** in the message box (or type `/`), hover **[!UICONTROL Connectors]**, and turn on the connector you added for this conversation.

   ![Claude — enable the connector for the conversation](/help/assets/guide-test-claude/claude-enable-connector-chat.png)

3. Ask a question that matches one of the generated actions. For example: *Show me some coffee.*

Verify that:

- [!DNL Claude] invokes the expected action.
- The widget displays the expected sample data.
- The text response matches the widget.
- Widget controls work as expected.

## What's next

- [Customize the generated widgets](/help/guides/widgets.md).
- [Create an action from scratch](/help/guides/create-action.md).
