# OWASP Top 10 2025: Application Design Flaws

**Room:** [OWASP Top 10 2025: Application Design Flaws](https://tryhackme.com/room/owasptopten2025two) · Easy · Walkthrough

## Why it matters
Part two of the OWASP Top 10 2025 rooms, covering risks that come from how an application is designed and built.

## Key concepts
- **A02 Security Misconfiguration:** default settings, verbose errors, unnecessary features enabled.
- **A03 Software Supply Chain Failures:** vulnerable or malicious dependencies, compromised build pipelines.
- **A06 Insecure Design:** missing threat modelling and security requirements; flaws that perfect code cannot fix.
- **Cryptographic failures** also come up here as a design-level issue: choosing weak algorithms or rolling your own crypto.
- The room description also links this group to **A10 Mishandling of Exceptional Conditions**: errors that fail open, leak information or leave inconsistent state.

## Defender's perspective
- Hardened baselines, dependency scanning and SBOMs, threat modelling during design, and fail-safe error handling.

## Takeaways
- Design flaws are the most expensive to fix late. Security belongs at the whiteboard stage.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
