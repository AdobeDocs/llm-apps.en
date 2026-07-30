---
title: An overview of Adobe LLM Apps
description: Learn what Adobe LLM Apps is, how it works, and what you need to get started.
---

# Adobe LLM Apps - An Overview {#adobe-llm-apps-an-overview}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta. 
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

## What is [!DNL Adobe LLM Apps]?

[!DNL Adobe LLM Apps] lets your brand offer useful actions—such as product discovery, availability checks, or service bookings—inside AI assistants such as [!DNL ChatGPT].

[!DNL LLM Apps] is available at [experience.adobe.com](https://experience.adobe.com/#/@llmapps/llm-apps/).

## What you can do with [!DNL LLM Apps]

- **Create brand-owned LLM actions** — Define the specific business flows you want to activate inside AI assistants (for example, *Schedule a Test Drive*, *Compare Products*, *Book a Service*).
- **Build interactive LLM widgets** — Create visual UI components (product cards, booking forms, store locators) managed as AEM components in your [!DNL GitHub] repository.
- **Maintain centralized brand governance** — Authors and developers retain full control over all content, copy, and visuals exposed inside the LLM platform, with approvals managed through AEM.
- **Deploy to staging and production** — A controlled deployment pipeline lets you test the experience in a staging environment before promoting to production.
- **Control visibility at the action level** — After deployment, individual actions can be toggled on or off without redeploying the entire app.
- **Measure what drives decisions** — Built-in analytics (powered by Adobe Customer Journey Analytics) surface action trigger counts, success rates, abandonment rates, top user prompts, and visibility scores.

## Why [!DNL LLM Apps] matter

LLM interactions are fundamentally different from traditional search. The average LLM session lasts four times longer than a traditional search session. More than 40% of consumers rely on AI tools for complex purchase decisions. Without [!DNL LLM Apps], you might win the mention but lose the customer. [!DNL LLM Apps] ensures your brand is not just visible but actionable at the exact moment a user is ready to decide.

## Key concepts {#key-concepts}

### LLM App

Your branded assistant that users interact with inside [!DNL ChatGPT] or other LLM platforms. It groups together all your actions and deploys as a single unit.

### Action {#actions}

A capability your app offers, such as *Find a distributor* or *Browse products*. The LLM platform invokes an action when a request matches its description. Action metadata is managed in [!DNL LLM Apps], while its handler is code in your [!DNL GitHub] repository.

### Action handler

The server-side function that runs when an action is invoked. It can validate input, call your APIs, and return text plus structured data.

### Widget {#widgets-eds}

The visual response shown with the LLM's reply, such as a card, carousel, or table. Generated widgets are blocks in an [!DNL Edge Delivery Services] (EDS) repository that you own.

### MCP server

The endpoint exposed after deployment. A supported LLM platform connects to this endpoint to discover and invoke your actions.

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

## Requirements {#requirements}

Complete all of the following requirements before creating an app.

### Adobe Developer Console

Your Adobe IMS organization must have access to [[!DNL App Builder]](https://developer.adobe.com/app-builder/docs/intro_and_overview/). You need the **Developer** or **System Admin** role.

To verify your access, open [Adobe Developer Console](https://developer.adobe.com/console). The Quick Start screen confirms that you have the required access.

![Adobe Developer Console — Quick Start screen confirming developer access](/help/assets/overview/dev-console-access-granted.png)

If you see **Restricted access**, contact your IMS organization administrator and request the Developer role.

![Adobe Developer Console — Restricted access message](/help/assets/overview/dev-console-access-denied.png)

### [!DNL GitHub]

You need a [!DNL GitHub] account that **can** do the following. This is a permission check — do not install anything yet:

- Create two repositories in the account or organization that will own the app.
- Install the Adobe LLM Apps [!DNL GitHub] App, or has an organization administrator who can approve its installation.
- Install AEM Code Sync for the EDS repository, or has an organization administrator who can approve its installation.

To verify repository creation access, open [github.com/new](https://github.com/new) and confirm that the intended account or organization appears under **Owner**.

![GitHub — select a repository owner](/help/assets/overview/github-repo-owner-dropdown.png)

For organization-owned repositories, an organization administrator might need to approve the [!DNL GitHub] Apps. Grant each app access only to the repositories used by the LLM App.

>[!NOTE]
>
>This is a permission check, not a setup step. Do not install either [!DNL GitHub] App yet — [Create your first app automatically](/help/guides/create-app.md) walks you through installing each one, scoped to the exact repositories you create, at the point where it is needed.

### AEM Sites with Edge Delivery Services

Your organization needs an Adobe Experience Manager Sites license that includes Edge Delivery Services (EDS). You also need administrator access to the EDS site created from the widget repository.

To verify access, open the [EDS User Admin tool](https://tools.aem.live/tools/user-admin/index.html), enter the organization name, and fetch the users. Confirm that your account has the **admin** badge.

### Website

You need a public HTTPS website that represents the products, services, or tasks that the app should support. The platform analyzes this website to propose actions and create representative sample data.

Do not use a website that exposes confidential or access-controlled information.

### [!DNL ChatGPT] or [!DNL Claude] for testing

To complete the getting-started tutorial, use a supported [!DNL ChatGPT] plan with developer mode enabled, or a supported [!DNL Claude] plan with custom connectors enabled. Workspace or organization administrators can restrict access. See [Test in ChatGPT](/help/guides/test-in-chatgpt.md#plan-requirements) or [Test in Claude](/help/guides/test-in-claude.md#plan-requirements).

## Choose your journey {#choose-your-journey}

### 1. Build and launch your first app

Start with [Build and launch your first app](/help/guides/create-app.md). This journey begins with two empty repositories and ends with a production-ready app tested as a plugin in a supported LLM platform such as [!DNL ChatGPT].

### 2. Customize the generated app

Choose this journey when the platform created the app automatically and you want to replace sample behavior:

1. [Customize the generated handlers](/help/guides/customize-handler.md) to connect your APIs and define the data returned by each action.
2. [Customize the generated widgets](/help/guides/widgets.md) to use that data and apply your interactions and design.

### 3. Add a new action from scratch

Choose [Add a new action from scratch](/help/guides/create-action.md) to define new metadata, write the handler, connect a widget, test, and deploy the action.

### 4. Connect an existing EDS project

Choose [Connect an existing EDS project](/help/guides/bring-your-own-eds.md) when you already have an EDS site or did not build the app automatically.

Every journey uses the shared [deployment](/help/guides/deploy-your-app.md) step, then [ChatGPT plugin testing](/help/guides/test-in-chatgpt.md) or [Claude connector testing](/help/guides/test-in-claude.md).

