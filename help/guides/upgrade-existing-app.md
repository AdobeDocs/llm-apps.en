---
title: Upgrade an existing app
description: Update an older Adobe LLM App's runtime and EDS SDK before enabling Adobe Analytics or Customer Journey Analytics.
---

# Upgrade an existing app {#upgrade-existing-app}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

Use this guide only if your app uses `@adobe/llm-apps-runtime` earlier than 1.2.0 or its EDS widgets use the LLM Apps SDK earlier than 0.1.13. Apps that already meet both requirements can proceed directly to [Set up Adobe Analytics and Customer Journey Analytics](/help/guides/analytics-setup.md).

**In this guide:** Learn how to update and verify an older app's runtime and EDS SDK. Then return to the analytics setup guide to enable Analytics and verify collection.

## Before you begin {#before-you-begin}

You need access to the handler repository and, for apps with EDS widgets, the EDS repository linked to your app. For a Playground app, [invite yourself as a collaborator](/help/guides/create-app.md#playground-repository-access) before making updates. See [Work in the Playground repositories](/help/guides/create-app.md#playground-repository-access).

To redeploy an app with your own repositories, you need [permission to change the app](/help/guides/permissions.md#own-repositories). If the app shows **[!UICONTROL Read only]**, see [Read-only apps](/help/guides/permissions.md#read-only).

Creating another app is not required. Update only the components that are below the supported versions. You can reuse existing Adobe configuration that meets the [analytics setup requirements](/help/guides/analytics-setup.md#setup-checklist).

For apps with EDS widgets, publish and verify the SDK update first, then merge the runtime update and redeploy the app. The two repository updates can be prepared independently, but both must be available before you test the analytics-enabled deployment.

## Check and update the LLM Apps Action Repository {#upgrade-runtime}

1. Open the handler repository linked to your app and install its dependencies:

   ```bash
   npm install
   ```

1. Check the installed runtime:

   ```bash
   npm ls @adobe/llm-apps-runtime
   ```

1. If the runtime is earlier than 1.2.0, install the current version:

   ```bash
   npm install @adobe/llm-apps-runtime@latest
   npm ls @adobe/llm-apps-runtime
   ```

   Confirm that the installed version is 1.2.0 or later. Keep a later supported version if your app already uses one.

1. Confirm that the runtime dependency and its resolved version meet the minimum requirement. The application's own version is separate from the runtime dependency.
1. Run the repository's checks. For the LLM Apps boilerplate:

   ```bash
   npm test -- --runInBand
   npm run build
   npm run lint
   ```

   Investigate failures before deploying. If a check already fails on the original version, record that baseline separately from any failures introduced by the upgrade. A successful local build does not verify analytics collection.

1. Commit the dependency update and its lockfile, then push and merge the update into the handler repository's default branch, usually `main`. Deployment clones that branch. An update that exists only locally or on an unmerged feature branch is not included in the deployment.

   When a lockfile exists, deployment installs dependencies with `npm ci`, which uses the recorded versions. Redeploying does not upgrade the runtime automatically. Before redeploying, confirm the upgraded dependency and resolved version on the repository's default branch.

## Check and update the LLM Apps Widget Repository {#upgrade-sdk}

For apps with EDS widgets, check the SDK in the EDS repository as well as the server runtime. Updating one repository does not update the other.

Some EDS repositories include copied SDK scripts without an npm dependency. The browser loads those served scripts directly, so the absence of a package entry does not mean the SDK is missing. Refresh the copied SDK distribution using your project's SDK update process. Adding a persistent npm dependency is not required for a project that maintains the SDK as copied scripts.

For projects that manage the SDK through npm:

1. From the EDS repository root, install the current SDK and confirm its version:

   ```bash
   npm install --save-dev @adobe/llmapps-sdk@latest
   npm ls @adobe/llmapps-sdk
   ```

   Use 0.1.13 or later. Keep a later supported version if your project already uses one.

1. Verify that installation refreshed the served SDK distribution. The installation hook overwrites the copied SDK scripts, so review any local customizations before committing. Updating only the dependency declaration does not update the scripts that EDS serves. See [Install the LLM Apps SDK](/help/guides/bring-your-own-eds.md#install-the-llm-apps-sdk).
1. Run the EDS repository's checks, such as `npm run lint`, and check that an existing widget still renders and responds to interactions.
1. Commit the refreshed SDK distribution together with any dependency and lockfile updates. EDS serves the copied scripts, not the installed npm package directly.

After either update method, push and merge the update into the EDS branch used by the action's **[!UICONTROL Script URL]**. Verify that the URL serves the updated SDK and that its supporting libraries load successfully. If the URL uses your EDS live site, complete the publication steps for that site.

## Next step {#next-step}

Return to [Set up Adobe Analytics and Customer Journey Analytics](/help/guides/analytics-setup.md). All apps must enable Analytics and deploy to collect events; upgrading the runtime or SDK alone does not enable collection.

After saving the Analytics settings, deploy to Stage and [verify new action-call and widget-interaction events](/help/guides/analytics-setup.md#verify) before deploying to Production. Confirm that the action and widget still work and that a single link selection produces one widget-interaction event.

Analytics starts collecting new interactions after the analytics-enabled deployment. The upgrade does not reconstruct interactions that occurred before collection was enabled.
