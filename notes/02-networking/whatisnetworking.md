# What is Networking?

**Room:** [What is Networking?](https://tryhackme.com/room/whatisnetworking) · Info · Walkthrough

## Why it matters
Networking is the foundation of almost every IT and security task. You cannot defend or troubleshoot what you cannot trace across a network.

## Key concepts
- A network is two or more connected devices sharing resources; the internet is a network of networks.
- **Private vs public networks.**
- **Identifying devices:** IP addresses (logical, can change) and MAC addresses (physical, burned into the NIC, but can be spoofed).
- **IPv4 vs IPv6.**
- **Ping (ICMP)** tests reachability and round-trip time.

## Tools and commands
```bash
ping -c 4 8.8.8.8
ip a        # or ipconfig on Windows
```

## Takeaways
- MAC spoofing shows why MAC-based filtering alone is weak access control.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
