# Sensitive Information Disclosure

**Room:** [Sensitive Information Disclosure](https://tryhackme.com/room/sensitiveinformationdisclosure) · Medium · Walkthrough

## Why it matters
LLM applications can leak private data through training data, retrieval and weak access controls (OWASP LLM02).

## Key concepts
- **Common disclosure scenarios:** system prompt leaks, other users' data, PII in training data.
- **Attacks on vector databases:** querying embeddings for data you should not see.
- **RAG retrieval failures:** retrieving documents without checking user permissions.
- **Access control and data segmentation.**
- **Safeguards:** data minimisation, redaction, permission-aware retrieval, output filtering.

## Takeaways
- If the model can retrieve it, assume a determined user can get it out.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
