# OAuth Vulnerabilities

**Room:** [OAuth Vulnerabilities](https://tryhackme.com/room/oauthvulnerabilities) · Medium · Walkthrough

## Why it matters
OAuth 2.0 powers "Sign in with..." and API delegation. Implementation mistakes lead to account takeover.

## Key concepts
- **Roles:** resource owner, client, authorization server, resource server.
- **Grant types:** authorization code (with PKCE), client credentials, (deprecated) implicit, device code.
- **Common flaws:** weak redirect_uri validation (token theft), missing or unchecked `state` parameter (CSRF), implicit grant token leakage, insufficient scope validation.
- OAuth 2.1 tightens many of these defaults.

## Defender's perspective
- Exact-match redirect URIs, require PKCE and `state`, avoid implicit flow, validate scopes server-side.

## Takeaways
- OAuth is authorisation. OpenID Connect adds the authentication layer on top.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
