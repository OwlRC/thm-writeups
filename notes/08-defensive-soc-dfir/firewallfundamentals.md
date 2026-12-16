# Firewall Fundamentals

**Room:** [Firewall Fundamentals](https://tryhackme.com/room/firewallfundamentals) · Easy · Walkthrough

## Why it matters
Firewalls are a basic network control on every perimeter and endpoint.

## Key concepts
- **Purpose:** allow or deny traffic based on rules.
- **Types:** stateless packet filters, stateful, proxy/application-level, next-generation (NGFW), host-based vs network-based.
- **Rules:** source, destination, port, protocol, action, direction; rule order matters; implicit deny.
- **Windows Defender Firewall** with profiles and inbound/outbound rules.
- **Linux iptables / ufw.**

## Tools and commands
```bash
sudo ufw allow 22/tcp; sudo ufw enable; sudo ufw status verbose
```

## Takeaways
- Default deny inbound, allow only what is needed, and review rules regularly.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
