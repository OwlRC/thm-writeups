# IDS Fundamentals

**Room:** [IDS Fundamentals](https://tryhackme.com/room/idsfundamentals) · Easy · Walkthrough

## Why it matters
Intrusion detection systems spot malicious activity in network traffic or on hosts.

## Key concepts
- **IDS vs IPS** (detect vs block).
- **Types:** NIDS vs HIDS; signature-based vs anomaly-based vs hybrid.
- **Snort:** modes (sniffer, packet logger, NIDS), rules (action, protocol, source, destination, options like msg, content, sid).

## Example rule
```text
alert icmp any any -> $HOME_NET any (msg:"ICMP ping detected"; sid:1000001; rev:1;)
```

## Takeaways
- Writing a few Snort or Suricata rules in a lab is a great way to understand detection engineering.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
