---
title: Authenticate end users with your own identity provider
description: Turn on end-user authentication for your Adobe LLM App so a supported LLM platform signs the user in with your identity provider before calling protected actions.
---

# Authenticate end users with your own identity provider {#authentication}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

By default every action on your app is public: any LLM platform that has your MCP server URL can call it, and your handler cannot identify the end user.

Turn on authentication when an action needs to know which end user is asking — for example, to return their orders, entitlements, or account details. The LLM platform signs the user in with **your** identity provider (IdP), sends the resulting access token with every call, and your handler receives the verified identity.

**In this guide:** You'll connect your identity provider and choose which actions require users to sign in. Then you'll use the verified identity in your handlers, deploy the app, and test sign-in and protected actions.

This is an advanced branch, not part of the first-run journey. Complete [Infrastructure setup](/help/guides/create-app.md), [Create actions](/help/guides/creating-actions.md), and [Deploy your app](/help/guides/deploy-your-app.md) first.

## How it works

You bring your own identity provider. Your deployed app is only an OAuth 2.1 **resource server** — it verifies tokens that your authorization server issued. It never issues tokens, and [!DNL Adobe] never stores your client ID or client secret.

```
┌── Your identity provider ───────────────────────────────────────────────┐
│  Authorization server — you own it                                      │
│  Issues access tokens, holds the user directory, defines the scopes     │
└─────────────────────────────────────────────────────────────────────────┘
        ▲  2  user signs in, platform gets an access token
        │                                    │
        │  1  platform discovers your        │  3  every tools/call carries
        │     authorization server from      │     Authorization: Bearer <token>
        │     your app's metadata            ▼
┌── LLM platform (ChatGPT, Claude, …) ────────────────────────────────────┐
└─────────────────────────────────────────────────────────────────────────┘
                                             │
                                             ▼
┌── Your LLM App on Adobe I/O Runtime ────────────────────────────────────┐
│  Resource server — verifies the token's signature, issuer, audience,    │
│  and expiry, then enforces the auth mode you set for each action        │
│                                                                         │
│  Your handler reads the verified identity from its second argument      │
└─────────────────────────────────────────────────────────────────────────┘
```

Authentication is configured **per environment**. **[!UICONTROL Stage]** and **[!UICONTROL Production]** hold independent settings, so you can verify the configuration against a development IdP tenant before enabling it on **[!UICONTROL Production]**.

## Before you begin

- An OAuth 2.1 or OpenID Connect identity provider that issues **JWT** access tokens signed with an asymmetric algorithm. Opaque tokens and HMAC-signed tokens are not supported. See [Token requirements](/help/reference/authentication-reference.md#token-requirements).
- Administrator access to that identity provider, so you can register an API and a client.
- Your app deployed at least once to the environment you are configuring. The deployed MCP server URL is the value your tokens must be scoped to.

## Copy the resource identifier

Your app's **resource identifier** is its MCP server URL. Every access token your identity provider issues for this app must name that exact URL as its audience — that binding is what stops a token minted for another service from being replayed against your app.

1. Open the App Detail page.
2. Scroll to **[!UICONTROL Test the app]**.
3. Under the environment you are configuring, select **[!UICONTROL Copy URL]**.

![App Detail — copy the staging MCP server URL](/help/assets/guide-onboarding-agent/app-mcp-url.png)

Keep this value: you need it in your identity provider in the next step. Paste the copied URL rather than retyping it. The audience check is an exact string match, including any path component, so a single character difference causes every token to fail validation.

>[!NOTE]
>
>Each environment has its own MCP server URL, and therefore its own audience. Configure **[!UICONTROL Stage]** and **[!UICONTROL Production]** separately.

## Configure your identity provider

Exact steps differ by provider, but every provider needs the same four things.

1. **Register your app as an API (resource).** Set its identifier — the value the provider puts in the token's `aud` claim — to the MCP server URL you copied. Providers label this field variously, commonly *Identifier* or *Audience*. Do not use a generic value such as `api`; the identifier must be unique to this app, or a token issued for another service can be replayed against it.
2. **Define the scopes** you want to gate actions with, for example `orders:read` or `profile:read`. Use one scope per meaningful permission, so an action only asks for what it needs.
3. **Support PKCE.** LLM platforms send a `code_challenge` with `code_challenge_method=S256` on every authorization request, so your authorization server must support S256 PKCE and advertise `"code_challenge_methods_supported": ["S256"]` in its metadata.
4. **Choose how the LLM platform identifies its OAuth client.** Use Client ID Metadata Documents (CIMD) if your provider supports the platform's requirements, dynamic client registration (DCR), or a pre-registered OAuth client. Supply a client ID and secret only when your chosen method requires them. Register the exact redirect URI documented or displayed by the platform; for [!DNL Claude]'s hosted surfaces that is `https://claude.ai/api/mcp/auth_callback`. [!DNL ChatGPT] may use a stable or connector-specific callback depending on the provider's advertised capabilities, so copy its displayed URI rather than guessing. See the current [ChatGPT authentication documentation](https://developers.openai.com/plugins/build/auth) and [Claude authentication documentation](https://claude.com/docs/connectors/building/authentication).

>[!IMPORTANT]
>
>Your identity provider's issuer, JWKS, authorization, and token endpoints must all be reachable over public HTTPS. Both the LLM platform and your deployed app fetch metadata from your provider directly, so an identity provider behind a VPN or an IP allowlist cannot complete the sign-in. A firewall or web application firewall in front of your provider is a common cause, and it can break the flow even when your app itself is reachable.

## Turn on authentication

1. In the left navigation, select **[!UICONTROL Settings]**, then open the **[!UICONTROL Authentication]** tab.
2. In **[!UICONTROL Workspace]**, choose **[!UICONTROL Stage]** or **[!UICONTROL Production]**.
3. Turn on **[!UICONTROL Enable authentication]**.
4. Under **[!UICONTROL Core settings]**, enter:
   - **[!UICONTROL Issuer]** — your identity provider's issuer URL, which is also the value it puts in each token's `iss` claim. This is required, must be HTTPS, and is also published as your app's authorization server so LLM platforms can discover where to send users. Only one identity provider is supported per app.
   - **[!UICONTROL Scopes supported]** — every scope this app's actions are allowed to require. Mirror the scopes you defined in your identity provider.
5. **[!UICONTROL Advanced settings]** is optional. Set **[!UICONTROL JWKS URI]** only when your signing keys are not where your authorization server's metadata advertises them; otherwise the app discovers them automatically.
6. Select **[!UICONTROL Save]**.

![Authentication — enable authentication and complete the core settings](/help/assets/guide-authentication/auth-core-settings.png)

For what each field accepts, see [Authentication settings](/help/reference/authentication-reference.md#authentication-settings).

## Choose an auth mode for each action

When you turn on **[!UICONTROL Enable authentication]**, every action currently set to **[!UICONTROL None]** changes to **[!UICONTROL Required]**. Under **[!UICONTROL Per-action configuration]**, review that assignment and set the mode each action needs:

| Mode | Behavior |
|------|----------|
| **[!UICONTROL None]** | Public. The action is callable without a token. |
| **[!UICONTROL Required]** | Gated. The action is only callable with a valid token that carries every scope you list for it. Unauthenticated callers are challenged to sign in. |
| **[!UICONTROL Optional]** | Callable anonymously, but the action also advertises that it supports sign-in. Your handler decides per call whether to serve a generic result or ask the user to sign in for a personalized one. |

![Authentication — set an auth mode and scopes for each action](/help/assets/guide-authentication/auth-per-action.png)

Actions already set to **[!UICONTROL Required]** or **[!UICONTROL Optional]** keep their existing mode.

For a **[!UICONTROL Required]** or **[!UICONTROL Optional]** action, add the **[!UICONTROL Scopes]** it needs. Every scope must already appear in **[!UICONTROL Scopes supported]** above; otherwise the app would require a permission it does not advertise to LLM platforms. Saving is blocked until the mismatch is resolved.

**[!UICONTROL Scopes supported]** is the authority for this list. If you remove a scope from it, that scope is removed from every action that required it as soon as you make the change — so add a scope there first, then assign it to an action.

Selecting **[!UICONTROL Require auth on all actions]** changes **[!UICONTROL None]** actions to **[!UICONTROL Required]**, but preserves actions already set to **[!UICONTROL Optional]**. To require sign-in for every action, change any remaining **[!UICONTROL Optional]** rows to **[!UICONTROL Required]** individually. Clearing the checkbox returns every action to **[!UICONTROL None]**.

Select **[!UICONTROL Save]** when you are done. Auth mode and scope changes save alongside the app-level settings.

>[!IMPORTANT]
>
>Turning **[!UICONTROL Enable authentication]** back off discards this per-action configuration for the selected environment — every action's mode and scopes are cleared, not remembered. Turning it on again starts over from all-**[!UICONTROL Required]**.

>[!NOTE]
>
>Setting every action to **[!UICONTROL None]** does not disable authentication. No call is refused in that state, but the app still advertises your authorization server to LLM platforms, so a client can offer the user a sign-in that grants no additional access. To make the app fully public, turn **[!UICONTROL Enable authentication]** off and deploy.

Mixing modes across one app — some actions public, others gated — is supported, and [!DNL ChatGPT] applies each action's mode individually: only the gated actions prompt the user to sign in.

[!DNL Claude] also supports mixed apps through **lazy authentication**. With **[!UICONTROL Sign in when needed]** selected during connector setup, public actions remain usable anonymously and the platform asks for sign-in when a **[!UICONTROL Required]** action is called. An app whose actions are all **[!UICONTROL Required]** requires sign-in before use. See [LLM platform behavior](/help/reference/authentication-reference.md#platform-behavior) for the distinction between a required action and an optional handler requesting sign-in.

>[!NOTE]
>
>This behavior is supported by the current runtime, verified against version 1.1.5. Older deployed apps may require a runtime update and redeployment. Some UI builds still show a legacy warning that Claude requires authentication for the whole connector; verify the deployed runtime and use Claude's current **[!UICONTROL Sign in when needed]** option rather than relying on that warning.

## Deploy the change

Authentication changes take effect on this app's next deploy. **Deploy the app again** to the environment you configured. See [Deploy your app](/help/guides/deploy-your-app.md).

Your MCP server URL does not change. Refresh the connection's metadata and verify that its authentication settings match the app's new configuration. A platform may require you to reconnect or recreate the connection when its authentication method changes.

## Read the identity in your handler

A verified identity reaches your handler as the second argument. It is present whenever the caller sent a valid token, regardless of the action's auth mode, so an **[!UICONTROL Optional]** action can personalize its result when a token is present and still return a result when it is not.

Use `getAuthenticatedUser` to read the signed-in user:

```javascript
const { getAuthenticatedUser } = require('@adobe/llm-apps-runtime');

module.exports = async ({ orderId }, extra) => {
  const userId = getAuthenticatedUser(extra);

  if (!userId) {
    return { content: [{ type: 'text', text: 'Sign in to see your orders.' }] };
  }

  const order = await fetchOrderForUser(userId, orderId);

  return {
    content: [{ type: 'text', text: `Order ${order.id} is ${order.status}.` }],
    structuredContent: order
  };
};
```

You do not need to verify the token yourself. For a **[!UICONTROL Required]** action, the runtime blocks every call that lacks a valid token carrying the scopes you listed, so the handler only ever runs for an authorized caller. Use `hasScope` when you want to branch on a permission rather than rely on the gate — for example, in an **[!UICONTROL Optional]** action.

An **[!UICONTROL Optional]** action can ask the user to sign in mid-conversation by returning `extra.challengeAuth()`. This is available only on **[!UICONTROL Optional]** actions:

```javascript
module.exports = async ({ signIn }, extra) => {
  if (signIn && !extra.authInfo) {
    return extra.challengeAuth({
      error: 'invalid_token',
      errorDescription: 'Sign in to see member pricing.'
    });
  }

  return {
    content: [{
      type: 'text',
      text: extra.authInfo ? await memberDeals() : await publicDeals()
    }]
  };
};
```

Decide whether to escalate from an explicit input parameter, as `signIn` does here, rather than by inspecting the user's wording.

Set `error` to match the condition you are reporting. Use `invalid_token` when the caller has no valid session and needs to sign in, as in the example above, and `insufficient_scope` when the caller is already signed in but the token lacks a scope the action needs. The LLM platform chooses the wording of the prompt the user sees, and how far that wording varies with this value differs by platform — so send the code that describes the condition accurately.

Challenge only when the identity you need is genuinely missing, as the `!extra.authInfo` check does here. A handler that challenges unconditionally cannot be satisfied by signing in, so the user is asked to authenticate again on every call.

>[!NOTE]
>
>`extra.challengeAuth()` returns a tool-result challenge used by [!DNL ChatGPT]. It is not a portable way to start sign-in in [!DNL Claude], which needs an HTTP authentication challenge before the handler runs. For an operation that must sign a user in across supported platforms, expose it as a **[!UICONTROL Required]** action. You can keep a separate **[!UICONTROL None]** action for the public experience.

Keep the identity server-side. Pass only what the widget needs into `structuredContent`, and never put the access token there — see [Customize a generated handler](/help/guides/customize-handler.md).

For the full contract, see [Handler auth API](/help/reference/authentication-reference.md#handler-auth-api).

## Test the protected app

Your existing plugin or connector picks up the change after the deploy. To set one up from scratch:

### [!DNL ChatGPT]

In the **[!UICONTROL New Plugin]** dialog, set **[!UICONTROL Authentication]** to match how you configured the app's actions:

| Your app's actions | Select |
|--------------------|--------|
| All set to **[!UICONTROL None]** | **[!UICONTROL No Auth]** |
| All set to **[!UICONTROL Required]** | **[!UICONTROL OAuth]** |
| Any other combination | **[!UICONTROL Mixed]** |

An **[!UICONTROL Optional]** action always accepts anonymous calls, so an app that contains one is never fully gated — choose **[!UICONTROL Mixed]** even if every action is set to **[!UICONTROL Optional]**. Only **[!UICONTROL Required]** refuses unauthenticated callers.

See [Test the ChatGPT plugin](/help/guides/test-in-chatgpt.md) for the rest of the dialog.

### [!DNL Claude]

Add the custom connector and review its authentication settings. For a mixed public/protected app, choose **[!UICONTROL Sign in when needed]** when available. Use **[!UICONTROL Sign in now]** if users should sign in before using the connector. The dialog varies by account or organization; see [Test the Claude connector](/help/guides/test-in-claude.md).

### Verify

- The platform redirects you to your own identity provider's sign-in page.
- A protected action returns user-specific data after sign-in.
- A protected action prompts you to sign in when you are signed out.
- On a mixed app, an action set to **[!UICONTROL None]** still responds without signing in. In [!DNL Claude], verify this with **[!UICONTROL Sign in when needed]**.
- After sign-in, retry the protected action and confirm the expected permissions are enforced.

If sign-in does not start, or a token is rejected, see [Troubleshooting](/help/reference/troubleshooting.md#authentication).

## Security guidance

- Grant the narrowest scope that each action needs. Do not reuse one broad scope across every action.
- Keep your client secret in your identity provider and on the LLM platform's connector configuration. Never put it in action metadata, handler code, widget JavaScript, or source control.
- Treat token claims as input from an external system. Validate anything you read out of `authInfo.extra` before using it in a query.
- Authorize as well as authenticate. A valid token proves who the user is, not that they may see a particular record — check ownership in your handler before returning data.
- Do not log tokens, complete claim sets, or user identifiers.
- Return safe errors. Do not surface upstream identity provider responses or stack traces to the user.
- Set up and verify **[!UICONTROL Stage]** against a non-production identity provider tenant before enabling authentication on **[!UICONTROL Production]**.

## What's next

- [Authentication reference](/help/reference/authentication-reference.md) — fields, token requirements, and platform behavior.
- [Customize a generated handler](/help/guides/customize-handler.md) — call a protected upstream API from a handler.
- [Deploy your app](/help/guides/deploy-your-app.md).
