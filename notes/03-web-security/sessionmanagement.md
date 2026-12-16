# Session Management

**Room:** [Session Management](https://tryhackme.com/room/sessionmanagement) · Easy · Walkthrough

## Why it matters
After login, the session token is the user's identity. Weak session handling lets attackers hijack accounts without a password.

## Key concepts
- **Session lifecycle:** creation, tracking, expiry, termination.
- **Cookies vs tokens (JWT).**
- **Attacks:** session fixation, predictable tokens, missing expiry, logout that does not invalidate the session, insecure cookie storage.
- **Cookie flags:** Secure, HttpOnly, SameSite.

## Defender's perspective
- Regenerate the session ID at login, expire idle sessions, invalidate on logout server-side, and set all cookie flags.

## Takeaways
- Check cookie flags in dev tools on any app you build. It takes a minute.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
