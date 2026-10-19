---
title: Create actions
description: Generate Adobe LLM App actions from a public website, follow generation progress, review the generated work, or choose manual action creation.
---

# Create actions {#creating-actions}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

Actions are the capabilities your app offers inside an LLM conversation, such as finding products, checking availability, or booking a service. Each action's handler performs the task, and an optional widget presents the result.

After [infrastructure setup](/help/guides/create-app.md), choose how to create actions from the app page. Automatic generation is available with both Adobe managed infrastructure and your own repositories.

**In this guide:** Learn how to generate actions from your website or create them yourself. For automatic generation, start the process and review the results before deploying and testing the app.

## Choose how to build actions

Open your app. If Adobe is still preparing its infrastructure, wait for setup to finish.

In the **[!UICONTROL Actions]** section, **[!UICONTROL How do you want actions to be built?]** offers two choices:

| Choice | Use it when |
|---|---|
| **[!UICONTROL Build actions automatically]** | You want the platform to analyze your website and generate suggested actions, handler code, tests, and widgets. This is the recommended starting point. |
| **[!UICONTROL I'll create actions myself]** | You want to define each action and supply its implementation yourself. |

Choosing the infrastructure in the create-app wizard does not select either of these options for you.

## Generate actions from a website {#generate-from-website}

1. Select **[!UICONTROL Build actions automatically]**.
2. In **[!UICONTROL Your website]**, enter a public HTTPS website that represents your brand's products, services, or customer tasks. This example uses `https://frescopa.coffee/`.
3. Select **[!UICONTROL Build my actions]**.

![Actions — automatic generation selected with the public website entered before starting](/help/assets/guide-creating-actions/build-choice.png)

Use a website you are authorized to analyze. Do not provide a site that exposes confidential or access-controlled information.

Selecting **[!UICONTROL Build my actions]** starts generation; entering the URL alone does not. You do not need to recreate the app or reopen the infrastructure wizard.

### Follow generation progress

The app page shows **[!UICONTROL Actions are being generated]**. Select **[!UICONTROL Go to actions]**, or open **[!UICONTROL Actions]** from the navigation, to follow progress.

The UI estimates up to 30 minutes for generation. Leave the page and return later if needed.

![Actions — generation is running, with a link to follow progress on the Actions page](/help/assets/guide-creating-actions/generating.png)

During generation, the platform:

1. Analyzes the website and identifies customer tasks for the app.
2. Creates suggested action metadata, including descriptions and input parameters.
3. Generates server-side handlers and tests in the action repository.
4. Generates widgets in the EDS repository.
5. Prepares the generated actions for review.

While the platform analyzes the website, the Actions page shows **[!UICONTROL Discovering actions for your conversational experience]**. Suggested actions appear as the platform discovers them; their code and widget previews may still be generating. Wait for generation to finish before reviewing each action.

>[!IMPORTANT]
>
>Generated handlers initially use representative sample data. Website analysis does not automatically connect your app to production APIs, live inventory, payment services, or booking systems.

If generation reports a failure, read the visible error and check the [troubleshooting guidance](/help/reference/troubleshooting.md). Do not approve an action simply to bypass a generation error.

## Review the generated actions {#review-generated-actions}

Review each suggested action before deployment. Confirm that it represents a useful task and that the generated behavior matches what you intend the app to do.

![Actions — generated Frescopa actions are ready for review and have not been deployed](/help/assets/guide-creating-actions/actions-ready-for-review.png)

1. On the **[!UICONTROL Actions]** page, select **[!UICONTROL Review]** for an action that is ready.
2. Review the action's description, input parameters, annotations, visibility, and generated handler.
3. Review the widget configuration and preview, if the action has a widget.
4. Inspect the generated code and tests, including any linked pull requests. Check what is sample behavior and what must be replaced with real integrations.
5. When the action is ready, select **[!UICONTROL Mark as reviewed]**.
6. Return to the action list and repeat for the remaining actions.

The saved-action editor separates **[!UICONTROL LLM Widget details]**, **[!UICONTROL Action details]**, and **[!UICONTROL Analytics]**. Review the widget and handler pull requests in their respective tabs.

![Generated action — current editor tabs and Mark as reviewed, with the repository link hidden](/help/assets/guide-creating-actions/generated-action-review.png)

Selecting **[!UICONTROL Mark as reviewed]** merges the action's generated pull requests if no merge blockers remain. If an open pull request blocks review, resolve the blocker and retry. Do not approve an implementation with unresolved code-generation or merge failures.

After you review all generated actions, the Actions page shows **[!UICONTROL All actions are reviewed!]**. To return to the app, select **[!UICONTROL Go to App page]**.

Review is not deployment. The actions are not available through your app's MCP server until you deploy the app.

## Create actions yourself {#manual-actions}

If you prefer not to generate actions from a website:

1. In the app page's action-creation choice, select **[!UICONTROL I'll create actions myself]**.
2. Select **[!UICONTROL I'll create my actions]**.
3. On the Actions page, select **[!UICONTROL Create Action]**.
4. Follow [Create an action from scratch](/help/guides/create-action.md) to define the metadata, implement a handler, and connect a widget if needed.

The infrastructure remains the same. Choosing manual creation does not create handler code or connect your business systems for you.

Add manual actions after reviewing automatically generated actions as needed.

## Deploy and test

After reviewing the generated work:

1. [Deploy the app](/help/guides/deploy-your-app.md) to **[!UICONTROL Stage]**.
2. Test it in [ChatGPT](/help/guides/test-in-chatgpt.md) or [Claude](/help/guides/test-in-claude.md), using the staging MCP server URL.
3. Test prompts that match each action and unrelated prompts that do not call for that action. Check both the text response and widget interactions.

Before making the app available to customers, [customize the handlers](/help/guides/customize-handler.md) to connect your APIs and [customize the widgets](/help/guides/widgets.md). Test the app in Stage to confirm that it works as expected. Deploy to Production only after testing succeeds.
