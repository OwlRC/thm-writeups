# Multi-Factor Authentication

**Room:** [Multi-Factor Authentication](https://tryhackme.com/room/multifactorauthentications) · Easy · Walkthrough

## Why it matters
MFA blocks most credential-based attacks, but weak implementations can be bypassed.

## Key concepts
- **Factors:** something you know, have, are, plus location and time.
- **Types:** TOTP apps, push notifications, SMS (weakest), hardware keys (FIDO2).
- **Common weaknesses:** OTP leakage in responses, no rate limiting on OTP entry (brute force), logic flaws that skip the MFA step, MFA fatigue (push bombing).

## Defender's perspective
- Rate limit and lock OTP attempts, bind MFA to the session server-side, use number matching for push, prefer phishing-resistant FIDO2 keys.

## Takeaways
- MFA is strong only if every route to the account enforces it.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
