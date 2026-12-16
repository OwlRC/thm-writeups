# Active Reconnaissance

**Room:** [Active Reconnaissance](https://tryhackme.com/room/activerecon) · Easy · Walkthrough

## Why it matters
Active recon directly interacts with the target using simple tools, which is detectable but gives precise information.

## Key concepts
- **Web browser and dev tools** for viewing headers, source and technologies.
- **ping** to check if a host is up (ICMP may be blocked).
- **traceroute** to map the route and hops.
- **telnet** and **netcat** to connect to a port and grab a service banner.

## Tools and commands
```bash
ping -c 3 HOST
traceroute HOST
telnet HOST 80
nc -nv HOST 21
```

## Defender's perspective
- Banner grabbing reveals software versions. Suppress or genericise banners where possible.

## Takeaways
- These basic tools are on almost every system and work even when you cannot install anything.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
