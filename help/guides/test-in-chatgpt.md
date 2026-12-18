---
title: Test your LLM App as a ChatGPT plugin
description: Create a ChatGPT plugin from your Adobe LLM Apps MCP server URL and test it in a conversation.
---

# Test your LLM App as a [!DNL ChatGPT] plugin {#test-in-chatgpt}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

After deployment, your LLM App exposes an MCP server URL. Add this URL to [!DNL ChatGPT] as a plugin, then test the generated actions and widgets.

**In this guide:** Learn how to connect your deployed app to [!DNL ChatGPT] and test its actions and widgets in a conversation. Refresh the connection after changing the app.

## Plan requirements

Use an account and workspace that permit adding custom MCP servers. Availability and administrator controls vary by account and workspace. See OpenAI's current [Connect and test your plugin](https://developers.openai.com/plugins/deploy/connect-chatgpt) documentation.

## Check access to custom MCP servers

Open [ChatGPT Plugins](https://chatgpt.com/plugins) and check that your account allows adding a custom MCP server. If your account requires developer mode, enable that mode using your account's controls. If the custom MCP server option is missing or blocked, ask your workspace administrator.

## Copy the MCP server URL

In [!DNL LLM Apps]:

1. Open the App Detail page.
2. Find **[!UICONTROL Test the app]**.
3. Under **[!UICONTROL Stage environment]**, select **[!UICONTROL Copy URL]**.

## Create the plugin

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins).
2. Select **[!UICONTROL Add]**, then **[!UICONTROL Add custom MCP server]**.
3. Configure the connection:
   - **[!UICONTROL Name]** — the plugin name.
   - **[!UICONTROL Description]** — optional.
   - Choose the public server connection method and enter your app's full HTTPS MCP server URL.
   - Choose the authentication method that matches your app. For a public app with authentication disabled, use **[!UICONTROL No Auth]** where offered.

   >[!NOTE]
   >
   >If you have turned on end-user authentication, select **[!UICONTROL OAuth]** when every action is set to **[!UICONTROL Required]**, or **[!UICONTROL Mixed]** for a combination of public and protected actions, where those choices are offered. See [Authenticate end users with your own identity provider](/help/guides/authentication.md).

4. Select **[!UICONTROL I understand and want to continue]**.
5. Select **[!UICONTROL Create as a plugin]**.
6. Review the discovered tools and metadata, then install or connect the resulting plugin. Complete sign-in if your app requires it.

OpenAI owns the setup UI, and its layout may vary by account. Follow the current [connection instructions](https://developers.openai.com/plugins/deploy/connect-chatgpt) if the displayed labels differ.

## Test the plugin

1. Start a new chat.
2. Type `@` in the prompt box and select the installed plugin.
3. Ask a question that matches one of the generated actions. For example: *Show me some coffee.*

![Illustrative ChatGPT response — a Frescopa action returns product cards in the conversation](/help/assets/guide-onboarding-agent/chatgpt-generated-app.png)

Verify that:

- [!DNL ChatGPT] invokes the expected action.
- The widget displays the expected sample data.
- The text response matches the widget.
- Widget controls work as expected.

Also test invalid input, empty results, unrelated prompts that do not call for the app, and actions that change data. Review each confirmation and authentication prompt rather than approving all requests in advance.

### Test optional extensions

If you configured [ChatGPT extensions](/help/guides/chatgpt-extensions.md), try each selected entrypoint, display setting, and composer search, and compare the result with the expected behavior in that guide. If multiple entrypoints use the same widget, test every selected way of opening it, including without a file for Global or Thread. Connecting the app or invoking an action in a conversation does not verify these features. Check [client requirements](/help/guides/chatgpt-extensions.md#before-you-begin) first: file entrypoints require desktop, and OpenAI's extension web support excludes classic ChatGPT.

## Refresh after app changes

After changing action descriptions, inputs, authentication, or widget configuration:

1. Deploy the updated app to the same environment.
2. Open its connection on [ChatGPT Plugins](https://chatgpt.com/plugins) and select **[!UICONTROL Refresh]**.
3. Verify that the advertised actions changed.
4. Start a new conversation and repeat the affected tests.

## What's next

- [Customize the generated widgets](/help/guides/widgets.md).
- [Create an action from scratch](/help/guides/create-action.md).
