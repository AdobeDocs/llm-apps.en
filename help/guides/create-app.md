---
title: Create your first LLM App with the Onboarding Agent
description: Create an Adobe LLM App from your website, review the generated actions, deploy it, and test it in ChatGPT.
---

# Create Your First App with the Onboarding Agent {#create-first-app}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

The Onboarding Agent turns your website into a working app scaffold. It proposes actions, writes handler code and tests, creates EDS widgets, and sends the generated files to two [!DNL GitHub] repositories that you own.

Allow approximately 15 minutes for generation. At the end of this tutorial, you will have a deployed app that you can test in [!DNL ChatGPT].

**Journey:** Confirm requirements → create two repositories → create the app → review generated actions → deploy to Stage → test the plugin → connect production systems.

## Before you begin

Complete all [LLM Apps requirements](/help/overview/overview.md#requirements) before starting this tutorial.

This tutorial creates an LLM App for [Frescopa Coffee](https://frescopa.coffee/).

## Create two empty repositories

The Onboarding Agent needs two repositories. Create both under the same [!DNL GitHub] account or organization. You can use the default settings for `Configuration`:

- **Handler repository** — stores action handlers and tests. You need to use this repository as boilerplate [llm-apps-boilerplate](https://github.com/adobe-rnd/llm-apps-boilerplate). You can press on **[!UICONTROL Use this template]** on top right and give it a name. For example, `my-brand-llm-app`.
- **EDS repository** — stores generated widget blocks and styles. For example, `my-brand-llm-app-eds`.

Go to [github.com/new](https://github.com/new) for each repository.

Do not initialize either repository with a README, `.gitignore`, or license. The Onboarding Agent prepares the required project structure.

>[!TIP]
>
>Use repository names that identify the app and the purpose of each repository. This makes them easier to recognize in the app-creation dialog.

### Handler repository

Create the handler repository from the boilerplate template:

1. Open the boilerplate:

   ```
   https://github.com/adobe-rnd/llm-apps-boilerplate
   ```

2. Click **[!UICONTROL Use this template]** in the top right.
3. Give the new repository a name (for example, `my-brand-llm-app`).
4. Keep the default settings and create the repository.

### EDS repository

Create the EDS repository from the AEM boilerplate template:

1. Open the boilerplate:

   ```
   https://github.com/adobe/aem-boilerplate
   ```

2. Click **[!UICONTROL Use this template]** in the top right.
3. Give the new repository a name (for example, `my-brand-llm-app-eds`).
4. Keep the default settings and create the repository.

## Start the app

1. Open [Adobe LLM Apps](https://experience.adobe.com/#/@llmapps/llm-apps/) and select **[!UICONTROL Create App]**.
2. Enter the **[!UICONTROL LLM App Name]** and an optional description.
3. Select the **[!UICONTROL Analytics region]**.

   >[!IMPORTANT]
   >
   >The analytics region cannot be changed after the app is created.

4. In **[!UICONTROL Build My App]**, select **[!UICONTROL Build my app automatically]**.
5. In **[!UICONTROL your website]**, enter your website URL including the `https://` protocol. The Onboarding Agent analyzes this site to determine useful actions and representative sample results.

![Create LLM App — app details and Build My App enabled](/help/assets/guide-onboarding-agent/app-details-onboarding.png)

## Give [!DNL LLM Apps] access to the repositories

The Adobe LLM Apps [!DNL GitHub] App gives [!DNL LLM Apps] access to the repositories you select.

>[!NOTE]
>
>Connecting a [!DNL GitHub] organization is a one-time setup. If the organization already appears in the dialog, use **[!UICONTROL Manage repos on GitHub]** instead of connecting it again.

### Connected organization

If the Adobe LLM Apps [!DNL GitHub] App was already installed before you created the repositories:

1. Select the connected organization.
2. Select **[!UICONTROL Manage repos on GitHub]**.
3. Add the two repositories to the existing [!DNL GitHub] App installation.
4. Return to [!DNL LLM Apps] and refresh the repository lists.

### First-time connection only

If the organization does not appear in the dialog:

1. Select **[!UICONTROL Connect a GitHub org]**.
2. Install the Adobe LLM Apps [!DNL GitHub] App.
3. Choose **[!UICONTROL Only select repositories]** and select the two repositories.
4. Return to the Create LLM App dialog.

If you cannot install or update the [!DNL GitHub] App, ask an organization administrator.

## Select the repositories

![Build My App — select the GitHub organization, Boilerplate Repository, and EDS Repository](/help/assets/guide-onboarding-agent/build-my-app.png)

>[!NOTE]
>
>If you don't see your repositories, click **[!UICONTROL Connect another GitHub org]**, add your repositories, then click the refresh icon.

1. Under **[!UICONTROL Boilerplate Repository]**, select the organization and the empty handler repository.
2. Under **[!UICONTROL EDS Repository]**, select the organization and the empty EDS repository.
3. Under **[!UICONTROL Terms & Conditions]**, check **[!UICONTROL I accept the Adobe Developer Terms]**.
4. Select **[!UICONTROL Create App]**.

## Complete the EDS setup

When the selected EDS repository is empty, [!DNL LLM Apps] initializes it with the AEM boilerplate. The dialog then asks you to install AEM Code Sync before trying to create the app again.

1. In the message below the EDS repository, select **[!UICONTROL Install AEM Code Sync]**.
2. On [!DNL GitHub], install AEM Code Sync and grant it access to the EDS repository.
3. Return to the Create LLM App dialog.

![Create LLM App — empty EDS repository initialized and AEM Code Sync required](/help/assets/guide-onboarding-agent/install-aem-code-sync.png)

You must be an administrator for the EDS site. If the dialog reports that you are not an administrator:

1. Select **[!UICONTROL Open AEM Live Admin]**.
2. Add yourself as an administrator for the EDS site.
3. Return to [!DNL LLM Apps], refresh the EDS repository, and select **[!UICONTROL Create App]** again.

![Create LLM App — EDS administrator access required](/help/assets/guide-onboarding-agent/eds-admin-required.png)

After the repository and administrator checks pass, [!DNL LLM Apps] creates the app and starts the Onboarding Agent.

## Wait for Actions generation

Go to **[!UICONTROL Actions]** page, from the left. The Actions page shows **Discovering actions for your conversational experience** while the agent analyzes the website and generates the app. Generation usually takes approximately 15 minutes. You can leave this page and return later.

![Actions — Onboarding Agent generating recommendations](/help/assets/guide-onboarding-agent/actions-generating.png)

During generation, [!DNL LLM Apps]:

1. Analyzes the website and identifies useful customer intents.
2. Creates action metadata, including descriptions and input parameters.
3. Generates a handler and tests for each action in the handler repository.
4. Generates an EDS widget for each action in the EDS repository.
5. Prepares the actions for your review.

The generated handlers initially use sample data derived from the website. They demonstrate the complete experience but do not connect to your production systems.

## Review the generated actions

When generation finishes, the Actions page displays the generated actions and widget previews. Each action has an **[!UICONTROL AI-generated action, needs review]** badge.

![Actions — generated actions ready for review](/help/assets/guide-onboarding-agent/actions-ready-for-review.png)

For each action:

1. Select **[!UICONTROL Review]**.
2. Review the name, description, parameters, annotations, generated handler, and widget.
3. Select **[!UICONTROL Mark as reviewed]**. This merges the generated pull requests.
4. Return to the Actions page and repeat for the remaining actions.

![Generated action — ready to mark as reviewed](/help/assets/guide-onboarding-agent/generated-action-review.png)

When all actions are reviewed, select **[!UICONTROL Go to App page]**.

![Actions — all generated actions reviewed](/help/assets/guide-onboarding-agent/actions-reviewed.png)

>[!NOTE]
>
>Generated code is a starting point that you own. You can change action metadata, handlers, tests, widget JavaScript, and widget styles after review.

## Deploy the app

1. Return to the App Detail page.
2. Select **[!UICONTROL Deploy]**.
3. Select **[!UICONTROL Stage]** as the target environment.
4. Select **[!UICONTROL Deploy]**.

![Deploy — select the Stage environment](/help/assets/guide-onboarding-agent/deploy-stage.png)

Wait while [!DNL LLM Apps] prepares, builds, and publishes the app.

![Deploy — deployment pipeline running](/help/assets/guide-onboarding-agent/deploy-running.png)

![Deploy — successful staging deployment](/help/assets/guide-onboarding-agent/deploy-successful.png)

After deployment, the **[!UICONTROL Test the app]** section displays the staging MCP server URL. Select **[!UICONTROL Copy URL]**.

![App Detail — copy the staging MCP server URL](/help/assets/guide-onboarding-agent/app-mcp-url.png)

## Test in [!DNL ChatGPT]

Follow [Test in ChatGPT](/help/guides/test-in-chatgpt.md) to create a plugin using the staging MCP server URL.

Ask a question that matches one of the generated actions. Verify that:

- [!DNL ChatGPT] selects the expected action.
- The widget renders and contains the expected sample data.
- Widget controls produce the expected follow-up behavior.
- The text response accurately summarizes the result.

![ChatGPT — generated LLM App plugin response](/help/assets/guide-onboarding-agent/chatgpt-generated-app.png)

You now have a working end-to-end scaffold.

## Make the app production-ready

The generated app uses sample data. Before using it with customers:

1. **Connect your systems** — [customize each generated handler](/help/guides/customize-handler.md) to replace sample data with calls to your APIs or data sources.
2. **Protect credentials** — store API URLs and credentials in managed runtime configuration, never in source code or widget JavaScript.
3. **Validate data** — validate action arguments and API responses, add request timeouts, and return safe error messages.
4. **Update the widgets** — keep each widget aligned with its handler's `structuredContent`, then apply your branding and accessibility requirements. See [Customize a generated widget](/help/guides/widgets.md).
5. **Test the handlers** — cover valid input, invalid input, empty results, API failures, and the data shape expected by the widget.
6. **Verify in Stage** — redeploy and test every action through the [!DNL ChatGPT] plugin.
7. **Deploy to Production** — after Stage testing succeeds, deploy to Production and create or update the plugin with the production MCP server URL.

To add a capability that the Onboarding Agent did not create, see [Create an action from scratch](/help/guides/create-action.md).

