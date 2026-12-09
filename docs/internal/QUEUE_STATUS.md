# Queue status — 2026-10-19

This file records what was shipped, what is blocked/failed, and what is rejected for this repository. It complements `AUDIT_FINDINGS.md`.

## Shipped
- Docs aligned with the existing tap.

## Blocked / failed
- Formula 1.12.0 is the newest release that has a binary asset. GitHub releases
  v1.12.5–v1.12.7 were published with no assets, so the formula cannot follow PyPI
  1.12.7 until binaries are uploaded to a release.
- Linux/Intel installs unavailable.

## Rejected / deferred
- Linux formula until a Linux release asset exists.

## Policy

Any future feature or upgrade must check `AUDIT_FINDINGS.md` and this file before implementation. A blocked item is retried only when its external dependency is available; a rejected item needs new user evidence or a design change to reopen.
