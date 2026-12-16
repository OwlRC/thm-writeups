# Burp Suite: Intruder

**Room:** [Burp Suite: Intruder](https://tryhackme.com/room/burpsuiteintruder) · Medium · Walkthrough

## Why it matters
Intruder automates requests with varying payloads, used for fuzzing parameters and testing authentication.

## Key concepts
- **Positions:** mark where payloads go.
- **Attack types:** Sniper (one set, one position at a time), Battering ram (same payload everywhere), Pitchfork (parallel lists), Cluster bomb (all combinations).
- **Payload processing** and grep match/extract to spot interesting responses.
- Handling **CSRF tokens** with macros and session rules.
- Community edition is rate limited, so ffuf or similar tools are often used instead.

## Defender's perspective
- Rate limiting, lockout and CAPTCHAs make Intruder-style automation slow or impossible.

## Takeaways
- Response length and status code differences are the main signal in fuzzing results.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
