# Q&A (Anticipated Questions)

This file is a working document for accumulating questions expected in
review, together with their answers.

Working policy: feedback is first accumulated here, and once enough has
built up, it is reflected into the Explainer all at once with a version
bump. Updating the Explainer in a drizzle would make discussion between
people who saw different versions mismatch. At the stage of formal
submission to WICG (filing the Issue and preparing the English version),
these become candidates for incorporation into the Explainer itself.

## Q. How is this different from the JWT / access token storage problem in SPAs?

The shape of the problem is the same. Both share the point that there is
nowhere on the browser side to put "a secret that JS must use but must
not be allowed to read."

For session credentials, HttpOnly cookies already provide a mechanism
where "the browser holds it, does not let JS read it, and attaches it
automatically," and DBSC is strengthening this further. But there is no
corresponding mechanism for a long-lived, user-supplied API key that is
attached as an Authorization header to a cross-origin third-party API.
This proposal covers that remaining case.

## Q. Wouldn't a BFF (Backend for Frontend) be enough?

A BFF is the existing pattern closest to this proposal, in that a
mediating layer issues authenticated requests, and for apps that have a
backend it can indeed be realized as a server proxy. However, even for
apps that can have a backend, the answer is not unconditionally "yes,
that's enough," because in BYOK the custody problem remains.

OAuth tokens are "issued for that client, short-lived, scoped, and
revocable," so the operator holding them is within the design's
assumptions. In BYOK, by contrast, what the proxy holds is not a token
issued for the app, but the user's personal API key (long-lived and
directly tied to a billing account). Holding it amounts to "custody of
someone else's key": the operator takes on responsibility for safeguarding
secrets, and the user ends up handing their key to a third party. In this
proposal, the key exists only between the user's browser and the
provider, so this custody never arises in the first place.

Moreover, for local-first apps without a backend — the main target of
this proposal — a BFF is unusable by premise.

(Note for incorporation: add the "custody problem" to the BFF row in
Explainer §5 as well.)

## Q. Why not HttpOnly cookies?

Only a server on that domain can issue a cookie for it. API
authentication normally uses the Authorization header, and cookie
authentication invites CSRF. In addition, where the app and the provider
are cross-site, current browser cookie restrictions also apply. Cookies
therefore cannot be repurposed for a provider's API.

## Q. How is this different from a password manager?

Credential storage and the management UI resemble this proposal, but with
a password manager, at the moment of autofill the plaintext enters a form
field on the page and becomes readable from JS. It is a mechanism for
"storing," not a mechanism for "letting the page use it without handing
it over." The positioning of this proposal is: password-manager-like in
the shape of storage and management, passkey (WebAuthn)-like in how the
secret is handled.

## Q. Isn't OpenRouter's OAuth PKCE flow sufficient?

OpenRouter's OAuth PKCE flow can issue a new app-specific API key with
the user's authorization, with a spending limit and expiry attached.
However, the issued key ultimately reaches the app (JS) in plaintext,
and its storage is left to the app, so it does not achieve
non-extractability. It limits damage and allows revocation, but it does
not reach the "usable but not readable" property this proposal aims for.

## Q. Why not a desktop app with an OS keystore?

An OS keystore protects only at rest; at use time, the program receives
the plaintext. On the desktop, the only code that touches the plaintext
is installed, fixed, first-party code, so the actors are limited. On the
web, page JS is delivered remotely and third-party code is mixed in, so
the same design cannot be carried over as-is. This proposal "limits the
actors that handle the key to a desktop-like degree, even on the web
where the provenance of code cannot be trusted."
