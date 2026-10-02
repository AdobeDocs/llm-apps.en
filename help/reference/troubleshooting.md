---
title: Troubleshoot Adobe LLM Apps
description: Resolve common repository, onboarding, handler, widget, deployment, and ChatGPT plugin problems.
---

# Troubleshooting {#troubleshooting}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

Start with the symptom you can see. Do not share credentials, tokens, private MCP URLs, or sensitive handler results while troubleshooting.

## App creation and onboarding

| Symptom | What to try |
|---------|-------------|
| New repositories do not appear | Select **Manage repos on GitHub**, grant the Adobe LLM Apps GitHub App access to both repositories, return to the dialog, and refresh the lists |
| EDS repository requires AEM Code Sync | Install AEM Code Sync for the EDS repository, then return to the Create LLM App dialog |
| EDS validation says you are not an administrator | Select **Open AEM Live Admin**, add yourself as an administrator for the EDS site, then refresh the repository |
| Onboarding is still generating | Allow approximately 15 minutes. You can leave the page and return later |
| Onboarding reports failure | Confirm that both repositories are accessible and that the website is public over HTTPS, then contact the Beta team with the visible error message |

## Actions and handlers

| Symptom | What to try |
|---------|-------------|
| Action is not invoked | Attach the ChatGPT plugin, confirm **Expose to AI model** is enabled, improve the action description, and redeploy metadata changes |
| Empty or error response | Run `npm test`, then call the handler with MCP Inspector or `curl`. See [Local handler development and testing](/help/reference/development.md) |
| Handler works locally but not after deployment | Confirm the latest commit was pushed, runtime configuration is present, and the action code identifier matches `actions/<code-identifier>/index.js` |
| Generated action cannot be marked as reviewed | Confirm handler and widget generation succeeded. Check the generated pull requests for merge conflicts, reload the action, and select **Mark as reviewed** again |

## Widgets

| Symptom | What to try |
|---------|-------------|
| Widget does not render | Verify the Script URL, Widget URL, HTTPS, EDS publication, CSP domains, and CORS headers |
| Widget renders but shows no data | Call the handler with MCP Inspector and compare its `structuredContent` shape with the fields read from `bridge.toolResult` |
| Widget works in direct preview but not in ChatGPT | Direct preview might use sample data. Test the deployed handler result and verify the EDS origin is allowed by CORS and CSP |
| Browser request is blocked | Add only the required origin to the correct CSP field and redeploy |
| HTTP Headers Editor cannot save the configuration | Use the [AEM Configuration Service](https://aem.live/docs/config-service-setup) or ask the EDS administrator to initialize the site headers configuration |

Do not log complete `bridge.toolResult` values when they can contain personal or sensitive data.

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
| Sign-in does not start | Confirm the app has been deployed since you enabled authentication, and that the action you are calling is set to **[!UICONTROL Required]**. An **[!UICONTROL Optional]** action only prompts when its handler asks for sign-in |
| The platform sends the user to the wrong sign-in page | Verify **[!UICONTROL Issuer]** exactly matches your identity provider's issuer URL, and that it is reachable over public HTTPS |
| Sign-in succeeds but every call is still rejected | Confirm your identity provider issues tokens whose audience is the app's MCP server URL for that environment, and that the token is a JWT signed with an asymmetric algorithm. See [Token requirements](/help/reference/authentication-reference.md#token-requirements) |
| The identity provider never receives any traffic | Your provider's discovery, authorization, and token endpoints must be reachable over public HTTPS. Check for a firewall, WAF, or IP allowlist in front of it — your app can be reachable while your provider is not |
| The identity provider refuses to issue a token for the requested audience | Some providers only issue tokens for a resource that is registered with them. Confirm the app's MCP server URL is registered as a resource identifier in your identity provider |
| A newly added scope is not requested at sign-in | LLM platforms cache the app's published metadata for a few minutes. Wait, then retry the sign-in |
| The user is asked to sign in again for a scope | The action requires a scope the token does not carry. Add the scope to the client's grant in your identity provider, or remove it from the action |
| The user is asked to sign in over and over, in a loop | An action is challenging on every call. A handler that returns `extra.challengeAuth()` without first checking whether the caller is already authenticated can never be satisfied, because signing in again produces the same challenge. Challenge only when the identity the action needs is missing |
| The sign-in is rejected before the user reaches your identity provider | The redirect URI the LLM platform sent is not registered with your authorization server. Some platforms issue a different one for each connector, so register the value shown on the connector setup screen |
| Save is blocked with an unsupported scope message | Add the scope to **[!UICONTROL Scopes supported]**, or remove it from the action that requires it |
| An action set to **[!UICONTROL None]** still prompts for sign-in | Expected on [!DNL Claude], which authenticates per connector rather than per action. |
| The app prompts for sign-in even though every action is **[!UICONTROL None]** | Turn **[!UICONTROL Enable authentication]** off and deploy. While it is on, the app advertises an authorization server even when no action is gated |

Do not paste access tokens, claim sets, or identity provider client secrets into a support request.

## ChatGPT plugins

| Symptom | What to try |
|---------|-------------|
| Plugin does not appear | Enable developer mode, open [chatgpt.com/plugins](https://chatgpt.com/plugins), verify the plugin exists, and select **Connect** |
| Plugin creation fails | Confirm developer mode is enabled, copy the MCP server URL again from **Test the app**, and use **Server URL** with **No Auth** |
| Plugin connects but cannot invoke actions | Confirm the plugin is attached to the chat, the actions are exposed to the model, and the latest version is deployed |
| Plugin uses the wrong environment | Edit or recreate the plugin with the intended Stage or Production MCP server URL |

If the issue persists, record the app name, environment, failed step, time, and visible error message before contacting the Beta team. Do not include secrets or sensitive customer data.
