---
title: Infrastructure setup
description: Create an Adobe LLM App using LLM Apps managed infrastructure or your own repositories added to Cloud Manager.
---

# Infrastructure setup {#create-first-app}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

Infrastructure is the technical foundation for your app: the repositories that store its code and the services that run its action handlers and deliver its widgets to users.

As explained in the [overview](/help/overview/overview.md#key-concepts), an **action handler** performs a task, such as finding products, while a **widget** presents the result as an interactive experience in the conversation.

[!DNL LLM Apps] stores handler and widget source code in two separate repositories:

- **Action repository** — contains the server-side handlers and their tests.
- **Widget repository** — contains the code and styles for the interactive widgets.

For example, a product-search handler retrieves matching products, and its widget displays them as product cards. The repositories store that code; Adobe I/O Runtime runs the deployed handlers, and Edge Delivery Services serves the widgets.

The setup wizard prepares these repositories and connects the services your app needs. Choose one of two options:

- **[!DNL LLM Apps] managed infrastructure** is the fastest way to get started. Adobe creates and hosts the repositories for your action handlers and widgets, so you do not need to set up repositories yourself.
- **Your own repositories** keep your app's code in repositories you own, added to [!DNL Cloud Manager]. They can be hosted on [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket], or [!DNL Azure DevOps]. The platform initializes empty repositories with the required project files, so you do not need to prepare action or widget code beforehand.

**In this guide:** Learn how to choose an infrastructure option and create your app with the setup wizard. After setup, continue to [Create actions](/help/guides/creating-actions.md).

Creating the app does **not** start action generation. Start action generation separately from the app page.

## Open the create-app wizard

Open [Adobe LLM Apps](https://experience.adobe.com/llm-apps). From the welcome page, select **[!UICONTROL Get started]**. If you already have an app open, use the app selector and select **[!UICONTROL Create new app]**.

The **[!UICONTROL Create your LLM App]** wizard starts with **[!UICONTROL Get started]**. Choose how to set up the technical environment.

![Create your LLM App — Get started with Let us handle it and Use my Cloud Manager setup; the red outline marks the own-repository option](/help/assets/guide-infrastructure/setup-choice.png)

| Infrastructure option | Select in the wizard | What it means |
|---|---|---|
| **[!DNL LLM Apps] managed infrastructure** | **[!UICONTROL Let us handle it]** | Adobe creates and manages the repositories and connected services for your app. Code access is available on request. |
| **Your own repositories** | **[!UICONTROL Use my Cloud Manager setup]** | You select two repositories added to [!DNL Cloud Manager]: one for action handlers and one for widgets. The platform initializes them if they are empty. |

Both options support automatic action generation later. Neither option requires you to write actions manually.

## Use [!DNL LLM Apps] managed infrastructure {#adobe-managed-infrastructure}

Use this option to let Adobe set up and manage the repositories and connected services for your app. You do not need to create repositories or install [!DNL GitHub] Apps yourself.

1. Select **[!UICONTROL Let us handle it]**.
2. Select **[!UICONTROL Next step]**.
3. Complete [App details](#app-details).
4. Select **[!UICONTROL Create App]**.

The app page shows **[!UICONTROL Setting up your app]** while Adobe prepares the repositories and connects the widget site. The UI indicates that setup usually takes 1–2 minutes; actions, testing, and deployment remain unavailable until setup is ready.

![App setup — Adobe is preparing the app infrastructure](/help/assets/guide-infrastructure/provisioning.png)

If setup fails, read the error and select **[!UICONTROL Retry]**. If the page cannot check progress, setup continues in the background; select **[!UICONTROL Check again]** to reconnect.

When setup completes, continue with [Create actions](/help/guides/creating-actions.md).

## Use your own repositories {#your-own-repositories}

Select **[!UICONTROL Use my Cloud Manager setup]**, then **[!UICONTROL Next step]**. This path has four wizard steps:

**Get started → Action infrastructure setup → Widget infrastructure setup → App details.**

[!DNL LLM Apps] reaches your repositories through [!DNL Cloud Manager], using your Adobe account. You do not install a [!DNL GitHub] App.

### Before you begin {#own-repositories-prerequisites}

- Access to the [!DNL Cloud Manager] program that the app will belong to.
- Two repositories, one for action handlers and one for widgets. Empty repositories are fine, including a repository that contains only the README its git host created.
- Both repositories [added to Cloud Manager](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-manager/content/managing-code/external-repositories) as private repositories, with ownership validated and the status **Ready**. [!DNL Cloud Manager] must be able to write to them; a read-only access token is not enough.

Only repositories you host yourself are listed. Repositories hosted by Adobe in [!DNL Cloud Manager] are not supported.

#### Your widget repository is an Edge Delivery Services site {#widget-repository-is-an-eds-site}

Widgets are served from an [!DNL Edge Delivery Services] (EDS) site, and your widget repository holds that site's code. Make sure the widget repository belongs to an EDS site, or will. There are two ways to set one up:

- **Any git provider, with Bring Your Own Git.** Create the EDS site in [!DNL Cloud Manager] and link it to your repository with **Bring Your Own Git**. [!DNL Cloud Manager] then syncs the repository's code to the site. Do this before you start the wizard. See [Bring your own Git](https://www.aem.live/developer/byo-git).
- **A [!DNL GitHub] repository, with AEM Code Sync.** Set up the EDS site yourself, as in the [Edge Delivery Services tutorial](https://www.aem.live/developer/tutorial). The wizard guides you through installing AEM Code Sync and checking access after you validate the repository.

The widget step detects which case applies. See [Set up the widget infrastructure](#set-up-the-widget-infrastructure).

>[!TIP]
>
>Even if your company already has an EDS site, create a separate EDS site for your [!DNL LLM Apps] widgets.

>[!NOTE]
>
>For an empty repository, validation writes the initial project files. Choose repositories intended for this app before selecting **[!UICONTROL Validate repository]**.

### Set up the action infrastructure

The action repository contains the server-side handlers and tests that run when an LLM platform invokes an action.

1. Under **[!UICONTROL Cloud Manager program]**, select the program that contains your action repository.
2. Under **[!UICONTROL Cloud Manager repository]**, select the action repository. If it is missing, add it in [!DNL Cloud Manager] with **[!UICONTROL Go to Cloud Manager]**, then refresh the list.
3. Select **[!UICONTROL Validate repository]**. Validation initializes an empty repository with the Adobe LLM Apps boilerplate. An existing repository must contain a compatible actions project.
4. When **[!UICONTROL Repository validated]** appears, select **[!UICONTROL Next step]**.

![Action infrastructure setup — Cloud Manager program and repository selected, with Repository validated](/help/assets/guide-infrastructure/action-repository.png)

The platform pushes generated action code to a branch of this repository. Selecting **[!UICONTROL Mark as reviewed]** merges the branch. See [Create actions](/help/guides/creating-actions.md).

### Set up the widget infrastructure {#set-up-the-widget-infrastructure}

Widgets are optional visual responses attached to actions, such as product cards or booking forms. Edge Delivery Services (EDS) serves them from a site that uses your widget repository.

1. Under **[!UICONTROL Widget source]**, select **[!UICONTROL Select widget repository manually]**.

   ![Widget infrastructure setup — Widget source with Select widget repository manually](/help/assets/guide-infrastructure/widget-source.png)

2. Under **[!UICONTROL Cloud Manager program]**, select the program that contains the widget repository. It can differ from the action repository's program.
3. Under **[!UICONTROL Edge Delivery Services repository]**, select the widget repository. Do not select the action repository.
4. Select **[!UICONTROL Validate repository]**. Validation initializes an empty repository with the AEM boilerplate. An existing repository must be a compatible EDS project.

What happens next depends on where the widget repository is hosted.

#### Widget repository on another provider (Bring Your Own Git) {#widget-repository-byog}

For a repository on [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps], or [!DNL GitHub Enterprise], validation finds the EDS site that [!DNL Cloud Manager] links to the repository. The wizard shows the site under **[!UICONTROL Edge Delivery Services site]**.

![Widget infrastructure setup — widget repository validated and the Edge Delivery Services site that Cloud Manager syncs it to](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager] syncs the repository's code to that site, so you do not need AEM Code Sync. Select **[!UICONTROL Next step]**.

If validation reports that no site is linked, link the repository to an EDS site in [!DNL Cloud Manager] with **Bring Your Own Git**, then validate again. See [Bring your own Git](https://www.aem.live/developer/byo-git).

#### Widget repository on GitHub {#widget-repository-github}

A [!DNL GitHub] repository uses AEM Code Sync to publish its code. After validation, the wizard shows **[!UICONTROL Install AEM Code Sync]**. Use the same Adobe account for [!DNL LLM Apps], AEM site access, and DA write access.

##### Set up AEM site access {#aem-site-access}

**New installation:** Select **[!UICONTROL Install AEM Code Sync]** and grant it access to the widget repository. Complete the setup wizard on the installation confirmation page to add yourself as a site administrator.

**Existing EDS site:** Keep your AEM Code Sync installation and confirm that it covers the selected widget repository. Ask an existing site administrator to open AEM User Admin at `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` and add your Adobe account with the `admin` role. You do not need to reinstall Code Sync.

Replace `<org>` and `<site>` with your AEM organization and site names. Your site administrator can confirm these values.

##### Grant DA write access {#da-write-access}

For both new and existing sites, ask a DA organization administrator to:

1. Open DA configuration at `https://da.live/config#/<org>/`, replacing `<org>` with the DA organization that stores your site's content.
2. Open the **permissions** sheet. If it does not exist, select **[!UICONTROL Add sheet]**, name it `permissions`, and add the column headers **path**, **groups**, and **actions**. You can also add a **comments** column to describe each rule.
3. Add a row granting your Adobe account write access to all content in the site: use the site's content path in **path**, your Adobe account email in **groups**, and `write` in **actions**. Save the configuration.

   ![DA permissions sheet showing example accounts in the groups column and write access in the actions column](/help/assets/guide-infrastructure/da-write-permissions.png)

   The screenshot uses fictional accounts. Replace `widget-author@example.com` with your Adobe account email and use your site's content path instead of the organization-wide `/ + **` example. The `CONFIG` row is for configuration administrators; you do not need to change it to grant content access.

AEM site roles do not grant DA write access. You do not need organization-wide write access.

For details on configuring DA permissions, see [Permissions and security](https://www.aem.live/docs/ew/administering/permissions).

##### Validate the AEM setup {#validate-aem-setup}

1. Return to [!DNL LLM Apps] and select **[!UICONTROL Validate AEM setup]**.
2. When **[!UICONTROL AEM setup verified]** appears, select **[!UICONTROL Next step]**.

If validation fails, follow the message to check [AEM site access](#aem-site-access) or [DA write access](#da-write-access), then validate again.

>[!NOTE]
>
>The wizard marks **[!UICONTROL Use Cloud Manager Edge Delivery Services]** as **[!UICONTROL Coming soon]** and does not allow selection. Use the manual widget-repository option.

## Enter app details {#app-details}

Both infrastructure options finish with **[!UICONTROL App details]**.

![App details — LLM App Name entered, the AEM program set from the Cloud Manager repository, and the Application Insights data region](/help/assets/guide-infrastructure/app-details.png)

1. Enter the **[!UICONTROL LLM App Name]**. Use a name that identifies the brand or experience, such as *Frescopa Coffee*.
2. Select the **[!UICONTROL AEM program]** the app belongs to. If you have access to only one program, the wizard selects that program automatically. With your own repositories, the program is the action repository's program and cannot be changed here.
3. Under **[!UICONTROL Application Insights data region]**, choose **[!UICONTROL United States (US)]** or **[!UICONTROL Europe (EU)]**.
4. Select **[!UICONTROL Create App]**.

>[!IMPORTANT]
>
>The AEM program and Application Insights data region cannot be changed after the app is created. The region determines where the app's Application Insights data is stored.

If no AEM program is available, ask your administrator for access. If loading the programs fails, select **[!UICONTROL Retry loading programs]**.

The wizard opens the app page after creation. With [!DNL LLM Apps] managed infrastructure, wait for infrastructure setup to finish before continuing.

To check the repositories later, open the app's **[!UICONTROL Settings]**. The **[!UICONTROL Repository]** section shows each repository's program and name and, for a widget repository that uses Bring Your Own Git, its EDS site and origin. Repositories cannot be changed after the app is created.

![App settings — Repository section with the boilerplate and Edge Delivery Services repositories, including the linked site and origin](/help/assets/guide-infrastructure/settings-repositories.png)

Apps created earlier with the Adobe LLM Apps [!DNL GitHub] App keep working with their existing repositories.

## Next: create the actions

Your app now has its infrastructure, but no generated actions yet. Continue with [Create actions](/help/guides/creating-actions.md) to analyze a website or choose manual action creation.

For the relationship between action metadata, handlers, widgets, and the deployed MCP server, see [How an app is wired together](/help/guides/app-architecture.md).
