# Onboarding screenshot manifest

Capture inbox: `docs-captures/<YYYY-MM-DD>/`

Output directory: `help/assets/guide-onboarding-agent/`

Capture only checkpoints that materially help the user make a decision or verify state.

Source filenames do not need to match final filenames. The skill maps screenshots by visible UI state, preserves the raw files, and creates sanitized copies using the names below.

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
- Alt text: `Actions — Onboarding Agent generating recommendations`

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
