---
title: Deploy your app
description: Learn how to deploy your Adobe LLM App to staging and production using the LLM Apps UI.
---

# Deploy your app {#deploy-your-app}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

Once you have reviewed generated actions or pushed your own handler code to the linked repository, deploy the app from [!DNL LLM Apps]. For generated actions, review and merge the generated work before deploying.

**In this guide:** Learn how to deploy your app to Stage, check the deployment result, and copy its MCP server URL for testing. Deploy to Production after testing succeeds.

To deploy an app with your own repositories, you need [permission to change the app](/help/guides/permissions.md#own-repositories). If the app shows **[!UICONTROL Read only]**, **[!UICONTROL Deploy]** is unavailable; see [Read-only apps](/help/guides/permissions.md#read-only).

## Start the deployment

Open the App Detail page and select **[!UICONTROL Deploy]**.

Select the target environment, then select **[!UICONTROL Deploy]**.

If your handlers use [app variables](/help/guides/app-variables.md), configure them for the target environment before deploying. Added, updated, or deleted variables take effect on this deployment; Stage and Production have independent values.

![Deploy — select the target environment](/help/assets/guide-onboarding-agent/deploy-stage.png)

The deployment runs four steps:

1. **Preparing** — retrieves the configuration required to deploy the app.
2. **Start deployment** — starts the background deployment process.
3. **Build app** — installs dependencies and builds the latest repository code.
4. **Publish** — publishes the app to [!DNL Adobe I/O Runtime].

>[!NOTE]
>
>If an action has metadata in the UI but no matching handler file in the repository, deployment still registers the action. Invocations use a default stub handler until you add the real code.

## After a successful deployment

When all steps complete, the dialog shows **[!UICONTROL Deploy successful]**.

To dismiss the dialog, select **[!UICONTROL Close]**. On the App Detail page, scroll to **[!UICONTROL Test the app]**:

![App Detail — copy the MCP server URL](/help/assets/guide-onboarding-agent/app-mcp-url.png)

Each deployed environment shows an MCP server URL. Select **[!UICONTROL Copy URL]** and use it to create a plugin or connector in the target LLM platform.

The **Deployment history** section shows the last 10 deployments:

![Deployment history](/help/assets/guide-deploy/deployment-history.png)

Each row shows the target **Environment** (Stage or Production), **Status** (Success or Failed), and **Deployed at** date. Use the table to track deployment dates and verify that the latest deployment succeeded.

## Deploy configuration changes

Changes to action metadata, the app page's **[!UICONTROL Visibility]** switches, authentication, app variables, and Analytics settings take effect on the next deployment to that environment. Saving a setting does not update the deployed MCP server by itself.

Check the target environment every time. Deploying to Stage does not deploy the same changes to Production.

If your app does not meet the analytics runtime or SDK requirements, follow [Upgrade an existing app](/help/guides/upgrade-existing-app.md) before redeploying.

## Next step

- [Test the deployed app as a ChatGPT plugin](/help/guides/test-in-chatgpt.md).
- [Test the deployed app as a Claude connector](/help/guides/test-in-claude.md).
- [Send your app's events to Adobe Analytics or Customer Journey Analytics](/help/guides/analytics-setup.md).
