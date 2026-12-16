# CSRF Introduction

**Room:** [CSRF Introduction](https://tryhackme.com/room/csrfintroduction) · Easy · Walkthrough

## Why it matters
Cross-Site Request Forgery tricks a logged-in user's browser into sending an unwanted state-changing request.

## Key concepts
- Browsers attach cookies automatically, so a malicious page can trigger requests that carry the victim's session.
- **Types:** GET-based, form POST-based, JSON/XHR-based (depending on CORS and content type).
- **Defences and their weaknesses:** anti-CSRF tokens (must be unpredictable and tied to the session), SameSite cookies, checking Origin/Referer headers.

## Defender's perspective
- Use framework CSRF tokens on all state-changing requests, set SameSite=Lax or Strict, and never change state on GET.

## Takeaways
- Ask of every action: could another site make the browser do this?

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
