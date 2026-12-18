---
title: Prepare your app for ChatGPT submission
description: Use Adobe LLM Apps to prepare the submission package, preparation report, and test recordings for your app, then submit the app in the OpenAI portal.
---

# Prepare your app for ChatGPT submission {#prepare-submission}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

To list your app in the [!DNL ChatGPT] plugin directory, you upload a submission package to OpenAI. [!DNL LLM Apps] helps you prepare it. It creates the package ZIP from your app, sends test requests to your deployed app, and records the results so that you can check them. You then upload the package and finish the submission in the OpenAI portal.

**In this guide:** Learn how to prepare a submission package for your app in [!DNL LLM Apps], and what to do next in the OpenAI portal.

>[!NOTE]
>
>[!DNL LLM Apps] does not submit your app to OpenAI. Developer and domain verification, connection testing, review, and publication happen in the OpenAI portal. See [Upload and submit your plugin](https://developers.openai.com/plugins/deploy/submission).

## Before you begin

- Make sure that you can make changes to the app. Saving submission details and preparing a package change the app, so a read-only app cannot be prepared. See [Permissions to create and manage apps](/help/guides/permissions.md#own-repositories).
- [Deploy your app](/help/guides/deploy-your-app.md) to **Production**. [!DNL LLM Apps] sends its test requests to the Production version of your app.
- Make sure that the actions you want to publish are reviewed and enabled.
- Have your publisher name ready, and the URLs of your support page, privacy policy, and terms of service.
- Have two icons ready: a logo and a composer icon. Each must be a square, non-animated PNG, 64–4096 pixels per side, and no larger than 1 MiB. Use only images that you have permission to publish.
- If your app [authenticates end users](/help/guides/authentication.md), register an OAuth client for [!DNL ChatGPT] in your identity provider, unless your identity provider supports dynamic client registration (DCR) or client ID metadata documents (CIMD).

## Open Prepare for submission

After you deploy your app to Production for the first time, the app page shows the **[!UICONTROL Prepare for submission]** card below **[!UICONTROL Test the app]**.

![Prepare for submission - the Production preparation status and Set up](/help/assets/guide-submission/submission-card.png)

Select **[!UICONTROL Set up]**. Later, the button on the card changes to show the next step, such as **[!UICONTROL View progress]** or **[!UICONTROL View results]**.

The **[!UICONTROL Prepare for submission]** dialog opens. It has three sections: **[!UICONTROL Set up & prepare]**, **[!UICONTROL Results]**, and **[!UICONTROL Run history]**.

## Add your submission details

In **[!UICONTROL Set up & prepare]**:

1. Under **[!UICONTROL Publisher & legal]**, enter **[!UICONTROL Publisher name]**, **[!UICONTROL Support URL]**, **[!UICONTROL Privacy policy URL]**, and **[!UICONTROL Terms of service URL]**.
    - For **[!UICONTROL Publisher name]**, enter the public name that you will verify as the publisher in the OpenAI portal.
    - For **[!UICONTROL Support URL]**, enter the URL of a support or contact page. An email address is not accepted.
    - The privacy policy must describe the data that your app, authentication, widget, and analytics collect and use.
2. Under **[!UICONTROL Approved icons]**, select **[!UICONTROL Choose logo]** and then **[!UICONTROL Choose composer icon]**, and choose a PNG file for each.
3. If your app uses authentication, open **[!UICONTROL OAuth client registration]** and choose how [!DNL ChatGPT] gets an OAuth client. Choose only an option that your identity provider supports:
    - **[!UICONTROL Provided]** - you registered a client for [!DNL ChatGPT]. Enter its **[!UICONTROL Registered client ID]**. Do not enter your Adobe IMS client ID.
    - **[!UICONTROL DCR]** - [!DNL ChatGPT] registers a client by using dynamic client registration.
    - **[!UICONTROL CIMD]** - [!DNL ChatGPT] identifies itself with a client ID metadata document.

    [!DNL LLM Apps] never asks for a client secret.
4. Optionally, open **[!UICONTROL Additional submission details]** and enter the listing text, package name and version, purchase details, hosted demo URL, supported countries, and release notes. If you leave a field blank, [!DNL LLM Apps] drafts the text where it can. Anything it cannot draft appears later under **[!UICONTROL Before you submit]**.
5. Select **[!UICONTROL Save changes]**.

![Set up & prepare - Publisher & legal details, Approved icons, and Save changes](/help/assets/guide-submission/submission-setup.png)

Preparation uses only the details and icons that you saved.

>[!TIP]
>
>OpenAI reviewers need a demo video of your app, ideally recorded in [!DNL ChatGPT], at a URL that they can open. The test recording from [!DNL LLM Apps] is for your own checks and does not replace this demo. Record the demo, upload it to a location that reviewers can access, and enter its URL in **[!UICONTROL Hosted demo URL]** before you prepare the package.

## Prepare the package

Under **[!UICONTROL Prepare your package]**, check **[!UICONTROL Readiness]**. **[!UICONTROL Ready to prepare]** means that your saved details meet the requirements. Otherwise, the section lists what is missing, such as a required detail or a successful Production deployment.

1. Read **[!UICONTROL What happens when you prepare]**. [!DNL LLM Apps] creates the package and sends test requests to your deployed app. This can take several minutes, and the test requests can appear in your app's analytics.
2. Select the **[!UICONTROL I understand this will call my deployed app to prepare review evidence.]** checkbox.
3. Select **[!UICONTROL Prepare package]**.

![Prepare your package - Ready to prepare, the confirmation checkbox, and Prepare package](/help/assets/guide-submission/submission-prepare.png)

While preparation runs, the dialog shows **[!UICONTROL Preparation in progress]**. [!DNL LLM Apps] uses your app and details as they were when you selected **[!UICONTROL Prepare package]**.

![Preparation in progress - progress bar and start time](/help/assets/guide-submission/submission-progress.png)

You can close the dialog and come back later. Preparation continues in the background, and the card on the app page shows **[!UICONTROL Preparing package]** until it finishes. If preparation fails, your saved details are kept.

## Review the results

When preparation finishes, open **[!UICONTROL Results]**. The top of the section summarizes the outcome. **[!UICONTROL Preparation needs attention]** means that [!DNL LLM Apps] created a draft package but found problems that you must fix first, such as placeholder legal links.

![Results - the preparation summary, Download report, Download package, and Download recording](/help/assets/guide-submission/submission-results.png)

- **[!UICONTROL Package & report]** - select **[!UICONTROL Download package]** to get the submission ZIP, and **[!UICONTROL Download report]** to get the preparation report. **[!UICONTROL Download package]** is available only when preparation produces a complete package.
- **[!UICONTROL Review recordings]** - select **[!UICONTROL Download recording]** and watch the video to confirm that your app behaves as intended. One video can include several test cases.
- **[!UICONTROL Test cases]** - for each test case, check the request that was sent and its status. Open **[!UICONTROL Expected behavior]** to see what the app should do. Some test cases ask for things that your app does not support. For these, the app should decline the request without calling an action.

![Test cases - a review case with its request, Expected behavior, and Recorded status](/help/assets/guide-submission/submission-test-cases.png)

The recordings come from the [!DNL LLM Apps] test environment. They do not mean that [!DNL ChatGPT] verified your app or that OpenAI approved it.

**[!UICONTROL Before you submit]** lists the details that you still need to confirm or enter, such as the package version, whether the app involves purchases, the hosted demo URL, supported countries, and release notes. Below the list, each check shows **PASS**, **WARN**, or **FAIL**. Expand a check to see the details. To fix a detail, select **[!UICONTROL Update details]**, save your changes, and prepare the package again.

![Before you submit - remaining details, Update details, and the package checks](/help/assets/guide-submission/submission-before-submit.png)

If you change your app or your details after preparation, **[!UICONTROL Results]** shows **[!UICONTROL App or inputs changed since this run]**. Select **[!UICONTROL Prepare again]** to create a new package from the current app and details. **[!UICONTROL Run history]** lists earlier preparations. Opening one does not change your saved details.

## Submit in the OpenAI portal

When the package is complete, download it and follow [Upload and submit your plugin](https://developers.openai.com/plugins/deploy/submission) in the OpenAI documentation to:

1. Upload the ZIP and fix any problems that the automatic checks find.
2. Connect your MCP server and complete domain verification.
3. Enter the review information, including sign-in details for reviewers if your app requires sign-in, and submit the app for review.
4. Publish the approved plugin.

To verify your domain:

1. After you upload the package, copy the challenge token that the OpenAI portal shows.
2. In [!DNL LLM Apps], open your app's **[!UICONTROL Settings]** > **[!UICONTROL Submission]**.
3. Under **[!UICONTROL Domain verification]**, paste the token into **[!UICONTROL OpenAI challenge token]** and select **[!UICONTROL Save]**.
4. [Deploy your app](/help/guides/deploy-your-app.md) to Production again. The token is published only after the next deployment.
5. Return to the OpenAI portal and complete the verification.

[!DNL LLM Apps] serves the token at `/.well-known/openai-apps-challenge` on your app's domain, so you do not need to host it yourself.

### Tips for a smooth review

- **Check the authentication of every action.** When the OpenAI portal scans your MCP server, it calls every action. If an action is marked as requiring authentication but the call cannot be authenticated, the scan fails. You then need to fix the app, prepare a new package, and upload it again.
- **Allow time for the review.** After you submit, OpenAI reviews your app before you can publish it and sends feedback by email. Take this time into account when you plan your release date.
- **Upload a new package when listing details change.** After publication, [!DNL ChatGPT] picks up changes to your MCP server automatically when you redeploy. Changes to the listing details or other package metadata need a new package. Prepare it again in [!DNL LLM Apps] and upload it in the OpenAI portal.

## Related

- [Deploy your app](/help/guides/deploy-your-app.md)
- [Test your LLM App as a ChatGPT plugin](/help/guides/test-in-chatgpt.md)
- [Configure ChatGPT extensions](/help/guides/chatgpt-extensions.md)
