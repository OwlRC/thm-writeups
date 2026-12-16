# OSI Model

**Room:** [OSI Model](https://tryhackme.com/room/osimodelzi) · Info · Walkthrough

## Why it matters
The OSI model is the shared vocabulary for describing where a network problem or attack happens.

## Key concepts
| Layer | Name | Examples |
|---|---|---|
| 7 | Application | HTTP, DNS, SMTP |
| 6 | Presentation | Encoding, encryption (TLS) |
| 5 | Session | Session setup and teardown |
| 4 | Transport | TCP, UDP, ports |
| 3 | Network | IP, routing |
| 2 | Data link | MAC addresses, switches, ARP |
| 1 | Physical | Cables, signals |

- **Encapsulation:** each layer adds its own header on the way down and removes it on the way up.

## Takeaways
- Troubleshoot bottom-up: link light, IP config, routing, port, application.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
