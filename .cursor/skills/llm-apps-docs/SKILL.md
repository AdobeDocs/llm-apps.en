---
name: llm-apps-docs
description: Create, update, review, and validate Adobe LLM Apps public documentation and screenshots. Use whenever editing llm-apps.en articles, its Experience League TOC, onboarding-agent guidance, EDS widget docs, production-readiness guidance, or documentation screenshots.
---

# LLM Apps Documentation

Create task-oriented, verifiable public documentation for Adobe LLM Apps.

## Source-of-truth order

Verify product claims in this order:

1. Current Production UI at `https://experience.adobe.com/#/@llmapps/llm-apps/`
2. Current UI and API implementation available in the workspace
3. Current public SDK and boilerplate behavior
4. Existing public documentation

If Production conflicts with source or plans, document Production and report the mismatch. Do not publish an upcoming workflow as currently available.

## Start every task

1. Read `help/main-toc/TOC.md`.
2. Read the target article and directly related articles.
3. Classify the content using [content-model.md](content-model.md).
4. Identify UI labels, URLs, commands, and contracts that require verification.
5. Keep the end-to-end sample and terminology consistent across pages.

## Authoring rules

- Lead first-time users through **Infrastructure setup**, then **Create actions**. The create-app wizard sets up infrastructure only; **[!UICONTROL Build actions automatically]** and **[!UICONTROL Build my actions]** start website-based action generation afterward, from the app page. Use **Adobe managed infrastructure** for the option labeled **[!UICONTROL Let us handle it]** in the UI.
- Organize navigation around user journeys and outcomes, not implementation topics.
- Near the beginning of each guide, use **In this guide:** followed by one or two plain-language sentences explaining what the reader will do and the next step. Do not use **Journey:** labels or arrow-separated step lists.
- Do not use internal codenames (for example, "Onboarding Agent") in customer-facing docs — that capability is never exposed in the product UI. Describe it generically (for example, "the platform") and use exact current UI copy such as **[!UICONTROL Build my actions]** for controls.
- [!DNL Adobe LLM Apps] is platform-agnostic — its MCP server works with any supported LLM platform, not only [!DNL ChatGPT]. Do not phrase general or illustrative claims as if [!DNL ChatGPT] were the only target (for example, prefer "a supported LLM platform such as [!DNL ChatGPT]" over "ChatGPT" alone). Only name [!DNL ChatGPT] explicitly in content that is genuinely and currently [!DNL ChatGPT]-specific: the dedicated [Test in ChatGPT guide](/help/guides/test-in-chatgpt.md), its direct cross-links/procedural steps, and [!DNL ChatGPT]-specific reference or troubleshooting content.
- Explain a technical concept when the user first encounters it; link to deeper concept or reference material.
- Keep tutorials linear, how-to guides task-focused, and reference pages factual.
- Include only information the reader needs for the current task; prefer short, direct sentences.
- Use one representative app across the journey.
- Distinguish generated scaffold from production-ready integration.
- Avoid internal worker names, database fields, implementation tickets, and unstable pipeline details.
- Do not duplicate field tables across guides; link to reference.
- Preserve Experience League frontmatter and directives: `[!DNL]`, `[!UICONTROL]`, `[!IMPORTANT]`, `[!NOTE]`, and `[!TIP]`.
- Use root-relative internal links: `/help/...`.
- Use sentence case for titles and headings unless a product label requires otherwise.
- Use descriptive image alt text that explains the screen and state.

## Protected PM-approved narrative

In `help/overview/overview.md`, these sections are PM-approved:

- **What you can do with LLM Apps**
- **Why LLM Apps matter**

Preserve their headings, bullet points, wording, order, and claims verbatim.
Do not shorten, rewrite, reorganize, or remove them during general documentation
updates. Change either section only when the user explicitly requests it and
confirms that the new copy is PM-approved.

## Security requirements

- Never include credentials, tokens, private URLs, personal data, internal hostnames, or customer identifiers.
- Show secrets loaded from managed configuration, never hardcoded.
- Require HTTPS for external services.
- Validate external input and upstream responses.
- Render external values with safe DOM APIs; do not recommend interpolating them into `innerHTML`.
- Recommend least-privilege GitHub App, API, CSP, CORS, and browser permissions.
- Use safe user-facing errors and avoid logging sensitive data.

## Screenshot workflow

For new or refreshed images, follow [screenshots.md](screenshots.md) and [screenshot-manifest.md](screenshot-manifest.md).

The default workflow uses a user-created Production capture pack:

1. Look for screenshots under `docs-captures/<run-id>/`, or use the folder supplied by the user.
2. Inventory and visually inspect every PNG, JPEG, and WebP file; do not rely on its filename alone.
3. Match screenshots to manifest states using visible UI content.
4. Report missing, duplicate, ambiguous, stale, or unsafe captures before changing documentation.
5. Preserve source captures unchanged.
6. Create sanitized final copies, using the stable manifest filenames under `help/assets/`.
7. Update the tutorial and related guides to match the actual captured Production workflow.
8. Add accurate alt text and run documentation validation.

Agent-guided browser capture remains an optional fallback. Do not store browser state or credentials, and do not run production-mutating screenshot capture in CI.

When asked to “update docs from screenshots”:

- Treat the newest explicitly selected capture folder as the source.
- Ask only when the app flow or screenshot mapping is genuinely ambiguous.
- Never commit raw capture folders.
- Never delete or modify source captures without explicit approval.
- If sensitive information cannot be removed without obscuring the task, request a safe recapture.

## Build a review archive

Generate a shareable offline HTML site and ZIP archive:

```bash
node .cursor/skills/llm-apps-docs/scripts/build_review_bundle.mjs
```

The build is written beside the repository, not inside it. It includes only
published articles and sanitized assets, converts Experience League directives
for offline review, and notes that its styling is not the final Experience
League rendering.

## Validate

Run:

```bash
python3 .cursor/skills/llm-apps-docs/scripts/validate_docs.py
```

Fix every missing internal article, missing asset, invalid root-relative path, and missing frontmatter field before handing off.

Also check:

- UI labels and screenshots match Production.
- Script and widget URL examples agree across guides and reference.
- Commands match the current boilerplate.
- New pages are linked from the TOC.
- The Adobe article validation workflow passes when available.

## Supporting references

- [Content model and terminology](content-model.md)
- [Production screenshot procedure](screenshots.md)
- [Screenshot manifest](screenshot-manifest.md)
