# Screenshot manifest

Capture inbox: `docs-captures/<YYYY-MM-DD>/`

Capture only checkpoints that materially help the user make a decision or verify state.

Source filenames do not need to match final filenames. The skill maps screenshots by visible UI state, preserves the raw files, and creates sanitized copies using the names below.

Each guide below declares its own output directory. Use the one for the section the capture belongs to.

# Onboarding guide

Output directory: `help/assets/guide-onboarding-agent/`

## Required captures

### `app-details-onboarding.png`

- State: App name, analytics region, and **Build my app automatically** selected.
- Include: App details, analytics region, and the beginning of Build My App.
- Alt text: `Create LLM App — app details and Build My App enabled`

### `install-aem-code-sync.png`

- State: Empty EDS repository initialized with AEM boilerplate; AEM Code Sync required.
- Include: EDS repository validation message and installation link.
- Alt text: `Create LLM App — empty EDS repository initialized and AEM Code Sync required`

### `eds-admin-required.png`

- State: AEM Code Sync installed, but the current user is not an EDS site administrator.
- Include: the complete validation message and **Open AEM Live Admin**.
- Alt text: `Create LLM App — EDS administrator access required`

### `actions-generating.png`

- State: Actions page while onboarding is active.
- Include: progress message and generation steps.
- Alt text: `Actions — generating recommendations`

### `actions-ready-for-review.png`

- State: Generated action list after onboarding completes and before approval.
- Include: action names, generated/review status, and review control.
- Use only fixture content.
- Alt text: `Actions — generated actions ready for review`

### `generated-action-review.png`

- State: One representative generated action.
- Include: Action and Widget Metadata navigation, handler generation result, and **Mark as reviewed**.
- Mask: repository owner if necessary.
- Alt text: `Generated action — ready to mark as reviewed`

### `actions-reviewed.png`

- State: Every generated action has been reviewed.
- Include: **All actions are reviewed**, action badges, and **Go to App page**.
- Alt text: `Actions — all generated actions reviewed`

### `deploy-stage.png`

- State: Deployment dialog before starting.
- Include: Stage target environment and **Deploy**.
- Alt text: `Deploy — select the Stage environment`

### `deploy-running.png`

- State: Deployment pipeline running.
- Include: prepare, start, build, and publish steps.
- Alt text: `Deploy — deployment pipeline running`

### `deploy-successful.png`

- State: Successful staging deployment.
- Include: environment and success status.
- Mask: runtime namespace, full MCP URL, IDs, timestamps if identifying.
- Alt text: `Deploy — successful staging deployment`

### `app-mcp-url.png`

- State: Test the app section after deployment.
- Include: Staging environment, **Copy URL**, and successful deployment history.
- Mask: the MCP server URL.
- Alt text: `App Detail — copy the staging MCP server URL`

### `chatgpt-plugins-page.png`

- State: ChatGPT Plugins page.
- Include: Plugins tab, search, and create button.
- Alt text: `ChatGPT — Plugins page`

### `chatgpt-new-plugin.png`

- State: New Plugin dialog.
- Include: name, description, Server URL, authentication, acknowledgement, and Create.
- Mask: the MCP server URL.
- Alt text: `ChatGPT — create a plugin with the MCP server URL`

### `chatgpt-plugin-connect.png`

- State: Confirmation after plugin creation.
- Include: **Add <plugin> to ChatGPT** and **Connect**.
- Mask: browser URL and connector identifiers.
- Alt text: `ChatGPT — connect the new plugin`

### `chatgpt-generated-app.png`

- State: Fixture plugin invoked in ChatGPT.
- Include: attached app, generated widget, and text response.
- Exclude: conversation history, account name, and unrelated apps.
- Alt text: `ChatGPT — generated LLM App plugin response`

## Optional captures

Add a capture only when prose cannot explain the decision clearly:

- GitHub App repository-access selection.
- Failed onboarding state for troubleshooting.
- Plugin icon upload.

Do not add screenshots for static field lists that are already clear in prose.

# Authentication guide

Output directory: `help/assets/guide-authentication/`

Referenced by [authentication.md](../../../help/guides/authentication.md).

The **[!UICONTROL Copy the resource identifier]** step reuses the onboarding guide's
`app-mcp-url.png`. Do not capture it again.

Every capture in this section shows security configuration. Mask before saving:

- The **[!UICONTROL Issuer]** URL, and any hostname that identifies the identity provider or its vendor.
- The MCP server URL, in full, wherever it appears.
- Tenant, client, and organization identifiers.
- Account name, avatar, and email.

Use neutral placeholder values where a field must stay legible — for example an issuer of
`https://auth.example.com`. Scope names should read as generic examples such as `orders:read`.

## Required captures

### `auth-core-settings.png`

- State: **[!UICONTROL Settings]** > **[!UICONTROL Authentication]** with **[!UICONTROL Enable authentication]** on and **[!UICONTROL Core settings]** filled in.
- Include: the **[!UICONTROL Workspace]** picker showing **[!UICONTROL Stage]**, **[!UICONTROL Enable authentication]** in its on state, **[!UICONTROL Issuer]**, and **[!UICONTROL Scopes supported]** holding at least two scopes.
- Include the collapsed **[!UICONTROL Advanced settings]** control, so the reader can see that **[!UICONTROL JWKS URI]** is optional and where it lives.
- Mask: the issuer hostname.
- Alt text: `Authentication — enable authentication and complete the core settings`

Captured 2026-08-25. Cropped to drop the empty canvas; no masking needed, because
**[!UICONTROL Issuer]** was set to `https://auth.example.com` in the product before the
capture. Prefer that to editing the image afterwards. **[!UICONTROL Scopes supported]** holds
one scope (`read:all`); two would illustrate the field better but this is not worth a
re-capture on its own.

### `auth-per-action.png`

- State: **[!UICONTROL Per-action configuration]** after enabling authentication, with the modes deliberately mixed.
- Include: at least three actions, one per mode — **[!UICONTROL None]**, **[!UICONTROL Required]**, and **[!UICONTROL Optional]** — and the **[!UICONTROL Scopes]** column populated on the gated ones.
- Include: **[!UICONTROL Require auth on all actions]**, ideally in its indeterminate state, which is what a mixed configuration produces.
- Use only fixture action names.
- Alt text: `Authentication — set an auth mode and scopes for each action`

Captured 2026-08-25. Cropped only, nothing to mask. Shows all three modes, a populated
**[!UICONTROL Scopes]** cell, and **[!UICONTROL Require auth on all actions]** in its
indeterminate state, with `Test Action 1/2/3` as fixture names.

Crop **inside** the settings panel's own container border — a full-height 1px rule sits at each
side of the capture, and leaving either one in frame reads as a stray line down the edge of the
image.

The product's own warning about [!DNL Claude] applying authentication per connector was
**not observed on this tab across two capture rounds**, so it is not required here. The
guide states that behavior in prose instead. If the warning does exist in a later build,
capture it as `auth-claude-warning.png` and add an entry.

### `chatgpt-authentication-mode.png`

- State: the **[!UICONTROL New Plugin]** dialog with the **[!UICONTROL Authentication]** dropdown open.
- Include: all three values — **[!UICONTROL No Auth]**, **[!UICONTROL Mixed]**, and **[!UICONTROL OAuth]** — so the mapping table in the guide can be checked against the real control.
- Mask: the MCP server URL, and any connector identifier in the browser URL.
- Alt text: `ChatGPT — select the authentication mode for the plugin`

Frame it the same way as the onboarding guide's `chatgpt-new-plugin.png`: the dialog card with
a margin of the page still visible around it, roughly 40px left and top. Do not crop flush to
the card.

Captured 2026-08-25, light mode, to match every other capture in the documentation. The
dropdown occludes the **[!UICONTROL Server URL]** field, so the MCP URL is not legible — but
its translucent material let a blurred image of that field's contents bleed through beside the
options. The three unhighlighted rows were repainted with the panel fill and their labels
re-rendered, which removes it. Verify by sampling, not by eye: the bleed is faint enough to
miss and it is the MCP server URL.

Note the live control offers **four** values — **[!UICONTROL OAuth]**, **[!UICONTROL Access
token / API key]**, **[!UICONTROL No Auth]**, and **[!UICONTROL Mixed]**. The guide's mapping
table covers only the three that an app's auth modes can map to, which is correct, but do not
describe the dropdown as having three options.

## Optional captures

Add only if the prose proves insufficient:

- `auth-scope-blocked.png` — **[!UICONTROL Save]** blocked because an action requires a scope missing from **[!UICONTROL Scopes supported]**. Useful for the troubleshooting entry.
- The mid-conversation sign-in prompt an **[!UICONTROL Optional]** action raises. Platform-owned UI that changes often, and it is described in prose already.

Do not capture the identity provider's own sign-in page. It identifies the vendor, which this documentation does not name.

# App variables guide

Output directory: `help/assets/guide-app-variables/`

Referenced by [app-variables.md](../../../help/guides/app-variables.md).

Use the fixture variable `GREETING_PREFIX` with the value `Good day`, in the **[!UICONTROL Stage]** workspace. Variable values are visible in the table, so never capture a real setting.

## Required captures

### `variables-empty.png`

- State: **[!UICONTROL Settings]** > **[!UICONTROL Variables & Secrets]** with no variables in **[!UICONTROL Stage]**.
- Include: the settings navigation, the **[!UICONTROL Workspace]** picker, and **[!UICONTROL Add]**.
- Alt text: `Variables & Secrets — empty Stage workspace with the Add button`

Captured 2026-10-05. Cropped to drop the empty canvas; nothing to mask.

### `add-variable-dialog.png`

- State: **[!UICONTROL Add Variable or Secret]** dialog filled in, before saving.
- Include: the *Secrets aren't supported yet* notice, **[!UICONTROL Name]** `GREETING_PREFIX`, **[!UICONTROL Type]** **[!UICONTROL Variable]**, and **[!UICONTROL Value]** `Good day`.
- Alt text: `Add Variable or Secret — GREETING_PREFIX set to Good day`

Captured 2026-10-05. Cropped below the dialog; nothing to mask.

### `variable-added.png`

- State: the variables table after saving, with one `GREETING_PREFIX` row.
- Include: **[!UICONTROL Name]**, **[!UICONTROL Type]**, **[!UICONTROL Value]**, **[!UICONTROL Last updated]**, and the copy, edit, and delete controls.
- Alt text: `Variables & Secrets — GREETING_PREFIX saved in the Stage workspace`

Captured 2026-10-05. Cropped to drop the empty canvas; nothing to mask.

### `update-variable-dialog.png`

- State: **[!UICONTROL Update GREETING_PREFIX]** dialog with **[!UICONTROL Current value]** `Good day` and **[!UICONTROL New value]** `Howdy`.
- Alt text: `Update GREETING_PREFIX — change the value from Good day to Howdy`

Captured 2026-10-05. Cropped the clipped page title and the empty overlay below the dialog; the text caret after `Howdy` was painted out. Nothing to mask.

### `delete-variable-dialog.png`

- State: **[!UICONTROL Delete GREETING_PREFIX?]** confirmation dialog.
- Alt text: `Delete GREETING_PREFIX — confirm the permanent deletion`

Captured 2026-10-05. Cropped the empty overlay below the dialog; nothing to mask.
