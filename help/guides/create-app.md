---
title: Create an App
description: Learn how to create your first LLM App and link it to your GitHub repository.
---

# Create an App

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta. 
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

>[!NOTE]
>
>If you are a **Beta program participant**, use the [Beta Onboarding guide](/help/beta-onboarding/beta-onboarding.md) instead — it covers the full setup end-to-end for your specific app.

>[!NOTE]
>
>Before you begin, make sure all [prerequisites](/help/overview/overview.md#prerequisites) are met.

This guide walks you through creating your first [!DNL Adobe LLM Apps] — from the empty state to a fully configured project linked to your [!DNL GitHub] repository.

## Open [!DNL LLM Apps]

Navigate to [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps). If no app has been created yet, you see the first-load page with a prompt to create your first app.

![Apps page — no apps created yet](/help/assets/guide-create-app/first-load.png)

The left sidebar lets you navigate between **[!UICONTROL Apps]** and **[!UICONTROL Actions]**. Click **[!UICONTROL Create App]** to start.

## Fill in app details

The Create App dialog opens fullscreen.

![Create App dialog](/help/assets/guide-create-app/app-details-1.png)

Enter the following:

- **[!UICONTROL LLM App Name]** (required) — the display name for your app. Only letters, numbers, and spaces are allowed.
- **[!UICONTROL LLM App description]** — a short description of what your app does. For example, *Helps users discover products and book services through an LLM platform*.
- **[!UICONTROL Your website]** (required) — the URL of your brand website. [!DNL LLM Apps] uses this to create pre-configured actions automatically.

## Select an analytics data region

Choose the region where analytics data for this app will be stored.

>[!IMPORTANT]
>
>The analytics data region cannot be changed after the app is created.

![Analytics data region dropdown](/help/assets/guide-create-app/app-details-analytics-dropdown.png)

The **Analytics region** dropdown defaults to **United States (US)**. The available options are **United States (US)** and **Europe (EU)**. Select the region that best matches your data residency requirements before proceeding.

## Link a [!DNL GitHub] repository

Below the app details, you can link a [!DNL GitHub] repository. This repository is where your action handler code lives — JavaScript functions under an `actions/` folder that run on [!DNL Adobe I/O Runtime] when the LLM platform invokes your app.

If this is your first time, no repositories appear in the list. You need to install the **[!DNL Adobe LLM Apps Link]** [!DNL GitHub] App on your organization:

1. Click **Manage Repos on Github** at the bottom of the dialog.
2. This opens the [!DNL Adobe LLM Apps Link] [!DNL GitHub] App page in a new tab.

   ![Adobe LLM Apps Link — GitHub App install page](/help/assets/guide-create-app/github-app-install.png)

3. Click **[!UICONTROL Install]** and select your [!DNL GitHub] organization.
4. Under **[!UICONTROL Repository access]**, choose **Only select repositories** and select the repository that will host the app code.

   ![Adobe LLM Apps Link — repository access](/help/assets/guide-create-app/github-repo-access.png)

5. Click **[!UICONTROL Save]**. Return to the Create App dialog — your repository now appears in the **Select repository** dropdown.
6. Pick the repository you want to use.

![Create App dialog — repository linked](/help/assets/guide-create-app/app-details-repo-linked.png)

>[!NOTE]
>
>You can skip linking a repository during app creation and do it later from app settings. However, you cannot deploy until a repository is linked.

## Create the app

Click **[!UICONTROL Create App]**. A loading screen appears while the project is being created in Developer Console.

![Creating app — loading screen](/help/assets/guide-create-app/app-loading.png)

Once complete, you are redirected to the **App Detail** page.

## The App Detail page

The App Detail page is the central hub for managing your app.

![App Detail page — top sections](/help/assets/guide-create-app/app-detail-top.png)

### App banner

![App Banner](/help/assets/guide-create-app/app-banner.png)

The colored banner at the top shows the currently selected app — including the app avatar, name, description, and a dropdown to switch between apps. The banner stays fixed at the top when you scroll.

### Page title and actions

![App Banner](/help/assets/guide-create-app/page-title.png)

Below the banner you see the app name as a heading, with the following action buttons:

- **...** (more actions) — create a new app or delete the current one.
- **[!UICONTROL Settings]** — configure the linked repository and other options.
- **[!UICONTROL Deploy]** — deploy your app to [!DNL Adobe I/O Runtime] (disabled until a repository is linked).

### App info card

![App info card](/help/assets/guide-create-app/app-info-card.png)

This card summarizes your app's key metadata: name, description, status badge (**Not deployed** or **Deployed**), App ID, and creation date. It also shows the two linked repositories:

- **Handler repo** — where the action handler code lives (JavaScript functions on [!DNL Adobe I/O Runtime]).
- **EDS repo** — where the widget UI lives (blocks and styles served by [!DNL Edge Delivery Services]).

### Actions, Test the app, and Deployment history

![App Detail page — bottom sections](/help/assets/guide-create-app/app-detail-bottom.png)

Below the info card you find three sections:

- **[!UICONTROL Actions]** — lists the action handlers defined for your app. Click **Go to Actions** to navigate to the Actions page.
- **[!UICONTROL Test the app]** — after deployment, displays the MCP server URLs for Staging and Production environments.
- **Deployment history** — tracks every deployment across environments with status and date.

## Next steps

- [Guide: Create an Action](/help/guides/create-action.md) — Define an action with metadata and widget settings.

