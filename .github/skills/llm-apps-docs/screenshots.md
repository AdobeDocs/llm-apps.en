# Agent-driven screenshot procedure

Capture the running UI yourself with browser automation. The user provides
authentication and approves resource changes; the agent navigates, captures,
sanitizes, and integrates the images. Do not require a manually assembled
screenshot pack before starting.

## Choose the environment

Use the URL the user supplies. Otherwise, use Production:

`https://experience.adobe.com/llm-apps`

Record the capture date, environment, and observed state in
[screenshot-manifest.md](screenshot-manifest.md). A local or Stage capture does not
verify Production behavior. Compare the UI with the matching implementation, and
report conflicts rather than presenting an unverified flow as released.

## Open and authenticate the browser

1. Check that the requested UI is running. Do not start a duplicate server.
2. Use the available browser automation. Reuse a browser session only when its
   ownership and access scope are clear.
3. If the automation cannot attach, open a separate browser under agent control.
   For Chrome, use a dedicated session profile outside the repository and bind
   remote debugging to `127.0.0.1` on an unused local port. Never copy the user's
   personal browser profile or expose the debugging port to the network.
4. Verify that the browser is running and its automation endpoint responds.
5. Open the app and pause for the user to authenticate. The user handles Adobe,
   GitHub, and LLM-platform credentials, MFA, passkeys, captchas, organization
   selection, and privileged consent.
6. Resume after the user confirms authentication. With Playwright, attach through
   `chromium.connect_over_cdp()` when using a controlled Chrome debug session.
7. Locate the app frame by its origin or visible content. Unified Shell can place
   the app inside an iframe; do not assume a fixed frame index.

Never read, print, export, or commit credentials, tokens, cookies, or browser
storage. Do not call `storage_state()` or inspect authentication headers. Let the
browser handle login without extracting its state.

## Inspect and navigate safely

- Prefer semantic locators such as `get_by_role()` and `get_by_label()`. Inspect
  the accessibility tree and visible text before choosing a control.
- Verify exact UI labels against the rendered screen. The creation dialog and
  saved-action editor have different tabs; do not infer one from the other.
- Reuse an approved documentation-only app where possible. Use a public,
  non-sensitive website and recognizable fixture content.
- Fill unsaved forms with example values only after confirming that the form
  does not autosave. Cancel or discard those changes after capture, then verify
  that the saved settings remain unchanged.
- Ask before creating apps or repositories, starting action generation,
  validating a repository that may receive boilerplate files, saving settings,
  adding or deleting variables, merging pull requests, deploying, deleting or
  archiving resources, or changing repository access.
- Treat **Mark as reviewed** as a repository mutation because it can merge pull
  requests. Opening the review screen does not authorize approval.
- Keep GitHub App access limited to the fixture repositories. Request
  administrator approval when required.
- Do not approve actions or deploy an app merely to obtain an optional screenshot.
  Capture accessible states and report the missing state.

When new resources are necessary, confirm the target organization, website,
infrastructure option, AEM program, and fixture name before creating them. For
LLM Apps managed infrastructure, let the platform create the repositories. For the
own-repository path, use two empty repositories and obtain approval before
validation initializes them.

## Capture stable UI states

1. Choose the relevant checkpoints from the manifest. Capture decisions and
   verifiable results, not every click.
2. Use a desktop viewport that fits the relevant panel, 100% zoom, and the
   default product theme.
3. Wait for the expected content, fonts, menus, and dialog layout to settle.
   Unified Shell resizes its iframe around dialogs, so a visible heading alone
   does not prove that the capture region is stable.
4. Confirm that the target region stays in the same position and size. Wait for
   loading overlays, exit animations, toasts, and disabled-to-enabled transitions
   to finish unless one of those states is the subject of the image.
5. Move focus away from inputs and close unrelated menus when that does not
   change the documented state.
6. Capture the smallest complete region that includes the task and useful
   context. Prefer a panel or dialog screenshot over a whole desktop image.
7. With Playwright, use locator screenshots and `animations='disabled'`, plus
   capture-time masks for sensitive values. Inspect the resulting PNG; the
   screenshot API succeeding does not prove that the region is correct.

Never alter the DOM, repaint labels, or change a control's appearance to make a
screenshot look ready or successful.

## Store and sanitize images

Save each run under the Git-ignored directory:

```text
docs-captures/<run-id>/
```

Use descriptive filenames such as `setup-choice.png`, `action-basic-info.png`,
and `generated-action-review.png`. Preserve source captures unchanged. Keep raw
captures and browser profiles out of commits and review archives.

Before editing screenshots, ask the user which non-sensitive details to blur
and whether to add red outline callouts around relevant fields or controls.
Reuse preferences already provided rather than asking again. Confirm whether
to retain the full window or crop it, preserving navigation needed for the task.
Keep callouts clear of labels and explain that they are annotations, not UI
errors. Do not store the editing conversation or iteration history in the skill.

Create final copies under the output directories in the manifest:

- Crop out browser chrome, account navigation, unrelated apps, and empty canvas.
- Exclude secrets from the capture entirely, including raw captures.
- Mask personal names, avatars, organization and installation identifiers, private
  repository details, runtime namespaces, and full MCP server URLs. Prefer solid
  neutral masks to blur, which may leave values recoverable.
- Use safe values such as `https://auth.example.com`, `catalog:read`,
  `GREETING_PREFIX`, and `Good day` in unsaved example forms.
- Exclude generated contact details and other personal-looking sample data when
  that content is unnecessary for the step.
- Preserve the real UI state. Crop or redact sensitive content, not errors,
  warnings, or missing capabilities that the article needs to explain.
- Reuse stable public filenames when refreshing an existing checkpoint.

Do not delete source captures, browser profiles, or fixture resources without
approval. Do not remove an active browser profile while its browser is running.

## Review and integrate

For every final image:

1. Open the image and inspect it visually.
2. Check that the intended panel, labels, state, and relevant controls are visible.
3. Check for clipped text, empty or wrong regions, loading overlays, transient
   menus, and account details.
4. Confirm that the article describes the observed workflow and that the alt text
   identifies the screen and state.
5. Update the manifest with the capture environment, date, and any limits on
   verification.
6. Run the documentation validator and build the review site using the commands
   in `SKILL.md`.
7. Inspect the rendered article and confirm that every image loads at a readable
   size.

For third-party platforms, use an authenticated browser only within the user's
approved scope. If access is unavailable, verify instructions against current
official vendor documentation, omit unverified setup screenshots, and state
that those screens were not captured. Do not present an old third-party setup
image as current.

If the user supplies images, inspect and verify those images before reuse. They
are additional source material, not a prerequisite for the capture workflow.

## Report blockers

Pause for authentication, consent, or an unapproved resource change. Report
automation failures, unavailable states, unsafe captures, repository validation
errors, generation failures, and UI/source mismatches explicitly. Continue with
verified, non-mutating work where possible; never invent a successful state or
silently replace missing evidence with a stale image.
