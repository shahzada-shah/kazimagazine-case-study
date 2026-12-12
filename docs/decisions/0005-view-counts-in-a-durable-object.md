# 0005. View counts in a Durable Object

## Context

Story views were counted in KV. The free plan allows 1,000 KV writes a day for the whole account, the counter spent them, and submissions then failed with error 1101 because their daily cap also writes to KV.

## Decision

Count views in a Durable Object with a SQLite table, one row update per view, skipping crawlers and junk slugs. Old KV counts are read once and carried over. The submission caps fail open.

## Options weighed

- A paid plan: hides the design flaw.
- Sampling views: worse numbers for the trending list.

## Consequences

KV is now written only by rare events. A KV error can no longer block a submission. The rule 'never write KV per request' is in the rules file.

## Where it lives

`workers/viewCounterDO.ts`, `workers/viewCounts.ts`, `workers/submission.ts`
