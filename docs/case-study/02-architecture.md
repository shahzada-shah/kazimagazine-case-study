# Architecture

## The shape

```mermaid
flowchart LR
  subgraph browser["Browser"]
    app["React 19 SPA<br/>lazy page chunks"]
  end
  subgraph edge["Cloudflare"]
    worker["Worker<br/>routing, meta, crawler text,<br/>sitemaps, RSS, APIs"]
    assets[("Static assets")]
    views[("ViewCounterDO")]
    limiter[("Rate limiter DO")]
    kv[("KV")]
  end
  sanity[("Sanity CMS")]
  app -->|"GROQ over the CDN"| sanity
  app --> worker
  worker --> assets
  worker --> sanity
  worker --> views
  worker --> limiter
  worker --> kv
```

- **The app** is a single-page React 19 app built with Vite. Routing is a small matcher over `location.pathname` with `history.pushState`, no router library. Every page component is a lazy chunk and is never re-exported from a barrel file, which would defeat the split.
- **The Worker** answers every HTML request and the APIs. Static assets under `/assets` and `/content` skip it and are cached by headers alone (hashed files immutable for a year).
- **The CMS** is Sanity. GROQ queries sit next to the component that uses them. Images go through the image URL builder with automatic WebP or AVIF.

## The life of a request

1. **Route.** A trailing slash, `www`, old WordPress categories and retired author pages 301 in one hop. A removed page answers 410. A path that is not in the shared route list answers 404 with `noindex`.
2. **Look up.** For a story, cover, author or tag hub, the Worker asks Sanity for the SEO fields. Lookups are cached at the edge for five minutes under a key that carries the content generation.
3. **Rewrite.** `HTMLRewriter` writes the title, description, canonical, Open Graph tags and JSON-LD into the shell, and puts a plain-text copy of the page inside `#root` for crawlers. Browsers that run the app never paint that copy.
4. **Preload.** Story and homepage HTML preload the exact hero photo the page opens on, with the same widths and `sizes` as the app, from one shared file.
5. **Harden.** Every response gets HSTS, `nosniff`, a referrer policy and frame rules. HTML gets a report-only CSP.
6. **Fail soft.** If Sanity times out, the generic shell goes out with a 200 rather than an error page.

## Publishing

```mermaid
sequenceDiagram
  participant E as Editor
  participant S as Sanity
  participant W as Worker
  participant K as KV
  participant R as Reader
  E->>S: Publish
  S->>W: POST /api/revalidate (bearer secret)
  W->>K: content generation + 1
  R->>W: GET /news/story
  W->>W: cache key with the new generation misses
  W->>S: fetch fresh SEO fields
  W-->>R: new page
```

One number in KV is part of every edge cache key (Sanity lookups, sitemaps, RSS). A publish bumps it once and the whole site moves on, with no list of URLs to purge.

## Shared truth between the app and the Worker

Several lists live once and are read by both sides, so they can't drift:

- the list of pages (`siteRoutes`), used by the app's 404 and the Worker's 404
- page titles and descriptions
- tag links on stories
- hero image widths and crops
- edition dates for each series

Each one has a unit test.

## Data that is not content

- **View counts** live in a Durable Object with a SQLite table, one row update per view, crawlers and junk slugs skipped. See [ADR 0005](../decisions/0005-view-counts-in-a-durable-object.md).
- **Rate limits** for the music APIs use a shared Durable Object counter keyed on the client IP, because per-machine counters let bursts through.
- **KV** holds the content generation, daily submission caps, the music lanes cache and IndexNow state, and is never written per request.
