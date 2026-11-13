---
title: Configure ChatGPT extensions
description: Configure ChatGPT-only entrypoints, action icons, display preferences, and composer mentions, with requirements and troubleshooting.
---

# Configure ChatGPT extensions {#chatgpt-extensions}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

**These are ChatGPT-only extensions.** They do not configure features in [!DNL Claude] or other LLM platforms. Your app can still work in those platforms through its standard actions and widgets.

Use **[!UICONTROL ChatGPT Extensions]** to let people open your app directly, keep it beside a conversation, view supported files, or find items while composing a message.

**In this guide:** Learn how to configure these optional features and what people can do with them. A product catalog is the example; enable only the features your app needs.

Red outlines in the screenshots highlight controls used in the steps. They are documentation annotations, not UI error indicators.

## Before you begin {#before-you-begin}

You need:

- An existing LLM App, permission to edit its actions, and a working action for the task.
- A published widget for direct opening or file viewing. Text-only actions can provide mention search, but not entrypoints.
- `@adobe/llm-apps-runtime` 1.3.0 and, for the widget features, `@adobe/llmapps-sdk` 0.2.1, or later supported versions. Ask your app maintainer to confirm both versions and update the served widget scripts if needed.
- A connected app and a client that supports the selected extension.

>[!IMPORTANT]
>
>Availability varies by client. File entrypoints are **desktop-only**; composer mentions require **desktop or the Work browser**. OpenAI's web-support column excludes classic [!DNL ChatGPT]. Check [platform support](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#platform-support) before testing.

>[!IMPORTANT]
>
>The settings do **not** build a file viewer or implement search. Have your maintainer prepare the required [action](/help/guides/customize-handler.md) and [widget](/help/guides/widgets.md) first.

## Open ChatGPT Extensions {#open-extensions}

1. Open your app and select **[!UICONTROL Actions]**.
1. Open the action you want to configure.
1. Select the **[!UICONTROL ChatGPT Extensions]** tab.

The tab is also available during action creation. This guide uses an existing, reviewed action.

Select **[!UICONTROL Save changes]** after editing. For publishing the configuration, follow [Deploy your app](/help/guides/deploy-your-app.md) and [refresh the ChatGPT connection](/help/guides/test-in-chatgpt.md#refresh-after-app-changes).

## Choose where people open your app {#configure-entrypoints}

An **entrypoint** is a place where people open your app without asking the model to invoke it.

>[!NOTE]
>
>You can select multiple entrypoints for the same widget. Entrypoints provide additional ways to open it; they do not replace normal chat invocation. When the action is available to the model, people can still ask for it in chat and receive its widget.

1. Under **[!UICONTROL Entrypoints]**, optionally enter a public HTTPS image URL in **[!UICONTROL Icon URL]**. The icon is shared by this action's entrypoints; use an image you are permitted to publish.
1. Under **[!UICONTROL Where users can open this app]**, select any combination of the following checkboxes for the same widget. Leave all unchecked if the action does not need direct opening.

   | Type | Result |
   |---|---|
   | **[!UICONTROL Global]** | Open the catalog fullscreen from navigation |
   | **[!UICONTROL Thread]** | Open the catalog as a tab beside a conversation |
   | **[!UICONTROL File]** | Open matching files in your custom viewer |

1. For Global or Thread, confirm that the action works without required inputs.
1. For File, complete the setup below.

For example, select both Global and Thread to open the same catalog widget from navigation or beside a conversation. You can also select File if the widget supports file viewing. When File is combined with Global or Thread, leave **[!UICONTROL Required]** unchecked for the `file` input: File launches still supply the file object, but Global and Thread launch with no inputs. The handler and widget must support both cases. A File-only action can require `file`.

![ChatGPT Extensions - Global and Thread selected for the Home action, with File unchecked and a shared optional Icon URL](/help/assets/guide-chatgpt-extensions/global-thread-entrypoints.png)

**Expected result:** Open the catalog from navigation for Global, or as a conversation-side tab for Thread.

### Open from navigation or a conversation {#test-global-thread}

The following user-supplied screenshots illustrate the **Home** dashboard rather than the catalog example. Navigation and menu placement can vary by client.

For **Global**, open the navigation menu and select your app's entrypoint. In this example, the entrypoint is **Home**.

![Full ChatGPT window with the navigation menu open and Home highlighted as the global entrypoint](/help/assets/guide-chatgpt-extensions/global-entrypoint-menu.png)

Confirm that the dashboard opens fullscreen, with the navigation rail still available.

![Full ChatGPT window showing the Home dashboard opened from the global entrypoint](/help/assets/guide-chatgpt-extensions/global-entrypoint-open.png)

For **Thread**, open the conversation menu, select **[!UICONTROL Plugins]**, and choose the entrypoint. Confirm that the widget opens beside the conversation without needing a new prompt.

![Full ChatGPT window with the sidebar, blurred conversation, and Home dashboard open beside it](/help/assets/guide-chatgpt-extensions/thread-entrypoint-open.png)

### Open a supported file in your app {#file-entrypoint}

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

1. Set **[!UICONTROL Display when launched by the model]** to `inline`, `fullscreen`, or **[!UICONTROL No preference]**.
1. Select the widget's **[!UICONTROL Supported resource display modes]**: Inline, Fullscreen, or both. Leave both unchecked to use host defaults.
1. Choose **[!UICONTROL Initial resource display]**. If you selected supported modes, the initial mode must be included.

These are preferences; [!DNL ChatGPT] chooses the final presentation. Fullscreen does not create a side-panel tab: use a Thread entrypoint for that.

![Display mode - Inline and Fullscreen unchecked, initial resource display set to Host default, and model launch set to No preference](/help/assets/guide-chatgpt-extensions/display-settings.png)

Check that the widget remains usable in each mode you advertise.

## Let people find resources in the composer {#composer-mentions}

Composer mentions let people search and select catalog items while writing a message. Use an action that already returns selectable search results.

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

In the same tab, clear the entrypoint's checkbox or turn off **[!UICONTROL Enable composer mentions]**. Clear File if no extensions remain. To remove the shared icon, select **[!UICONTROL Clear icon]**. To restore display defaults, select **[!UICONTROL No preference]**, clear the supported modes, and select **[!UICONTROL Host default]**.

Removing an entrypoint does not delete the action or user files. See [field definitions and rules](/help/reference/reference-docs.md#chatgpt-extension-fields).

## Troubleshooting {#troubleshooting}

| What you see | What to do |
|---|---|
| Feature or controls are missing | Check [client support](#before-you-begin). For entrypoints, confirm a widget is configured. These extensions do not apply to Claude or other hosts |
| Save reports an incompatible required input | Global/Thread supply no inputs, File supplies `file`, and mentions supply `query`. Ask the maintainer to resolve the mismatch; do not remove an input the action needs |
| File setup or viewing fails | Add a supported extension, confirm the Object `file` input, and use a compatible desktop client. The widget must implement that file format |
| File saving fails | Confirm editing support and write permission. Reconcile conflicts instead of overwriting newer content; reduce oversized content |
| Icon URL cannot be saved | Enter a valid image URL or data URI, or clear the optional icon. Prefer a public HTTPS image URL |
| Display setting is rejected or ignored | Include the initial mode among supported modes. ChatGPT controls the final presentation |
| Mentions cannot be enabled | Check read-only behavior, app visibility, and the `query` input. Save removal of the old provider before enabling its replacement |
| Search returns no items or an error | Try a known item. Empty results can be valid; report missing known items or errors to the search maintainer |
| Actions cannot be loaded | Use **[!UICONTROL Retry loading app actions]** or **[!UICONTROL Refresh app actions]** when offered |
| Draft creation fails | Check client support. Do not automatically send a message that was intended as a draft |
| Saved changes are missing | Deploy to the tested environment, refresh the connection, and confirm widget changes are published |
| Unsupported Settings entrypoint blocks saving | Select the supported Global, Thread, or File checkboxes, or leave all unchecked |

For support, record the app, environment, client, failed step, and visible error. Do not include tokens, private URLs, or sensitive data.

## What's next {#whats-next}

- [Deploy your app](/help/guides/deploy-your-app.md)
- [Test your LLM App as a ChatGPT plugin](/help/guides/test-in-chatgpt.md)
- [Customize a generated widget](/help/guides/widgets.md)
