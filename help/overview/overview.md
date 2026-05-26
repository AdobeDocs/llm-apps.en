---
title: Overview
description: Learn what Adobe LLM Apps is, how it works, and what you need to get started.
---

>[!NOTE]
>
>[!DNL Adobe LLM Apps] is currently in Beta. Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

## What is [!DNL Adobe LLM Apps]?

[!DNL Adobe LLM Apps] lets your brand expose key actions — like product discovery, availability checks, or service bookings — directly inside AI assistants like [!DNL ChatGPT] or Claude. Instead of being passively mentioned in AI-generated answers, your brand can guide customers through real business flows without them ever leaving the conversation.

[!DNL LLM Apps] is available at [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps).

## What you can do with [!DNL LLM Apps]

- **Create brand-owned LLM actions** — Define the specific business flows you want to activate inside AI assistants (for example, *Schedule a Test Drive*, *Compare Products*, *Book a Service*).
- **Build interactive LLM widgets** — Create visual UI components (product cards, booking forms, store locators) managed as AEM components in your [!DNL GitHub] repository.
- **Maintain centralized brand governance** — Authors and developers retain full control over all content, copy, and visuals exposed inside the LLM platform, with approvals managed through AEM.
- **Deploy to staging and production** — A controlled deployment pipeline lets you test the experience in a staging environment before promoting to production.
- **Control visibility at the action level** — After deployment, individual actions can be toggled on or off without redeploying the entire app.
- **Measure what drives decisions** — Built-in analytics (powered by Adobe Customer Journey Analytics) surface action trigger counts, success rates, abandonment rates, top user prompts, and visibility scores.

## Why [!DNL LLM Apps] matter

LLM interactions are fundamentally different from traditional search. The average [!DNL ChatGPT] session lasts four times longer than a traditional search session. More than 40% of consumers rely on AI tools for complex purchase decisions. Without [!DNL LLM Apps], you might win the mention but lose the customer. [!DNL LLM Apps] ensures your brand is not just visible but actionable at the exact moment a user is ready to decide.

## Key concepts

**LLM App** — your branded assistant that users interact with inside [!DNL ChatGPT] or other LLM platforms. It groups together all your actions and deploys as a single unit.

**Action** — a capability your app offers. For example, "Find a distributor" or "Browse products". Each action is invoked by the LLM when the user asks a relevant question. Every action has two parts: metadata (name, description, parameters) managed in the [!DNL LLM Apps] UI, and a handler (your code) in [!DNL GitHub].

**Action handler** — the code that runs when an action is invoked. It can call your APIs, fetch live data, or return static data. Handlers live in your [!DNL GitHub] repository at `actions/<name>/index.js`.

**Widget** — the visual response shown to the user — a card, carousel, table, or any custom UI rendered alongside the LLM's text reply. Widgets are HTML pages hosted on an [!DNL Edge Delivery Services] (EDS) site.

## How it works

The diagram below shows how the pieces fit together — from defining an app in the UI to seeing results live in the LLM platform.

```
┌─────────────────────────────────────────────────────────────┐
│                      LLM Apps UI                            │
│  ┌──────────┐   ┌──────────┐   ┌───────────────────────┐    │
│  │   App    │──▶│ Actions  │──▶│ Metadata + Widget cfg │    │
│  └──────────┘   └──────────┘   └───────────┬───────────┘    │
└─────────────────────────────────────────── │ ────────────-──┘
                                             │ deploy
                                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  Adobe I/O Runtime                          │
│               MCP Server (auto-generated)                   │
│  ┌───────────────┐ ┌──────────────────┐ ┌───────────────┐   │
│  │ search-       │ │ get-product-     │ │ find-where-   │   │
│  │ products      │ │ details          │ │ to-buy        │   │
│  └───────────────┘ └──────────────────┘ └───────────────┘   │
└──────────────────────────────┬──────────────────────────────┘
                               │ MCP protocol
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                        ChatGPT                              │
│  Conversation                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  EDS Widget                                           │  │
│  │  Product carousel, store locator, detail card ...     │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Adobe Developer Console

You need access to the [Adobe Developer Console](https://developer.adobe.com/console) with the **Developer** role (or **System Admin** role) in your Adobe IMS organization. Ensure your organization has access to [[!DNL App Builder]](https://developer.adobe.com/app-builder/docs/intro_and_overview/).

To verify, go to [developer.adobe.com/console](https://developer.adobe.com/console). If you see the Quick Start screen, your permissions are correctly set up.

![Adobe Developer Console — Quick Start screen confirming developer access](/help/assets/overview/dev-console-access-granted.png)

If you see a **Restricted access** message instead, you do not have the Developer role. Contact your IMS organization admin to request access.

![Adobe Developer Console — Restricted access message](/help/assets/overview/dev-console-access-denied.png)

### AEM Sites with [!DNL Edge Delivery Services]

Action widgets are hosted on **Adobe Experience Manager [!DNL Edge Delivery Services] (EDS)**. Your organization needs an AEM Sites license that includes [!DNL Edge Delivery Services]. You must have the **Admin** role in your EDS organization.

To verify, go to the [EDS User Admin tool](https://tools.aem.live/tools/user-admin/index.html), enter your organization name, leave **Site** blank, and click **Fetch Users**. Find your account in the list and confirm it shows the **admin** badge.

![EDS User Admin tool showing a user with the admin role](/help/assets/overview/eds-user-admin.png)

### [!DNL GitHub]

You need a [!DNL GitHub] account with the following permissions in your organization:

- **Create repositories** — you need to create two repositories in your organization: one for action handler code and one for the EDS widget site. To verify, go to [github.com/new](https://github.com/new) — if you can select your organization from the **Owner** dropdown, you have the permission.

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

### LLM Platform (for testing)

To test your deployed app, you need a supported subscription tier that allows custom MCP apps and **Developer Mode** enabled. For example, [!DNL ChatGPT] requires a **Pro**, **Business**, or **Enterprise / Edu** subscription.

## Get started

Choose the path that matches your situation:

| | **Beta participant** | **General availability** |
|---|---|---|
| **You have** | You participate in the Beta program and have received an application code archive, an EDS project archive, and an app configuration reference from Adobe | A use case in mind — Adobe guides you through building and deploying your app |
| **Start here** | [Beta Onboarding](/help/beta-onboarding/beta-onboarding.md) | [Create an App](/help/guides/create-app.md) |

