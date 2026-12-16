# Intro to LAN

**Room:** [Intro to LAN](https://tryhackme.com/room/introtolan) · Info · Walkthrough

## Why it matters
Local area networks are where endpoints live. Topologies, subnetting, ARP and DHCP are core Network+ and help desk knowledge.

## Key concepts
- **Topologies:** star, bus, ring, plus switches and routers.
- **Subnetting:** network address, host addresses, default gateway, subnet mask (for example /24 = 255.255.255.0).
- **ARP:** maps IP addresses to MAC addresses on the local network.
- **DHCP:** DORA process (Discover, Offer, Request, Acknowledge) to hand out IP configuration.

## Defender's perspective
- ARP has no authentication, which allows ARP spoofing / man-in-the-middle on a LAN. Dynamic ARP inspection mitigates it.
- Rogue DHCP servers can redirect clients. DHCP snooping mitigates it.

## Takeaways
- An APIPA address (169.254.x.x) means the client never got a DHCP lease, a classic help desk clue.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
