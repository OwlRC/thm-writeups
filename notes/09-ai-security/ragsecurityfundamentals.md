# RAG Security Fundamentals

**Room:** [RAG Security Fundamentals](https://tryhackme.com/room/ragsecurityfundamentals) · Easy · Walkthrough

## Why it matters
Retrieval-Augmented Generation (RAG) connects LLMs to company data, which creates new trust boundaries and attack paths.

## Key concepts
- **RAG architecture:** ingestion, chunking, embeddings, vector database, retrieval, generation.
- **RAG-specific attack surface:** the document store, ingestion pipeline and retrieval step.
- **Retrieval abuse and context manipulation:** poisoned or injected documents influencing answers.
- **Real-world failure scenarios.**
- **Defences:** access control at retrieval time, content validation, provenance and monitoring.

## Takeaways
- RAG must respect the user's existing permissions. Retrieval is an access control decision.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
