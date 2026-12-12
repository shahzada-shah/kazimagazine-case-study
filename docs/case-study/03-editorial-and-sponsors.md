# Editorial and sponsors

What the magazine publishes, how often, and where a partner can appear without touching the coverage.

## The formats

| Format | Rhythm | What makes it work |
|:--|:--|:--|
| **Digital covers** | 58 issues since August 2019 | Each cover is a long-form story with credited photos. The archive at `/digital-covers` steps through every issue. |
| **KAZI Heat** | Every Monday | The ten hottest artists in New York, ranked by a named columnist, on a map of the boroughs. Each week is a new edition, so the moves are real. |
| **Certified** | Monthly | New RIAA plaques for the month, one Studio document each, with an archive. |
| **Stream what's trending** | Updated through the week | Three Apple Music lanes (Mainstream, Rising, Underground) on the homepage. |
| **News and features** | Daily | Stories on fifteen desks in the CMS, from hip-hop to film, fashion and gaming. |

Every recurring format is an *edition*: a new document each time, never an overwrite ([ADR 0004](../decisions/0004-editions-are-never-overwritten.md)). Old charts and boards read the same years later, and readers can link to any week.

## How a story is published

An editor writes or edits the story in Sanity Studio, picks its desk and tags from fixed lists, credits the photo and sets its focal point, then publishes. The publish webhook moves every edge cache to the new content at once ([ADR 0003](../decisions/0003-one-cache-generation.md)). Nothing reaches readers without an editor pressing publish.

The rules the Studio and the tests enforce:

- One spelling per tag and one desk per story. A story that fits no desk goes to Culture, never to a music genre.
- Titles under 60 characters and descriptions under 160, the same limits the Worker uses for search.
- A photo without a credit gets no license metadata, and a credit is never invented.

## The audience

| | |
|:--|:--|
| Published stories | 694 (sitemap, December 12, 2026) |
| Story views counted on the site | 22,505 since May 20, 2026, from the site's own counter |
| Most-read story | 1,060 views |
| Readers on phones | about 70% (Cloudflare analytics, November 24, 2026) |

The view counter counts story opens in a Durable Object at the edge ([ADR 0005](../decisions/0005-view-counts-in-a-durable-object.md)). It skips known bots, crawlers and link-preview fetchers.

## Where a partner appears

The sponsor surfaces are built into the design system and stay switched off behind one flag until a partner signs, so readers never see an empty box.

| Surface | Where |
|:--|:--|
| "Presented by" slot | The top bar of KAZI Heat |
| Leaderboard | The homepage, under the hero |
| In-feed partner card | Tag feeds, after the first row |
| Article rail | Beside the story body, on desktop |
| Split sheet | The digital covers page, above the footer |
| Framed partner module | The homepage, between sections; last used for a co-branded series |

## What is never for sale

- **The order of KAZI Heat.** No label, sponsor or partner has a say in the ranking.
- **The Apple Music lanes.** Apple's terms forbid selling placement next to its content, so sponsors stay on the site's own slots.
- **Coverage.** The [Code of Ethics](https://kazimagazine.com/code-of-ethics) says so in public, lists businesses that sell fake KAZI placements, and sets the removal policy. Submissions are free.
