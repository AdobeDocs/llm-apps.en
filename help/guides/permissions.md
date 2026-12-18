---
title: Permissions to create and manage apps
description: Understand which Cloud Manager, Admin Console, and AEM permissions you need to create and change an Adobe LLM App, and how an app inherits them from its AEM environment.
---

# Permissions to create and manage apps {#permissions}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

**In this guide:** Learn which permissions you need to create and change an app, how to get them, and how to link an older app to an AEM environment.

Every app with your own repositories is linked to an AEM program and an AEM environment. [!DNL LLM Apps] does not have its own user roles: it inherits who can manage the app from that program and environment, and from your Adobe organization in the Admin Console.

You choose the program and environment in the last step of the create-app wizard, under **[!UICONTROL Who can manage this app?]**. See [Enter app details](/help/guides/create-app.md#app-details). Linking the app does not change anything in your AEM program or environment. [!DNL LLM Apps] uses the link only to decide who can manage the app.

![Create your LLM App — App details with an AEM program and AEM environment selected (names masked) under Who can manage this app?, outlined in red](/help/assets/guide-infrastructure/playground-app-details.png)

The program and environment cannot be changed after the app is created.

## Playground apps {#playground-apps}

Playground apps, which Adobe hosts, do not need the requirements below. You still select an AEM program and environment when you create one, and you can select any environment you can access. See [Create a Playground app](/help/guides/create-app.md#playground).

## Apps with your own repositories {#own-repositories}

To create an app, or make **any** change to an existing one, you need all three of the following in the Adobe organization you are signed in to. Changes include editing, deploying, and deleting the app, and changing its actions, variables, collaborators, submission, or code. Administrators in your organization's Admin Console grant this access.

1. **AEM Administrators in the app's environment.** You must be listed under **Users** in the AEM Administrators product profile for the Author or Publish tier of the environment selected for the app, and be able to access its program in [!DNL Cloud Manager]. The program must include AEM Sites or [!DNL Edge Delivery Services]. Being listed under the profile's **Admins** does not count, and neither does membership in another environment of the same program.
1. **The Developer role** on any product profile in your organization. It does not have to be an [!DNL App Builder] profile. Being a user or an administrator of a product profile, without the Developer role, does not count.
1. **An active [!DNL App Builder] entitlement** in your organization. Administrators usually grant it by adding you as a user on an [!DNL Adobe Developer App Builder] product profile.

### Get access {#grant-access}

Ask your administrator for the requirements you are missing.

After your access is updated, reload [!DNL LLM Apps]. Changes to AEM permissions may not apply immediately; if the app is still read-only, wait a few minutes and reload again.

## Choose an environment when you create an app {#choose-environment}

The **[!UICONTROL AEM environment]** list in the create-app wizard shows only environments where you meet all three requirements. If no environment is listed, the wizard reports that no environments are eligible. Ask your administrators for the missing access, then try again.

For an app with your own repositories, the AEM program is the program of your action repository. It cannot be changed in the last step.

## Read-only apps {#read-only}

If you can open an app but are missing a requirement, the app is read-only. The app page shows a **[!UICONTROL Read only]** tag, and buttons that change the app are unavailable. Hover over or focus a button to see why.

Select the **[!UICONTROL Read only]** tag to open **[!UICONTROL Access details]**. It lists the missing requirements. Send the list to your administrator, then reload the page after your access is updated.

If **[!UICONTROL We could not check your access.]** appears instead, the access check failed, not your permissions. Refresh the page to try again.

## Link an existing app to an AEM environment {#link-existing-app}

Apps with your own repositories that were created before this requirement may not be linked to an AEM environment, and some are not linked to a program either. Nobody can edit such an app until it is linked. In the app list, these apps show **[!UICONTROL Environment required]** or **[!UICONTROL Program and environment required]**. When you open one, the app page shows **[!UICONTROL Link this app to an AEM environment]**.

What you select depends on what the app already has:

- **The app already has a program:** the **[!UICONTROL AEM program]** is shown and cannot be changed. Select the **[!UICONTROL AEM environment]**, then select **[!UICONTROL Link app]**.
- **The app has neither:** select the **[!UICONTROL AEM program]**, then the **[!UICONTROL AEM environment]**, then select **[!UICONTROL Link app]**.

Only environments where you can link the app are listed. To link an app, you need requirements 1 and 2 for the environment you select. You do not need [!DNL App Builder] access. If you do not have the **Developer** role, the banner says so instead of showing the pickers.

Linking does not change anything in your AEM program or environment. After the link is saved, it cannot be changed, and all three requirements apply to every change to the app.
