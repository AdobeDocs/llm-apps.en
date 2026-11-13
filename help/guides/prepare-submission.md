---
title: Prepare your app for ChatGPT submission
description: Use Adobe LLM Apps to prepare the submission package, test report, and review recordings for your app, then submit it in the OpenAI portal.
---

# Prepare your app for ChatGPT submission {#prepare-submission}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

To list your app in the [!DNL ChatGPT] plugin directory, you submit a package to OpenAI. [!DNL LLM Apps] helps you prepare that submission: it drafts the package ZIP from your app, tests your deployed app with review cases, and records the runs for you to review. You then upload the package and complete the submission in the OpenAI portal.

**In this guide:** Learn how to prepare a submission package for your app in [!DNL LLM Apps]. Then follow OpenAI's guide to upload, review, and publish it.

>[!NOTE]
>
>[!DNL LLM Apps] does not submit your app to OpenAI. Developer and domain verification, connection testing, review, and publication happen in the OpenAI portal. See [Upload and submit your plugin](https://developers.openai.com/plugins/deploy/submission).

## Before you begin

- [Deploy your app](/help/guides/deploy-your-app.md) to **Production**. [!DNL LLM Apps] runs the review cases against your Production deployment, so you don't need to run them yourself.
- Review and enable the actions you want to submit.
- Have your publisher details ready: publisher name, support page, privacy policy, and terms of service URLs.
- Have two approved icons: a logo and a composer icon. Use square, non-animated PNGs, 64–4096 pixels per side, no larger than 1 MiB. Use images you have permission to publish.
- If your app [authenticates end users](/help/guides/authentication.md), have the client registered for [!DNL ChatGPT] in your identity provider.

## Open the submission preparation

After the first Production deployment, the app page shows **[!UICONTROL Prepare for submission]**, below **[!UICONTROL Test the app]**.

![Prepare for submission - the Production preparation status and Set up](/help/assets/guide-submission/submission-card.png)

Select **[!UICONTROL Set up]**. Later, the same button shows the next step, such as **[!UICONTROL View progress]** or **[!UICONTROL View results]**.

The **[!UICONTROL Prepare for submission]** dialog has three sections: **[!UICONTROL Set up & prepare]**, **[!UICONTROL Results]**, and **[!UICONTROL Run history]**.

## Add your submission details

In **[!UICONTROL Set up & prepare]**:

1. Under **[!UICONTROL Publisher & legal]**, enter **[!UICONTROL Publisher name]**, **[!UICONTROL Support URL]**, **[!UICONTROL Privacy policy URL]**, and **[!UICONTROL Terms of service URL]**. Use the public name of your intended verified publisher, and a support page rather than an email address. The privacy policy must cover your app, authentication, widget, and analytics data flows.
2. Under **[!UICONTROL Approved icons]**, select **[!UICONTROL Choose logo]** and **[!UICONTROL Choose composer icon]**.
3. If your app uses authentication, under **[!UICONTROL OAuth client registration]**, choose a registration mode that your identity provider supports. For a registered client, enter the client registered for [!DNL ChatGPT], not your Adobe client ID. [!DNL LLM Apps] does not collect a client secret.
4. Optionally, open **[!UICONTROL Additional submission details]** to provide listing text, package name and version, commerce details, a hosted demo URL, supported countries, and release notes. Leave a field blank to let the platform draft suitable copy.
5. Select **[!UICONTROL Save changes]**.

![Set up & prepare - Publisher & legal details, Approved icons, and Save changes](/help/assets/guide-submission/submission-setup.png)

The preparation uses only saved details and icons.

>[!TIP]
>
>OpenAI reviewers need a video walkthrough at a public URL. [!DNL LLM Apps] records the review cases, but does not host the video. Upload the walkthrough to a reviewer-accessible location first, then enter its link in **[!UICONTROL Hosted demo URL]** so it is included in the package.

## Prepare the package

Under **[!UICONTROL Prepare your package]**, check **[!UICONTROL Readiness]**. **[!UICONTROL Ready to prepare]** means your saved setup meets the requirements. Otherwise, the section lists what is still needed, such as a missing detail or a successful Production deployment.

1. Read **[!UICONTROL What happens when you prepare]**. The platform drafts the package and runs review cases against your deployed app. The runs can take several minutes and can appear in the app's analytics.
2. Select **[!UICONTROL I understand this will call my deployed app to prepare review evidence.]**
3. Select **[!UICONTROL Prepare package]**.

![Prepare your package - Ready to prepare, the confirmation checkbox, and Prepare package](/help/assets/guide-submission/submission-prepare.png)

While the run is in progress, the dialog shows **[!UICONTROL Preparation in progress]**. Your package is prepared from the saved app snapshot.

![Preparation in progress - progress bar and start time](/help/assets/guide-submission/submission-progress.png)

Preparation continues in the background. You can close the dialog and return later; the app page shows **[!UICONTROL Preparing package]** until the run finishes. If preparation fails, your saved details remain available.

## Review the results

When the run finishes, open **[!UICONTROL Results]**. The top of the section summarizes the run. **[!UICONTROL Preparation needs attention]** means the platform drafted a package but found something to fix first, for example placeholder legal links.

![Results - the preparation summary, Download report, Download package, and Download recording](/help/assets/guide-submission/submission-results.png)

- **[!UICONTROL Package & report]** - select **[!UICONTROL Download package]** to get the submission ZIP, and **[!UICONTROL Download report]** to get the preparation report. **[!UICONTROL Download package]** is available only when the run produces a complete package.
- **[!UICONTROL Review recordings]** - select **[!UICONTROL Download recording]** and watch the video to confirm the app behaves as intended. One video can cover several review cases.
- **[!UICONTROL Test cases]** - for each case, check the request and its status. Open **[!UICONTROL Expected behavior]** to see what the app should do. Cases for unsupported requests check that the app declines instead of calling an action.

![Test cases - a review case with its request, Expected behavior, and Recorded status](/help/assets/guide-submission/submission-test-cases.png)

The recordings come from the platform's test environment. They are not [!DNL ChatGPT] verification or OpenAI approval.

**[!UICONTROL Before you submit]** lists the details you still need to confirm or provide, such as the package version, purchases, the hosted demo URL, supported countries, and release notes. Below the list, each package and review check shows **PASS**, **WARN**, or **FAIL**; expand a check to see the details. Select **[!UICONTROL Update details]** to fix your saved details, then prepare again.

![Before you submit - remaining details, Update details, and the package checks](/help/assets/guide-submission/submission-before-submit.png)

If you change the app or your details after a run, the results show **[!UICONTROL App or inputs changed since this run]**. Select **[!UICONTROL Prepare again]** to reflect the current app. **[!UICONTROL Run history]** lists earlier preparations; opening one does not replace your saved details.

## Submit in the OpenAI portal

Download the package and follow [Upload and submit your plugin](https://developers.openai.com/plugins/deploy/submission) to:

1. Upload the ZIP and resolve the automated findings.
2. Connect your MCP server and complete domain verification.
3. Complete the review information, including reviewer credentials if your app requires sign-in, and submit for review.
4. Publish the approved plugin.

The portal generates the domain-verification token after you upload the package. To verify the domain, copy the challenge token from the OpenAI portal. In [!DNL LLM Apps], open **[!UICONTROL Settings]** > **[!UICONTROL Submission]**, paste it into **[!UICONTROL OpenAI challenge token]**, and save. [!DNL LLM Apps] serves the token at `/.well-known/openai-apps-challenge` on your app's MCP server, so you do not host it yourself.

### Tips for a smooth review

- **Check authentication on every action.** The portal calls each action of your MCP server when it scans the connection. If an action is marked as requiring authentication but your app does not authenticate it, the calls fail and you must correct the app and upload a new package.
- **Plan for the review time.** After you submit, OpenAI reviews the package before you can publish it, and sends feedback by email. Plan your release date with that review in mind.
- **Upload a new package for metadata changes.** After publication, changes to your MCP server are picked up automatically. Listing details and other package metadata require a new package: prepare it again in [!DNL LLM Apps], then upload it.

## Related

- [Deploy your app](/help/guides/deploy-your-app.md)
- [Test your LLM App as a ChatGPT plugin](/help/guides/test-in-chatgpt.md)
- [Configure ChatGPT extensions](/help/guides/chatgpt-extensions.md)
