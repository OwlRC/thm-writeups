# Networking Essentials

**Room:** [Networking Essentials](https://tryhackme.com/room/networkingessentials) · Easy · Walkthrough

## Why it matters
The protocols that make a network work automatically: getting an address, finding neighbours, routing packets and translating addresses.

## Key concepts
- **DHCP:** automatic IP configuration (DORA).
- **ARP:** resolves IP to MAC on the local segment.
- **ICMP:** ping and traceroute for diagnostics.
- **Routing:** how routers choose paths (OSPF, EIGRP, BGP, RIP at a high level).
- **NAT:** many private addresses share one public IP.

## Tools and commands
```bash
ping HOST; traceroute HOST   # tracert on Windows
tcpdump -n arp or icmp
```

## Takeaways
- Traceroute shows where along the path traffic stops, which narrows down network faults fast.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
