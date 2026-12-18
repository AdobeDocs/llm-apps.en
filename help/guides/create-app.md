---
title: Create your app
description: Create an Adobe LLM App in the Playground from your website, or with your own repositories added to Cloud Manager.
---

# Create your app {#create-first-app}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

An LLM App needs two repositories, one for its action handlers and one for its widgets, plus the services that run them. As explained in the [overview](/help/overview/overview.md#key-concepts), an **action handler** performs a task, such as finding products, while a **widget** presents the result as an interactive experience in the conversation. [!DNL Adobe I/O Runtime] runs the deployed handlers, and [!DNL Edge Delivery Services] serves the widgets.

**In this guide:** Learn how to choose between the Playground and your own repositories, and how to create the app with each option. Then test the Playground app, or continue to [Create actions](/help/guides/creating-actions.md) for an app with your own repositories.

## Choose how to create your app {#choose-option}

Open [Adobe LLM Apps](https://experience.adobe.com/llm-apps). The welcome page offers two ways to create an app:

![Welcome page — Create LLM App and Try in Playground; red outlines mark both options](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL Try in Playground]** | **[!UICONTROL Create LLM App]** |
|---|---|---|
| Use it to | Explore the experience in minutes with a ready-to-test app built from your website. | Build an app in repositories you own. |
| You provide | An app name, your website URL, an AEM program and environment, and a data region. | Two repositories added to [!DNL Cloud Manager], an app name, an AEM environment, and a data region. You also need [permissions in that environment](/help/guides/permissions.md#own-repositories). |
| Repositories | Adobe creates and hosts them on [!DNL GitHub]. You can invite collaborators to work in them. | Your repositories, on [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket], or [!DNL Azure DevOps]. |
| Actions | Adobe analyzes your website, generates the actions, reviews them, and deploys the app to Stage automatically, usually in 30–40 minutes. | You start action generation from the app page, or create actions yourself, then review and deploy them. |

The UI describes the Playground as a sandbox environment: your production website, applications, and existing configurations are not changed. Moving a Playground app to your own repositories is not available yet. See [Move to your own repositories](#move-to-your-own-repositories).

## Create a Playground app {#playground}

1. On the welcome page, select **[!UICONTROL Try in Playground]**. You can also select **[!UICONTROL Create a Playground app]** from the menu next to **Your app** on the page of an app with your own repositories.
1. Enter the **[!UICONTROL LLM App Name]**. Use a name that identifies the brand or experience, such as *Frescopa Coffee*.
1. Enter the **[!UICONTROL Website URL]** of a public website that represents your brand's products, services, or customer tasks, for example `https://frescopa.coffee/`. The platform analyzes this website to generate the app's actions. Use a website you are authorized to analyze.
1. Under **[!UICONTROL Who can manage this app?]**, select the **[!UICONTROL AEM program]** and **[!UICONTROL AEM environment]** the app belongs to. Your AEM program and environment are not changed.
1. Under **[!UICONTROL Application Insights data region]**, choose **[!UICONTROL United States (US)]** or **[!UICONTROL Europe (EU)]**.
1. Select **[!UICONTROL Create App]**.

![Create your LLM App — Playground App details with the app name, website URL, a selected AEM program and AEM environment (names masked), and the data region; the red outline marks Who can manage this app?](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>The AEM program, AEM environment, and Application Insights data region cannot be changed after the app is created. The region determines where the app's Application Insights data is stored.

To leave without creating the app, select **[!UICONTROL Cancel]**, then **[!UICONTROL Discard]**.

### Wait for the Playground to be ready {#playground-setup}

The app page shows **[!UICONTROL We're setting up your playground]** with the current stage, from setting up the workspace and building the actions to building the test environment. Setup usually takes 30–40 minutes. You can leave the page; setup continues in the background.

During setup, the platform:

1. Creates the app's repositories and connects the widget site.
1. Analyzes the website and identifies customer tasks for the app.
1. Generates the actions: metadata, handlers with tests, and widgets.
1. Reviews the generated actions and deploys the app to Stage.

If setup fails, read the message under **[!UICONTROL Setup didn't finish]** and select **[!UICONTROL Retry]**. If the page cannot check progress, setup continues in the background; select **[!UICONTROL Check again]**. If the page shows **[!UICONTROL Your app wasn't deployed to Stage]**, [review the actions](/help/guides/creating-actions.md#review-generated-actions) and [deploy the app](/help/guides/deploy-your-app.md) yourself.

>[!IMPORTANT]
>
>Generated handlers use representative sample data from your website. The Playground does not connect your app to production APIs, live inventory, payment services, or booking systems.

### Use the Playground {#use-the-playground}

When setup completes, the app page shows **Your path to launch** and **How to use the playground**:

![Playground app page — Your path to launch, the Test environment link, the generated actions with widget previews, and Deploy; red outlines mark Copy URL, Manage actions, and Deploy](/help/assets/guide-infrastructure/playground-home.png)

1. **Test your app and share the link with your teammates.** Select **[!UICONTROL Copy URL]** to copy the **[!UICONTROL Test environment]** link, the app's Stage MCP server URL. Use it to test the app in [ChatGPT](/help/guides/test-in-chatgpt.md) or [Claude](/help/guides/test-in-claude.md), and share it with your team. Select **[!UICONTROL See guidelines]** for testing guidance.
1. **Check the actions and widgets we created for you.** Each card shows an action and a preview of its widget. Select **[!UICONTROL Manage actions]** to open the actions, edit them, or add new ones. See [Review the generated actions](/help/guides/creating-actions.md#review-generated-actions).
1. **Customize your app and deploy your changes.** Change business logic in the handler repository or the UI in the widget repository, then select **[!UICONTROL Deploy]**. Select **[!UICONTROL Customization guide]** for help. See [Customize a generated handler](/help/guides/customize-handler.md) and [Customize a generated widget](/help/guides/widgets.md).

### Work in the Playground repositories {#playground-repository-access}

Adobe hosts the Playground app's repositories on [!DNL GitHub]. To work in them, open the app's **[!UICONTROL Settings]**, then **[!UICONTROL General]**. Under **[!UICONTROL Repository access]**:

1. Enter a **[!UICONTROL GitHub username]**. Collaborators do not need to belong to your organization.
1. Under **[!UICONTROL Access]**, select **[!UICONTROL Can edit]** or **[!UICONTROL Can view]**.
1. Select **[!UICONTROL Invite]**.

![App settings — Repository section with masked repository names, and Repository access with the GitHub username, Access, and Invite controls outlined](/help/assets/guide-infrastructure/playground-repository-access.png)

Each invitation gives access to both repositories. An app can have up to 10 collaborators. The **[!UICONTROL Repository]** section above lists the repositories; they cannot be changed after the app is created.

### Move to your own repositories {#move-to-your-own-repositories}

**Your path to launch** continues with **Migrate**, **Submit to platforms**, and **Go live**. Migrating a Playground app to your own repositories is not available yet. To move to repositories you own now, [create an app with your own repositories](#your-own-repositories); the platform still generates its actions from your website. You can also contact AEM Support for help moving the app.

## Create an app with your own repositories {#your-own-repositories}

On the welcome page, select **[!UICONTROL Create LLM App]**. You can also select **[!UICONTROL Create a new app]** from the menu next to **Your app** on the page of an app with your own repositories. The **[!UICONTROL Create your LLM App]** wizard has three steps:

**Action infrastructure setup → Widget infrastructure setup → App details.**

[!DNL LLM Apps] reaches your repositories through [!DNL Cloud Manager], using your Adobe account. You do not install a [!DNL GitHub] App.

### Before you begin {#own-repositories-prerequisites}

- The permissions to manage apps in the AEM environment that the app will belong to: access to its [!DNL Cloud Manager] program, the **Developer** role, an [!DNL App Builder] entitlement, and **AEM Administrators** membership in the environment. See [Permissions to create and manage apps](/help/guides/permissions.md).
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

The last wizard step is **[!UICONTROL App details]**.

1. Enter the **[!UICONTROL LLM App Name]**. Use a name that identifies the brand or experience, such as *Frescopa Coffee*.
2. Under **[!UICONTROL Who can manage this app?]**, the **[!UICONTROL AEM program]** is the program of your action repository. It cannot be changed here.
3. Under **[!UICONTROL AEM environment]**, select the environment the app belongs to. The app inherits its permissions from this environment: people can manage the app if they are listed under **[!UICONTROL Users]** in the **AEM Administrators** profile for Author or Publish of this environment, and also have the **Developer** role and [!DNL App Builder] access in your organization. Only environments where you meet these requirements are listed. See [Permissions to create and manage apps](/help/guides/permissions.md).
4. Under **[!UICONTROL Application Insights data region]**, choose **[!UICONTROL United States (US)]** or **[!UICONTROL Europe (EU)]**.
5. Select **[!UICONTROL Create App]**.

>[!IMPORTANT]
>
>The AEM program, AEM environment, and Application Insights data region cannot be changed after the app is created. The region determines where the app's Application Insights data is stored.

Linking the app does not change anything in your AEM program or environment.

If no AEM program is available, ask your administrator for access. If loading the programs fails, select **[!UICONTROL Retry loading programs]**. If no environment is eligible, ask your administrators for the missing access described in [Permissions to create and manage apps](/help/guides/permissions.md#own-repositories).

The wizard opens the app page after creation. Creating the app does **not** start action generation; start it from the app page.

To check the repositories later, open the app's **[!UICONTROL Settings]**. The **[!UICONTROL Repository]** section shows each repository's program and name and, for a widget repository that uses Bring Your Own Git, its EDS site and origin. Repositories cannot be changed after the app is created.

![App settings — Repository section with the boilerplate and Edge Delivery Services repositories, including the linked site and origin](/help/assets/guide-infrastructure/settings-repositories.png)

Apps created earlier with the Adobe LLM Apps [!DNL GitHub] App keep working with their existing repositories.

## Next steps

- **Playground app:** [test it](#use-the-playground) with the test link, then [customize the handlers](/help/guides/customize-handler.md) and [widgets](/help/guides/widgets.md).
- **App with your own repositories:** continue with [Create actions](/help/guides/creating-actions.md) to analyze a website or create actions yourself.

For the relationship between action metadata, handlers, widgets, and the deployed MCP server, see [How an app is wired together](/help/guides/app-architecture.md).
