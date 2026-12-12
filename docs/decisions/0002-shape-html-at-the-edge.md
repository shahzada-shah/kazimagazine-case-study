# 0002. Shape the HTML at the edge, not with an SSR framework

## Context

Crawlers and link previews need real titles, structured data and text. Readers want the speed of an SPA after the first load.

## Decision

A Cloudflare Worker rewrites the static shell for every HTML request with `HTMLRewriter`: meta, JSON-LD, a hero preload and a plain-text copy of the page in `#root` that the app replaces.

## Options weighed

- Full server rendering: a new runtime, hydration costs and a rewrite.
- Prerendering at build time: content changes many times a day and must not wait for a deploy.

## Consequences

Every route has server-shaped SEO with a few kilobytes of Worker code per page type. The crawler copy must stay in step with the app, so shared copy lives in shared modules with tests.

## Where it lives

`workers/site.ts`, `workers/seo.ts`, `workers/prerender.ts`
