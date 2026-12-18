---
title: An overview of Adobe LLM Apps
description: Learn what Adobe LLM Apps is, how it works, and how to start building your app.
---

# Adobe LLM Apps - An Overview {#adobe-llm-apps-an-overview}

## What is [!DNL Adobe LLM Apps]?

>[!NOTE]
>
>Adobe LLM Apps is available to all AEM as a Cloud Service and AEM 6.5 AMS customers.

[!DNL Adobe LLM Apps] lets your brand offer useful actions—such as product discovery, availability checks, or service bookings—inside supported AI assistants such as [!DNL ChatGPT] and [!DNL Claude].

**In this guide:** Learn what [!DNL LLM Apps] does, the key concepts behind an app, and how to start building your first app.

>[!VIDEO](https://video.tv.adobe.com/v/3504875/?learn=on&enablevpops)

You can open [!DNL LLM Apps] from [[!DNL AEM Experience Hub]](https://experience.adobe.com/experiencemanager/) or go directly to [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps).


## What you can do with [!DNL LLM Apps]

- **Create brand-owned LLM actions** — Define the specific business flows you want to activate inside AI assistants (for example, *Schedule a Test Drive*, *Compare Products*, *Book a Service*).
- **Build interactive LLM widgets** — Create visual UI components (product cards, booking forms, store locators) managed as AEM components in your git repository, on any supported git platform.
- **Maintain centralized brand governance** — Authors and developers retain full control over all content, copy, and visuals exposed inside the LLM platform, with approvals managed through AEM.
- **Deploy to staging and production** — A controlled deployment pipeline lets you test the experience in a staging environment before promoting to production.
- **Control visibility at the action level** — Enable or disable individual actions, then deploy the app to apply the change.
- **Measure what drives decisions** — Built-in analytics (powered by Adobe Customer Journey Analytics) surface action trigger counts, success rates, abandonment rates, top user prompts, and visibility scores.

## Why [!DNL LLM Apps] matter

LLM interactions are fundamentally different from traditional search. The average LLM session lasts four times longer than a traditional search session. More than 40% of consumers rely on AI tools for complex purchase decisions. Without [!DNL LLM Apps], you might win the mention but lose the customer. [!DNL LLM Apps] ensures your brand is not just visible but actionable at the exact moment a user is ready to decide.

## Key concepts {#key-concepts}

### LLM App

Your branded assistant that users interact with inside [!DNL ChatGPT] or other LLM platforms. It groups together all your actions and deploys as a single unit.

### Action {#actions}

A capability your app offers, such as *Find a distributor* or *Browse products*. The LLM platform invokes an action when a request matches its description. [!DNL LLM Apps] manages action metadata, and the [!DNL GitHub] repository stores the handler code.

### Action handler

The server-side function that runs when the LLM platform invokes an action. Use the handler to validate input, call your APIs, and return text plus structured data.

### Widget {#widgets-eds}

The visual response shown with the LLM's reply, such as a card, carousel, or table. Generated widgets are blocks in an [!DNL Edge Delivery Services] (EDS) repository. In a Playground app, Adobe prepares and hosts the repository for you. Alternatively, connect your own repository.

### MCP server

The endpoint exposed after deployment. A supported LLM platform connects to this endpoint to discover and invoke your actions.

## How it works

You define your brand's capabilities in [!DNL LLM Apps]. The platform makes those capabilities available as actions, and an AI assistant uses the actions to answer customer requests in the conversation.

```
┌────────────────────┐          ┌────────────────────┐          ┌────────────────────┐
│     Your brand     │          │      LLM Apps      │          │    AI assistant    │
│                    │          │                    │          │                    │
│   What you offer   │   ───▶   │  Turns that into   │   ───▶   │ Answers with your  │
│  and how you help  │          │    something AI    │          │    brand, live     │
│  customers today   │          │     can act on     │          │  inside the chat   │
└────────────────────┘          └────────────────────┘          └────────────────────┘
```

For technical details about what to build and how the components work together, see [How an app is wired together](/help/guides/app-architecture.md).

## Get started {#choose-your-journey}

Build your app in three steps:

1. [Create your app](/help/guides/create-app.md). Select **[!UICONTROL Try in Playground]** to get a ready-to-test app built from your website, or **[!UICONTROL Create LLM App]** to use your own repositories added to [!DNL Cloud Manager].
2. [Create your actions](/help/guides/creating-actions.md). A Playground app generates, reviews, and deploys its actions to Stage automatically. For an app with your own repositories, have the platform analyze your website and generate actions, or create them yourself.
3. [Deploy and test the app](/help/guides/deploy-your-app.md). Review the generated work, deploy to Stage, and test in a supported LLM platform.

To create or change an app with your own repositories, you need specific [!DNL Cloud Manager], Admin Console, and AEM permissions; see [Permissions to create and manage apps](/help/guides/permissions.md).

Automatic generation gives you a starting point with sample behavior. Before making the app available to customers, [connect your handlers to your systems](/help/guides/customize-handler.md) and [customize the widgets](/help/guides/widgets.md).

To report on your app in your own [!DNL Adobe Analytics] or [!DNL Customer Journey Analytics], see [Set up Adobe Analytics and Customer Journey Analytics](/help/guides/analytics-setup.md).
