# Data Poisoning in RAG Systems

**Room:** [Data Poisoning in RAG Systems](https://tryhackme.com/room/datapoisoninginragsystems) · Medium · Walkthrough

## Why it matters
Data poisoning changes AI behaviour by manipulating what it learns from or retrieves, often without visible errors.

## Key concepts
- **Training data poisoning** vs **retrieval-time poisoning**.
- **Embeddings and vector databases:** similarity search can be gamed with crafted content.
- **Ingestion pipeline attacks:** injecting documents through connectors and uploads.
- **Impact on model behaviour:** biased, wrong or attacker-controlled answers.
- **Detection and mitigation:** source vetting, provenance, anomaly detection on embeddings, review of ingested content.

## Takeaways
- Garbage in, garbage out, and attacker-chosen garbage is worse.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
