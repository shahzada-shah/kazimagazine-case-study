# 0008. Ship only finished work, archive instead of delete

## Context

Placeholder sections and half-built pages made the site look unfinished, but deleting them threw away work that would come back.

## Decision

Unfinished features sit behind site switches that keep their code out of the bundle. Retired homepage sections move to an archive list with restore steps. New desks start in the CMS and get a hub page when they have the stories.

## Options weighed

- Delete and rebuild later: lost work.
- Ship placeholders: readers see 'coming soon'.

## Consequences

Readers only see finished work. Bringing something back is a one-line change.

## Where it lives

`src/lib/comingSoonFlags.ts`, `src/components/home/homeSections.tsx`, `archivedHomeSections.ts`
