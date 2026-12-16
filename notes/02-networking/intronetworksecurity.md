# Network Security

**Room:** [Network Security](https://tryhackme.com/room/intronetworksecurity) · Easy · Walkthrough

## Why it matters
An overview of network security: types of controls, how attackers approach a network, and a practice exercise showing why exposed cleartext services are dangerous.

## Key concepts
- **Controls:** physical, technical, administrative.
- **Network security devices:** firewalls, IDS/IPS, VPN, anti-malware, proxies.
- **Attack methodology:** the Cyber Kill Chain (recon, weaponisation, delivery, exploitation, installation, C2, actions on objectives).
- Practice: scanning a target, finding services, and logging in with weak or exposed credentials.

## Tools and commands
```bash
nmap -sV TARGET
```

## Defender's perspective
- Reduce exposed services, remove anonymous access, and use encrypted protocols.

## Takeaways
- Attackers follow a process. Defences that break any one stage of the kill chain can stop an attack.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
