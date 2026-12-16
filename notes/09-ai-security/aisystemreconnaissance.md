# AI System Reconnaissance

**Room:** [AI System Reconnaissance](https://tryhackme.com/room/aisystemreconnaissance) · Medium · Walkthrough

## Why it matters
Recon for AI infrastructure: finding exposed ML services and the components behind an AI product.

## Key concepts
- **AI infrastructure stack:** model servers, inference APIs, vector databases, orchestration frameworks, notebooks.
- **Fingerprinting AI services** by ports, headers and API responses.
- **Enumerating** models, endpoints and metadata.
- **Mapping the AI attack surface.**
- **Structured methodology and detection** of recon activity.

## Tools
Nmap, curl.

## Defender's perspective
- Do not expose model servers, notebooks or vector databases to the internet without authentication.

## Takeaways
- Exposed AI tooling is often deployed quickly and left unauthenticated.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
