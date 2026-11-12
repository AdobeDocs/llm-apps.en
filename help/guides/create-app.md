---
title: Infrastructure setup
description: Create an Adobe LLM App using Adobe managed infrastructure or provide two empty GitHub repositories for the platform to initialize.
---

# Infrastructure setup {#create-first-app}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

Infrastructure is the technical foundation for your app: the repositories that store its code and the services that run its action handlers and deliver its widgets to users.

As explained in the [overview](/help/overview/overview.md#key-concepts), an **action handler** performs a task, such as finding products, while a **widget** presents the result as an interactive experience in the conversation.

[!DNL LLM Apps] stores handler and widget source code in two separate [!DNL GitHub] repositories:

- **Action repository** — contains the server-side handlers and their tests.
- **Widget repository** — contains the code and styles for the interactive widgets.

For example, a product-search handler retrieves matching products, and its widget displays them as product cards. The repositories store that code; Adobe I/O Runtime runs the deployed handlers, and Edge Delivery Services serves the widgets.

The setup wizard prepares these repositories and connects the services your app needs. We recommend starting with **Adobe managed infrastructure**, the fastest way to get started. Adobe creates and hosts the repositories for your action handlers and widgets. You do not need to set up repositories yourself.

Alternatively, provide two empty [!DNL GitHub] repositories in your own account or organization. The platform initializes them with the required project files; you do not need to prepare action or widget code beforehand.

**In this guide:** Learn how to choose an infrastructure option and create your app with the setup wizard. After setup, continue to [Create actions](/help/guides/creating-actions.md).

Creating the app does **not** start action generation. Start action generation separately from the app page.

## Open the create-app wizard

Open [Adobe LLM Apps](https://experience.adobe.com/llm-apps). From the welcome page, select **[!UICONTROL Get started]**. If you already have an app open, use the app selector and select **[!UICONTROL Create new app]**.

The **[!UICONTROL Create your LLM App]** wizard starts with **[!UICONTROL Get started]**. Choose how to set up the technical environment.

![Create your LLM App — choose between Adobe managed infrastructure and connecting your own repositories](/help/assets/guide-infrastructure/setup-choice.png)

| Infrastructure option | Select in the wizard | What it means |
|---|---|---|
| **Adobe managed infrastructure** | **[!UICONTROL Let us handle it]** | Adobe creates and manages the repositories and connected services for your app. Code access is available on request. |
| **Your own repositories** | **[!UICONTROL I'll set it up myself]** | You provide two empty GitHub repositories and grant access through the wizard. The platform initializes one for action handlers and the other for widgets. |

Both options support automatic action generation later. Neither option requires you to write actions manually.

## Use Adobe managed infrastructure {#adobe-managed-infrastructure}

Use this option to let Adobe set up and manage the repositories and connected services for your app. You do not need to create repositories or install [!DNL GitHub] Apps yourself.

1. Select **[!UICONTROL Let us handle it]**.
2. Select **[!UICONTROL Next step]**.
3. Complete [App details](#app-details).
4. Select **[!UICONTROL Create App]**.

The app page shows **[!UICONTROL Setting up your app]** while Adobe prepares the repositories and connects the widget site. The UI indicates that setup usually takes 1–2 minutes; actions, testing, and deployment remain unavailable until setup is ready.

![App setup — Adobe is preparing the app infrastructure](/help/assets/guide-infrastructure/provisioning.png)

If setup fails, read the error and select **[!UICONTROL Retry]**. If the page cannot check progress, setup continues in the background; select **[!UICONTROL Check again]** to reconnect.

When setup completes, continue with [Create actions](/help/guides/creating-actions.md).

## Connect your own repositories {#your-own-repositories}

Select **[!UICONTROL I'll set it up myself]**, then **[!UICONTROL Next step]**. This path has four wizard steps:

**Get started → Action infrastructure setup → Widget infrastructure setup → App details.**

You need access to the selected repositories and permission to install or configure the required [!DNL GitHub] Apps. For organization-owned repositories, an administrator may need to approve access.

Create two empty repositories: one for action handlers and one for widgets. Do not initialize either with a README, license, or `.gitignore`. The platform adds the required project structure when you validate each repository in the wizard.

If you already have compatible action and EDS projects, you can connect those instead, but existing code is not required.

>[!NOTE]
>
>For an empty repository, validation writes the initial project files. Choose repositories intended for this app before selecting **[!UICONTROL Validate repository]**.

### Set up the action infrastructure

The action repository contains the server-side handlers and tests that run when an LLM platform invokes an action.

1. Under **[!UICONTROL Actions source]**, select **[!UICONTROL GitHub]**. The other code sources are not currently available.
2. Answer **[!UICONTROL Do you have a GitHub repository already created?]**:
   - Select **[!UICONTROL Yes, I will use a repo already created]** to connect a compatible existing project or an empty repository.
   - Select **[!UICONTROL I don't have a repository yet]**, then **[!UICONTROL Create repositories on GitHub]**, to create an empty action repository. Return to the wizard afterward.
3. Connect the repository to the Adobe LLM Apps [!DNL GitHub] App:
   - If no organization is connected, select **[!UICONTROL Install on GitHub]**.
   - If an organization is already connected, select **[!UICONTROL Connect repository]** and add the repository to that installation.
4. On [!DNL GitHub], choose **[!UICONTROL Only select repositories]** and grant access only to the repositories used by this app.
5. Return to the wizard. Under **[!UICONTROL Select repository]**, choose the **[!UICONTROL Organization]** and **[!UICONTROL Repository]**.
6. Select **[!UICONTROL Validate repository]**. Validation initializes an empty repository with the Adobe LLM Apps boilerplate. An existing repository must contain a compatible actions project.
7. After validation succeeds, select **[!UICONTROL Next step]**.

![Action infrastructure setup — choose GitHub and connect an action repository](/help/assets/guide-infrastructure/action-repository.png)

If an organization or repository is missing, use **[!UICONTROL Connect another org]** or **[!UICONTROL Connect another repository]** in its picker. After changing access on [!DNL GitHub], select **[!UICONTROL Refresh organizations and repositories]**.

### Set up the widget infrastructure

Widgets are optional visual responses attached to actions, such as product cards or booking forms. The wizard connects an [!DNL Edge Delivery Services] (EDS) repository to host them.

Use the same Adobe account for [!DNL LLM Apps], AEM site access, and DA write access.

#### Connect the widget repository {#connect-widget-repository}

1. Under **[!UICONTROL Widget source]**, select **[!UICONTROL Select widget repository manually]**.
2. Under **[!UICONTROL Code source]**, select **[!UICONTROL GitHub]**.
3. Choose whether you already have a repository. If not, select **[!UICONTROL Create repositories on GitHub]**, create an empty widget repository, and return to the wizard.
4. Install or configure the Adobe LLM Apps [!DNL GitHub] App for this repository, as you did for the action repository.
5. Select its **[!UICONTROL Organization]** and **[!UICONTROL Repository]**. Do not select the action repository.
6. Select **[!UICONTROL Validate repository]**. Validation initializes an empty repository with the AEM boilerplate. An existing repository must be a compatible EDS project.

#### 7. Set up AEM site access {#aem-site-access}

**New installation:** Select **[!UICONTROL Install AEM Code Sync]** and grant it access to the widget repository. Complete the setup wizard on the installation confirmation page to add yourself as a site administrator.

**Existing EDS site:** Keep your AEM Code Sync installation and confirm that it covers the selected widget repository. Ask an existing site administrator to open AEM User Admin at `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` and add your Adobe account with the `admin` role. You do not need to reinstall Code Sync.

Replace `<org>` and `<site>` with your AEM organization and site names. Your site administrator can confirm these values.

#### 8. Grant DA write access {#da-write-access}

For both new and existing sites, ask a DA organization administrator to:

1. Open DA configuration at `https://da.live/config#/<org>/`, replacing `<org>` with the DA organization that stores your site's content.
2. Open the **permissions** sheet. If it does not exist, select **[!UICONTROL Add sheet]**, name it `permissions`, and add the column headers **path**, **groups**, and **actions**. You can also add a **comments** column to describe each rule.
3. Add a row granting your Adobe account write access to all content in the site: use the site's content path in **path**, your Adobe account email in **groups**, and `write` in **actions**. Save the configuration.

   ![DA permissions sheet showing example accounts in the groups column and write access in the actions column](/help/assets/guide-infrastructure/da-write-permissions.png)

   The screenshot uses fictional accounts. Replace `widget-author@example.com` with your Adobe account email and use your site's content path instead of the organization-wide `/ + **` example. The `CONFIG` row is for configuration administrators; you do not need to change it to grant content access.

AEM site roles do not grant DA write access. You do not need organization-wide write access.

For details on configuring DA permissions, see [Permissions and security](https://www.aem.live/docs/ew/administering/permissions).

#### 9. Validate the AEM setup {#validate-aem-setup}

1. Return to [!DNL LLM Apps] and select **[!UICONTROL Validate AEM setup]**.
2. When **[!UICONTROL AEM setup verified]** appears, select **[!UICONTROL Next step]**.

If validation fails, follow the message to check [AEM site access](#aem-site-access) or [DA write access](#da-write-access), then validate again.

>[!NOTE]
>
>The wizard marks **[!UICONTROL Use Cloud Manager Edge Delivery Services]** as **[!UICONTROL Coming soon]** and does not allow selection. Use the manual widget-repository option.

## Enter app details {#app-details}

Both infrastructure options finish with **[!UICONTROL App details]**.

![App details — enter an app name, select an AEM program, and choose the analytics data region](/help/assets/guide-infrastructure/app-details.png)

1. Enter the **[!UICONTROL LLM App Name]**. Use a name that identifies the brand or experience, such as *Frescopa Coffee*.
2. Select the **[!UICONTROL AEM program]** the app belongs to. If you have access to only one program, the wizard selects that program automatically.
3. Under **[!UICONTROL Analytics data region]**, choose **[!UICONTROL United States (US)]** or **[!UICONTROL Europe (EU)]**.
4. Select **[!UICONTROL Create App]**.

>[!IMPORTANT]
>
>The AEM program and analytics data region cannot be changed after the app is created. The analytics region determines where the app's analytics data is stored.

If no AEM program is available, ask your administrator for access. If loading the programs fails, select **[!UICONTROL Retry loading programs]**.

The wizard opens the app page after creation. With Adobe managed infrastructure, wait for infrastructure setup to finish before continuing.

## Next: create the actions

Your app now has its infrastructure, but no generated actions yet. Continue with [Create actions](/help/guides/creating-actions.md) to analyze a website or choose manual action creation.

For the relationship between action metadata, handlers, widgets, and the deployed MCP server, see [How an app is wired together](/help/guides/app-architecture.md).
