---
title: Prerequisites for Adobe LLM Apps
description: What you need to set up before your Adobe LLM Apps Beta onboarding session.
---

# Prerequisites for Adobe LLM Apps {#prerequisites-for-adobe-llm-apps}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta. 
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

Before your [!DNL Adobe LLM Apps] onboarding session with Adobe, confirm you have the following in place. Where possible, run the verification steps below — the results tell you who needs to be in the room, not whether you can proceed.

## Adobe Developer Console

You need access to the [Adobe Developer Console](https://developer.adobe.com/console) with the **Developer** role (or **System Admin** role) in your Adobe IMS organization. Ensure your organization has access to [[!DNL App Builder]](https://developer.adobe.com/app-builder/docs/intro_and_overview/).

To verify, go to [developer.adobe.com/console](https://developer.adobe.com/console). If you see the Quick Start screen, your permissions are correctly set up.

![Adobe Developer Console — Quick Start screen confirming developer access](/help/assets/overview/dev-console-access-granted.png)

If you see a **Restricted access** message instead, you do not have the Developer role. Invite your IMS organization admin to the onboarding session.

![Adobe Developer Console — Restricted access message](/help/assets/overview/dev-console-access-denied.png)

## [!DNL GitHub]

You need a [!DNL GitHub] account with the following permissions in your organization:

- **Create repositories** — you need to create two repositories in your organization: one for the application code and one for the EDS project. To verify, go to [github.com/new](https://github.com/new) — if you can select your organization from the **Owner** dropdown, you have the permission.

  ![GitHub new repository Owner dropdown showing organization selection](/help/assets/overview/github-repo-owner-dropdown.png)

- **Install [!DNL GitHub] Apps** — you need the appropriate permissions to install a [!DNL GitHub] App on your organization. See [Requirements to install a GitHub App](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party#requirements-to-install-a-github-app).

**Verify your permissions before your onboarding session**

Run this quick check before meeting with Adobe. The result tells you who needs to be in the room — not whether you can proceed.

1. Go to [github.com/new](https://github.com/new), select your organization as the owner, and create a repository named `llm-apps-test`.
2. Go to the [Adobe LLM Apps Permission Checker](https://github.com/apps/adobe-llm-apps-permission-checker/installations/new) installation page and install the app for the `llm-apps-test` repository only.

| Result | What it means | Action |
|---|---|---|
| Both steps succeed | You have the required permissions | You are ready for the onboarding session |
| Step 2 shows **Request** instead of **Install** | You do not have permission to install [!DNL GitHub] Apps | Invite your [!DNL GitHub] organization admin to the onboarding meeting |

Once done, delete the `llm-apps-test` repository and uninstall the permission checker app from your organization settings.

## AEM Sites with [!DNL Edge Delivery Services]

Action widgets are hosted on **Adobe Experience Manager [!DNL Edge Delivery Services] (EDS)**. Your organization needs an AEM Sites license that includes [!DNL Edge Delivery Services]. You must have the **Admin** role in your EDS organization.

To verify, go to the [EDS User Admin tool](https://tools.aem.live/tools/user-admin/index.html), enter your organization name, leave **Site** blank, and click **Fetch Users**. Find your account in the list and confirm it shows the **admin** badge.

![EDS User Admin tool showing a user with the admin role](/help/assets/overview/eds-user-admin.png)

If you do not have an EDS organization yet, no action is needed — one will be created for you during the onboarding process.

## LLM Platform (for testing)

To test your deployed app, you need a supported subscription tier that allows custom MCP apps and **Developer Mode** enabled. For example, [!DNL ChatGPT] requires a **Pro**, **Business**, or **Enterprise / Edu** subscription.
