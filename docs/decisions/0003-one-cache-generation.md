# 0003. One cache generation for all content

## Context

SEO lookups, sitemaps and feeds are cached at the edge. A publish has to show up quickly everywhere, and purging a list of URLs is easy to get wrong.

## Decision

Every edge cache key carries one content generation number kept in KV. The CMS publish webhook bumps it once.

## Options weighed

- Purge by URL: every new page type needs its purge rule.
- Short TTLs only: either stale pages or a lot of CMS traffic.

## Consequences

A publish moves the whole site in one write, which fits the free plan's KV budget. Old entries expire on their own.

## Where it lives

`POST /api/revalidate` in `workers/site.ts`
