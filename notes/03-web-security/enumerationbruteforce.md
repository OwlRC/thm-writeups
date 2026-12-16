# Enumeration & Brute Force

**Room:** [Enumeration & Brute Force](https://tryhackme.com/room/enumerationbruteforce) · Easy · Walkthrough

## Why it matters
Shows how attackers enumerate users and brute force authentication on modern web apps, including password reset and HTTP Basic auth.

## Key concepts
- **Verbose errors** reveal valid accounts.
- **Password reset flaws:** predictable tokens, reset links sent to attacker-controlled addresses, token reuse.
- **HTTP Basic authentication** brute forcing with Base64-encoded credentials.
- **OSINT** (Wayback Machine, Google dorks) to find old endpoints.

## Defender's perspective
- Uniform error messages, random single-use reset tokens with short expiry, MFA and rate limiting.

## Takeaways
- Every authentication path, including reset and legacy endpoints, needs the same protections as the main login.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
