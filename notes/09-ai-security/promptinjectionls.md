# Prompt Injection

**Room:** [Prompt Injection](https://tryhackme.com/room/promptinjectionls) · Medium · Walkthrough

## Why it matters
Prompt injection is the top risk in the OWASP Top 10 for LLM applications.

## Key concepts
- **How LLMs follow instructions:** system prompt, user input and retrieved content all end up in one context, with no hard boundary between instructions and data.
- **Direct prompt injection:** user input that overrides the developer's instructions.
- **Indirect prompt injection:** malicious instructions hidden in content the model reads (web pages, documents, emails).
- **Impact:** data leakage, unauthorised actions through tools, misinformation.

## Defender's perspective
- Treat model output as untrusted, limit tool permissions, separate and label untrusted content, add human approval for sensitive actions.

## Takeaways
- Any data an LLM reads can act as instructions. Design as if it will.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
