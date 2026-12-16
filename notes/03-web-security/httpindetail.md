# HTTP in Detail

**Room:** [HTTP in Detail](https://tryhackme.com/room/httpindetail) · Easy · Walkthrough

## Why it matters
HTTP is the language of the web. Every web attack and every web log entry is an HTTP request or response.

## Key concepts
- **HTTP vs HTTPS.**
- **URL structure:** scheme, user, host, port, path, query string, fragment.
- **Requests and responses:** request line, headers, body.
- **Methods:** GET, POST, PUT, DELETE.
- **Status codes:** 1xx info, 2xx success, 3xx redirect, 4xx client error (401, 403, 404), 5xx server error.
- **Headers:** Host, User-Agent, Content-Type, Set-Cookie, Cookie, Server.
- **Cookies:** HTTP is stateless; cookies carry session state.

## Defender's perspective
- Server and X-Powered-By headers leak software versions. Minimise them.
- Web logs record method, path, status and user agent, which is enough to spot most scanning.

## Takeaways
- Reading raw requests in Burp or browser dev tools is a foundational web security skill.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
