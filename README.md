<div align="center">

# Tw_bruteforcex2

**What the auth surface actually enforces — not what it advertises.**

![status](https://img.shields.io/badge/status-work%20in%20progress-30363d?style=flat-square&labelColor=30363d)
![scope](https://img.shields.io/badge/scope-authorized%20assessment-30363d?style=flat-square&labelColor=30363d)

</div>

---

Authentication-surface research on consumer login endpoints — work in
progress.

## Scope

| Question | What gets measured |
|---|---|
| Rate limiting | Threshold shape — per-account, per-IP, per-device; sliding vs fixed windows |
| Lockout policy | Trigger count, duration, recovery path, whether it resets on success |
| Advertised vs enforced | Claims in docs/marketing vs observed behavior under sustained probing |
| Enumeration side-channels | Response timing, error-string drift, lockout state leaking valid accounts |

## Method

Instrumented credential attempts against instrumented test accounts,
recording request/response timing, lockout transitions, and backoff
behavior — no production accounts, no real credentials.

## Status

Draft tooling; findings not yet published.

> Research tooling for authorized assessment only. Not for use against
> systems you don't own or have explicit permission to test.
