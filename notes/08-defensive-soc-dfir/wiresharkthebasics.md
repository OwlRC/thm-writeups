# Wireshark: The Basics

**Room:** [Wireshark: The Basics](https://tryhackme.com/room/wiresharkthebasics) · Easy · Walkthrough

## Why it matters
Wireshark is the standard packet analyser for network troubleshooting and incident investigation.

## Key concepts
- **Interface:** packet list, packet details, packet bytes.
- **Packet dissection** by OSI layer.
- **Navigation:** go to packet, find, mark, comments, export objects, expert info.
- **Filtering:** capture filters vs display filters; "apply as filter", conversation filters, follow TCP/HTTP stream.

## Tools and commands
```text
ip.addr == 10.0.0.5
tcp.port == 80 && http.request.method == "POST"
dns.qry.name contains "example"
```

## Takeaways
- "Follow stream" reconstructs a whole conversation and is often the fastest route to an answer.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
