---
title: Quickstart Guide
description: This is the Quickstart Guide.
---
## Quickstart guide

Follow these steps to create your first LLM App and deploy it to a staging environment.

### Step 1: Create your LLM App

1. Log in to Adobe Experience Manager and navigate to **LLM Apps**.
2. Click **Create App**.
3. In the *Create LLM App* dialog, provide the following:
   - **LLM App Name** — A display name for your app (for example, *BMW App*).
   - **LLM App description** — A short description of what the app does (for example, *Helps users discover BMW models and book a test drive through ChatGPT*).
   - **Your website** — The URL of your brand website (for example, `www.bmw.com`). LLM Apps uses this to create pre-configured actions.
   - **Select repository** — Choose the GitHub repository where LLM widgets will be stored and managed.
4. Click **Create LLM App**.

The system begins scanning your AEM experience fragments and website to generate intelligent action pre-configurations. This initial setup takes approximately 10 minutes.

> **Note:** If your repository does not appear in the list, go to **Manage Repos on GitHub** to add it.

---

### Step 2: Review and customize actions

Once action generation is complete, navigate to **LLM Actions** to review the suggested actions.

Each action card displays:
- A **name and description** of the action.
- A **widget preview** showing how the action will appear inside a ChatGPT conversation.
- A **deployment status** badge (*Not deployed*, *Deployed to staging*, or *Deployed to prod*).
- A **review status** badge (*Pre-configured, needs review* or *Reviewed*).

For each action, you can:

1. Click **Review** to open the action detail view.
2. Under **LLM Widget details**, connect your GitHub owner and repository name, then click **Generate LLM Widget**. The system creates the layout, components, and fields for the action and opens a pull request in your repository.
3. Once the pull request is merged, update the **LLM Widget Link** to point to the main branch URL.
4. Under **Action details**, review or edit the action description, annotations (Destructive hint, Open world hint, Read only hint), and OpenAI metadata.
5. Click **Mark as reviewed** when the action is ready.

Repeat this process for each action. When all actions are reviewed, a confirmation banner appears: *All actions are reviewed! Now you need to go to the deployment page to deploy your app.*

> **Tip:** You can also create actions manually by clicking **Create Action** at the top of the LLM Actions page.

---

### Step 3: Deploy your app

1. From the **Your app** overview page, click **Deploy**.
2. In the *Deploy App* dialog, select a **Target environment** (for example, *Staging*).
3. Click **Deploy**.

The app status updates to *Deployed to staging* and all reviewed actions are activated in that environment.

Once deployed to staging, the **Test the app** section on the **Your app** page generates a shareable URL that you and your teammates can use to validate the experience inside ChatGPT.

After staging validation is complete, repeat the deployment process and select **Production** as the target environment.

> **Note:** After deployment to production, you must also connect the LLM App to the LLM surface (for example, publish it to the OpenAI marketplace). Contact your Adobe account representative for guidance on this step.

---

### Step 4: Link and test inside ChatGPT

To test your deployed app inside ChatGPT:

**Set up your ChatGPT account:**
1. Log in to your ChatGPT paid account.
2. Open **Settings → Advanced settings** and enable **Developer mode**.

**Connect your app:**
1. Go to **Apps → Create App**.
2. Enter the following:
   - **Name** — Any name (for example, *My Brand App*).
   - **MCP URL** — Available from the **Your app** page after deployment.
   - **Authentication** — None.
3. Check the confirmation checkbox and click **Create**.

**Run test prompts:**
1. Open a new ChatGPT chat window.
2. Click the **+** icon and select your app from **More**.
3. Try prompts aligned to your configured actions — for example:
   - *"What BMW models are available to lease right now?"*
   - *"I'd like to schedule a test drive."*
   - *"Build me a custom BMW."*

---

### Step 5: Control visibility after deployment

After deployment, you can enable or disable individual actions from the **Your app** overview page without triggering a full redeployment.

Each action card displays a **Visibility** toggle. Turning a toggle off hides that action from the live LLM surface immediately.

> **Note:** If you update and re-review an action after deployment, a *Deployment needed* banner appears. Redeploy the app to apply the latest changes.

---

## Analytics

The LLM Apps analytics dashboard provides insights into how users interact with your app inside LLM conversations. It is powered by Adobe Customer Journey Analytics (CJA) and is accessible from the **Analytics** section of the LLM Apps interface.

### Available metrics

| Metric | Description |
|--------|-------------|
| **Action triggers** | Total number of times actions were triggered by users. |
| **Successfully completed** | Percentage of triggered actions that resulted in a completed interaction. |
| **Abandonment rate** | Percentage of users who triggered an action but did not complete it. |
| **Triggers per action** | Breakdown of trigger counts by individual action. |
| **Action success rate** | Per-action completion percentage. |
| **Top triggering prompts** | The user queries that most frequently activated brand experiences, with popularity, visibility score, and mention counts. |

### CJA dashboards

For deeper analysis, click **Open in CJA** to access full Customer Journey Analytics dashboards. CJA dashboards for LLM Apps provide:

- **Intent before conversion** — Understand what users were asking before they completed or abandoned an action.
- **AI-native journey mapping** — Visualize the path users take through your actions in a single conversation using tool invocation path flows.
- **Conversation tone and sentiment** — Measure the emotional tone of conversations that activated your brand experiences.
- **Augmented existing analytics** — Combine LLM interaction data with your existing web and app analytics for a unified view of the customer journey.

---

## Try a live demo: The Sunstar app

Adobe provides a live demo app built for Sunstar oral care that you can connect to your own ChatGPT account today — no deployment required.

**Step 1 — Link the Sunstar app to ChatGPT**

1. Log in to your ChatGPT paid account.
2. Open **Settings → Apps → Advanced settings** and enable **Developer mode**.
3. Go to **Apps → Create App** and enter:
   - **Name:** `SunstarApp` (or any name)
   - **MCP URL:** `https://publish-p169116-e1811065.adobeaemcloud.com/llma-boilerplate`
   - **Authentication:** None
4. Check *I understand and want to continue*, then click **Create**.
5. Click the arrow next to the app name to view its available actions: *Get product list*, *List product details*, *Find nearby store*.

**Step 2 — Try some prompts**

1. Open a new ChatGPT window.
2. Click **+**, go to **More**, and select *SunstarApp*.
3. Try the following prompts:
   - *"I have sensitive gums, what do you recommend?"*
   - Click **More details** on one of the product cards that appears.
   - *"Find a nearby store where I can buy it."*

---

## Learn more

Here are resources to help you get the most out of Adobe LLM Apps:

- **[Join the beta program](#)** — Partner with Adobe to shape the future of AI-driven customer journeys inside LLMs and secure first-mover advantage in AI performance channels.
- **[Adobe Experience Manager documentation](https://experienceleague.adobe.com/en/docs/experience-manager)** — Learn about the AEM platform that powers LLM Apps.
- **[Adobe Customer Journey Analytics](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-landing)** — Explore the analytics capabilities underlying LLM Apps reporting.
- **[Adobe LLM Optimizer](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/home)** — Complement LLM Apps with brand visibility tracking and generative engine optimization.

---

*Adobe LLM Apps is part of Adobe Experience Manager. This product is currently in beta. Features, UI, and documentation are subject to change.*
