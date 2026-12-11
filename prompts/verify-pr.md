---
description: Verify a PR or revision against real local boundaries without mocks
argument-hint: "<pr-or-revision>"
---

Verify $ARGUMENTS in localdev. This is verification, not implementation.

1. Use an isolated worktree or checkout and a disposable real local database/runtime matching this revision's schema, seeded with synthetic fixtures. Do not touch preview/production, mutate shared databases, edit product code, commit, or push.
2. Exercise real system boundaries: fake external or paid third-party services only at the server's outbound HTTP boundary (recording fake). Do not mock the database, internal modules, or rely on browser-only request interception for server fetches.
3. For concurrency, race, or cancellation paths, use a deterministic synchronization barrier rather than sleeps or artificial network throttling.
4. Prove that each check and scenario actually executed against the real local boundary rather than merely reporting a zero exit code. Report concrete evidence, reproduction outcomes, and any unverified paths.
