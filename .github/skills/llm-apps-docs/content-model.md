# Content model and terminology

## Content types

### Tutorial

Teaches a new user through one complete, successful journey.

- State the outcome and prerequisites.
- Use one sample app and one sequence.
- Explain only concepts needed at each step.
- End with a working result and clear next steps.

First-run journey: `help/guides/create-app.md` (infrastructure setup), then `help/guides/creating-actions.md` (action generation and review).

### Concept

Explains how parts relate without becoming a procedure or field catalog.

- Focus on mental models and ownership boundaries.
- Explain what each part does, how the user experiences it, and where to make changes.
- Keep build tools, file paths, protocol calls, and code contracts in the linked technical guides or reference, not the general overview.
- Use a small diagram when it improves understanding.
- Preserve useful existing diagrams when simplifying a page; simplify the labels rather than removing the visual explanation.
- Link to tutorials, how-to guides, and reference.

### How-to guide

Helps an informed user complete one task.

- Start with the desired outcome.
- Include only prerequisites specific to the task.
- Prefer one recommended path.
- Link to reference for exhaustive fields.

Examples: create an action from scratch, customize a widget, bring an EDS project, deploy, and test.

### Reference

Provides factual information that users consult while working.

- Organize by the product or code surface.
- Define every field, contract, command, limit, and status precisely.
- Avoid tutorial narration and repeated examples.

### Troubleshooting

Starts from an observable symptom.

- Describe likely causes.
- Give safe diagnostic steps.
- Avoid asking users to reveal credentials or sensitive logs.

## Canonical terminology

- **Adobe LLM Apps** — full product name on first mention.
- **LLM App** — one app managed by the product.
- **Playground** — the Adobe-hosted option: **Try in Playground** on the welcome page, or **Create a Playground app** in the app menu. Adobe creates and hosts the GitHub repositories, generates actions from the website, reviews them, and deploys to Stage. Formerly "LLM Apps managed infrastructure" (**Let us handle it**); do not use the old terms. Use the UI's own description (sandbox environment; migration not available yet) and make no other production-eligibility claims.
- **Create LLM App** — welcome-page entry for an app with your own repositories added to Cloud Manager (wizard: Action infrastructure setup → Widget infrastructure setup → App details). Not a requirement to write actions manually; the default path starts with two empty repositories that the platform initializes, and compatible existing projects are optional.
- **Repository access** — Settings > General section where Playground apps invite GitHub collaborators (Can edit / Can view, up to 10).
- **Build actions automatically** — recommended action-creation choice on the app page of an app with your own repositories.
- **Build my actions** — button that starts website-based action generation.
- **Action** — capability exposed to the LLM platform.
- **Action metadata** — name, description, schema, annotations, visibility, and widget configuration stored by LLM Apps.
- **Visibility** — the app page's action on/off switch. It controls whether the next deployment includes the action. The action editor has no separate Enabled switch; its model and widget exposure settings serve a different purpose.
- **Action handler** — server-side function in the handler repository.
- **Code identifier** — immutable action identifier used in MCP calls, distinct from the display name. Generated handler and block folder names use a hyphenated form; the runtime also resolves underscores in the identifier to hyphens in handler paths.
- **Handler repository** — repository containing handlers and tests, selected during **Action infrastructure setup** when connecting your own repositories.
- **EDS repository** — repository containing widget blocks and content.
- **Widget** — visual response rendered in the LLM platform.
- **`structuredContent`** — structured action-result data used by the widget. Do not describe it as private, model-invisible, or token-free; it is part of the MCP result delivered to the host.
- **MCP server URL** — deployed endpoint registered with an LLM platform.
- **ChatGPT plugin** — the ChatGPT integration created from an MCP server URL.
- **Staging** and **Production** — deployment environments.

Avoid switching between “tool” and “action” in user-facing prose unless explaining an MCP protocol detail.

The product is platform-agnostic: its MCP server works with any supported LLM platform, not only ChatGPT. Use "a supported LLM platform such as ChatGPT" (or similar) for general or illustrative claims. Name ChatGPT alone only in content that is genuinely ChatGPT-specific today — the Test in ChatGPT guide, its direct cross-links, and ChatGPT-specific reference or troubleshooting content.

## Recommended reader sequence

1. Overview.
2. Create an app: a Playground app (actions generated and deployed to Stage automatically) or an app with your own repositories.
3. For an app with your own repositories, start website-based action generation from the app page. Review the generated actions.
4. Deploy to Stage and test in a supported LLM platform.
5. Customize generated handlers and widgets.
6. Deploy the customized app to Production.

Creating an action from scratch and bringing an EDS project are advanced branches, not the default first-run journey.

The BYO EDS guide is currently hidden from the TOC with `hidefromtoc: true`.
Preserve that status unless the user asks to restore the navigation entry.
