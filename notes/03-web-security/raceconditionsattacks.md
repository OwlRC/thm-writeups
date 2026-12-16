# Race Conditions

**Room:** [Race Conditions](https://tryhackme.com/room/raceconditionsattacks) · Medium · Walkthrough

## Why it matters
Race conditions happen when an app's result depends on the timing of concurrent requests, which can allow double spending or bypassing limits.

## Key concepts
- **Programs, processes and threads**, and how concurrency creates shared-state problems.
- **Time-of-check to time-of-use (TOCTOU).**
- **Examples:** redeeming a coupon or transferring money twice by sending requests in parallel.
- Testing with Burp Repeater's parallel request sending.

## Defender's perspective
- Use database transactions and locks, idempotency keys and atomic operations for anything involving balances or limits.

## Takeaways
- Business logic that "checks then acts" needs to be atomic.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
