# Securing the AI Supply Chain

**Room:** [Securing the AI Supply Chain](https://tryhackme.com/room/securing-the-ai-supplychain) · Medium · Walkthrough

## Why it matters
Practical controls for inspecting models, auditing dependencies and governing LLM supply chains.

## Key concepts
- **Safe serialisation formats:** prefer safetensors over pickle-based formats that can execute code on load.
- **Model verification and provenance:** hashes, signatures, trusted sources.
- **Behavioural analysis** and **scanning models before use**.
- **Architecture-level threats** and inspection.
- **Dependency auditing and SBOMs** (including AI-BOMs).
- **API provider assessment:** data handling, retention, security posture.

## Takeaways
- Pickle files can run code when loaded. Scan or avoid them.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
