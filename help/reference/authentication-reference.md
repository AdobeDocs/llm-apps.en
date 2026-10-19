---
title: Authentication reference
description: Field definitions, token requirements, discovery endpoints, handler API, and LLM platform behavior for end-user authentication in Adobe LLM Apps.
---

# Authentication reference {#authentication-reference}

>[!IMPORTANT]
>
>[!DNL Adobe LLM Apps] is currently in Beta.
>
>Features, workflows, and UI shown here do not necessarily represent the final state of the product. To join the Beta, send an email to llm-apps-beta@adobe.com.

Use this page to look up authentication fields and contracts. For the setup journey, see [Authenticate end users with your own identity provider](/help/guides/authentication.md).

## Authentication settings {#authentication-settings}

Found under **[!UICONTROL Settings]** > **[!UICONTROL Authentication]**. Every field is stored per environment — the **[!UICONTROL Workspace]** picker selects which one you are editing, and saving never affects the other.

| Field | Required | Description |
|-------|----------|-------------|
| **[!UICONTROL Workspace]** | — | Which environment these settings apply to: **[!UICONTROL Stage]** or **[!UICONTROL Production]** |
| **[!UICONTROL Enable authentication]** | — | Master switch. When off, every action is public regardless of its auth mode |
| **[!UICONTROL Issuer]** | Yes | Your identity provider's issuer URL, and the expected `iss` claim. Must be HTTPS. Also published as this app's authorization server. One identity provider per app |
| **[!UICONTROL Scopes supported]** | No | The complete set of scopes this app's actions may require. Published to LLM platforms as the app's supported scopes |
| **[!UICONTROL JWKS URI]** | No | Advanced. The HTTPS URL of your signing key set. Only needed when it differs from what your authorization server's metadata advertises |

### Validation rules

| Rule | Effect |
|------|--------|
| **[!UICONTROL Issuer]** is empty while **[!UICONTROL Enable authentication]** is on | Save is blocked |
| **[!UICONTROL Issuer]** or **[!UICONTROL JWKS URI]** is not an HTTPS URL | Save is blocked |
| An action requires a scope missing from **[!UICONTROL Scopes supported]** | Save is blocked until you add the scope or remove it from the action |
| A scope is removed from **[!UICONTROL Scopes supported]** | It is removed from every action that required it, immediately, without waiting for a save |
| **[!UICONTROL Scopes supported]** is empty | No scope can be granted, so any scope already on an action is removed. No warning is shown in this case |
| `offline_access` is listed in **[!UICONTROL Scopes supported]** or on an action | Removed when the app is deployed, regardless of casing or surrounding whitespace, so the settings page can show a scope the deployed app does not have. `offline_access` requests a refresh token from your authorization server rather than granting access to this app, so it is not a scope this app advertises. You do not need to list it — the LLM platform requests it from your authorization server directly |

Trailing slashes on **[!UICONTROL Issuer]** are normalized, and the `iss` comparison tolerates the difference — a provider that always emits a trailing slash still validates.

## Auth modes {#auth-modes}

Set per action under **[!UICONTROL Per-action configuration]**.

| Mode | Token required | Handler receives identity | Advertised to the platform as |
|------|----------------|---------------------------|-------------------------------|
| **[!UICONTROL None]** | No | Only when the caller supplies a valid token | `noauth` |
| **[!UICONTROL Required]** | Yes, with every listed scope | Always | `oauth2` |
| **[!UICONTROL Optional]** | No | When a valid token is present | `noauth` and `oauth2` |

A **[!UICONTROL Required]** action's handler never runs without a valid, correctly scoped token. An **[!UICONTROL Optional]** action's handler always runs, and may request sign-in itself with `extra.challengeAuth()`.

**[!UICONTROL Required]** is therefore the only mode that refuses unauthenticated callers. An app is fully gated only when every one of its actions is **[!UICONTROL Required]**; a single **[!UICONTROL None]** or **[!UICONTROL Optional]** action makes the app mixed, because anonymous calls still succeed for at least one action.

Auth modes are only in force when **[!UICONTROL Enable authentication]** is on. Changes take effect on the app's next deploy.

Toggling that switch rewrites the per-action modes:

| Switch change | Effect on per-action modes |
|---------------|----------------------------|
| Off to on | Every **[!UICONTROL None]** action becomes **[!UICONTROL Required]**. Actions already **[!UICONTROL Required]** or **[!UICONTROL Optional]** keep their mode |
| On to off | Every action's mode and scopes are cleared for that environment. The configuration is not restored if you turn the switch on again |

Switching **[!UICONTROL Workspace]** never rewrites modes — it loads the other environment's saved configuration as-is.

**[!UICONTROL Enable authentication]** on with every action set to **[!UICONTROL None]** is a valid but inert combination: no call is ever refused, yet the app still publishes its authorization server for discovery. Turn the switch off to make the app fully public.

Modes can be mixed freely across one app. See [LLM platform behavior](/help/reference/authentication-reference.md#platform-behavior) for how each platform applies them.

## Token requirements {#token-requirements}

Your identity provider must issue access tokens that satisfy all of the following. A token that fails any check is treated as absent — the caller is unauthenticated, and a **[!UICONTROL Required]** action challenges them to sign in.

| Requirement | Detail |
|-------------|--------|
| Format | Signed JWT. Opaque tokens are not supported |
| Signing algorithm | `RS256`, `RS384`, `RS512`, `ES256`, `ES384`, `ES512`, `PS256`, `PS384`, or `PS512`. HMAC algorithms such as `HS256` are rejected |
| `iss` | Must match **[!UICONTROL Issuer]** |
| `aud` | Must contain the app's resource identifier — its MCP server URL for that environment |
| `exp` | Must be in the future |
| `scope` or `scp` | The runtime reads a space-delimited `scope` string, or falls back to an array of strings in `scp`. Use one of these shapes for scopes checked against each action's requirements |
| `sub` | The user identifier your handler reads through `getAuthenticatedUser` |
| Transport | `Authorization: Bearer <token>` request header |

Any additional flat claims your provider includes — for example `tenant` or `email` — are passed through to your handler. Nested objects are dropped, and long string values are truncated.

## Identity provider discovery {#discovery}

Your app publishes its own [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728) protected resource metadata so LLM platforms can locate your authorization server. You do not create, host, or configure anything for it.

You must provide discovery on your own side:

| Requirement | Detail |
|-------------|--------|
| Authorization server metadata | Your authorization server must publish discovery metadata for LLM clients. Unless **[!UICONTROL JWKS URI]** is set, this app's runtime looks specifically for [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414) OAuth authorization-server metadata to locate `jwks_uri`; it does not fall back to the OIDC discovery path |
| An issuer with a path | The well-known segment goes before the path, not after it. An issuer at `https://auth.example.com/oauth2/default` serves its metadata at `https://auth.example.com/.well-known/oauth-authorization-server/oauth2/default` |
| Direct signing-key URL | Set **[!UICONTROL JWKS URI]** when the keys are hosted elsewhere or the provider exposes only OIDC discovery. This bypasses runtime discovery of the keys, not the discovery required by LLM clients |

## Handler auth API {#handler-auth-api}

Exported from `@adobe/llm-apps-runtime`. Each helper takes `extra`, the second argument your handler receives.

| Helper | Returns |
|--------|---------|
| `getAuthenticatedUser(extra)` | The signed-in user's `sub` claim, or `undefined` when the call is unauthenticated |
| `hasScope(extra, scope)` | `true` when the caller's token carries `scope` |

The raw verified token information is on `extra.authInfo`, which is `undefined` for an unauthenticated call.

| Property | Description |
|----------|-------------|
| `authInfo.token` | The raw bearer token. Do not log it or return it to the client |
| `authInfo.clientId` | The `client_id` or `azp` claim, or `unknown` |
| `authInfo.scopes` | Array of granted scopes |
| `authInfo.expiresAt` | Token expiry, as the `exp` claim |
| `authInfo.resource` | The app's resource identifier that the token was validated against |
| `authInfo.extra` | `sub` plus any other flat claims your identity provider included |

`extra.challengeAuth(options)` is available only on **[!UICONTROL Optional]** actions. Return its result from your handler to ask the user to sign in instead of returning content.

This helper returns a tool-result challenge for [!DNL ChatGPT]. [!DNL Claude] requires a transport-level HTTP challenge, which the runtime supplies for **[!UICONTROL Required]** actions, not from this optional-handler helper.

| Option | Description |
|--------|-------------|
| `error` | An [RFC 6750](https://datatracker.ietf.org/doc/html/rfc6750) Bearer error code: `invalid_token`, `insufficient_scope`, or `invalid_request`. Defaults to `insufficient_scope` |
| `errorDescription` | The message shown to the user. Defaults to a generic sign-in prompt |
| `scope` | Space-delimited scopes to request. Omit it to let the platform fall back to the app's supported scopes |

>[!IMPORTANT]
>
>Always set `error` explicitly. Use `invalid_token` for a caller with no valid session, and `insufficient_scope` only for a caller whose token is valid but lacks a required scope. The value is passed through to the LLM platform, which decides for itself how to word the prompt it shows the user. Send the code that accurately describes the condition rather than the one whose prompt you would prefer.

## LLM platform behavior {#platform-behavior}

Both platforms can use public and protected actions in the same app, but their sign-in triggers differ.

| Behavior | [!DNL ChatGPT] | [!DNL Claude] |
|----------|----------------|---------------|
| Mixed authentication | Public actions work anonymously; **[!UICONTROL Required]** actions request sign-in | With **[!UICONTROL Sign in when needed]**, public actions work anonymously and a protected call starts sign-in |
| App with every action **[!UICONTROL Required]** | Configure OAuth authentication | Requires authentication before use |
| Connector setup | Use **[!UICONTROL No Auth]** for a public app, **[!UICONTROL OAuth]** when every action is **[!UICONTROL Required]**, and **[!UICONTROL Mixed]** otherwise, where those choices are offered | Review the detected settings. Choose **[!UICONTROL Sign in when needed]** for mixed apps, or **[!UICONTROL Sign in now]** for up-front sign-in |
| Missing identity or required scope | Runtime returns the platform's authentication challenge | Runtime returns HTTP 401 for missing/invalid identity, or HTTP 403 with an insufficient-scope challenge for a valid token missing a required scope |
| Optional handler's `extra.challengeAuth()` | Can start re-authentication | A successful HTTP tool-result response does not start sign-in. Use a **[!UICONTROL Required]** action for a portable sign-in gate |

See [Claude lazy authentication](https://claude.com/docs/connectors/building/lazy-authentication) and [ChatGPT authentication](https://developers.openai.com/plugins/build/auth) for current client behavior. Connector UI and policy can vary by account and organization.


## Related

- [Authenticate end users with your own identity provider](/help/guides/authentication.md)
- [Action and widget fields](/help/reference/reference-docs.md)
- [Troubleshooting](/help/reference/troubleshooting.md#authentication)
