---
title: Beta Onboarding
description: Get started with Adobe LLM Apps as a Beta program participant.
---

>[!IMPORTANT]
>
>**Disclaimer:** This is a beta release of LLM Apps. The features, workflows, and UI shown here do not necessarily represent the final state of the application or the product.

As a Beta program participant, you will receive an email with three files:

- **Application code** — contains the action handlers you will deploy to Adobe I/O Runtime.
- **EDS project** — contains the Edge Delivery Services code associated with your actions.
- **App configuration reference** — your app-specific document with all the values to enter in the LLM Apps UI: action names, descriptions, parameters, and widget URLs.

## Before you begin

Before diving into the steps, get familiar with the key concepts used throughout this guide. It will save you time and help everything click into place.

**LLM App** — your branded assistant that users interact with inside ChatGPT or other LLM platforms.

**Action** — a capability your app offers. For example, "Find a distributor" or "Browse products". Each action is invoked by the LLM when the user asks a relevant question.

**Action handler** — the code that runs when an action is invoked. It can call your APIs, fetch live data, or return static data. The sample handlers provided by Adobe return hardcoded data so you can verify the setup end-to-end before connecting your real backend.

**Widget** — the visual response shown to the user — a card, carousel, table, or any custom UI rendered alongside the LLM's text reply.

**App configuration reference** — a file Adobe provides that tells you exactly what to enter for each action when setting up your app.


## Step 1: Push the provided archives to GitHub

Adobe provides two zip archives by email:

- **Application code** (`<project-name>.zip`) — the action handlers that run on Adobe I/O Runtime and power your app's logic. You will deploy these as-is to get the app working end-to-end, then update them later to connect your real backend.
- **EDS project** (`<project-name>-eds.zip`) — the frontend code for your widgets. Adobe pre-built these for you; this is your codebase to own, customize, and style to match your brand.

Create **two new empty repositories** on GitHub (one per archive), then unzip each archive and push it. We recommend naming each repository after the corresponding zip file — `<project-name>` for the application code and `<project-name>-eds` for the EDS project.

> `<your-github-org>` refers to either your personal GitHub username or a GitHub organization — whichever account will own the repositories.

**Application code repository** — unzip the archive, initialize a local git repository, and push it to GitHub:

```bash
# Unzip and enter the folder
unzip <project-name>.zip
cd <project-name>

# Initialize and push
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:<your-github-org>/<your-repo>.git
git push -u origin main
```

**EDS repository** — repeat the same steps for the EDS archive, pointing to the second repository:

```bash
unzip <project-name>-eds.zip
cd <project-name>-eds

git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:<your-github-org>/<your-eds-repo>.git
git push -u origin main
```


## Step 2: Install the Adobe LLM Apps Link GitHub App

Install the **Adobe LLM Apps Link** GitHub App to allow LLM Apps to access your application code repository.

1. Go to [github.com/apps/adobe-llm-apps-link](https://github.com/apps/adobe-llm-apps-link) and click **Install**.
2. Select the GitHub account or organization where you pushed the two repositories and click **Install**.

   ![Adobe LLM Apps Link — GitHub App install page](/help/assets/guide-create-app/github-app-install.png)

3. Under **Repository access**, select **only the application code repository** (not the EDS one) and click **Save**.

   ![Adobe LLM Apps Link — repository access](/help/assets/guide-create-app/github-repo-access.png)


## Step 3: Create an LLM App

Navigate to [experience.adobe.com/#/@llmapps/llm-apps/](https://experience.adobe.com/#/@llmapps/llm-apps/) and click **Create LLM App**.

![Apps page — no apps created yet](/help/assets/guide-create-app/first-load.png)

Fill in the **App details** using the values from the **App details** section in your app configuration reference:

- **LLM App Name**
- **LLM App Description**
- **Your website**

![Create App dialog](/help/assets/guide-create-app/app-details-1.png)

Under **Analytics data region**, select the region where analytics data will be stored. This **cannot be changed** after the app is created.

>[!IMPORTANT]
>
>The analytics data region cannot be changed after the app is created.

![Analytics data region dropdown](/help/assets/guide-create-app/app-details-analytics-dropdown.png)

Under **Repository**, select the GitHub organization and the **application code repository** you pushed earlier.

![Create App dialog — repository linked](/help/assets/guide-create-app/app-details-repo-linked.png)

Leave **Automatically suggest actions based on your website** unchecked — you will configure actions manually.

Accept the **Adobe Developer Terms**, then click **Create App**.

![Creating app — loading screen](/help/assets/guide-create-app/app-loading.png)

![App Detail page](/help/assets/guide-create-app/app-detail-top.png)


## Step 4: Publish the EDS project so your widgets have a URL

In this step you set up the EDS project Adobe provided and publish it through DA.live — Adobe's authoring and CDN layer. Each published document becomes the widget shown to the user when an action is invoked, so this step is what makes your widgets live and reachable.

### Step 4.1: Connect the EDS repo to DA.live

1. Go to [github.com/apps/aem-code-sync](https://github.com/apps/aem-code-sync). If the app is not yet installed, click **Install**. If it is already installed, click **Configure** and add `<your-eds-repo>` to the list of repositories it can access.
2. After installation, you land on an **AEM Code Sync registered** confirmation page. Under **What's next → Create your content**, click the DA.live link.
3. On the **Demo content** screen, select **None** and click **Make something wonderful**.
4. You are taken to the DA.live Author view for your site.

### Step 4.2: Create a DA.live document for each action

In DA.live you need to create **one document per action**. Once published, each document becomes the widget shown to the user when that action is invoked.

For each action:

1. In DA.live, create a new document at the root of your site and name it as specified in your app configuration reference (see **DA.live documents** section).
2. In the document, use the left sidebar and click **Block** to insert a new block.
3. Set the block header to the block name specified in your app configuration reference (see **DA.live documents** section).
4. Publish the document using the **Publish** button (the paper plane icon in the top toolbar).

> Once published, each document is accessible at:
> `https://main--<your-eds-repo>--<your-github-org>.aem.live/<document-name>`
> This URL is what you will reference in the **Widget URL** field when configuring each action in the LLM Apps UI.


### Step 4.3: Configure CORS headers for the EDS site

To allow LLM platforms to load your widgets cross-origin, you need to add an `Access-Control-Allow-Origin` header to your EDS site.

Go to the **HTTP Headers Editor** at [tools.aem.live/tools/headers-edit/index.html](https://tools.aem.live/tools/headers-edit/index.html).

1. Enter your **Organization** (`<your-github-org>`) and **Site** (your EDS repository name) and click **Fetch**. You will be prompted to authenticate and authorize access to your site.
2. Under path `/**`, click **Add Header**.
3. Set the header name to `Access-Control-Allow-Origin` and the value to `*`.
4. Click **Save**.

> For full documentation on custom HTTP headers in AEM Edge Delivery Services, see [aem.live/docs/custom-headers](https://www.aem.live/docs/custom-headers).

After saving the headers, trigger a code sync to propagate the changes to all files:

```bash
curl -X POST "https://admin.hlx.page/code/<your-github-org>/<your-eds-repo>/main/*"
```


## Step 5: Add Actions

In the [LLM Apps UI](https://experience.adobe.com/#/@llmapps/llm-apps/), open your app and navigate to **Actions** in the left sidebar. Click **+** to create a new action. Repeat for every action described in your app configuration reference (see **Action 1**, **Action 2**, **Action 3** sections).

![Actions page — no actions yet](/help/assets/guide-create-action/actions-empty.png)

### Action tab

- **Action name** and **Description** — used by LLM platforms to decide when to invoke the action. Use the exact values from the **Action tab** section in your app configuration reference.
- **Input parameters** — name, type, and description for each parameter. Use the values from the **Action tab** section in your app configuration reference.

![Create Action — basic information](/help/assets/guide-create-action/action-basic-info.png)

### Widget Metadata tab

- **Type** — select **EDS**.

Expand **CSP Configuration** and fill in:

- **CSP — Connect domains** — use the values from the **Widget Metadata tab** section in your app configuration reference.
- **CSP — Resource domains** — use the values from the **Widget Metadata tab** section in your app configuration reference.

![Create Action — widget metadata](/help/assets/guide-create-action/widget-metadata.png)

![Create Action — permissions and CSP](/help/assets/guide-create-action/widget-permissions-csp.png)

### Widget Builder tab

Under **Widget source**, select **Use an existing widget**, then fill in:

- **Script URL** — use the value from the **Widget Metadata tab** section in your app configuration reference.
- **Widget URL** — use the value from the **Widget Metadata tab** section in your app configuration reference.

Click **Create action**. The action appears as a card on the Actions page with an **EDS** badge and parameter count.

![Actions page — action created](/help/assets/guide-create-action/actions-with-action.png)


## Step 6: Deploy

Once all actions are configured, go to the App Detail page and click **Deploy** in the top-right corner.

![App Detail — ready to deploy](/help/assets/guide-deploy/app-detail-deploy-ready.png)

Select the target environment and click **Deploy**. The pipeline runs through four steps: preparing credentials, starting deployment, building your app from the repository, and publishing to Adobe I/O Runtime.

![Deploy pipeline running](/help/assets/guide-deploy/deploy-pipeline-deploying.png)

When complete, scroll to the **Test the app** section on the App Detail page and copy the **MCP server URL** — you will need it to register your app in ChatGPT.

![Deploy successful](/help/assets/guide-deploy/app-detail-deploy-finish.png)

![Test the app — deployed URLs](/help/assets/guide-deploy/test-app-deployed.png)


## Step 7: Add the app to ChatGPT

> Adding custom apps to ChatGPT requires a **Pro**, **Business**, or **Enterprise** subscription. Free and Plus plans do not support custom MCP apps.

1. In ChatGPT, click your profile avatar and go to **Settings**.

   ![ChatGPT — Settings menu](/help/assets/guide-test-chatgpt/chatgpt-settings-menu.png)

2. Select **Apps** in the sidebar, click **Advanced settings**, and enable **Developer mode**.

   ![ChatGPT — Developer mode enabled](/help/assets/guide-test-chatgpt/chatgpt-developer-mode.png)

3. Go to **Settings → Apps** and click **Create app**.

   ![ChatGPT — Create app dialog](/help/assets/guide-test-chatgpt/chatgpt-create-app.png)

4. Paste the **MCP server URL** copied from LLM Apps, set **Authentication** to *No Auth*, check the acknowledgement checkbox, and click **Create**.

Your app appears under **Enabled apps** with a **DEV** badge.

![ChatGPT — app enabled](/help/assets/guide-test-chatgpt/chatgpt-app-enabled.png)

Start a new conversation, attach your app using the **+** button or by typing **@** followed by your app name, and ask a question that matches one of your configured actions.

![ChatGPT — select app from menu](/help/assets/guide-test-chatgpt/chatgpt-select-app.png)

![ChatGPT — action result](/help/assets/guide-test-chatgpt/chatgpt-response.png)

## What's next

The sample app you deployed uses hardcoded data. To turn it into a production-ready experience:

- **Connect your APIs** — Update the action handlers in your application code repository to call your real APIs, databases, or services. Each handler lives at `actions/<action-name>/index.js`.
- **Review and refine your widgets** — Open your EDS project, adjust the block styles and layout to match your brand, and verify the widget renders correctly with live data.
- **Redeploy** — Once your handlers and widgets are updated, push your changes to GitHub and click **Deploy** in the LLM Apps UI to publish the new version.
- **Submit for publishing** — When you are satisfied with the experience, submit your app for review through the ChatGPT plugin or connector publishing process. Adobe does not control this process — refer to the LLM platform's documentation for submission requirements and timelines.

