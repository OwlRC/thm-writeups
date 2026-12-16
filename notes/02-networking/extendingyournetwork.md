# Extending Your Network

**Room:** [Extending Your Network](https://tryhackme.com/room/extendingyournetwork) · Info · Walkthrough

## Why it matters
How private networks reach the internet and each other, and the devices that control that traffic.

## Key concepts
- **Port forwarding:** exposes an internal service through the router's public IP.
- **Firewalls:** stateful vs stateless, rules based on IP, port and protocol.
- **VPNs:** encrypted tunnels joining remote users or sites (PPTP is weak, IPsec and modern protocols are preferred).
- **Routers** route between networks; **switches** forward frames within a LAN; **VLANs** segment a switch logically.

## Defender's perspective
- Every port forward is a hole in the perimeter. Inventory and justify each one.
- VLAN segmentation limits lateral movement.

## Takeaways
- Segmenting users, servers and IoT into separate VLANs is a cheap and strong home lab project.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
