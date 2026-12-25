# Changelog

## v0.1.1 — 2026-12-25

First tagged release of the Free tier. Same code that has been on GitHub
since 2026-11-02; this release only adds version housekeeping.

- Version number aligned with Stop Watchdog (Pro) 0.1.1 (was 1.0.0).
- Added this changelog.

What Free does:

- Watches one long position on an IBKR **paper** account and its
  protective stop order (STP / STP LMT).
- Learns the stop's level passively, with no manual configuration.
- Logs a clear warning if the position is still open but its stop has
  vanished.
- Never places, changes or cancels an order. This build contains no
  order-placement code at all.

Auto re-arm, multi-position and live-account support are in
[Stop Watchdog (Pro)](https://algovigil.com/stop-watchdog).
