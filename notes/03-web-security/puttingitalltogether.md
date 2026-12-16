# Putting it all together

**Room:** [Putting it all together](https://tryhackme.com/room/puttingitalltogether) · Easy · Walkthrough

## Why it matters
Shows every component involved when you load a website, end to end.

## Key concepts
- DNS lookup, then TCP/TLS connection, then HTTP request.
- **Load balancers** spread traffic and run health checks.
- **CDNs** cache static content close to users.
- **Databases** store dynamic content.
- **WAFs** filter malicious requests.
- **Web servers** (Apache, Nginx, IIS), virtual hosts and document roots.
- **Static vs dynamic content** and server-side scripting.

## Takeaways
- When a site is slow or broken, walk the chain: DNS, network, load balancer, web server, application, database.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
