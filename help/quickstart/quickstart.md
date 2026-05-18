---
title: Quickstart (Beta)
description: Get started with Adobe LLM Apps as a Beta program participant.
---

>[!IMPORTANT]
>
>**Disclaimer:** This is a beta release of LLM Apps. The features, workflows, and UI shown here do not necessarily represent the final state of the application or the product.

As a Beta program participant, you will receive an email with three files:

- **Server code** — contains the action handlers you will deploy to Adobe I/O Runtime.
- **EDS repository** — contains the Edge Delivery Services code associated with your actions.
- **Instruction file** — explains how to configure each action in the LLM Apps UI.

## Create App

Navigate to [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps) and click **Create App**.

![Apps page — no apps created yet](/help/assets/guide-create-app/first-load.png)

Fill in your app name, description, and website URL, then select an analytics data region. Do not check the **Automatically suggest actions based on your website** checkbox — you will configure actions manually using the instruction file provided.

![Create App dialog](/help/assets/guide-create-app/app-details-1.png)

>[!IMPORTANT]
>
>The analytics data region cannot be changed after the app is created.

![Analytics data region dropdown](/help/assets/guide-create-app/app-details-analytics-dropdown.png)

### Link your GitHub repository

Instead of starting from a boilerplate, use the **server code archive** you received by email. Push its contents to your GitHub repository, then link that repository to your app.

If this is your first time, install the **Adobe LLM Apps Link** GitHub App on your organization:

1. Click **Manage Repos on Github** at the bottom of the dialog.
2. On the GitHub App page, click **Install** and select your organization.

   ![Adobe LLM Apps Link — GitHub App install page](/help/assets/guide-create-app/github-app-install.png)

3. Under **Repository access**, select the repository containing the server code archive and click **Save**.

   ![Adobe LLM Apps Link — repository access](/help/assets/guide-create-app/github-repo-access.png)

4. Back in the dialog, select your repository from the **Select repository** dropdown.

![Create App dialog — repository linked](/help/assets/guide-create-app/app-details-repo-linked.png)

Click **Create App**. Once complete, you are redirected to the **App Detail** page.

![Creating app — loading screen](/help/assets/guide-create-app/app-loading.png)

![App Detail page](/help/assets/guide-create-app/app-detail-top.png)

## Add Actions

Use the **instruction file** received by email to configure each action. Repeat the steps below for every action described in that file.

Navigate to **Actions** in the left sidebar and click **+ Create Action**.

![Actions page — no actions yet](/help/assets/guide-create-action/actions-empty.png)

### Action tab

![Create Action — basic information](/help/assets/guide-create-action/action-basic-info.png)

Fill in the **Action name** and **Description** as specified in the instruction file. The description is used by LLM platforms (ChatGPT, Claude) to decide when to invoke your action, so use the exact text provided.

Under **Visibility and input parameters**, add the input parameters listed in the instruction file. For each parameter, set the name, type, description, and whether it is required.

![Create Action — analytics user intent](/help/assets/guide-create-action/action-analytics-user-intent.png)

### Widget Metadata tab

![Create Action — widget metadata](/help/assets/guide-create-action/widget-metadata.png)

EDS is configured per action, not at the app level. Every EDS action requires the following fields — use the values from your instruction file:

- **Widget type:** EDS
- **Script URL**
- **Widget URL**
- **CSP — Resource domains**
- **CSP — Connect domains**

The values above are from the config file sent to you and can be used to verify the setup works. Once confirmed, replace them with your own EDS domain.

![Create Action — permissions and CSP](/help/assets/guide-create-action/widget-permissions-csp.png)

Click **Create new action**. The action appears as a card on the Actions page.

![Actions page — action created](/help/assets/guide-create-action/actions-with-action.png)

## Deploy

After configuring all the actions, go to the App Detail page and click **Deploy** in the top-right corner.

![App Detail — ready to deploy](/help/assets/guide-deploy/app-detail-deploy-ready.png)

Select the target environment from the dropdown and click **Deploy**.

![Deploy dialog — select target environment](/help/assets/guide-deploy/deploy-pipeline-dropdown.png)

The pipeline runs automatically through four steps — gathering credentials, triggering the build, cloning and bundling your repository, and deploying to Adobe I/O Runtime.

![Deploy pipeline running](/help/assets/guide-deploy/deploy-pipeline-deploying.png)

When complete, a confirmation appears with the deployed URL.

![Deploy successful](/help/assets/guide-deploy/app-detail-deploy-finish.png)

Click **Close** and scroll to the **Test the app** section. Copy the MCP server URL — you will need it to register your app in ChatGPT.

![Test the app — deployed URLs](/help/assets/guide-deploy/test-app-deployed.png)

## Test in ChatGPT

>[!NOTE]
>
>Adding custom apps to LLM platforms requires a supported subscription tier. For example, ChatGPT requires a **Pro**, **Business**, or **Enterprise / Edu** subscription. Free, Go, and Plus plans do not support custom MCP apps.

The following steps use **ChatGPT** as an example. Steps may vary for other LLM platforms.

### Enable developer mode

In ChatGPT, click your profile avatar and go to **Settings**.

![ChatGPT — Settings menu](/help/assets/guide-test-chatgpt/chatgpt-settings-menu.png)

Select **Apps** in the sidebar, click **Advanced settings**, and turn on the **Developer mode** toggle.

![ChatGPT — Developer mode enabled](/help/assets/guide-test-chatgpt/chatgpt-developer-mode.png)

### Add your app

Go to **Settings → Apps** and click **Create app**.

![ChatGPT — Create app dialog](/help/assets/guide-test-chatgpt/chatgpt-create-app.png)

Paste the MCP server URL you copied from LLM Apps, set **Authentication** to *No Auth*, check the acknowledgement checkbox, and click **Create**. Your app appears under **Enabled apps** with a **DEV** badge.

![ChatGPT — app enabled](/help/assets/guide-test-chatgpt/chatgpt-app-enabled.png)

### Run a test conversation

Start a new conversation, attach your app using the **+** button or by typing **@** followed by your app name, then ask a question that matches one of your configured actions.

![ChatGPT — select app from menu](/help/assets/guide-test-chatgpt/chatgpt-select-app.png)

ChatGPT invokes your handler and renders the EDS widget alongside a natural language response.

![ChatGPT — action result](/help/assets/guide-test-chatgpt/chatgpt-response.png)
