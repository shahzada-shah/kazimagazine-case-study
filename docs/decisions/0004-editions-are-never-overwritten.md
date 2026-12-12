# 0004. Editions are never overwritten

## Context

Weekly and monthly series (Heat, Certified, digests) used to overwrite one document. The archive changed under readers, and a chart's moves had nothing honest to compare against.

## Decision

Each refresh is a new edition document. The Studio action 'Archive and start new edition' freezes the current one. Edition URLs carry the date.

## Options weighed

- Keep history in revisions: not readable on the site.
- Snapshot to static files: editors would lose the Studio.

## Consequences

Archives read the same forever, and the move column compares against what readers saw last week. Edition dates come from each edition's own document.

## Where it lives

`src/lib/editions.ts`, the Studio edition action
