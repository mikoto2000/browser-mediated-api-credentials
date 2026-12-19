# Browser-Mediated API Credentials

Using User-Supplied API Keys Without Exposing Them to Web Application JavaScript

- Status: Draft explainer for a proposed web platform feature. Feedback is welcome.
- Revision: 2026-11-30 v0.3 (English translation of the Japanese original)

## 1. Introduction

This document uses the following terminology.

| Term | Meaning |
|---|---|
| User | The owner of an API key: the person who has a contract with a provider and has been issued a key |
| App | A web app that accepts BYOK, and its provider (e.g. the web version of Mederium). The side that is permitted to use the key |
| **Provider** | **The business that offers an API and issues keys** (for LLM APIs, e.g. OpenAI, Anthropic, Google). The "destination" of the key and the billing counterparty. Not an ISP or an app provider |
| Browser | The user agent that holds keys and provides the enrollment UI and the mediation |

BYOK (bring your own key) web apps are becoming more common. The user
brings their own API key for an LLM provider or similar service, and the
app calls the provider directly with that key. For local-first apps with
no backend, this is often the only way the app can be offered.

Yet the current web platform has no mechanism to deposit an API key and
allow its use without exposing the key itself. Every option
available to developers sacrifices something.

| Current approach | Limitations |
|---|---|
| Store in plaintext in `localStorage` / IndexedDB | Leaks as soon as the stored data is read |
| Encrypt with WebCrypto for storage, decrypt in JS at use time | Storage is protected, but the decrypted plaintext is handed to page JS, so same-origin XSS or a malicious dependency can steal it. A key that is "usable but not readable" cannot be made |
| Route through an operator-run server proxy | Not usable for local-first apps without a backend. The operator takes on infrastructure operations and responsibility for safeguarding secrets |
| Hold the key in a browser extension or a locally installed application | Installation introduces significant friction, and the "open it and use it" benefit of the web disappears |
| Password-manager autofill | The plaintext ends up in a form field after all. It is not a design the app can build on |

What is missing is not so much a "vault" itself as a mediation
mechanism: **the browser holds the key, attaches authentication only to
requests to permitted destinations, and never hands the plaintext to
page JS**. This is the API-key counterpart of the property HttpOnly
cookies provide for session cookies (unreadable from JS, but attached
automatically by the browser).

This proposal introduces **non-extractable delegation of API
credentials**, rather than attempting to make BYOK safe in general. The app receives not the
secret itself but only a constrained ability to use it. The relationship
to existing technologies is as follows; each has realized the property
of "not handing the secret to JS" for a particular purpose. This
proposal is the HTTP API authentication counterpart. BYOK is treated
not as the name of a feature but as this proposal's primary use case.

| Existing technology | Does not hand the secret to JS | Scope of use |
|---|---|---|
| HttpOnly cookies | Yes | Cookie sending conditions |
| WebCrypto non-extractable keys (`extractable: false`) | Yes | Cryptographic operations |
| WebAuthn | Yes | Authentication operations |
| **This proposal** | Yes | HTTP API authentication |

Calling provider APIs directly from the browser is, technically,
already being done. In a survey conducted on 2026-11-30, for the target
endpoints of six major LLM providers (OpenAI, Anthropic, Google
Gemini, Mistral, Cohere, Groq), CORS allow headers were confirmed in
preflight responses and in unauthenticated error responses (successful
authenticated calls were not verified). Anthropic officially documents
direct browser calls conditioned on a dedicated header, and OpenAI's
official SDK has an explicit flag for browser use. However, the fact
that a call can be made technically does not guarantee the provider's
official support for that usage pattern or its future compatibility.
Nor does today's CORS-based permission to communicate constitute
consent to a scheme in which the browser mediates the user's
credentials. This proposal's Provider Descriptor provides a mechanism
for expressing that acceptance explicitly (see
`PROVIDER_CORS_SURVEY.md` for measurement details).

As concrete examples, TypingMind is a static web app with no backend
that calls providers directly from the browser, and big-AGI states
explicitly in its official documentation that keys are stored in
plaintext in the browser's local storage. Open WebUI, although it has
a backend, offers Direct Connections, a mode in which the user's key
is not entrusted to a server and connections are made directly from
the browser (the key is stored in local storage), showing that demand
for this proposal is not limited to local-first apps. The problem lies
not in the design of individual apps but in the options the current
platform leaves to developers.

## 2. Use Cases

1. **Local-first BYOK apps**: LLM clients and the like with no backend.
   They call providers directly with the user's key but do not want to
   hand the key to page JS.
2. **Users who use the same provider across multiple web apps**: rather
   than pasting the key into each app, enroll it once in the browser
   and grant permission per app.
3. **Developer tools / API playgrounds**: tools that let users
   experiment with their own keys, offered in a form where the tool
   itself cannot hold or view the key.
4. **Internal tools**: tools that use employees' personal keys, arranged
   so that a compromise of the tool does not lead directly to key
   leakage.

## 3. Goals / Non-goals

### Goals

- Users can enroll API keys through a browser-managed UI, and page JS
  never receives the plaintext
- Key use is limited to the provider endpoints bound at enrollment time
- Permissions are managed per origin and can be revoked at any time
  from browser settings
- The mechanism can be introduced without changing existing
  authentication protocols (the format of authentication headers).
  Explicit provider support is required, however (publishing a
  descriptor and opting in; §4.1)

### Protected Assets and Threat Model

To clarify the scope of these goals, this section makes the protected
assets and the attackers explicit. The detailed mapping of attacks to
countermeasures is in §6, but "what this proposal protects" should be
readable already at the Goals stage.

| Protected asset | Threat actors | How (in outline) |
|---|---|---|
| The API key plaintext itself | The app entrusted with the key, including its compromise. Third-party scripts running on the same origin, malicious dependencies, code injected via XSS | The plaintext is never handed to page JS. Enrollment happens in browser UI; use happens through browser mediation |
| The API key plaintext itself | Sites on other origins | Handles are distinct per origin and are not shared across origins |
| The API key plaintext itself | Third parties on the network, and app providers including the operator | The key exists only between the browser and the provider. It never passes through an operator server |
| The user's billing quota (usage rights for the key) | Malicious or compromised apps that misuse the key's "use" | Destinations are limited to the endpoints in the Provider Descriptor, and permissions can be revoked per origin. However, "use" via XSS inside a legitimately permitted app cannot be prevented (§6; the same limitation as HttpOnly cookies) |
| The user's privacy (which providers' keys they hold) | Probing by arbitrary sites | No API is provided that lets sites enumerate or query the existence of handles without permission |

What is not protected: a compromised device, OS, or browser itself;
the user's own actions (including viewing in DevTools); and cases in
which users are tricked into enrolling their keys with an
impersonated provider. This line is kept consistent with the Non-goals and §6.

**Exfiltration vs. misuse**: what this proposal prevents is
exfiltration of the key (the plaintext being taken away and continued
to be used elsewhere). It does not prevent misuse, such as a
permitted app making large numbers of API calls or retrieving data
through the API. The value of this proposal is not to reduce the
damage of a compromise to zero, but to **confine the damage to use
within the permitted browser, and to let the user revoke that usage
right**. Operations already performed and data already retrieved
cannot be undone, however. Billing caps and request-count limits are
not included in the initial spec; responsibility for those is
separated to provider-side permission and quota management.

### Non-goals

- This is not a general-purpose secret store (a vault that can hold
  anything). The scope is limited to "keys used to authenticate HTTP
  requests"
- Cloud sync or cross-device sharing of keys is out of scope
- This is not a substitute for provider-side billing or quota
  management
- Protecting keys from a compromised device or OS is not a goal
- Provider-issued short-lived scoped tokens (OAuth and the like) are
  not rejected. They are the ideal, but this proposal fills the gap
  on the premise that the real-world API key ecosystem remains

## 4. Proposed Solution

The proposed mechanism is described below.

### 4.1 Provider Descriptor

The provider publishes a descriptor at a well-known location on its
own origin. Publishing the descriptor is not merely presenting a list
of endpoints; it **doubles as an explicit opt-in by the provider to
accept browser-mediated credentials safely** (see the
credential-in-responses item in §6). A provider that opts in is
required to do the following.

- Not reflect authentication credentials in responses (including
  bodies and error messages)
- Not send received credentials to unintended recipients
- Not inadvertently provide, on opted-in endpoints, a way to obtain
  new reusable authentication credentials (another API key or access
  token) without going through browser mediation. Even if the
  original key is hidden, if a newly issued credential can be obtained
  from JS, confining damage through permission revocation no longer
  holds

```json
// https://api.example.com/.well-known/api-key-provider
{
  "version": 1,
  "name": "Example AI API",
  "endpoints": [
    { "path": "/v1/messages", "methods": ["POST"] },
    { "path": "/v1/models", "methods": ["GET"] }
  ],
  "auth": { "type": "bearer" }
}
```

- The destinations where the key can be used are limited to this
  `endpoints` set (pairs of path and HTTP method). Pages and apps
  cannot designate an arbitrary URL as the destination and send a
  key-bearing request to it (preventing accidents where a request
  with the key attached is sent to an attacker's server).
  Account-management and key-management endpoints are not expected to
  be included
- `endpoints` are **limited to the same origin the descriptor was
  fetched from** (subdomains are also out of scope in the initial
  spec, to reduce considerations around differing operators and
  takeover). A descriptor pointing to another origin is invalid
- Path matching requires the spec to define URL normalization,
  percent-encoding, and the handling of path separators
- The `name` in the descriptor is merely self-declared and is not
  proof of authenticity. In browser UI, **the origin (domain) the
  descriptor was fetched from is shown as the primary identifier**,
  not only the `name` (see the impersonation enrollment item in §6)
- Authentication formats are limited to an allowlist in the initial
  spec: `Authorization: Bearer`, `x-api-key`, and `x-goog-api-key`.
  Allowing arbitrary header names would require considering conflicts
  with existing browser-managed headers and network constraints

#### Descriptor updates and permission expansion

When a provider updates its descriptor after enrollment, the governing
principle is to **never expand previously granted permissions
without the user's explicit approval**.

| Change | Behavior |
|---|---|
| Endpoint/method removal | Applied automatically |
| Endpoint/method addition | User re-approval required |
| Authentication format change | User re-approval required |
| Descriptor fetch failure | Use is suspended (initial proposal) |

Signed descriptors are not included in the initial spec. The starting
point is origin authentication via HTTPS together with management of
approved permissions.

### 4.2 Enrollment

- The app requests enrollment by specifying a provider, e.g.
  `navigator.apiKeys.request({ provider: "https://api.example.com" })`
  (API name is provisional). The return value is the handle, and
  `apiKey: handle` in §4.3 refers to it

```js
const handle = await navigator.apiKeys.request({
  provider: "https://api.example.com",
});
// The handle contains only an opaque identifier and display metadata. It does not contain the key plaintext.
```

- The actual key entry happens in **UI drawn by the browser**. The
  page receives no plaintext, only an opaque handle (ID) and display
  metadata (provider name, last few characters)
- A handle is a random identifier generated by the browser that merely
  indicates which slot in the browser's key store it refers to. It is
  a value unrelated to the key itself, so apps may store the handle in
  IndexedDB or similar and reuse it on later visits. Even if a handle
  leaks, the key cannot be used with the handle alone (at use time
  the browser checks the calling origin's permission)
- The browser UI makes explicit "which origin is requesting use of
  which provider's key"
- In the internal conceptual model, **the credential store and
  permissions are separate**. Credentials are managed centrally by the
  browser, and an independent permission and handle are issued per
  app. This allows credential deletion, key rotation, and per-app
  permission revocation to be handled independently (this separation
  is maintained even if the API keeps the `request()` shape)
- Enrollment and permission requests are limited to Secure Contexts
  (HTTPS) and top-level documents, and Transient User Activation (a
  user gesture) is required. Requests from iframes are out of scope
  in the initial spec
- Handles are bound to an origin and a browser profile

### 4.3 Use (Fetch with Mediated Credentials)

```js
const res = await fetch("https://api.example.com/v1/messages", {
  method: "POST",
  apiKey: handle,          // The handle returned by enrollment in §4.2. The plaintext never exists in JS.
  body: JSON.stringify({ /* ... */ }),
});
```

- The browser confirms that the destination is included in the
  descriptor's `endpoints` (path and method), then attaches the
  authentication header and sends the request
- **Existing network constraints are not relaxed**: this proposal is
  an extension of Fetch, and constraints such as CORS, CSP
  (`connect-src`), and Mixed Content are maintained as they are. CORS
  preflight proceeds as usual, and the name of the authentication
  header attached through mediation is included in the preflight
  determination. Provider-side CORS configuration remains necessary,
  and use with `mode: "no-cors"` is out of scope in the initial spec
- If the app itself specifies an authentication header subject to
  mediation (the §4.1 allowlist), this is an error in the initial
  spec (preventing two sets of authentication credentials from being
  mixed)
- **Where authentication is injected**: the authentication header is
  attached after the stage at which JS can observe or modify the
  request. The plaintext must not be obtainable from page JS, Web
  Workers, or Service Workers, whether through `Request.headers`,
  `Request.clone()`, error information, or any other route. Injection
  after the point where a Service Worker could intercept is a
  requirement
- **Redirects are prohibited in the initial spec**. If a mediated
  request encounters a redirect, it fails (even within the same
  origin, a redirect to a non-permitted path is possible, so the
  initial spec does not fall back to continuing with authentication
  dropped). Re-validation of redirect targets can be added later if
  needed
- Reading the request headers back from JS does not reveal the key.
  How DevTools' Network panel displays it is left as an open question
  (§7)
- After a permission is revoked, subsequent requests using an existing
  handle also fail

### 4.4 Permissions and Revocation

- Permissions are held as (origin, handle) pairs and can be revoked
  from a list in browser settings
- On first use, confirmation happens in browser UI. Whether to make it
  "always allow" is the user's choice. Silent, indefinite use must
  not be the default
- Lifecycle and site data (initial proposal): deleting an app's site
  data also deletes that app's permissions. Deleting an API key from
  the browser invalidates all related handles. Permissions in private
  browsing are separated from the normal profile. Persistent handles
  must not bypass privacy protections

## 5. Alternatives Considered

| Alternative | Limitations |
|---|---|
| Keep the status quo of app-built WebCrypto vaults | Storage can be protected, but the problem of plaintext being handed to JS at use time remains, and each app must reimplement and audit its own |
| Extend the Credential Management API | It currently targets login credentials and is designed so plaintext is handed to JS at retrieval time. However, the spec is designed to be extended per credential type, so it is actively considered as a candidate home for this proposal (§7) |
| OAuth + BFF (Backend for Frontend) | The closest existing pattern to this proposal, in that it isolates tokens from JS and has a mediating layer issue authenticated requests. However, it requires a backend and cannot be used by apps without one. This proposal can be described as moving part of that mediation responsibility into the browser itself |
| FedCM | Its main purpose is federated login via an identity provider; mediated use of existing API keys brought in by users is out of scope. A further decisive difference: FedCM is designed so that a token (`IdentityCredential.token`) is ultimately returned to JS |
| DBSC (Device Bound Session Credentials) | The philosophy of the mechanism — "the browser holds the secret, does not hand it to JS, and attaches proof automatically" — is the closest to this proposal. However, DBSC presumes server-initiated sessions and browser-generated key pairs; it is not a form where users bring in existing API keys issued externally, and its target is protecting login sessions (cookies). This proposal handles the reverse direction of input: bringing in an existing string key |
| Migrate wholesale to provider-issued short-lived tokens (OAuth etc.) | The ideal, but not every provider supports it, and it is not a practical answer during the transition period. The descriptor-file approach does not conflict with this migration |
| Mediation by browser extensions | The only mediation possible today without standardization, but installation friction and store review problems remain |
| WebCrypto key-management extensions (WICG proposal #214 etc.) | Useful as a lower-layer building block for hardware-backed key management, and orthogonal to this proposal. However, its target is cryptographic keys, and mediated use of HTTP authentication keys is out of scope |

## 6. Privacy & Security Considerations

Note: the browser does not scan or rewrite response bodies (doing so
would take on problems of streaming and response integrity). Not
reflecting credentials in responses is handled as a provider opt-in
requirement in §4.1.

The mapping of anticipated attacks to countermeasures is shown first.
This mapping is expected to be a central focus of review.

| Attack / concern | Countermeasure outline |
|---|---|
| A malicious site induces enrollment and runs up charges on the user's key without their consent | Explicit confirmation in browser UI is required for enrollment and first use. The UI shows the provider name and the requesting origin. Wording recommending provider-side usage caps is also included in the UI |
| **Credentials mixed into responses**: if a provider returns the authentication credentials it received in a response (including error responses), JS can read the key via the response even if the browser hid the header | Inspecting and stripping all responses on the browser side is not realistic (encoding and transformations can evade detection). The countermeasure is placed in the §4.1 opt-in: a provider that publishes a descriptor promises "not to reflect authentication credentials in responses." Note that the provider, as the issuer of the key, is itself a party that knows the key, so this is not a countermeasure against a malicious provider. The main risk is unintended reflection in error responses or debug output from honest providers. The browser does not scan or rewrite responses (see the note at the head of §6) |
| Making a key-bearing request be sent to an attacker's server | Destinations are limited to the `endpoints` in the Provider Descriptor. Apps cannot choose destinations freely |
| Users being tracked across multiple origins that use the same key | Handles are distinct per origin. Cross-origin handle sharing is not done by default |
| Phishing-style enrollment UI (fake provider) | Descriptors are fetched only from the provider's own origin. The provider name shown in the UI is derived from the descriptor, so apps cannot spoof the string |
| **Impersonation enrollment**: an attacker places a descriptor claiming a name such as "OpenAI" on their own origin and tricks the user into enrolling a real key under that descriptor. Once enrollment succeeds, subsequent use sends the key to the attacker's endpoints through the legitimate flow | A weakness of this proposal that the descriptor approach alone cannot prevent. Mitigations: (1) Limit `endpoints` to the same origin as the descriptor (the key cannot be routed to the real provider's endpoints under an attacker's descriptor). (2) In the UI, make the fetching domain more prominent than the self-declared `name`. (3) Passkeys are phishing-resistant because credentials are scoped to a relying party ID (RP ID) and cannot be used on a different RP, but API keys are existing strings that get pasted in and lack this property, so **this proposal explicitly does not provide phishing resistance**. Prominent display of the domain is only a mitigation. (4) A browser-held curated list of major providers, with warnings for providers not on the list, is an open question in §7 (not required in the initial spec) |
| The existence of an enrolled key itself becoming a fingerprint | No API is provided that lets sites enumerate the existence of handles without permission. Queries are limited to those initiated by a user gesture |
| Key use being misused via XSS | The plaintext cannot be stolen, but a compromised page's "use" of the key cannot itself be prevented. Per-origin revocation and an in-use indicator let the user notice. This is the same limitation as HttpOnly cookies and is stated explicitly as an accepted limitation |

## 7. Open Questions

1. Which API should expose the enrollment mechanism: an extension of
   the Credential Management API (`navigator.credentials`), or an
   independent API?
2. In DevTools' Network panel, may the key be shown to the user
   themselves? (One view: display is acceptable since it is the user's
   own key. Another: mask it against shoulder-surfing.)
3. Authenticity of Provider Descriptors (the problem of a key's
   destination being rewritten if a descriptor is tampered with or
   taken over). Should signatures be required?
4. The granularity and defaults of per-use consent (confirm every time /
   session permission / always allow)
5. How to handle providers that have multiple key types (organization
   keys, project keys, etc.)
6. Applicability to transports other than fetch, such as WebSocket
   (streaming responses over fetch are included in the initial spec,
   since they are essential for LLM APIs)
7. Whether enrollment and use can be prohibited through enterprise
   policy (managed browsers)
8. As a countermeasure against impersonation enrollment, should
   browsers hold a curated list of major providers? Who would maintain
   the list, and can that be reconciled with not excluding
   lesser-known providers (such as self-hosted OpenAI-compatible APIs)?
9. May display metadata (the last few characters of the key) be
   returned to JS? The trade-off between the convenience of apps
   showing "which key is selected" and the risk of it serving as a
   clue for correlating users across origins
10. As an enrollment path for credentials, should a path be provided
    for users to register in advance from browser settings, in addition
    to app-initiated enrollment (so that users do not have to trust
    only provider information an app steered them to)?
11. How should the relationship between fetch's `credentials` option
    and `apiKey` be defined (e.g. behavior when combined with
    `credentials: "omit"`)?
12. When an API key is rotated, are existing permissions and handles
    inherited?

## 8. Stakeholder Feedback (not yet obtained)

- Browser vendors: not yet obtained. Feedback will be solicited
  through WICG/proposals
- Providers: not yet obtained. To be checked together with the BYOK
  support status of LLM providers
- Developers: collecting use cases from developers of BYOK apps
  remains future work. A survey of real-world examples has been
  conducted (2026-11-30; list in Appendix C, details in
  `BYOK_APP_EXAMPLES.md`): in addition to seven apps that store keys
  in the browser or on the device (TypingMind, big-AGI, BetterChatGPT,
  LobeHub, NextChat, Chatbox, Obsidian Copilot), Open WebUI was also
  confirmed to have a browser-direct connection feature (Direct
  Connections) (initially classified as self-hosted only; corrected
  after a second opinion and re-verification). In particular, big-AGI
  states explicitly in its official documentation that it "stores keys
  in plaintext in local storage," which can serve as evidence of the
  structural weakness of the status quo. Feedback from the developers
  themselves, however, has not yet been obtained

## 9. References

- [WICG/proposals Issue #214](https://github.com/WICG/proposals/issues/214): WebCrypto Key Management API Extension
  (a prior proposal for lower-layer key management; targets a
  different layer from this proposal)
- DBSC ([WICG/proposals #106](https://github.com/WICG/proposals/issues/106) → [WICG/dbsc](https://github.com/WICG/dbsc); being standardized in
  WebAppSec): a precedent for a mechanism where the browser holds a
  secret and does not hand it to JS. Differences are spelled out in §5
- Digital Credentials API ([WICG/proposals #105](https://github.com/WICG/proposals/issues/105) → FedID WG): an existing
  precedent for browser-mediated credential presentation and for the
  approach of adding a new credential type to the Credential
  Management API
- [Anthropic official documentation](https://github.com/anthropics/anthropic-sdk-typescript): direct browser calls require the
  `anthropic-dangerous-direct-browser-access` header, and the official
  position is that "calls should be made from a backend." The current
  situation, in which only BYOK apps accept this warning and call from
  the browser, is one of the motivations for this proposal
- [WebAuthn PRF extension](https://www.w3.org/TR/webauthn-3/#prf-extension): an existing building block for deriving
  encryption keys from passkeys. Out of scope for the initial
  proposal; listed here only as a reference

---

# Appendix A: Draft Text for a WICG/proposals Issue

> **PROPOSAL: Browser-Mediated API Credentials — Using User-Supplied API Keys Without Exposing Them to Web Application JavaScript**
>
> BYOK web apps, in which users bring their own API keys, are becoming
> more common. On today's platform, however, an app must either store
> the key in plaintext or hand the plaintext to page JS at use time,
> leaving the plaintext exposed to exfiltration through XSS and
> similar attacks. An operator-run proxy is not usable for
> local-first apps without a backend.
>
> This proposal is non-extractable credential delegation for API
> credentials (Non-extractable Credential Delegation). The browser
> holds the key and attaches authentication only to requests to
> endpoints permitted by a descriptor the provider publishes (which
> doubles as an explicit opt-in), while JS receives only an opaque
> handle. The app receives not the secret itself but a constrained
> ability to use it (as an intuition, this is close to an API-key
> version of HttpOnly cookies). Existing constraints such as CORS and
> CSP are not relaxed. What this prevents is exfiltration of the key;
> it does not prevent misuse by a permitted app.
>
> The full explainer includes the proposed design, threat model, and
> open questions.

# Appendix C: Survey of BYOK Apps (detail for §8)

Surveyed 2026-11-30. Every row was verified against primary sources
such as official documentation and official repositories. Details and
citations are in `BYOK_APP_EXAMPLES.md`. Classification: A = the key
is stored in the browser or on the device, B = self-hosted (the key
is configured on the user's server), C = a service-side server holds
or relays the key.

| App | Class | Relation to this proposal | Key storage / routing | Source |
|---|---|---|---|---|
| TypingMind | A | Direct use case | Browser local storage. Never sent to the vendor's servers; requests go directly from the browser. Optional password-based AES encryption is also offered (but JS still has to handle the plaintext at use time) | https://docs.typingmind.com/general-faqs |
| big-AGI | A (direct connection) / C (relayed) | Direct use case | Stored in plaintext in local storage (stated explicitly in official docs). When direct calls are not possible, the vendor's server relays | https://big-agi.com/docs/key-storage |
| BetterChatGPT | A | Direct use-case candidate | A static web app where the user enters a key to use it (storage location not explicitly confirmed) | https://github.com/ztjhz/BetterChatGPT |
| LobeChat / LobeHub | A/B hybrid | The browser-direct connection mode is in scope | In Client Request Mode, requests go directly from the browser. The default routes through a server; self-hosted deployments use environment variables | https://lobehub.com/docs/usage/providers/meta |
| NextChat | A/B hybrid | The browser-direct connection mode is a candidate | Official README: "all data is stored locally in the browser." The primary form is self-deployment with environment variables | https://github.com/chatgptnextweb/nextchat |
| Chatbox | A-equivalent (on-device storage) | Related example (needs per-environment verification) | Official guide: "API keys are stored locally and are not sent to servers" | https://chatboxai.app/en/guide/faq/data-storage |
| Copilot for Obsidian | A-equivalent (on-device storage) | Precedent for host-managed credential storage | Migrating storage from a settings file to Obsidian's Keychain (an example of moving to a host-provided secure store) | https://github.com/logancyang/obsidian-copilot |
| SillyTavern | B | Example for comparison with server-mediated approaches | Keys live in `secrets.json` on the server and are not exposed to the frontend | https://github.com/SillyTavern/SillyTavern |
| LibreChat | B | Example for comparison with server-mediated approaches | `user_provided` keys are encrypted and stored server-side, bound to the account | https://www.librechat.ai/docs/configuration/pre_configured_ai/openai |
| Open WebUI | A/B | Direct use case (Direct Connections) / comparison case for server mediation | Normally server-side environment variables/secrets. With Direct Connections (an experimental feature), the key is stored in browser local storage and used for direct connections that bypass the backend | https://docs.openwebui.com/features/chat-conversations/direct-connections/ |

Candidates set aside as unverified: ChatHub (BYOK procedure confirmed
in official docs; storage location unconfirmed), RisuAI (the web
version's routing could not be confirmed from primary sources),
Chatbot UI (classification varies between A and B by version, so
further verification is needed).
