---
title: Configure ChatGPT extensions
description: Configure ChatGPT-only entrypoints, quick actions, display preferences, and composer mentions, then deploy and test your app.
---

# Configure ChatGPT extensions {#chatgpt-extensions}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

**These are ChatGPT-only extensions.** They do not configure features in [!DNL Claude] or other LLM platforms. Your app can still work in those platforms through its standard actions and widgets.

Use **[!UICONTROL ChatGPT Extensions]** to let people open your app directly, keep it beside a conversation, view supported files, or find items while composing a message.

**In this guide:** Learn how to configure these optional features, then deploy and test them. A product catalog is the example; enable only the features your app needs.

## Before you begin {#before-you-begin}

You need:

- An existing LLM App, permission to edit its actions, and a working action for the task.
- A published widget for direct opening or file viewing. Text-only actions can provide mention search, but not entrypoints.
- `@adobe/llm-apps-runtime` 1.3.0 and, for the widget features, `@adobe/llmapps-sdk` 0.2.1, or later supported versions. Ask your app maintainer to confirm both versions and update the served widget scripts if needed.
- A connected app and a client that supports the selected extension.

>[!IMPORTANT]
>
>Availability varies by client. File entrypoints are **desktop-only**; composer mentions require **desktop or the Work browser**. OpenAI's web-support column excludes classic [!DNL ChatGPT]. Check [platform support](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#platform-support) before testing.

The settings do **not** build a file viewer or implement search. Have your maintainer prepare the required [action](/help/guides/customize-handler.md) and [widget](/help/guides/widgets.md) first.

## Open ChatGPT Extensions {#open-extensions}

1. Open your app and select **[!UICONTROL Actions]**.
1. Open the action you want to configure.
1. Select the **[!UICONTROL ChatGPT Extensions]** tab.

The tab is also available during action creation. This guide uses an existing, reviewed action.

## Choose where people open your app {#configure-entrypoints}

An **entrypoint** is a place where people open your app without asking the model to invoke it.

1. Under **[!UICONTROL Entrypoints]**, select **[!UICONTROL Add]**.
1. Choose where the app should open:

   | Type | Result |
   |---|---|
   | **[!UICONTROL Global]** | Open the catalog fullscreen from navigation |
   | **[!UICONTROL Thread]** | Open the catalog as a tab beside a conversation |
   | **[!UICONTROL File]** | Open matching files in your custom viewer |

1. For Global or Thread, confirm that the action works without required inputs.
1. For File, complete the setup below.
1. [Save, deploy, and test](#deploy-and-test).

### Open a supported file in your app {#file-entrypoint}

For a prepared CSV catalog viewer:

1. Choose **[!UICONTROL File]**, select **[!UICONTROL Add extension]**, and enter `.csv`. Add each supported extension in its own field.
1. Under **[!UICONTROL Action details]** > **[!UICONTROL Input parameters]**, confirm an **Object** parameter named `file` that accepts `name` and `resourceUri`. No other inputs can be required.
1. After deployment, open a non-sensitive `.csv` file with your app on a supported desktop client.

**Expected result:** Your widget displays the file. Saving edits additionally requires implemented editing support and a writable file.

>[!IMPORTANT]
>
>File entrypoints are different from uploaded-file parameters. They receive an opened-file resource reference, not an upload download URL or file ID.

## Add a global quick action {#global-quick-action}

A quick action is a named shortcut on a Global entrypoint.

1. On a **[!UICONTROL Global]** entrypoint, turn on **[!UICONTROL Add a global quick action]**.
1. In **[!UICONTROL Quick-action title]**, enter `Browse products`.
1. Select **[!UICONTROL Add quick-action icon]** and enter a public HTTPS image URL in **[!UICONTROL Icon 1 source]**. At least one icon is required; use an image you are permitted to publish.
1. In **[!UICONTROL Quick-action target]**, select **[!UICONTROL This action]** or another enabled action that performs the intended task.
1. Leave **[!UICONTROL Quick-action JSON arguments]** empty unless your maintainer supplies the required inputs as a JSON object.
1. [Save, deploy, and test](#deploy-and-test).

**Expected result:** Selecting **Browse products** calls the chosen action.

## Choose how the app is displayed {#display-settings}

Under **[!UICONTROL Display mode]**:

1. Set **[!UICONTROL Display when launched by the model]** to `inline`, `fullscreen`, or **[!UICONTROL No preference]**.
1. Select the widget's **[!UICONTROL Supported resource display modes]**: Inline, Fullscreen, or both. Leave both unchecked to use host defaults.
1. Choose **[!UICONTROL Initial resource display]**. If you selected supported modes, the initial mode must be included.
1. [Save, deploy, and test](#deploy-and-test) each selected mode.

These are preferences; [!DNL ChatGPT] chooses the final presentation. Fullscreen does not create a side-panel tab: use a Thread entrypoint for that.

## Let people find resources in the composer {#composer-mentions}

Composer mentions let people search and select catalog items while writing a message. Use an action that already returns selectable search results.

1. Open the search action and select **[!UICONTROL Action details]**.
1. Confirm a **String** input named `query` that accepts empty text, with no other required inputs.
1. Under **[!UICONTROL LLM settings]**, enable **[!UICONTROL Read only hint]** and **[!UICONTROL Show as widget in app surface]**. The search action must actually be read-only.
1. In **[!UICONTROL ChatGPT Extensions]**, turn on **[!UICONTROL Enable composer mentions]**.
1. Only one provider is allowed per app. If replacing one, disable mentions on the old provider and save it before enabling the new provider.
1. [Save, deploy, and test](#deploy-and-test) in a supported desktop or Work-browser client.

**Expected result:** Search for a known product in the app's composer mention search, select it, and confirm the intended resource is referenced in the message.

The visibility setting makes the search action available to the app. The provider does not need its own visual widget.

## Additional ChatGPT widget features {#additional-widget-features}

The SDK also supports ChatGPT-specific deep links, extended selection context, editable drafts, and conversation targeting. These need widget implementation, not another switch in this tab.

| If your widget provides | Try |
|---|---|
| A link to an item | Open the link and confirm the intended product appears |
| Selection context | Select a non-sensitive product and ask a question about it |
| A draft or new-conversation control | Confirm the message opens where expected and a draft is not submitted automatically |

Basic widget messaging and other standard SDK APIs are not ChatGPT-only. Ask your maintainer which extensions your widget implements; see the [SDK documentation](https://www.npmjs.com/package/@adobe/llmapps-sdk).

## Save, deploy, and test {#deploy-and-test}

1. Select **[!UICONTROL Save changes]**. If the action instead shows **[!UICONTROL Mark as reviewed]**, complete the [generated-action review](/help/guides/creating-actions.md) first; that control can merge pull requests.
1. Have the maintainer publish any required handler or widget changes, and confirm the affected actions are enabled.
1. [Deploy to Stage](/help/guides/deploy-your-app.md), then [refresh the ChatGPT connection](/help/guides/test-in-chatgpt.md#refresh-after-app-changes).
1. In a compatible client, try each feature you enabled: open the app, use the shortcut, view a sample file, or search for a known item. Confirm the expected result described above.
1. After testing succeeds, deploy to Production and verify that connection.

>[!IMPORTANT]
>
>Saving does **not** update a deployment. Deploy and refresh the tested connection. Widget publication is separate; shared EDS URLs can make a widget change affect both Stage and Production.

## Change or remove an extension {#change-or-remove}

In the same tab, remove the entrypoint or turn off its quick-action/mention switch. Remove a File entrypoint if no extensions remain. To restore display defaults, select **[!UICONTROL No preference]**, clear the supported modes, and select **[!UICONTROL Host default]**.

Save, deploy, and refresh the connection. Removing an entrypoint does not delete the action or user files. See [field definitions and rules](/help/reference/reference-docs.md#chatgpt-extension-fields).

## Troubleshooting {#troubleshooting}

| What you see | What to do |
|---|---|
| Feature or controls are missing | Check [client support](#before-you-begin). For entrypoints, confirm a widget is configured. These extensions do not apply to Claude or other hosts |
| Save reports an incompatible required input | Global/Thread supply no inputs, File supplies `file`, and mentions supply `query`. Ask the maintainer to resolve the mismatch; do not remove an input the action needs |
| File setup or viewing fails | Add a supported extension, confirm the Object `file` input, and use a compatible desktop client. The widget must implement that file format |
| File saving fails | Confirm editing support and write permission. Reconcile conflicts instead of overwriting newer content; reduce oversized content |
| Quick action cannot be saved | Check the title, icon source, enabled target, and JSON arguments. The target must be uniquely identifiable |
| Display setting is rejected or ignored | Include the initial mode among supported modes. ChatGPT controls the final presentation |
| Mentions cannot be enabled | Check read-only behavior, app visibility, and the `query` input. Save removal of the old provider before enabling its replacement |
| Search returns no items or an error | Try a known item. Empty results can be valid; report missing known items or errors to the search maintainer |
| Actions cannot be loaded | Use **[!UICONTROL Retry loading app actions]** or **[!UICONTROL Refresh app actions]** when offered |
| Draft creation fails | Check client support. Do not automatically send a message that was intended as a draft |
| Saved changes are missing | Deploy to the tested environment, refresh the connection, and confirm widget changes are published |
| Unsupported Settings entrypoint blocks saving | Remove it or change it to Global, Thread, or File |

For support, record the app, environment, client, failed step, and visible error. Do not include tokens, private URLs, or sensitive data.

## What's next {#whats-next}

- [Deploy your app](/help/guides/deploy-your-app.md)
- [Test your LLM App as a ChatGPT plugin](/help/guides/test-in-chatgpt.md)
- [Customize a generated widget](/help/guides/widgets.md)
