# JWT Security

**Room:** [JWT Security](https://tryhackme.com/room/jwtsecurity) · Easy · Walkthrough

## Why it matters
JSON Web Tokens are widely used for API and single-page app authentication. Misconfigurations allow forging tokens.

## Key concepts
- **Structure:** header.payload.signature, each Base64URL encoded. The payload is readable by anyone.
- **Signing algorithms:** HS256 (shared secret), RS256 (public/private key).
- **Common flaws:** sensitive data in the payload, accepting `alg: none`, weak HMAC secrets, algorithm confusion (RS256 to HS256), not verifying the signature, no expiry, tokens accepted across different services.

## Defender's perspective
- Always verify signatures with a fixed allowed algorithm, use strong secrets, set short expiry, validate audience and issuer.

## Takeaways
- jwt.io or CyberChef decode a token in seconds. Never put secrets in the payload.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
