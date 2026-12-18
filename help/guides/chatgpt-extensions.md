---
title: Configure ChatGPT extensions
description: Configure ChatGPT extensions, including Global entrypoints also supported in Claude, with requirements and troubleshooting.
---

# Configure ChatGPT extensions {#chatgpt-extensions}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

These settings use OpenAI extension metadata and are configured in **[!UICONTROL ChatGPT Extensions]**. **Global entrypoints also work in [!DNL Claude]** using the same `openai/` metadata; no separate configuration is needed. The **[!UICONTROL Initial display]** preference also applies to [!DNL Claude]. Thread and File entrypoints, supported display modes, composer mentions, and the additional ChatGPT widget features in this guide apply only to [!DNL ChatGPT].

Use **[!UICONTROL ChatGPT Extensions]** to let people open your app directly, keep it beside a conversation, view supported files, or find items while composing a message.

**In this guide:** Learn how to configure these optional features and what people can do with them. A product catalog is the example; enable only the features your app needs.

Red outlines in the screenshots highlight controls used in the steps. They are documentation annotations, not UI error indicators.

## Before you begin {#before-you-begin}

You need:

- An existing LLM App, permission to change it, and a working action for the task. If the app shows **[!UICONTROL Read only]**, see [Read-only apps](/help/guides/permissions.md#read-only).
- A published widget for direct opening or file viewing. Text-only actions can provide mention search, but not entrypoints.
- `@adobe/llm-apps-runtime` 1.3.0 and, for the widget features, `@adobe/llmapps-sdk` 0.2.1, or later supported versions. Ask your app maintainer to confirm both versions and update the served widget scripts if needed.
- A connected app and a compatible client. For [!DNL ChatGPT], check [platform support](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#platform-support).

>[!IMPORTANT]
>
>The settings do **not** build a file viewer or implement search. Have your maintainer prepare the required [action](/help/guides/customize-handler.md) and [widget](/help/guides/widgets.md) first.

## Open ChatGPT Extensions {#open-extensions}

1. Open your app and select **[!UICONTROL Actions]**.
1. Open the action you want to configure.
1. Select the **[!UICONTROL ChatGPT Extensions]** tab.

The tab is also available during action creation. This guide uses an existing, reviewed action.

Select **[!UICONTROL Save changes]** after editing. To publish the configuration, follow [Deploy your app](/help/guides/deploy-your-app.md), then [refresh the ChatGPT connection](/help/guides/test-in-chatgpt.md#refresh-after-app-changes) or follow the [Claude connector testing instructions](/help/guides/test-in-claude.md).

## Choose where people open your app {#configure-entrypoints}

An **entrypoint** is a place where people open your app without asking the model to invoke it.

>[!NOTE]
>
>You can select multiple entrypoints for the same widget. Entrypoints provide additional ways to open it; they do not replace normal chat invocation. When the action is available to the model, people can still ask for it in chat and receive its widget.

1. Under **[!UICONTROL Entrypoints]**, optionally enter a public HTTPS image URL in **[!UICONTROL Icon URL]**. The icon is shared by this action's entrypoints; use an image you are permitted to publish.
1. Under **[!UICONTROL Where users can open this app]**, select any combination of the following checkboxes for the same widget. Leave all unchecked if the action does not need direct opening.

   | Type | Result |
   |---|---|
   | **[!UICONTROL Global]** | Open the catalog directly from ChatGPT navigation or Claude Artifacts |
   | **[!UICONTROL Thread]** | Open the catalog as a tab beside a conversation |
   | **[!UICONTROL File]** | Open matching files in your custom viewer |

1. For Global or Thread, confirm that the action works without required inputs.
1. For File, complete the setup below.

For example, select both Global and Thread to open the same catalog widget from navigation or beside a conversation. You can also select File if the widget supports file viewing. When File is combined with Global or Thread, leave **[!UICONTROL Required]** unchecked for the `file` input: File launches still supply the file object, but Global and Thread launch with no inputs. The handler and widget must support both cases. A File-only action can require `file`.

![ChatGPT Extensions - Global and Thread selected for the Home action, with File unchecked and a shared optional Icon URL](/help/assets/guide-chatgpt-extensions/global-thread-entrypoints.png)

**Expected result:** Open the catalog directly for Global in [!DNL ChatGPT] or [!DNL Claude], or as a conversation-side tab for Thread in [!DNL ChatGPT].

### Open from navigation or a conversation {#test-global-thread}

The following user-supplied screenshots illustrate the **Home** dashboard rather than the catalog example. Navigation and menu placement can vary by client.

In **[!DNL ChatGPT]**, for **Global**, open the navigation menu and select your app's entrypoint. In this example, the entrypoint is **Home**.

![Full ChatGPT window with the navigation menu open and Home highlighted as the global entrypoint](/help/assets/guide-chatgpt-extensions/global-entrypoint-menu.png)

Confirm that the dashboard opens fullscreen, with the navigation rail still available.

![Full ChatGPT window showing the Home dashboard opened from the global entrypoint](/help/assets/guide-chatgpt-extensions/global-entrypoint-open.png)

For **Thread**, open the conversation menu, select **[!UICONTROL Plugins]**, and choose the entrypoint. Confirm that the widget opens beside the conversation without needing a new prompt.

![Full ChatGPT window with the sidebar, blurred conversation, and Home dashboard open beside it](/help/assets/guide-chatgpt-extensions/thread-entrypoint-open.png)

>[!IMPORTANT]
>
>[!DNL Claude] also supports **Global entrypoints** using the same `openai/` metadata. No separate configuration is needed.

Requires **Claude Pro, Max, Ultra, Team, or Enterprise** with the [new Claude experience](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude); not available on Free.

To open a Global entrypoint in **[!DNL Claude]**:

1. [Connect your app to Claude](/help/guides/test-in-claude.md#add-the-custom-connector).
1. Select **[!UICONTROL Artifacts]** in the sidebar. Under **[!UICONTROL Make something new]**, select your app's entrypoint. Scroll the row if needed.
1. Alternatively, select **+** beside **[!UICONTROL Artifacts]** in the sidebar and choose the entrypoint from the menu. In this example, select **Home** under the connected app **test llm apps**.

![Claude Artifacts menu showing the Home Global entrypoint for the connected test llm apps connector](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-menu.png)

**Expected result:** The Home widget opens directly in [!DNL Claude] without a prompt or input parameters.

![Claude showing the Home dashboard opened from a Global entrypoint, with host Claude and fullscreen display mode](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-open.png)

### Open a supported file in your app {#file-entrypoint}

File entrypoints require [!DNL ChatGPT] desktop.

For a prepared CSV catalog viewer:

1. Select the **[!UICONTROL File]** checkbox, select **[!UICONTROL Add extension]**, and enter `.csv`. Add each supported extension in its own field.
1. Under **[!UICONTROL Action details]** > **[!UICONTROL Input parameters]**, confirm an **Object** parameter named `file` that accepts `name` and `resourceUri`. Selecting File adds an optional Object input if no `file` parameter exists; check any existing definition. No other inputs can be required. Keep `file` optional if Global or Thread is also selected.
1. In a supported desktop client, open a non-sensitive `.csv` file with your app.

**Expected result:** Your widget displays the file. Saving edits additionally requires implemented editing support and a writable file.

>[!IMPORTANT]
>
>File entrypoints are different from uploaded-file parameters. They receive an opened-file resource reference, not an upload download URL or file ID.

## Choose how the app is displayed {#display-settings}

Under **[!UICONTROL Display mode]**:

1. Select the widget's **[!UICONTROL Supported resource display modes]**: **[!UICONTROL Inline]**, **[!UICONTROL Fullscreen]**, or both. Leave both unchecked to use host defaults.
1. Set **[!UICONTROL Initial display]** to **[!UICONTROL Host default]**, **[!UICONTROL Inline]**, or **[!UICONTROL Fullscreen]**. If you selected supported modes, the initial mode must be included. The same preference applies when the model launches the widget and in [!DNL Claude].

These are preferences; the host chooses the final presentation. Fullscreen does not create a side-panel tab: use a Thread entrypoint for that.

![Display mode - Inline and Fullscreen unchecked and Initial display set to Host default; red outlines mark both settings](/help/assets/guide-chatgpt-extensions/display-settings.png)

Check that the widget remains usable in each mode you advertise.

## Let people find resources in the composer {#composer-mentions}

Composer mentions let people search and select catalog items while writing a message. Use an action that already returns selectable search results.

Use [!DNL ChatGPT] desktop or the Work browser, not classic [!DNL ChatGPT] web.

1. Open the search action and select **[!UICONTROL Action details]**.
1. Confirm a **String** input named `query` that accepts empty text, with no other required inputs.
1. Under **[!UICONTROL LLM settings]**, enable **[!UICONTROL Read only hint]** and **[!UICONTROL Show as widget in app surface]**. The search action must actually be read-only.
1. In **[!UICONTROL ChatGPT Extensions]**, turn on **[!UICONTROL Enable composer mentions]**.
1. Only one provider is allowed per app. If replacing one, disable mentions on the old provider and save it before enabling the new provider.

**Expected result:** Search for a known product in the app's composer mention search, select it, and confirm the intended resource is referenced in the message.

The visibility setting makes the search action available to the app. The provider does not need its own visual widget.

The following example uses **Search Mentions**, a text-only action that searches synthetic documents rather than the catalog. Its `query` input is a **String** with **Required** unchecked.

![Search Mentions action details - optional String input named query](/help/assets/guide-chatgpt-extensions/composer-mentions-query.png)

In the same action's **[!UICONTROL ChatGPT Extensions]** tab, **[!UICONTROL Enable composer mentions]** is on.

![Search Mentions - composer mentions enabled for a text-only action](/help/assets/guide-chatgpt-extensions/composer-mentions.png)

If another action already provides mention search, the toggle is unavailable and a warning identifies that action. Disable mentions on the existing provider and save before enabling a replacement.

![Composer mentions unavailable because Search Mentions already provides mention search for the app](/help/assets/guide-chatgpt-extensions/composer-mentions-conflict.png)

## Additional ChatGPT widget features {#additional-widget-features}

The SDK also supports ChatGPT-specific deep links, extended selection context, editable drafts, and conversation targeting. These need widget implementation, not another switch in this tab.

| If your widget provides | Try |
|---|---|
| A link to an item | Open the link and confirm the intended product appears |
| Selection context | Select a non-sensitive product and ask a question about it |
| A draft or new-conversation control | Confirm the message opens where expected and a draft is not submitted automatically |

Basic widget messaging and other standard SDK APIs are not ChatGPT-only. Ask your maintainer which extensions your widget implements; see the [SDK documentation](https://www.npmjs.com/package/@adobe/llmapps-sdk).

## Change or remove an extension {#change-or-remove}

In the same tab, clear the entrypoint's checkbox or turn off **[!UICONTROL Enable composer mentions]**. Clear File if no extensions remain. To remove the shared icon, select **[!UICONTROL Clear icon]**. To restore display defaults, clear the supported modes and set **[!UICONTROL Initial display]** to **[!UICONTROL Host default]**.

Removing an entrypoint does not delete the action or user files. See [field definitions and rules](/help/reference/reference-docs.md#chatgpt-extension-fields).

## Troubleshooting {#troubleshooting}

| What you see | What to do |
|---|---|
| Feature or controls are missing | Check [client support](#before-you-begin). For entrypoints, confirm a widget is configured. Claude compatibility applies only to Global entrypoints; connect the app and look in Artifacts |
| Save reports an incompatible required input | Global/Thread supply no inputs, File supplies `file`, and mentions supply `query`. Ask the maintainer to resolve the mismatch; do not remove an input the action needs |
| File setup or viewing fails | Add a supported extension, confirm the Object `file` input, and use a compatible desktop client. The widget must implement that file format |
| File saving fails | Confirm editing support and write permission. Reconcile conflicts instead of overwriting newer content; reduce oversized content |
| Icon URL cannot be saved | Enter a valid image URL or data URI, or clear the optional icon. Prefer a public HTTPS image URL |
| Display setting is rejected or ignored | Include the initial mode among supported modes. The host controls the final presentation |
| Mentions cannot be enabled | Check read-only behavior, app visibility, and the `query` input. Save removal of the old provider before enabling its replacement |
| Search returns no items or an error | Try a known item. Empty results can be valid; report missing known items or errors to the search maintainer |
| Actions cannot be loaded | Use **[!UICONTROL Retry loading app actions]** when offered |
| Draft creation fails | Check client support. Do not automatically send a message that was intended as a draft |
| Saved changes are missing | Deploy to the tested environment, refresh the connection, and confirm widget changes are published |
| Unsupported Settings entrypoint blocks saving | Select the supported Global, Thread, or File checkboxes, or leave all unchecked |

For support, record the app, environment, client, failed step, and visible error. Do not include tokens, private URLs, or sensitive data.

## What's next {#whats-next}

- [Deploy your app](/help/guides/deploy-your-app.md)
- [Test your LLM App as a ChatGPT plugin](/help/guides/test-in-chatgpt.md)
- [Customize a generated widget](/help/guides/widgets.md)
