# Jailbreaking

**Room:** [Jailbreaking](https://tryhackme.com/room/jailbreaking) · Medium · Walkthrough

## Why it matters
Jailbreaks bypass a model's safety and policy restrictions, which matters for anyone deploying LLMs.

## Key concepts
- **Prompt injection vs jailbreaking:** injection hijacks the application's instructions; jailbreaking targets the model's own safety training.
- **Why models have "jails":** safety training and policy filters.
- **Classic techniques:** role-play personas, hypothetical framing, encoding/obfuscation, token smuggling.
- **Multi-turn conditioning:** gradually steering a conversation.
- The "DAN" case study and the community's role in finding these issues.

## Takeaways
- No model is fully jailbreak-proof; defence in depth (filters, monitoring, least privilege) is required.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
