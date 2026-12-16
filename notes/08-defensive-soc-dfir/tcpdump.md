# Tcpdump: The Basics

**Room:** [Tcpdump: The Basics](https://tryhackme.com/room/tcpdump) · Easy · Walkthrough

## Why it matters
Tcpdump captures traffic on the command line, ideal for servers without a GUI.

## Key concepts
- **Capture:** choose interface (-i), write to file (-w), read file (-r), count (-c), no name resolution (-n).
- **Filters (BPF):** host, net, port, src/dst, protocol, logical operators.
- **Advanced filtering:** header bytes and TCP flags.
- **Display options:** -A (ASCII), -X (hex and ASCII), -e (link layer headers).

## Tools and commands
```bash
sudo tcpdump -i eth0 -n port 53 -w dns.pcap
tcpdump -r dns.pcap -n 'tcp[tcpflags] & tcp-syn != 0'
```

## Takeaways
- Capture with tcpdump on the server, analyse in Wireshark on your workstation.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
