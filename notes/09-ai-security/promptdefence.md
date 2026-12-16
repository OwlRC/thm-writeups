# Prompt Defence

**Room:** [Prompt Defence](https://tryhackme.com/room/promptdefence) · Medium · Walkthrough

## Why it matters
Defensive measures against prompt injection and jailbreaks, and their limits.

## Key concepts
- **Probabilistic security:** LLM defences reduce risk but never guarantee it.
- **System prompt hardening:** clear boundaries, instruction hierarchy, no secrets in prompts.
- **Guardrails:** input and output filtering, classifiers, allow lists.
- **Secure deployment:** least-privilege tools, sandboxing, rate limits, logging, human-in-the-loop.
- **Bypassing guardrails** to understand their weaknesses.

## Takeaways
- Never put secrets in a system prompt. Assume it will leak.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
