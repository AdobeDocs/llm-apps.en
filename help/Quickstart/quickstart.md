---
title: Quickstart Guide
description: This is the Adove LLM Apps Quickstart Guide.
---
## Quickstart guide

Follow these steps to create your first LLM App and deploy it to a staging environment.

### Step 1: Create your LLM App

1. Log in to Adobe Experience Manager and navigate to **LLM Apps**.
2. Click **Create App**.
3. In the *Create LLM App* dialog, provide the following:
   - **LLM App Name** — A display name for your app (for example: *Frescopa App*).
   - **LLM App description** — A short description of what the app does (for example, *Helps users discover Frescopa and a coffee testing through ChatGPT*).
   - **Your website** — The URL of your brand website (for example, `www.frescopa.com`). LLM Apps uses this to create pre-configured actions.
   - **Select repository** — Choose the GitHub repository where LLM widgets will be stored and managed.
4. Click **Create LLM App**.

The system begins scanning your AEM and website to generate intelligent action pre-configurations. This initial setup takes approximately 10 minutes.

> [!NOTE] 
> If your repository does not appear in the list, go to **Manage Repos on GitHub** to add it.

### Step 2: Review and customize actions

Once action generation is complete, navigate to **LLM Actions** to review the suggested actions.

Each action card displays:
- A **name and description** of the action.
- A **widget preview** showing how the action will appear inside a ChatGPT conversation.
- A **deployment status** badge (*Not deployed*, *Deployed to staging*, or *Deployed to prod*).
- A **review status** badge (*Pre-configured, needs review* or *Reviewed*).

For each action, you can:

1. Click **Review** to open the action detail view.
2. Under **LLM Widget details**, connect your GitHub owner and repository name, then click **Generate LLM Widget**. The system creates the layout, components, and fields for the widget and opens a pull request in your repository.
3. Once the pull request is merged, update the **LLM Widget Link** to point to the main branch URL.
4. Under **Action details**, review or edit the action description, annotations (*Destructive hint, Open world hint, Read only hint*), and OpenAI metadata.
5. Click **Mark as reviewed** when the action is ready.

Repeat this process for each action you want to publish. When all actions are reviewed, a confirmation banner appears: *All actions are reviewed! Now you need to go to the deployment page to deploy your app.*

> **Tip:** You can also create actions manually by clicking **Create Action** at the top of the LLM Actions page.

### Step 3: Deploy your app

1. From the **Your app** overview page, click **Deploy**.
2. In the *Deploy App* dialog, select a **Target environment** (for example, *Staging*).
3. Click **Deploy**.

The app status updates to *Deployed to staging* and all reviewed actions are activated in that environment.

Once deployed to staging, the **Test the app** section on the **Your app** page generates a shareable URL that you and your teamm can use to validate the experience inside ChatGPT.

After staging validation is complete, repeat the deployment process and select **Production** as the target environment.

> [!NOTE] 
> After deployment to production, you must also connect the LLM App to the LLM surface (for example, publish it to the OpenAI marketplace). Contact your OpenAI account representative for guidance on this step.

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
   - *"What coffee types are available right now?"*
   - *"I'd like to schedule a coffee tasting."*
   - *"Build me a coffee blend."*

### Step 5: Control visibility after deployment

After deployment, you can enable or disable individual actions from the **Your app** overview page without triggering a full redeployment.

Each action card displays a **Visibility** toggle. Turning a toggle off hides that action from the live LLM surface immediately.

> [!NOTE] 
> If you update and re-review an action after deployment, a *Deployment needed* banner appears. Redeploy the app to apply the latest changes.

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

## Try a live demo: The Frescopa app

Adobe provides a live demo app built for Freshcopa that you can connect to your own ChatGPT account today — no deployment required.

**Step 1 — Link the Frescopa app to ChatGPT**

1. Go to www.chatgpt.com.
2. Login to your ChatGPT corportate account with your Adobe email address and go through the normal SSO process.
3. Open Profile settings by clicking on the botton left side account icon.
4. Open Settings and click on the Apps menu.
![image](/help/assets/screenshot1.png)
5. Enable developer mode by clicking on Advanced settings (from within the Apps menu) and toggle the switch on.
![image](/help/assets/screenshot2.png)
6. Go back in the Apps menu and click on Create App.
7. In the pop-up of the model introduce the following items:
   - Name of the app: can be anything. You can name it FrescopaApp
   - MCP url: https://publish-p169116-e1811065.adobeaemcloud.com/frescopa
   - Authentication: No authentication
   - Check the "I understand and want to continue" and click create.
   ![image](/help/assets/screenshot3.png)
   You have now added your application within your account and you can test the application.
8. Clicking on create will create an entry of the app inside your app lists. 
![image](/help/assets/screenshot4.png)
9. By clicking on the arrow next to the app name you can see the actions that this application has: 
   - getCofeeList
   - getCofeeDetails
   - booktesting

   All of these actions and their widgets are available for ChatGPT to use within a conversation.
   ![image](/help/assets/screenshot5.png)
   Note: scroll to the end to show actions and widgets. Widgets are the UI consumers will interact with to finalize the action.
10. Open a new Chatgpt windows to write prompts and test the application. Before writing a prompt chose the application that you just added by clicking the + sign and then go to More and chose Frescopa App.
You can see that the app is "referenced" for every prompt. 
11. Now, open a new conversation in ChatGPT and select the Frescopa App.
   The user begins with a natural question:
   “I would love some exquisite coffee recommendations.”
   ChatGPT understands the intent and automatically calls the getCoffeeList action. Instead of just returning text from it's own knowledge, ChatGPT retrieves structured live product data from the brand.

      Now the user can continue refining their request.
      For example:
      “Tell me more about House Blend - Dark Roast"
      ChatGPT now calls another action: getCoffeeDetails.
      So the conversation evolves naturally while the ChatGPT interacts with the brand’s systems behind the scenes.
![image](/help/assets/screenshot6.png)
      Note: make sure that every prompt that you might have has the application added in the prompt referance.
12. At the end of the response, ChatGPT suggests next best actions. One of them is: "Book a tasting experience".
   This is where the ChatGPT moves from information to conversion.
   So the user asks:
   
      “Can you book a tasting near zipcode 12345?”
      ChatGPT now activates the booking action. Instead of sending the user to a website, a widget appears directly inside the conversation, allowing them to:
    - choose a location.
    - select a date.
    - confirm the booking.
The entire flow happens inside ChatGPT. No switching channels, no additional navigation.
![image](/help/assets/screenshot7.png)

## Frescopa app live demo Summary

This is powerful because it allows brands to:
- show up at the exact moment of consumer intent — not just to answer questions, but to actually take action.
- guide users through the right flow, activate real business outcomes, and complete the journey directly inside the conversation.
- gaining visibility into what consumers ask and which actions they take.
And brand can do this without rebuilding anything — by reusing existing APIs, content, and business logic, while maintaining full governance and control in AEM.

So what we’re really seeing is a shift:
- AI is no longer just a discovery channel — it becomes a place where business actually happens. 

If this is interesting to you, we’re currently working with a set of early customers to take these applications into production.
You can get access to the product, start experimenting with your team, by joining our beta program. Just send us a mail at: llm-apps-beta@adobe.com

## Learn more

Here are resources to help you get the most out of Adobe LLM Apps:

- Join the beta program— Partner with Adobe to shape the future of AI-driven customer journeys inside LLMs and secure first-mover advantage in AI performance channels.
- **[Adobe Experience Manager documentation](https://experienceleague.adobe.com/en/docs/experience-manager)** — Learn about the AEM platform that powers LLM Apps.
- **[Adobe Customer Journey Analytics](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-landing)** — Explore the analytics capabilities underlying LLM Apps reporting.
- **[Adobe LLM Optimizer](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/home)** — Complement LLM Apps with brand visibility tracking and generative engine optimization.