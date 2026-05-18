---
title: Overview
description: Learn what Adobe LLM Apps is, how it works, and what you need to get started.
---

# Overview

>[!NOTE]
>
>Adobe LLM Apps is currently in Beta. Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

## What is Adobe LLM Apps?

Adobe LLM Apps lets your brand expose key actions — like product discovery, availability checks, or service bookings — directly inside AI assistants like LLM platforms (ChatGPT, Claude). Instead of being passively mentioned in AI-generated answers, your brand can guide customers through real business flows without them ever leaving the conversation.

LLM Apps is available at [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps).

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

Key ideas:

- An **app** is a container that groups related actions together and maps to a project in Adobe Developer Console.
- An **action** has two halves: **metadata** (name, description, input schema, widget settings) managed in the LLM Apps UI; and a **handler** (a JavaScript function) that lives in your GitHub repository.
- At deploy time, the pipeline merges metadata with your handler code, bundles everything with webpack, and deploys a single MCP server to Adobe I/O Runtime.
- **Widgets** are visual responses rendered inside the LLM platform — product carousels, store locator maps, detail cards. They are hosted on a separate Edge Delivery Services (EDS) repository.

The platform manages two repositories per app:

| Repository | Purpose |
|-----------|---------|
| **Handler repo** | Action handler code — `actions/<name>/index.js`, server, webpack config |
| **EDS repo** | Widget UI — blocks, styles, `aem-embed.js` entry script |

You own the handler code and widget blocks. Everything else — MCP protocol handling, action discovery, metadata delivery, deployment pipeline — is managed by the platform.

## What you can do with LLM Apps

- **Create brand-owned LLM actions** — Define the specific business flows you want to activate inside AI assistants (for example, *Schedule a Test Drive*, *Compare Products*, *Book a Service*).
- **Build interactive LLM widgets** — Create visual UI components (product cards, booking forms, store locators) managed as AEM components in your GitHub repository.
- **Maintain centralized brand governance** — Authors and developers retain full control over all content, copy, and visuals exposed inside the LLM platform, with approvals managed through AEM.
- **Deploy to staging and production** — A controlled deployment pipeline lets you test the experience in a staging environment before promoting to production.
- **Control visibility at the action level** — After deployment, individual actions can be toggled on or off without redeploying the entire app.
- **Measure what drives decisions** — Built-in analytics (powered by Adobe Customer Journey Analytics) surface action trigger counts, success rates, abandonment rates, top user prompts, and visibility scores.

## Why LLM Apps matter

LLM interactions are fundamentally different from traditional search. The average ChatGPT session lasts four times longer than a traditional search session. More than 40% of consumers rely on AI tools for complex purchase decisions. Without LLM Apps, you might win the mention but lose the customer. LLM Apps ensures your brand is not just visible but actionable at the exact moment a user is ready to decide.

## Prerequisites

### Adobe Developer Console

You need access to the [Adobe Developer Console](https://developer.adobe.com/console) with the **Developer** role (or **System Admin** role) in your Adobe IMS organization. Your organization must have a purchased **App Builder** license.

If you do not have Developer access, contact your organization's system administrator to assign the Developer role through the [Admin Console](https://adminconsole.adobe.com/).

### AEM Sites with Edge Delivery Services

Action widgets are hosted on **Adobe Experience Manager Edge Delivery Services (EDS)**. Your organization needs an AEM Sites license that includes Edge Delivery Services. For more information, see the [AEM Sites and Edge Delivery Services](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/sites-and-edge) documentation.

### GitHub

You need a GitHub organization with at least one repository for action handler code and a second repository for the EDS widget site.

### LLM Platform (for testing)

To test your deployed app in an LLM platform, you need a supported subscription tier that allows custom MCP apps, plus **Developer Mode** enabled in the LLM platform settings. For example, ChatGPT requires a **Pro**, **Business**, or **Enterprise / Edu** subscription.

## Get started

**[Core Concepts](/help/concepts/concepts.md)**
Understand apps, actions, widgets, and the deployment model.

To get started with LLM Apps, there are two ways:

**[Quickstart (Beta)](/help/quickstart/quickstart.md)**
A condensed guide for customers who are part of the LLM Apps Beta program.

**[Create an App](/help/guides/create-app.md)**
The step-by-step guide for creating an app, linking your GitHub repository, and going live. This is the recommended path for all customers.
