# Protocols and Servers

**Room:** [Protocols and Servers](https://tryhackme.com/room/protocolsandservers) · Easy · Walkthrough

## Why it matters
The common application protocols that run on most servers, and why many of them are insecure by default.

## Key concepts
- **Telnet (23):** remote shell in cleartext, replaced by SSH.
- **HTTP (80):** web traffic, cleartext unless wrapped in TLS.
- **FTP (21):** file transfer, cleartext credentials; active vs passive mode.
- **SMTP (25), POP3 (110), IMAP (143):** sending and retrieving email.
- Connecting manually with telnet or netcat to see the raw protocol conversation.

## Tools and commands
```bash
telnet HOST 80     # then type: GET / HTTP/1.1  + Host header
nc HOST 21
```

## Defender's perspective
- Any cleartext protocol leaks credentials to anyone who can sniff the network.

## Takeaways
- Talking to a service by hand is a powerful troubleshooting technique: you see exactly what the server says.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
