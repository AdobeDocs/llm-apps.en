---
title: Test your LLM App as a Claude connector
description: Create a Claude connector from your Adobe LLM Apps MCP server URL and test it in a conversation.
---

# Test your LLM App as a [!DNL Claude] connector {#test-in-claude}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

After deployment, your LLM App exposes an MCP server URL. Add this URL to [!DNL Claude] as a custom connector, then test the generated actions and widgets.

**In this guide:** Learn how to add your deployed app as a [!DNL Claude] connector, choose its sign-in behavior, and test its actions and widgets in a conversation.

For an app with public and protected actions, [!DNL Claude] supports deferred sign-in until it calls a protected action. An app whose actions all require authentication needs sign-in before use. See [Authenticate end users with your own identity provider](/help/guides/authentication.md).

## Plan requirements

Custom connectors using remote MCP are available for Free, Pro, Max, Ultra, Team, and Enterprise plans. Free accounts support one custom connector. On Team and Enterprise, an authorized owner adds the connector for the organization before members connect to it. Enterprise custom roles may also grant that permission.

**Global entrypoints** require **Pro, Max, Ultra, Team, or Enterprise** with the [new Claude experience](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude); not available on Free.

See [Claude's current custom connector instructions](https://claude.com/docs/connectors/custom/add-unlisted) for plan and organization controls. The remote MCP endpoint must be reachable from Claude's infrastructure, not just from your local browser.

## Copy the MCP server URL

In [!DNL LLM Apps]:

1. Open the App Detail page.
2. Find **[!UICONTROL Test the app]**.
3. Under **[!UICONTROL Stage environment]**, select **[!UICONTROL Copy URL]**.

## Add the custom connector

1. Open [Customize > Connectors](https://claude.ai/customize/connectors). For an organization-wide connector, an authorized owner instead opens [Organization settings > Connectors](https://claude.ai/admin-settings/connectors).
2. Select **[!UICONTROL Add custom connector]**, or **[!UICONTROL Add]** > **[!UICONTROL Custom]** > **[!UICONTROL Web]** for the organization flow.
3. Enter the connector name if requested and paste the full HTTPS MCP server URL.
4. If the dialog has multiple steps, select **[!UICONTROL Continue]** and review the detected authentication settings:
   - **[!UICONTROL No sign-in]** for a public app with authentication disabled.
   - **[!UICONTROL Sign in when needed]** for an app with public and protected actions.
   - **[!UICONTROL Sign in now]** to request sign-in before connector use.
5. For OAuth, choose a client identity method supported by your identity provider. If you use a pre-registered client, enter its details only in the connector's OAuth settings, not in the URL or action metadata.
6. Select **[!UICONTROL Add]**. For an organization connector, each member then selects **[!UICONTROL Connect]** from their own connector list.

Some accounts show a single-screen dialog with **[!UICONTROL Advanced settings]**, while others show a multi-step flow. Use the [current platform instructions](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings) if your layout differs.

>[!NOTE]
>
>Use only connectors from developers you trust. Anthropic does not control which tools developers make available or guarantee that those tools work as intended or remain unchanged.

## Allow the generated tools

[!DNL Claude] lists each generated action under **[!UICONTROL Tool permissions]** on the connector page. New tools default to **[!UICONTROL Needs approval]**, prompting you to approve every call during testing.

Keep approval prompts enabled for actions that change data or perform sensitive operations. Use **[!UICONTROL Always allow]** only for specific trusted, low-risk actions when appropriate for your test.

## Test the connector

1. Start a new chat.
2. Select **+** in the message box (or type `/`), hover **[!UICONTROL Connectors]**, and turn on the connector you added for this conversation.
3. Ask a question that matches one of the generated actions. For example: *Show me some coffee.*

Verify that:

- [!DNL Claude] invokes the expected action.
- The widget displays the expected sample data.
- The text response matches the widget.
- Widget controls work as expected.

For mixed authentication, first call a public action without signing in. Then call a protected action, complete the sign-in prompt, and confirm that the same request succeeds afterward. Test missing permissions and invalid input as well.

If you configured a **Global** entrypoint in **[!UICONTROL ChatGPT Extensions]**, also test direct opening from **[!UICONTROL Artifacts]** after connecting the app. Claude recognizes the same `openai/` metadata for Global entrypoints only. See [entrypoint configuration and testing](/help/guides/chatgpt-extensions.md#test-global-thread).

After changing the app, redeploy and repeat the affected tests. If you need to change a connector's saved authentication settings, [!DNL Claude] may require you to remove and add the connector again.

## What's next

- [Customize the generated widgets](/help/guides/widgets.md).
- [Create an action from scratch](/help/guides/create-action.md).
