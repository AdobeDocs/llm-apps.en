---
title: Troubleshoot Adobe LLM Apps
description: Resolve common infrastructure, action generation, handler, widget, deployment, authentication, and LLM platform connection problems.
---

# Troubleshooting {#troubleshooting}

>[!IMPORTANT]
>
>LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. Once metering begins, each app invocation will count toward the customer's AEM Sites Content Requests. Adobe will announce the metering rate and start date before metering takes effect.

Start with the observable symptom. Do not share credentials, tokens, private MCP URLs, or sensitive handler results while troubleshooting.

## App creation and action generation

| Symptom | What to try |
|---------|-------------|
| Playground app setup fails | Read the error under **[!UICONTROL Setup didn't finish]**, then select **[!UICONTROL Retry]**. If the page cannot check progress, select **[!UICONTROL Check again]**; setup continues in the background. If **[!UICONTROL Your app wasn't deployed to Stage]** appears, review the actions and deploy the app yourself. See [Create a Playground app](/help/guides/create-app.md#playground-setup) |
| No AEM program is available | Ask your administrator for program access. If loading failed, select **Retry loading programs** |
| No AEM environment is eligible, or you cannot create in the selected environment | You need the Developer role, active App Builder access, and membership under **Users** in the AEM Administrators profile for Author or Publish in that environment. See [Permissions to create and manage apps](/help/guides/permissions.md#own-repositories) |
| The app shows **[!UICONTROL Read only]**, or its buttons are unavailable | Select **[!UICONTROL Read only]** to see the missing access, then ask your administrator for it. If **[!UICONTROL We could not check your access.]** appears instead, refresh the page. See [Read-only apps](/help/guides/permissions.md#read-only) |
| A change or deployment fails with a permission error | Every change to an app with your own repositories requires the same access. Reload the page. If the app shows **[!UICONTROL Read only]**, select it to see the missing access, then ask your administrator for it. See [Permissions to create and manage apps](/help/guides/permissions.md#own-repositories) |
| **[!UICONTROL Link this app to an AEM environment]** appears | The app was created before apps were linked to an environment, so nobody can edit it. Select its environment, and its program if the app has none, then select **[!UICONTROL Link app]**. See [Link an existing app](/help/guides/permissions.md#link-existing-app) |
| Repository validation asks for the Developer role or AEM Administrators access | Ask your administrator for the listed access, then select **Validate repository** again. See [Permissions to create and manage apps](/help/guides/permissions.md#own-repositories) |
| New repositories do not appear | Add the repository to the Cloud Manager program as a private repository and wait for its status to be **Ready**, then reopen the repository list. Repositories hosted by Adobe in Cloud Manager are not supported |
| No Edge Delivery Services site linked | A widget repository that is not on GitHub must be linked to an EDS site in Cloud Manager with Bring Your Own Git. Link it, then select **Validate repository** again. See [Bring your own Git](https://www.aem.live/developer/byo-git) |
| Action or widget repository validation fails | Use a compatible existing project or an empty repository. Use separate repositories for actions and widgets, then select **Validate repository** again |
| AEM site setup or access validation fails (GitHub widget repository) | Follow [Set up AEM site access](/help/guides/create-app.md#aem-site-access). For a new Code Sync installation, complete its confirmation-page wizard. For an existing site, keep the installation and ask a site administrator to grant your Adobe account `admin` access through AEM User Admin. Confirm that Code Sync covers the widget repository, then select **Validate AEM setup** |
| DA write access is required | Ask a DA organization administrator to grant the Adobe account used in LLM Apps write access to all content in the site. Follow [Grant DA write access](/help/guides/create-app.md#da-write-access), sign in with that account, then select **Validate AEM setup**. AEM site roles do not grant DA permissions |
| AEM or DA access could not be verified | Try **Validate AEM setup** again for a temporary verification failure. If the message instead reports an access denial, correct the AEM or DA permissions using the instructions above before retrying |
| Creating an app with your own repositories did not generate actions | Creating the app only sets up its repositories. On the app page, select **[!UICONTROL Build actions automatically]**, enter **[!UICONTROL Your website]**, and select **[!UICONTROL Build my actions]**. See [Create actions](/help/guides/creating-actions.md). Playground apps generate actions automatically |
| Actions are still generating | The UI estimates up to 30 minutes for generation. Follow progress on the Actions page, or leave the page and return later |
| Action generation reports failure | Confirm the website is public over HTTPS and, for your own repositories, that repository access is still valid. Contact the LLM Apps team with the visible error message if the problem persists |

## Actions and handlers

| Symptom | What to try |
|---------|-------------|
| Action is not invoked | Enable the app's plugin or connector in the conversation. Confirm **Expose to AI model** in the action settings and the action's **Visibility** switch on the app page are on. Improve the description and redeploy metadata changes |
| Empty or error response | Run `npm test`, then call the handler with MCP Inspector or `curl`. See [Local handler development and testing](/help/reference/development.md) |
| Handler works locally but not after deployment | Check the latest pushed commit, confirm the runtime configuration, and verify that the action code identifier matches `actions/<code-identifier>/index.js` |
| Generated action cannot be marked as reviewed | Confirm handler and widget generation succeeded. Check the generated pull requests or branches for merge conflicts, reload the action, and select **Mark as reviewed** again. With your own repositories, if the review asks you to merge a branch yourself, merge it with your usual process first |

## Widgets

| Symptom | What to try |
|---------|-------------|
| Widget does not render | Verify the Script URL, Widget URL, HTTPS, EDS publication, CSP domains, and CORS headers |
| Widget renders but shows no data | Call the handler with MCP Inspector and compare its `structuredContent` shape with the fields read from `bridge.toolResult` |
| Widget works in direct preview but not in the LLM platform | Direct preview might use sample data. Test the deployed handler result and verify the EDS origin is allowed by CORS and CSP |
| Browser request is blocked | Add only the required origin to the correct CSP field and redeploy |
| HTTP Headers Editor cannot save the configuration | Use the [AEM Configuration Service](https://aem.live/docs/config-service-setup) or ask the EDS administrator to initialize the site headers configuration |

Do not log complete `bridge.toolResult` values when they can contain personal or sensitive data.

## ChatGPT extensions

For missing entrypoints, file-viewer problems, invalid icon URLs, display settings, or composer mention errors, see [ChatGPT extensions troubleshooting](/help/guides/chatgpt-extensions.md#troubleshooting). Check client support before changing the app: a working connection does not mean every extension is supported in that client.

## Deployment

| Symptom | What to try |
|---------|-------------|
| Deployment fails during **Preparing** | Verify the handler repository is linked and your Adobe Developer Console access is still valid |
| Deployment fails during **Build app** | Run `npm install`, `npm test`, and `npm run build` locally. Fix dependency, syntax, or test failures and push the changes |
| Deployment succeeds but changes are missing | Confirm the expected commit was pushed and redeploy to the same environment |
| Action remains **Not deployed** | Deploy again after reviewing the action or changing its metadata |

## Authentication {#authentication}

Applies when **[!UICONTROL Enable authentication]** is on. See [Authenticate end users with your own identity provider](/help/guides/authentication.md).

| Symptom | What to try |
|---------|-------------|
| Actions are still public after saving the settings | Deploy the app again to that environment. Authentication changes take effect on the next deploy |
| Settings look wrong after switching environments | Confirm the **[!UICONTROL Workspace]** picker shows the environment you intended. **[!UICONTROL Stage]** and **[!UICONTROL Production]** are configured independently |
| Sign-in does not start | Confirm that you deployed the app after enabling authentication and that the action uses **[!UICONTROL Required]**. An **[!UICONTROL Optional]** action only prompts when its handler asks for sign-in |
| The platform sends the user to the wrong sign-in page | Verify **[!UICONTROL Issuer]** exactly matches your identity provider's issuer URL, and that it is reachable over public HTTPS |
| Sign-in succeeds but every call is still rejected | Confirm your identity provider issues tokens whose audience is the app's MCP server URL for that environment, and that the token is a JWT signed with an asymmetric algorithm. See [Token requirements](/help/reference/authentication-reference.md#token-requirements) |
| The identity provider never receives any traffic | Your provider's discovery, authorization, and token endpoints must be reachable over public HTTPS. Check for a firewall, WAF, or IP allowlist in front of it — your app can be reachable while your provider is not |
| The identity provider refuses to issue a token for the requested audience | Some providers only issue tokens for a resource that is registered with them. Confirm the app's MCP server URL is registered as a resource identifier in your identity provider |
| A newly added scope is not requested at sign-in | LLM platforms cache the app's published metadata for a few minutes. Wait, then retry the sign-in |
| The user is asked to sign in again for a scope | The action requires a scope the token does not carry. Add the scope to the client's grant in your identity provider, or remove it from the action |
| The user receives repeated sign-in prompts | A handler that returns `extra.challengeAuth()` on every call without checking the caller's identity requests sign-in again after authentication. Request authentication only when the identity the action needs is missing |
| The sign-in is rejected before the user reaches your identity provider | The redirect URI the LLM platform sent is not registered with your authorization server. Some platforms issue a different one for each connector, so register the value shown on the connector setup screen |
| Save is blocked with an unsupported scope message | Add the scope to **[!UICONTROL Scopes supported]**, or remove it from the action that requires it |
| A public action still prompts for sign-in in [!DNL Claude] | Check that the connector uses **[!UICONTROL Sign in when needed]**, not **[!UICONTROL Sign in now]**. For an older deployed app, update the runtime and redeploy. A mixed app on the current runtime leaves public actions callable anonymously |
| An **[!UICONTROL Optional]** action returns sign-in text but no Claude sign-in prompt | `extra.challengeAuth()` is a ChatGPT tool-result challenge. For a portable sign-in gate, use a **[!UICONTROL Required]** action so the runtime returns the HTTP challenge Claude expects |
| The app prompts for sign-in even though every action is **[!UICONTROL None]** | Turn **[!UICONTROL Enable authentication]** off and deploy. While it is on, the app advertises an authorization server even when no action is gated |

Do not paste access tokens, claim sets, or identity provider client secrets into a support request.

## ChatGPT plugins

| Symptom | What to try |
|---------|-------------|
| Plugin does not appear | Open [chatgpt.com/plugins](https://chatgpt.com/plugins), confirm that your account or workspace allows custom MCP servers, and install or connect the resulting plugin |
| Plugin creation fails | Copy the full HTTPS MCP server URL again from **Test the app** and choose the authentication method matching the app. Use **No Auth** only for a public app, not as a workaround for failed OAuth |
| Plugin connects but cannot invoke actions | Confirm the plugin is attached to the chat, the actions are exposed to the model, and the latest version is deployed |
| Plugin uses the wrong environment | Edit or recreate the plugin with the intended Stage or Production MCP server URL |
| Plugin still shows old action metadata | Deploy the changes, select **Refresh** on the ChatGPT connection, then start a new conversation |

If the issue persists, record the app name, environment, failed step, time, and visible error message before contacting the LLM Apps team. Do not include secrets or sensitive customer data.
