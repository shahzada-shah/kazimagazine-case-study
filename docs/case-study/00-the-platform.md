# The platform

KAZI Magazine started as a hip-hop site. It is now a platform for every beat a culture magazine covers, and the parts that make that possible are the same for every beat.

## The parts

| Part | What it is | Where it lives |
|:--|:--|:--|
| **Desks** | Fifteen story categories an editor picks from: Hip-Hop, R&B, Pop, Rock, Alternative, EDM, Global, Country, Gaming, Film & TV, Fashion, Sneakers, Tech, Food & Nightlife, Culture | A single list in the Studio schema |
| **Tags** | One spelling per tag, kebab-case, with topic tags that get their own indexable list | Sanity, checked by unit tests |
| **Hubs** | Genre hubs, the Alternative lane, Gaming, collection hubs for a city or a role (Houston, Rising, Producers) and the latest list at `/news` | The app and the Worker, from one route list |
| **Editions** | Recurring series (the weekly Heat chart, monthly Certified plaques, monthly digests) where each refresh is a new, frozen document | Sanity plus an archive route per series |
| **The Studio** | Where editors write, tag, credit, crop and publish | Sanity Studio |
| **The edge** | Per-page meta, JSON-LD, crawler text, sitemaps, feeds, caching and APIs | One Cloudflare Worker |

## Rules that keep it one platform

- **Pop is pop music only.** A story that fits no desk goes to Culture, never to a music genre, so genre hubs stay clean.
- **A quiet lane for everything else.** Genres outside the core four (metal, indie, folk and more) live in the Alternative lane. It shows on the homepage and `/news`, and it has its own tag hubs, but it stays out of the core music hubs.
- **New beats start in the CMS.** A desk exists for editors first. Its public hub page ships only when it has enough finished stories, because the site releases only completed work ([ADR 0008](../decisions/0008-ship-only-finished-work.md)).
- **One template, many beats.** A food story, a club night and an album review use the same story template, the same byline rules and the same structured data.

## Status by beat

| Beat | Status |
|:--|:--|
| Hip-Hop, Rock, Pop, Electro hubs | Live |
| Alternative lane and its tag hubs | Live |
| Gaming | Live, with its own hub |
| Global, Food & Nightlife, Film & TV, Fashion, Sneakers, Tech, Culture | Live as desks in the CMS; stories appear in `/news` and the homepage. Dedicated hub pages are next |
| Digital covers | Live, with an archive |
| Charts and roundups | Live, with frozen editions |
