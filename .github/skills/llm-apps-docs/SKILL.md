---
name: llm-apps-docs
description: Create, review, and validate Adobe LLM Apps documentation, apply its editorial standards, and capture current UI screenshots through browser automation. Use for llm-apps.en articles, navigation, screenshots, and offline review bundles.
---

# LLM Apps Documentation

Create task-oriented, verifiable public documentation for Adobe LLM Apps.

This repository-local Copilot skill lives at `.github/skills/llm-apps-docs/`.

## Source-of-truth order

Use the running UI and environment the user specifies. Otherwise, default to
Production at `https://experience.adobe.com/llm-apps`.
Verify product claims in this order for that environment:

1. The current UI, observed through browser automation.
2. The matching UI and API implementation in the workspace.
3. The current public SDK, runtime, and boilerplate.
4. Existing public documentation

Record the capture date and source environment in the screenshot manifest. Do not
present local or Stage observations as verified Production behavior. If the UI,
implementation, and published guidance disagree, report the mismatch and describe
only the behavior the available evidence supports.

## Start every task

1. Read `help/main-toc/TOC.md`.
2. Read the target article and directly related articles.
3. Classify the content using [content-model.md](content-model.md).
4. Identify UI labels, URLs, commands, and contracts that require verification.
5. Keep the end-to-end sample and terminology consistent across pages.
6. When the task needs UI verification or screenshots, inspect the running UI and capture the images yourself. Ask the user to authenticate or approve resource changes, not to assemble a screenshot pack.

## Authoring rules

- Lead first-time users through **Create your app**. The welcome page offers **[!UICONTROL Try in Playground]** (a Playground app: Adobe hosts the repositories, generates actions from a website, reviews them, and deploys to Stage automatically) and **[!UICONTROL Create LLM App]** (a three-step wizard with the user's own repositories added to Cloud Manager). For apps with their own repositories, **[!UICONTROL Build actions automatically]** and **[!UICONTROL Build my actions]** start website-based action generation afterward, from the app page; continue with **Create actions**.
- Call the Adobe-hosted option the **Playground** (formerly "LLM Apps managed infrastructure" / **Let us handle it**, which no longer exist in the UI). Describe it with the UI's own claims: a ready-to-test app in a sandbox environment that doesn't change the production website, applications, or configurations, and that migrating a Playground app to own repositories is not available yet. Do not make other claims about production eligibility.
- Playground users get repository access themselves under **[!UICONTROL Settings]** > **[!UICONTROL General]** > **[!UICONTROL Repository access]** (GitHub collaborators). Do not tell them to request code access.
- Organize navigation around user journeys and outcomes, not implementation topics.
- Near the beginning of each guide, use **In this guide:** followed by one or two plain-language sentences that explain the task and next step. Prefer "Learn how to..." over future-tense promises. Do not use **Journey:** labels or arrow-separated step lists.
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

## Editorial standards

- Address the reader directly and use imperative instructions: "Select Save", not "You can select Save".
- Put the goal before the action when the purpose needs explanation: "To add a parameter, select Add". Avoid redundant purpose clauses.
- Prefer active voice and present tense. Name the actor when it matters: "The platform generates the handler".
- Replace ambiguous references such as "this", "these", or "it" with a specific noun when the reference is unclear.
- Keep one main idea per sentence. Shorten long sentences and split embedded clauses when the extra detail obscures the task. Preserve necessary conditions and warnings.
- Reduce prepositional chains and dense noun phrases. Prefer "configure app variables for Stage" over "perform the configuration of the variables for the app in Stage".
- Use plain wording instead of idioms, figurative language, or unnecessary phrases. Explain unfamiliar technical terms when the reader first encounters them.
- Check word order, sentence structure, missing or duplicated words, punctuation, and sentence-start capitalization. Keep list items grammatically parallel.
- Match official product names and capitalization: Adobe LLM Apps, Adobe I/O Runtime, Edge Delivery Services, GitHub, ChatGPT, Claude, and Model Context Protocol (MCP). Preserve exact UI labels and code spelling even when they differ from prose conventions.
- Use inclusive, respectful language. Avoid stereotypes, gender assumptions, stigmatizing metaphors, and wording that assumes every reader has the same abilities or experience. Use terms such as "allowlist" and "blocklist" where accurate; do not rename literal APIs, branches, commands, or code identifiers for an editorial preference.
- Keep modal verbs when they express real optionality, capabilities, permissions, conditions, uncertainty, or host variation. Do not turn an estimate into a guarantee or a recommendation into a requirement.
- Preserve exact UI labels, commands, code examples, identifiers, technical contracts, and PM-approved copy during an editorial pass.
- Use automated findings as review signals, not mandatory substitutions. Locate the flagged sentence, fix the actual issue, or retain meaningful wording with a reason. A generic grammar category or aggregate score is not enough to identify a specific error. Do not claim an improved score without running the same evaluator.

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

Capture screenshots yourself with the available browser automation. Follow
[screenshots.md](screenshots.md) for browser setup, authentication, safe navigation,
stability checks, sanitization, and image review. Use
[screenshot-manifest.md](screenshot-manifest.md) for current checkpoints and filenames.

1. Open the requested running UI and pause for the user to authenticate.
2. Reuse an approved documentation fixture and inspect the required UI states.
3. Capture stable screenshots into the ignored `docs-captures/<run-id>/` directory. Do not wait for a user-created capture pack.
4. Crop or mask safe copies for `help/assets/`, then inspect every final image visually.
5. Match the article, exact UI labels, and alt text to the observed state.
6. Validate links and assets, and inspect the rendered review site.

Ask before creating apps or repositories, starting generation, validating a
repository that may receive boilerplate files, saving settings, merging generated
pull requests, deploying, deleting, or changing access. Keep authentication and
privileged consent with the user. Never inspect or export credentials, tokens,
cookies, or browser storage, and never run a mutating capture flow without approval.

If automation, access, or a required state is unavailable, report the specific
blocker. Do not invent a screenshot, silently reuse an outdated image, or present
source-only verification as a fresh UI capture. Preserve existing source captures.

## Build a review archive

Generate a shareable offline HTML site and ZIP archive:

```bash
node .github/skills/llm-apps-docs/scripts/build_review_bundle.mjs
```

The build is written beside the repository, not inside it. It includes only
published articles and sanitized assets, converts Experience League directives
for offline review, and notes that its styling is not the final Experience
League rendering.

## Validate

Run:

```bash
python3 .github/skills/llm-apps-docs/scripts/validate_docs.py
```

Fix every missing internal article, missing asset, invalid root-relative path, and missing frontmatter field before handing off.

Also check:

- UI labels and screenshots match the recorded source environment.
- Script and widget URL examples agree across guides and reference.
- Commands match the current boilerplate.
- New pages are linked from the TOC unless intentionally marked `hidefromtoc: true`.
- The Adobe article validation workflow passes when available.

## Supporting references

- [Content model and terminology](content-model.md)
- [Agent-driven screenshot procedure](screenshots.md)
- [Screenshot manifest](screenshot-manifest.md)
