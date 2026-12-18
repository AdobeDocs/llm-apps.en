# Screenshot manifest

Capture these states with browser automation using
[screenshots.md](screenshots.md). Select the checkpoints relevant to the article;
this manifest does not authorize resource creation, generation, approval, or
deployment.

Raw captures stay in `docs-captures/<run-id>/`. Publish only visually reviewed,
sanitized PNGs under `help/assets/`. Keep the filenames below stable when
refreshing images.

## Create your app

Article: `/help/guides/create-app.md`

Output directory: `help/assets/guide-infrastructure/`

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `create-options.png` | Welcome page header with **Create LLM App** and **Try in Playground** and their captions; greeting masked; callouts on both buttons | Welcome page - Create LLM App and Try in Playground |
| `playground-app-details.png` | Playground **App details** dialog: fixture name, public website, an AEM program and AEM environment selected (values masked), and the managers note; callout on **Who can manage this app?**. Discard afterward | Create your LLM App - Playground App details with the AEM program and environment |
| `playground-home.png` | Playground app page after setup: Your path to launch, Test environment, generated action cards, Deploy. Test environment URL masked; callouts on Copy URL, Manage actions, Deploy | Playground app page - test link, generated actions, and Deploy |
| `playground-repository-access.png` | Settings > General: Repository (names masked) and Repository access with the invite row outlined; no invitation sent | App settings - Repository access |
| `action-repository.png` | Cloud Manager program and repository selected, **Repository validated** (wizard header cropped) | Action infrastructure setup - Cloud Manager program and repository selected |
| `widget-source.png` | Widget source with **Select widget repository manually** (Cloud Manager EDS marked Coming soon; wizard header cropped) | Widget infrastructure setup - Widget source |
| `widget-repository.png` | Non-GitHub widget repository validated, **Edge Delivery Services site** note | Widget infrastructure setup - widget repository validated and its linked EDS site |
| `settings-repositories.png` | Settings > Repository with both Cloud Manager repository cards and the linked site | App settings - Repository section |

Last capture of `playground-app-details.png`: 2026-12-18, local UI (`main` at 9c1ccb1) inside the Stage Unified
Shell, Frescopa fixture values in an unsaved wizard that was discarded. Also used by
`/help/guides/permissions.md`. Not yet verified in Production. The **Check website** control was removed
from the UI (b3c3251) and is no longer documented.

Last capture of `create-options.png`, `playground-home.png`, and
`playground-repository-access.png`: 2026-11-26, local UI (`main` at cd2e7ba) inside the Stage Unified
Shell (`experience-stage.adobe.com`), Frescopa Playground fixture app. Not yet verified in Production.
Not captured: the Playground setup progress page (requires creating an app) and the own-repository
**App details** step (requires repository validation).

Earlier captures, with the old four-step wizard header cropped from `action-repository.png` and
`widget-source.png` on 2026-11-26:
2026-11-13, Stage
(`experience-stage.adobe.com/llm-apps`), GitLab action and widget repositories with Bring Your
Own Git. Program, repository, site, and origin values are masked; red outlines are callouts.
Not captured: the GitHub widget path (Install AEM Code Sync, Validate AEM setup). Not yet
verified in Production.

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
| `generated-action-review.png` | Action details, LLM Widget details, Application Insights, ChatGPT Extensions, the **Branch pushed** notice (own repositories), and Mark as reviewed. Last capture: 2026-11-13, Stage, GitLab app; app name masked | Generated action review - Branch pushed and Mark as reviewed |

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
| `action-basic-info.png` | Action details: Search Products, its code identifier, description, and the `category` and `query` parameters | Create new action - Action details with action information and input parameters |
| `action-llm-settings.png` | LLM settings expanded: read-only, idempotent, open-world annotations, status texts, visibility | Create new action - LLM settings |
| `action-analytics-user-intent.png` | Application Insights: Collect user intent and the default instructions | Create new action - Application Insights |
| `widget-metadata.png` | LLM Widget details: Edge Delivery Services block, example widget domain, widget description, and template URLs | Create new action - LLM Widget details |
| `widget-csp.png` | Template URLs and the CSP Configuration domain lists | Create new action - CSP Configuration |

Last capture: 2026-11-13, Stage, after the dialog refactor (same tabs as the action editor:
Action details, LLM Widget details, Application Insights, ChatGPT Extensions; Permissions,
Prefers border, and the File parameters section removed). Example values only; the dialog
was cancelled without saving. Red outlines are callouts.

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
| `display-settings.png` | Supported resource display modes (Inline, Fullscreen) and **Initial display** at host defaults; callouts on both. Last captured 2026-12-18 from an unsaved **Create new action** dialog (local UI `main` at 9c1ccb1, Stage Unified Shell), cancelled afterward | Display mode - supported modes and Initial display at defaults |
| `composer-mentions.png` | Search Mentions text-only action with the mention toggle on | Search Mentions - composer mentions enabled |
| `composer-mentions-query.png` | Search Mentions action details with an optional String query input | Search Mentions - optional String input named query |
| `composer-mentions-conflict.png` | Disabled mention toggle and warning naming the existing provider | Composer mentions unavailable because Search Mentions is already the provider |

Use an approved, non-sensitive catalog fixture. Confirm forms do not autosave
before entering example values; discard unsaved changes afterward. Do not save,
approve generated actions, or deploy solely to complete this checklist.
Third-party results need authenticated access to a compatible client. File
entrypoints require desktop; the Work browser is not classic ChatGPT.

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

## Prepare for submission

Article: `/help/guides/prepare-submission.md`

Output directory: `help/assets/guide-submission/`

| Filename | State and useful context | Suggested alt text |
|---|---|---|
| `submission-card.png` | App page after a Production deployment, Prepare for submission card with Set up | Prepare for submission - the Production preparation status and Set up |
| `submission-setup.png` | Prepare for submission dialog, Set up & prepare, example publisher details and both icons saved | Set up & prepare - Publisher & legal details, Approved icons, and Save changes |
| `submission-prepare.png` | Same dialog scrolled to Prepare your package, Readiness shows Ready to prepare, checkbox cleared | Prepare your package - Ready to prepare, the confirmation checkbox, and Prepare package |
| `submission-progress.png` | Same dialog while a run is in progress | Preparation in progress - progress bar and start time |
| `submission-results.png` | Results after a finished run with placeholder legal links: Preparation needs attention, Download package disabled | Results - the preparation summary, Download report, Download package, and Download recording |
| `submission-test-cases.png` | Results, Test cases, first case outlined | Test cases - a review case with its request, Expected behavior, and Recorded status |
| `submission-before-submit.png` | Results, Before you submit list and the PASS/WARN/FAIL checks; run ID below the crop | Before you submit - remaining details, Update details, and the package checks |

Captured on stage, 2026-11-13, from an app deployed to Production. Use only
example publisher values (`Frescopa Coffee (example)`, `https://www.example.com/...`)
and placeholder icons. Each preparation run calls the deployed app and takes about
20 minutes; start one only when the Results screens need a refresh. Mask MCP URLs,
run IDs, and app names in Results captures.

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
