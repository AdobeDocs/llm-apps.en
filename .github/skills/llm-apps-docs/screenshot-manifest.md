# Screenshot manifest

Capture these states with browser automation using
[screenshots.md](screenshots.md). Select the checkpoints relevant to the article;
this manifest does not authorize resource creation, generation, approval, or
deployment.

Raw captures stay in `docs-captures/<run-id>/`. Publish only visually reviewed,
sanitized PNGs under `help/assets/`. Keep the filenames below stable when
refreshing images.

## Infrastructure setup

Article: `/help/guides/create-app.md`

Output directory: `help/assets/guide-infrastructure/`

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `setup-choice.png` | Get started with both infrastructure options visible | Create your LLM App - choose Adobe managed infrastructure or your own repositories |
| `app-details.png` | App name, AEM program, analytics region, and immutable-setting warning | App details - enter a name, select an AEM program, and choose an analytics region |
| `action-repository.png` | Own-repository path with GitHub selected and repository connection instructions | Action infrastructure setup - connect an empty or compatible action repository |
| `provisioning.png` | Approved Adobe managed setup in progress | App setup - Adobe is preparing the infrastructure |

Exclude account details, organization IDs, real program names, repository
identifiers, and app IDs. Use empty fields or a neutral fixture name where
possible. Repository validation can initialize code, so obtain approval before
capturing a validation result.

## Create actions and review generated work

Article: `/help/guides/creating-actions.md`

Output directory: `help/assets/guide-creating-actions/`

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `build-choice.png` | Build actions automatically selected, a public website entered, and a stable start control if included | Actions - choose automatic generation and enter a public website |
| `generating.png` | Generation running, the time estimate, and Go to actions | Actions - generation is running |
| `actions-ready-for-review.png` | Fixture action names, review badges, and Review controls | Actions - generated actions are ready for review and not deployed |
| `generated-action-review.png` | LLM Widget details, Action details, Analytics, a generated pull request notice, and Mark as reviewed | Generated action - inspect the widget and handler before approval |

Mask private repository and pull request links. Crop out generated personal or
contact details when the article only needs the review status. Do not select
**Mark as reviewed** without approval.

Capture the all-actions-reviewed state only when approval is in scope and the
state genuinely exists. Do not approve generated work to satisfy a screenshot
checklist.

## Create an action from scratch

Article: `/help/guides/create-action.md`

Output directory: `help/assets/guide-create-action/`

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `action-basic-info.png` | Search Products, its derived identifier, a useful description, and read-only annotations | Create new action - basic information and annotations |
| `action-analytics-user-intent.png` | Collect user intent and the default anonymized-summary instructions | Create new action - review user intent collection |
| `widget-metadata.png` | Edge Delivery Services block type and a safe example sandbox origin | Create new action - widget type and sandbox domain |
| `widget-template-urls.png` | Example script and widget URLs | Create new action - script and widget URLs |
| `widget-permissions.png` | Optional browser permissions, with unused permissions off | Create new action - browser permissions |
| `widget-csp.png` | Resource, connect, frame, redirect, and base URI domain controls | Create new action - content security policy domains |

The existing captures show **Action** and **Widget Metadata** in the creation
dialog, and **LLM Widget details**, **Action details**, and **Analytics** in the
saved editor. The current implementation also has **ChatGPT Extensions** in both
flows; verify that tab in the running UI when refreshing the images. Capture the
layout the procedure actually uses. Fill example fields without saving, then
discard the edits.

## Authentication

Article: `/help/guides/authentication.md`

Output directory: `help/assets/guide-authentication/`

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `auth-core-settings.png` | Stage, authentication enabled, `https://auth.example.com`, `catalog:read`, `profile:read`, and Advanced settings | Authentication - enable authentication and complete the core settings |
| `auth-per-action.png` | Fixture actions showing None, Required, Optional, and an assigned scope | Authentication - choose an auth mode and scopes for each action |

Use unsaved settings and discard them afterward. Verify that saved authentication
remains unchanged. The resource-identifier step reuses
`help/assets/guide-onboarding-agent/app-mcp-url.png`.

If the UI shows a warning that conflicts with the deployed runtime or current
platform behavior, document the discrepancy. A table-only crop is appropriate
when teaching modes, but do not hide a relevant warning without explaining it.

## App variables

Article: `/help/guides/app-variables.md`

Output directory: `help/assets/guide-app-variables/`

Use `GREETING_PREFIX` with `Good day` as the example value and `Howdy` as the
replacement value. Never capture a real configuration value.

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `variables-empty.png` | Empty Stage workspace, Workspace picker, and Add | Variables & Secrets - empty Stage workspace |
| `add-variable-dialog.png` | Unsaved GREETING_PREFIX variable and the current secret-support notice | Add Variable or Secret - enter GREETING_PREFIX and Good day |
| `variable-added.png` | Approved fixture variable with name, type, value, timestamp, and row controls | Variables & Secrets - GREETING_PREFIX in the Stage workspace |
| `update-variable-dialog.png` | Current value Good day and unsaved new value Howdy | Update GREETING_PREFIX - change Good day to Howdy |
| `delete-variable-dialog.png` | Confirmation dialog without confirming deletion | Delete GREETING_PREFIX - inspect the deletion confirmation |

Opening a dialog does not authorize a save or deletion. Reuse a safe existing
fixture variable or ask before creating one. Retain an older image only after
verifying that its fields and controls still match the current UI.

## ChatGPT extensions

Article: `/help/guides/chatgpt-extensions.md`

Output directory: `help/assets/guide-chatgpt-extensions/`

Global and Thread entrypoint screenshots, display settings, and composer-mention
configuration screenshots were supplied on 2026-11-10 and are published as
recorded below. Other checkpoints remain planned, not existing assets. Do not
add article image links until real captures have been sanitized and visually
reviewed.

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `extensions-tab.png` | Saved, widget-backed action with ChatGPT Extensions selected | ChatGPT Extensions - entrypoints, display mode, and composer mentions |
| `global-thread-entrypoints.png` | Global and Thread selected together for the Home widget, with File unchecked | ChatGPT Extensions - Global and Thread selected for the Home action |
| `global-entrypoint-menu.png` | Home entrypoint in the client's navigation menu | ChatGPT navigation menu showing the Home global entrypoint |
| `global-entrypoint-open.png` | Full client window with Home opened fullscreen and navigation rail visible | Home dashboard opened from the global entrypoint |
| `thread-entrypoint-menu.png` | Conversation menu with Plugins expanded | Conversation menu - choose the Home thread entrypoint |
| `thread-entrypoint-open.png` | Home dashboard beside a conversation | Home dashboard open beside a ChatGPT conversation |
| `file-entrypoint.png` | Unsaved File entrypoint with .csv | File entrypoint - offer a custom viewer for CSV files |
| `entrypoint-icon.png` | Unsaved optional Icon URL shared by the action's selected entrypoints | Entrypoint icon - set an optional shared action icon |
| `display-settings.png` | Model-launch preference, supported resource modes, and initial display at host defaults | Display mode - resource and model-launch preferences at defaults |
| `composer-mentions.png` | Search Mentions text-only action with the mention toggle on | Search Mentions - composer mentions enabled |
| `composer-mentions-query.png` | Search Mentions action details with an optional String query input | Search Mentions - optional String input named query |
| `composer-mentions-conflict.png` | Disabled mention toggle and warning naming the existing provider | Composer mentions unavailable because Search Mentions is already the provider |

Use an approved, non-sensitive catalog fixture. Confirm forms do not autosave
before entering example values; discard unsaved changes afterward. Do not save,
approve generated actions, or deploy solely to complete this checklist.
Third-party results need authenticated access to a compatible client. File
entrypoints require desktop; the Work browser is not classic ChatGPT.

### User-supplied Global and Thread screenshots, 2026-11-10

- Source: user-supplied PNGs in `docs-captures/2026-10-05/`. The source filenames
  show 2026-11-10 despite the enclosing directory's older date. Source environment
  and client version were not recorded; Production parity is not verified.
- `Screenshot 2026-11-10 at 10.40.34.png` supplies
  `global-thread-entrypoints.png`, showing the Home action's extension settings.
- `Screenshot 2026-11-10 at 09.56.56.png` supplies
  `global-entrypoint-menu.png`, showing Home in navigation.
- `Screenshot 2026-11-10 at 09.56.23.png` supplies
  `thread-entrypoint-menu.png`, showing the conversation's Plugins submenu.
- `Screenshot 2026-11-10 at 09.56.43.png` supplies
  `thread-entrypoint-open.png`, showing Home beside a conversation.
- The overlapping `09.56.03` capture is retained as source material but is not
  published because the menu and open-widget states are clearer separately.
- Final copies were visually reviewed. No credentials, account details, personal
  names, private URLs, or organization identifiers are visible; no masks were
  needed. The menu and conversation images were cropped to remove excess canvas
  and clipped unrelated content. PNG metadata was not carried into final copies.
  Raw captures remain unchanged.
- At the user's request, the irrelevant "Greeting exchange" conversation title
  was blurred in both Thread images while preserving the title control and
  surrounding layout. This is a presentation edit, not PII redaction.
- The user also requested redaction of the conversation in
  `thread-entrypoint-open.png`. Both message texts are covered with solid neutral
  masks; the conversation layout, controls, and Home widget remain visible.
- In `global-thread-entrypoints.png`, the Icon URL value and the "LLM Apps SDK"
  breadcrumb name were blurred at the user's request. A subsequent crop removes
  the header (including that breadcrumb) and excess outer whitespace while
  retaining the full action-editor sidebar and entrypoint settings. The Icon URL
  remains blurred; field labels, boundaries, and controls remain unchanged.
- `global-entrypoint-menu.png` was restored to the original full framing so the
  client's left navigation sidebar and menu-opening control remain visible.
- These images illustrate the Home dashboard, not the article's catalog example.
  At this stage, File entrypoints, display settings, and composer mentions were
  uncaptured; the next update adds display and mention configuration images.
  No live verification, saved settings, or deployment was performed for this update.

### Additional user-supplied UI screenshots, 2026-11-10

- Source: four additional PNGs in `docs-captures/2026-10-05/`, supplied by the
  user from their UI. The shell shows Dev Mode and LLM Apps Stage, but the
  backend environment and deployed configuration were not independently
  verified. These are not evidence of Production parity.
- `Screenshot 2026-11-10 at 11.30.59.png` replaces the earlier source of
  `global-thread-entrypoints.png`. Both the application navigation rail and
  action-editor sidebar are preserved. The shell account bar and unrelated
  display settings are excluded; the app breadcrumb name and Icon URL value
  remain blurred as previously requested.
- `Screenshot 2026-11-10 at 11.31.24.png` supplies `display-settings.png` and
  `composer-mentions-conflict.png`. These focused crops preserve all display
  preferences and the complete one-provider warning, respectively. The source
  is scrolled and has no visible action-editor sidebar to retain.
- `Screenshot 2026-11-10 at 11.32.28.png` supplies `composer-mentions.png`,
  showing the enabled toggle on the text-only Search Mentions action. Both
  sidebars are retained; the app breadcrumb name and Icon URL placeholder are
  blurred consistently with the other editor image.
- `Screenshot 2026-11-10 at 11.32.37.png` supplies
  `composer-mentions-query.png`, showing the optional String `query` input.
  Both sidebars are retained and the app breadcrumb name is blurred.
- All final images were visually inspected. Account navigation is excluded,
  PNG metadata is stripped, and raw captures remain unchanged. The Search
  Mentions description refers to synthetic documents, not catalog products;
  the article identifies that difference.
- File entrypoint setup and viewer results, composer search in a client, and
  actual display-mode behavior remain uncaptured. The collapsed LLM settings
  section does not verify its read-only or visibility options. No settings were
  changed, saved, or deployed by the agent for this update.
- At the user's request, red outline annotations highlight the Icon URL field,
  entrypoint choices, display-mode controls, optional query definition, mention
  toggle, and Global/Thread menu choices across six published images. Labels,
  sidebars, existing blurs, and control states remain visible and unchanged.
  The provider-conflict image retains its native red warning without added
  outlines. The article distinguishes annotations from UI error indicators.

### Full-window ChatGPT refresh, 2026-11-10

- Source: new user-supplied captures in `docs-captures/2026-10-05/`. Client
  version and backend environment are not independently verified.
- `11.36.57` replaces `global-entrypoint-menu.png`, `11.37.10` supplies
  `global-entrypoint-open.png`, and `11.37.26` replaces
  `thread-entrypoint-open.png`. All three retain their original 3456 x 1810
  framing, including available sidebars, navigation rails, and composer.
- Conversation titles, pinned-chat titles, messages, timestamps, account
  avatars, unrelated custom app names, and the fixture's SDK name are blurred.
  Relevant Home labels, widget state, host/theme/locale values, and controls
  remain readable. Red outlines identify the relevant Home entrypoint or tab.
  PNG metadata is stripped; all original captures remain unchanged.
- The `11.36.50` capture shows only the first conversation-menu step, without
  its Plugins submenu open. It is omitted as redundant. The article also omits
  the old cropped Thread-menu image, keeping three full-window interactions:
  Global selection, Global result, and Thread result. The old sanitized menu
  asset is preserved in
  `docs-captures/2026-10-05/retired/thread-entrypoint-menu.png`, outside published
  assets and review archives.
- This refresh supersedes the earlier crop and solid-message-mask treatment
  for the two replaced ChatGPT assets. All three final images were visually
  reviewed. No app settings were changed, saved, or deployed.

### Entrypoint documentation update, 2026-11-05

- Source: current local `llm-apps-ui` components and input validation, not a
  Production UI walkthrough.
- Quick-action controls have been removed. Global, Thread, and File use
  checkboxes that support multiple selections for one widget. Icon URL is an
  optional action-level setting shared by entrypoints.
- Selecting File adds an optional Object input named `file` when absent.
  Combining File with Global or Thread requires that input to remain optional.
- Browser inspection was blocked because both automation browser profiles were
  already in use. No new screenshots were captured.

### Text draft provenance, 2026-11-03

- Source environment: local UI/API/runtime/SDK implementation, not a completed
  Production action-editor walkthrough.
- Published-package verification confirmed extension APIs in runtime 1.3.0 and
  SDK 0.2.1. These are the documented baseline versions, not a claim that every
  feature was introduced in those exact releases.
- OpenAI's public extension specification was checked for platform restrictions.
- Production sign-in succeeded in a separate agent-controlled browser. No app
  settings were saved, no fixture was selected, and no deployment was started.
- The user deferred screenshots. No new images were captured or substituted.
  Exact Production control labels and end-to-end host behavior still require a
  live walkthrough before publication.

## Deployment and testing

Article: `/help/guides/deploy-your-app.md`

| Output directory | Filename | State and useful context |
|---|---|---|
| `help/assets/guide-onboarding-agent/` | `deploy-stage.png` | Target environment Stage and the Deploy control, before starting |
| `help/assets/guide-onboarding-agent/` | `app-mcp-url.png` | Current Test the app card, environment labels, and Copy URL; mask every runtime URL |
| `help/assets/guide-deploy/` | `deployment-history.png` | Environment, status, and deployment date columns without app identifiers |

Use a read-only existing deployment for the test card and history when permitted.
Do not start a deployment to obtain those states unless the user approves it.
Capture running or successful deployment dialogs only when that state is both
relevant and authorized.

For `/help/guides/test-in-chatgpt.md`, the retained
`help/assets/guide-onboarding-agent/chatgpt-generated-app.png` illustrates a product
response. It does not verify the current setup UI. New ChatGPT or Claude setup
screenshots require current authenticated access; otherwise use official vendor
instructions and omit unverified images.

## Analytics setup

Article: `/help/guides/analytics-setup.md`

Output directory: `help/assets/guide-analytics/`

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `analytics-settings.png` | App settings, Analytics tab, Enable Analytics on, empty Datastream ID, Requirements expanded, Save changes disabled | App settings, Analytics tab - Enable Analytics turned on, an empty Datastream ID field, and the expanded Requirements list |
| `datastream-analytics-service.png` | Data Collection, Add Service, Adobe Analytics enabled with a dummy report suite ID | Add Service - Adobe Analytics enabled with an example report suite ID |
| `datastream-platform-service.png` | Data Collection, Adobe Experience Platform service with only the event dataset selected | Adobe Experience Platform service - the event dataset selected and the other options cleared |
| `datastream-services.png` | Datastream details with both services enabled, a dummy Datastream ID, and the mapping schema | Datastream details - both services enabled, with the example Datastream ID and the mapping schema |

Never capture a real datastream ID. Do not select **Save changes**: after a save,
only an admin can change the datastream. Show Experience Platform, Adobe Analytics,
and Customer Journey Analytics screens only where they show a setting specific to
LLM Apps; link to Experience League for everything else. Replace organization
names, report suite IDs, datastream IDs, dataset IDs, emails, and personal names
with these dummy values: `example-org`, `demo.<suffix>` report suites,
`00000000-0000-0000-0000-000000000000`, `0000…0001`, `user@example.com`, and
`Example User`.

## Existing capture provenance

The 2026-10-19 capture run used the user-requested local UI, with matching UI/API
source checks. It does not establish Production parity.

- Raw captures: `docs-captures/2026-10-19/` and its `full-review/` subdirectory.
- Earlier or replaced public images remain in the local `retired/` subdirectories.
- The documentation fixture reached the generated-action review stage. No action
  approvals, pull request merges, deployments, or saved authentication/variable
  changes were part of that capture run.
- Variable row, update, and delete images from an earlier run were retained after
  checking their controls against the current implementation.
- Third-party setup screens were not re-captured. Obsolete setup screenshots were
  removed instead of presented as current.

For each new refresh, update the date, source environment, verified states,
sanitization, and any remaining verification limits. Do not copy old provenance
forward as evidence of a new capture.

### Action editor switch removal, 2026-10-19

Refreshed `guide-creating-actions/generated-action-review.png` from the running
local UI after removing the editor's Enabled switch. The app page's Visibility
switch remains the action on/off control; model and widget exposure settings
remain in the editor. The repository link is masked and account navigation is
excluded. No action was saved, approved, toggled, or deployed during this refresh.
Raw capture: `docs-captures/2026-10-19/remove-enabled/`.

### Analytics settings, 2026-10-21

Refreshed `guide-analytics/analytics-settings.png` from the user-supplied
`Screenshot 2026-10-21 at 11.48.36.png`, not an agent-driven run. Source
environment: not recorded and not visible on the image; Production parity is not
verified. Visual review confirmed Enable Analytics is on, the Datastream ID field
is empty, Requirements is expanded, and Save changes is disabled. The image was
copied without edits; no identifiers or account details are visible.

### Datastream screenshots, 2026-10-19

Added `guide-analytics/datastream-analytics-service.png`,
`datastream-platform-service.png`, and `datastream-services.png` from existing
internal Data Collection captures (2026-07-29 and 2026-10-19). The report suite ID
and the Datastream ID were replaced with dummy text overlays (`demo.aem.llm` and
`00000000-0000-0000-0000-000000000000`); the overlay font is San Francisco, so it
differs slightly from the product font. The platform-service image needed no
changes. The Analytics-service image still shows the mouse pointer from the
original capture. An OCR pass over the final images found no original identifiers.
Replace these with fresh captures that use dummy values typed into the UI when
the article is next refreshed.
