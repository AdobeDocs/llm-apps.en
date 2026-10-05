---
title: Deploy your app
description: Learn how to deploy your Adobe LLM App to staging and production using the LLM Apps UI.
---

# Deploy Your App {#deploy-your-app}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta. 
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

Once you have written your handler code and pushed it to your linked repository, you can deploy the app from the [!DNL LLM Apps] UI.

This is a shared step for every journey. After deployment, continue to [test the ChatGPT plugin](/help/guides/test-in-chatgpt.md) or [test the Claude connector](/help/guides/test-in-claude.md).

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

![Deploy — deployment pipeline running](/help/assets/guide-onboarding-agent/deploy-running.png)

>[!NOTE]
>
>If an action has metadata in the UI but no matching handler file in the repository, it is still registered. Invocations use a default stub handler until you add the real code.

## After a successful deployment

When all steps complete, the dialog shows **Deploy successful**.

![Deploy — successful deployment](/help/assets/guide-onboarding-agent/deploy-successful.png)

Click **Close** to dismiss the dialog. Scroll down to the **[!UICONTROL Test the app]** section on the App Detail page:

![App Detail — copy the MCP server URL](/help/assets/guide-onboarding-agent/app-mcp-url.png)

Each deployed environment shows an MCP server URL. Select **[!UICONTROL Copy URL]** and use it to create a plugin in the target LLM platform.

The **Deployment history** section shows the last 10 deployments:

![Deployment history](/help/assets/guide-deploy/deployment-history.png)

Each row shows the target **Environment** (Stage or Production), **Status** (Success or Failed), and the **Deployed at** date. You can use this table to track when deployments happened and verify that the
latest deployment succeeded.

## Next step

- [Test the deployed app as a ChatGPT plugin](/help/guides/test-in-chatgpt.md).
- [Test the deployed app as a Claude connector](/help/guides/test-in-claude.md).
