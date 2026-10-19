# Production screenshot procedure

Use this procedure to capture real public-documentation screenshots from:

`https://experience.adobe.com/#/@llmapps/llm-apps/`

The preferred workflow is human capture followed by agent-assisted intake. The user decides which Production states are relevant; the skill organizes, sanitizes, and integrates them into the documentation.

## Capture inbox

Place each capture run in:

```text
docs-captures/<YYYY-MM-DD>/
```

The directory is ignored by Git. Raw screenshots must remain local and must never be committed.

The user may use any filenames, but ordered names make review easier:

```text
01-create-app.png
02-connect-github.png
03-onboarding-enabled.png
04-generating-actions.png
05-review-actions.png
```

An optional `capture-notes.md` can describe missing states, unusual behavior, or the intended order.

## Safety boundaries

- The user enters Adobe, GitHub, and LLM-platform credentials directly in the browser.
- Stop for MFA, passkeys, captchas, organization selection, and privileged consent.
- Never read, print, save, or commit tokens, cookies, browser storage, or credentials.
- Use a non-sensitive public website and fresh documentation-only repositories.
- Grant GitHub Apps access only to the two repositories used by the fixture.
- Ask before creating, deploying, deleting, archiving, or changing repository access.
- Do not capture personal information, organization IDs, repository installation IDs, tokens, or full runtime URLs.

## Fixture naming

Use names that clearly identify disposable documentation resources:

```text
App: LLM Apps Docs <YYYY-MM-DD>
Handler repo: llm-apps-docs-<YYYYMMDD>
EDS repo: llm-apps-docs-<YYYYMMDD>-eds
```

Before creating anything, confirm the target Adobe organization, GitHub owner, public website, and fixture names with the user.

Create both repositories empty and private. Do not initialize them with a README, license, or `.gitignore`.

## Capture settings

- Use a desktop viewport large enough to show complete dialogs without browser chrome.
- Keep zoom at 100%.
- Use the default product theme unless the article specifically teaches themes.
- Capture the smallest complete region that contains the task and necessary context.
- Avoid cursors, open menus unrelated to the step, toasts from previous actions, and transient spinners unless the spinner is the documented state.
- Use PNG.
- Keep filenames stable; replace image contents instead of renaming files during refreshes.

## Recommended capture sequence

The user should capture the relevant states from the manifest, including:

1. Create App before GitHub is connected.
2. GitHub App repository-access selection.
3. Infrastructure choice and app details in the create-app wizard; capture action and widget repository setup separately when using your own repositories.
4. Adobe managed infrastructure provisioning, followed by **Build actions automatically** and the public website entered on the app page.
5. Actions being generated after selecting **Build my actions**.
6. Generated actions ready for review.
7. One representative action's metadata, handler, and widget.
8. Per-action review and the all-actions-reviewed state.
9. Successful staging deployment.
10. App registration and a representative result in the LLM platform.

Capture additional screens when they explain a real decision, error, or prerequisite. Do not capture every click.

## Skill intake workflow

When the user asks to update documentation from a capture folder:

1. Confirm the exact capture directory.
2. Inventory all PNG, JPEG, and WebP files and inspect each image visually.
3. Build a mapping from source files to entries in `screenshot-manifest.md`.
4. Compare visible UI labels and sequence with the existing tutorial.
5. Report:
   - missing required states;
   - duplicate or redundant images;
   - ambiguous ordering;
   - stale screenshots;
   - sensitive information;
   - Production behavior that conflicts with the docs.
6. Do not edit source captures.
7. For each accepted image, create a sanitized copy with the stable manifest filename under the output directory its manifest section declares.
8. Crop only when surrounding UI adds no useful context.
9. Mask sensitive values. If safe masking is not possible, ask for a recapture.
10. Update the article and alt text to match the captured workflow.
11. Run link and asset validation.
12. Leave the capture folder in place until the user explicitly asks to remove it.

## Optional agent-guided capture

If the user asks the agent to drive the browser, use the same manifest and safety boundaries. Pause for authentication, privileged consent, repository changes, app creation, deployment, and cleanup. Never run this Production-mutating flow unattended.

## Image review

For every image:

- Match it to one manifest entry.
- Verify UI copy against the article.
- Crop out account navigation when it is not needed.
- Mask personal names, avatars, organization identifiers, repository installation identifiers, runtime namespaces, and unrelated apps.
- Confirm no browser autofill, email, access token, or private repository detail is visible.
- Write alt text that identifies both the screen and the state.

## When to stop

Stop and report a blocker when:

- Production does not match the workflow being documented.
- The review flow differs materially from the published documentation.
- Repository validation rejects the intended empty-repository flow.
- The onboarding pipeline fails.
- A privileged action requires a user or administrator.
- A screenshot cannot be made safe without hiding information essential to the step.
