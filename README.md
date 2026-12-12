<div align="center">

<img src="docs/readme/logo.svg" width="110" alt="KAZI" />

# KAZI Magazine

### An independent music magazine since 2019, rebuilt as a product.

58 digital cover issues, a weekly New York chart and daily music news, at [kazimagazine.com](https://kazimagazine.com).<br/>
A React 19 app with Sanity as the CMS and a Cloudflare Worker that shapes every page at the edge.<br/>
Fast on the phones most readers use, readable by every search engine, and edited without a deploy.

<br/>

![React 19](https://img.shields.io/badge/React-19-121212?style=for-the-badge&logo=react&logoColor=fafafa)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-121212?style=for-the-badge&logo=typescript&logoColor=fafafa)
![Sanity](https://img.shields.io/badge/Sanity-CMS-121212?style=for-the-badge&logo=sanity&logoColor=fafafa)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-121212?style=for-the-badge&logo=cloudflare&logoColor=fafafa)
![Tests](https://img.shields.io/badge/tests-592_passing-eb2d2d?style=for-the-badge)

<br/>

### [▶&nbsp; Watch it in motion](docs/readme/kazi-reel.mp4)

<sub>A one-minute reel recorded on the live site, desktop and phone side by side.</sub>

<br/>

<a href="docs/readme/kazi-reel.mp4"><img src="docs/readme/hero-heat.gif" width="100%" alt="KAZI Heat on a desktop and a phone: the page scrolls to the chart, the Brooklyn filter lights up the borough on the map, and the ranking re-forms." /></a>

<sub>KAZI Heat, the weekly Top 10 of New York artists, on kazimagazine.com. Filtering by borough lights up the map and re-forms the ranking.</sub>

<br/><br/>

[Covers](#58-covers-since-2019) · [Why](#why-it-exists) · [Tour](#the-tour) · [Sponsors](#for-sponsors-and-partners) · [CMS to edge](#from-the-cms-to-the-edge) · [Architecture](#architecture) · [Security](#security-and-reliability) · [Engineering](#how-it-was-built) · [Decisions](#key-decisions)

</div>

<br/>

> [!NOTE]
> This is the public case study for [kazimagazine.com](https://kazimagazine.com). The production code is private; this repository documents the product, the architecture and the decisions behind it. A walkthrough of the code is available on request.

<br/>

<table>
<tr>
<td align="center" width="25%"><h2>58</h2><sub>digital cover issues,<br/>August 2019 to today</sub></td>
<td align="center" width="25%"><h2>694</h2><sub>published stories<br/>in the sitemap</sub></td>
<td align="center" width="25%"><h2>22.5k</h2><sub>story views counted on the site<br/>since May 2026</sub></td>
<td align="center" width="25%"><h2>~80 ms</h2><sub>to the first byte<br/>from the edge</sub></td>
</tr>
<tr>
<td align="center"><h2>122</h2><sub>pull requests merged,<br/>July 31 to December 9, 2026</sub></td>
<td align="center"><h2>58k</h2><sub>lines of TypeScript,<br/>excluding static data files</sub></td>
<td align="center"><h2>592</h2><sub>unit tests in 60 suites,<br/>plus Playwright smoke tests</sub></td>
<td align="center"><h2>9</h2><sub>runtime dependencies<br/>in the whole app</sub></td>
</tr>
</table>

<sub>How these were counted, on December 12, 2026: issues from the live cover archive; stories and URLs from <code>sitemap.xml</code>; views from the site's own first-party counter (<code>/api/trending</code>, summed over every story; counting started May 20, 2026); first byte from three requests to the homepage; merged PRs from the GitHub search API; lines with <code>wc -l</code> over <code>src/</code> and <code>workers/</code> minus data files; tests from <code>vitest run</code>; dependencies from <code>package.json</code>.</sub>

<br/>

## 58 covers since 2019

<img src="docs/readme/cover-wall.jpg" width="100%" alt="Twenty-four KAZI digital covers: King Von, Pusha T, Coi Leray, G Herbo, NLE Choppa, Key Glock, Hit-Boy, Curren$y, DDG, Toosii, Leon Thomas, Jacquees, J.I., Lola Brooke, Aitch, Pap Chanel, Stunna 4 Vegas, Lakeyah, Queen Naija, Duke Deuce, Big Flock, Baby Jungle, YungChris and Yung Bleu." />

KAZI has put out 58 digital covers since August 2019: King Von, Pusha T, Coi Leray, G Herbo, NLE Choppa, Key Glock, Hit-Boy, Curren$y, DDG, Leon Thomas and, in October 2026, Gabe P. Every issue stays in a [cover archive](https://kazimagazine.com/digital-covers) readers can step through, with its credits and its cover story.

<br/>

## Why it exists

An independent magazine lives on three things: covers people want to share, coverage people come back for, and pages that load on the phone in their hand. The old site was a blog theme that made all three harder.

**The rebuild treats the magazine like a product: one design system, one content model and a release on every merge.**

<table>
<tr>
<td width="25%" valign="top"><b>Covers and charts</b><br/><sub>Digital covers, KAZI Heat every Monday and Certified, a monthly board of new RIAA plaques. Every edition is kept, so the archive reads true years later.</sub></td>
<td width="25%" valign="top"><b>Made for phones</b><br/><sub>About 70% of reader views come from phones. The Worker preloads the exact hero photo a page opens on, and every animation is transform-only.</sub></td>
<td width="25%" valign="top"><b>Found by search</b><br/><sub>Each page leaves the edge with its own title, structured data and a plain-text copy of the story, so crawlers read it without running the app.</sub></td>
<td width="25%" valign="top"><b>Editors in control</b><br/><sub>Stories, charts, roundups, crops and credits live in Sanity Studio. A publish reaches every edge cache in one request, with no deploy.</sub></td>
</tr>
</table>

<sub>The phone share is from Cloudflare analytics for November 24, 2026.</sub>

<br/>

## The tour

Every image below is a frame from the [reel](docs/readme/kazi-reel.mp4): the published site, recorded on a desktop and a phone.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/tour-1-cover.jpg" alt="The homepage on desktop and phone with the Gabe P cover story" /><br/><b>The cover story.</b> The site opens on this month's cover. A small K holds the page only until that photo is ready, and the Worker has already preloaded it.</td>
<td width="50%" valign="top"><img src="docs/readme/tour-2-header.jpg" alt="The header as a floating bar over the Heat chart, and the phone menu sheet" /><br/><b>One header, two shapes.</b> On a desktop the bar folds into a floating pill as you read. On a phone it opens a sheet with the genres, this month's cover and the KAZI network.</td>
</tr>
<tr>
<td valign="top"><img src="docs/readme/tour-4-heat.jpg" alt="KAZI Heat with the New York map and the ranking" /><br/><b>KAZI Heat.</b> The ten hottest New York artists every Monday, on a custom SVG map linked to the ranking. Moves are measured against last week's frozen edition.</td>
<td valign="top"><img src="docs/readme/tour-5-trending.jpg" alt="Stream what's trending with album art and the albums or singles switch" /><br/><b>Stream what's trending.</b> Three lanes on Apple Music, Mainstream, Rising and Underground, with an albums or singles switch. The music token is signed at the edge.</td>
</tr>
<tr>
<td valign="top"><img src="docs/readme/tour-6-covers.jpg" alt="The digital cover archive stepping through issues" /><br/><b>The cover archive.</b> All 58 issues, stepped through with the arrows or the keyboard. Covers, credits and photo crops come from the CMS.</td>
<td valign="top"><img src="docs/readme/tour-7-story.jpg" alt="A story page on desktop and phone" /><br/><b>Stories.</b> A fast page for readers and a full page for search: the Worker writes the story's title, structured data and text into the HTML.</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/search.gif" alt="The search palette opens with Command K, the word heat is typed and the arrow keys move through the results" /><br/><sub><b>⌘K search.</b> It queries the CMS as you type, with a filter per section and full keyboard control.</sub></td>
<td width="50%" valign="top"><img src="docs/readme/covers.gif" alt="The cover archive steps back from issue 58 to 56 and forward again" /><br/><sub><b>The archive in motion.</b> Issue 58 back to 56 and forward again, each with its own cover, date and story.</sub></td>
</tr>
</table>

<br/>

## For sponsors and partners

| The audience | |
|:--|:--|
| Cover issues | **58** since August 2019 |
| Published stories | **694**, with new ones daily |
| Story views counted on the site | **22,505** since May 20, 2026 |
| Most-read story | **1,060** views (Wu-Tang Clan at the Lions' Thanksgiving halftime) |
| Readers on phones | about **70%** |
| Recurring formats | KAZI Heat every Monday, Certified every month, digital covers |

<sub>Views are the site's own count of story opens, with known bots filtered out, not an ad network's estimate.</sub>

<table>
<tr>
<td width="50%" valign="top">

**Where a partner appears**

- A **"presented by" slot on KAZI Heat**, built into the chart's top bar.
- **Display slots** on the homepage, in the tag feeds and beside articles: a leaderboard, an in-feed card and an article rail, designed to match the magazine.
- **Placements on the digital covers page.**
- A **framed partner module** on the homepage, last used for a co-branded series.

The slots are built to the design system and stay switched off behind one flag until a partner signs, so readers never see an empty box.

</td>
<td width="50%" valign="top">

**What is never for sale**

- The order of KAZI Heat. No label, sponsor or partner has a say in the ranking.
- The Apple Music lanes. Sponsors stay on the site's own slots, away from Apple's content.
- Coverage. Submissions are free, and the rules are public in the [Code of Ethics](https://kazimagazine.com/code-of-ethics).

**Contact.** For partnerships, the media kit and current numbers, reach the magazine through [kazimagazine.com](https://kazimagazine.com). Artists pitch through the free [submissions portal](https://kazimagazine.com/submissions).

</td>
</tr>
</table>

<img src="docs/readme/trending.gif" width="100%" alt="The trending lanes switch from Mainstream to Rising to Underground and the albums or singles switch flips, on desktop and phone" />

<sub>Stream what's trending, recorded on desktop and phone: the lanes switch from Mainstream to Rising to Underground, then to singles.</sub>

<br/>

## From the CMS to the edge

Editors never wait on a deploy. Content changes reach readers through the CMS and the edge cache; code changes go through pull requests.

```mermaid
flowchart LR
  editor["Editor in<br/>Sanity Studio"] -->|"publish"| sanity[("Sanity<br/>content lake")]
  sanity -->|"webhook, bearer secret"| revalidate["Worker<br/>POST /api/revalidate"]
  revalidate -->|"generation + 1"| kv[("KV<br/>content generation")]
  reader["Reader or crawler"] --> worker["Worker<br/>workers/site.ts"]
  worker -->|"cache key carries<br/>the generation"| cache[("Edge cache<br/>5 min lookups, 1 h sitemaps")]
  cache -.->|"miss"| sanity
  worker --> html["HTML with meta,<br/>JSON-LD and crawler text"]
```

- **One cache generation.** Every edge cache key (Sanity lookups, sitemaps, RSS) carries a number in KV. A publish bumps it once, so the whole site moves to new content without a purge list.
- **Editions are frozen.** A weekly chart or monthly roundup is a new document each time, never an overwrite, so `/news/heat/2026-11-23` reads the same forever and week-over-week moves are real.
- **Crops follow the editor.** Share images and story heroes crop around the hotspot the editor sets in the Studio.
- **Outages stay quiet.** If Sanity times out, the Worker serves the generic page with a 200 instead of failing it, and a missing story is a real 404 with `noindex`.

[Full CMS and edge flow →](docs/case-study/02-architecture.md)

<br/>

## Architecture

A single-page React app, served as static assets by a Cloudflare Worker that also answers every HTML request, the APIs and the feeds. There is no app server and no database of our own: content lives in Sanity, counters in a Durable Object.

```mermaid
flowchart LR
  subgraph browser["Browser"]
    app["React 19 SPA<br/>lazy page chunks"]
  end
  subgraph edge["Cloudflare"]
    worker["Worker<br/>routing, meta, crawler text,<br/>sitemaps, RSS, APIs"]
    assets[("Static assets<br/>hashed, immutable")]
    views[("ViewCounterDO<br/>SQLite")]
    limiter[("Rate limiter DO")]
    kv[("KV<br/>generation, caps")]
  end
  sanity[("Sanity CMS")]
  resend["Resend<br/>staff email"]
  music["Apple Music API"]
  app -->|"GROQ, CDN"| sanity
  app --> worker
  worker --> assets
  worker --> sanity
  worker --> views
  worker --> limiter
  worker --> kv
  worker -->|"submissions"| resend
  worker -->|"signed token"| music
```

- **One route list.** The app and the Worker read the same list of pages, so a page added to one side can never be a 404 for Google or a soft 404 in Search Console.
- **Pages load on demand.** Every page is a lazy chunk, and the build reports zero ineffective dynamic imports.
- **The Worker is typed and tested.** It typechecks strictly with the app, and its pure parts (SEO, sitemaps, submissions, rate limits, view counts) have unit tests.

[Full architecture →](docs/case-study/02-architecture.md)

<br/>

## Security and reliability

A public site that takes submissions, signs music tokens and counts views needs written rules. These are the ones in place, each with a test or a live check.

| Threat | What stops it |
|:--|:--|
| Spam or abuse of the submissions form | Same-origin only, a 32 KB body cap, strict field validation, every value escaped in the staff email, 3 a minute and 5 a day per IP, 150 a day site-wide |
| Scraping or draining the music token | A signed token that lives 12 hours and is locked to the site's origin, with a shared Durable Object rate limiter keyed on the client IP and a dashboard rule as a backstop |
| Script injection from an embed or CDN | A Content Security Policy in report-only mode first, with violations logged at the edge before it is enforced |
| Clickjacking, downgrade and sniffing | HSTS, `nosniff`, a referrer policy and frame rules on every response |
| A forged revalidation call | The webhook needs a bearer secret, and the endpoint answers 404 until the secret is set |
| Search engines indexing junk | Unknown paths and missing stories answer 404 with `noindex`, removed pages answer 410 Gone, and old WordPress URLs 301 in one hop |

**Real bugs found and fixed:**

- **Submissions failing with error 1101.** The page-view counter was writing to KV on every view and spent the free plan's 1,000 daily writes, which then broke submissions. Views moved to a Durable Object with SQLite, and the KV caps now fail open. [ADR 0005](docs/decisions/0005-view-counts-in-a-durable-object.md)
- **Soft 404s in Search Console.** When the crawler's renderer could not reach the CMS, the app showed "Article not found" on real stories. The Worker now sends a plain-text copy of each story inside the page, and only a real missing story says not found.
- **Missing `creditText` warnings.** License metadata went out on photos without a credit. Now an uncredited photo gets no rights fields at all, and a credit is never invented.
- **Phone LCP rated poor.** The hero photo waited for the app. The Worker now preloads the exact photo the page opens on, using the same widths and `sizes` as the app, which took the homepage to 0.7 s.

[Full security and reliability notes →](docs/case-study/04-security.md)

<br/>

## How it was built

**122 merged pull requests** from July 31 to December 9, 2026, 105 of them since October 27, on top of 757 commits since April. Every pull request runs lint, 592 unit tests, a strict typecheck with the production build, and Playwright smoke tests in CI.

I set the product direction, the design rules and the review bar, and reviewed and merged every change. Much of the implementation was done with **AI coding agents** working the way a team works with a lead:

- **One rules file.** `CLAUDE.md` and `AGENTS.md` hold the stack, the routing rules, the Worker rules and the gotchas, so they don't depend on anyone's memory.
- **One doc per subsystem.** 49 docs in `docs/`, updated in the same pull request as the change.
- **Small pull requests with one goal each,** a branch lane per kind of work and a localhost preview before review.
- **Merging is releasing.** Every push to `main` builds and deploys the app and the Worker, so agents open pull requests and only a person merges.
- **Hard rules as tests.** Copy rules, route lists, partner rules and platform wording are unit tests that fail loudly.

<table>
<tr>
<td width="50%" valign="top">

**Stack**

React 19 · TypeScript (strict) · Vite 8 · Tailwind CSS v4 · Sanity v5 with GROQ and Portable Text · Cloudflare Workers, Durable Objects, KV and static assets · Resend · Apple MusicKit JS · three.js for one 3D section · Vitest and Playwright. **Nine runtime dependencies.**

</td>
<td width="50%" valign="top">

**Design system**

A dark-only site on `#121212` with one red accent. Two typefaces, General Sans and Crimson Text. Sizes only from one type scale with an 11 px floor. Tokens live in one CSS file. Motion is transform-only and pauses off screen and under reduced motion. [Design system →](docs/case-study/05-design-system.md)

</td>
</tr>
</table>

<details>
<summary><b>Build log, month by month</b></summary>

<br/>

| Month | Shipped |
|:--|:--|
| April to June | The React rebuild of the magazine, homepage sections, digital cover pages, the submissions portal with its staff email, code splitting and per-page meta |
| July | Vitest unit tests, ESLint at zero errors, Playwright smoke tests, CI on every push |
| September | The code-splitting cleanup to zero ineffective dynamic imports, new homepage sections, the network menu |
| October | The Heat chart, Certified, the Alternative lane, the Code of Ethics with a public list of unauthorized sellers |
| Early November | Edition archives, crawler-readable hubs, structured data and crawl fixes, a full site audit, security headers, the command-bar header, Apple Music lanes with a shared rate limiter |
| Late November | Phone LCP down to 0.7 s, Gaming as a category, social embeds, view counts in a Durable Object, fail-open submissions |
| December | Fifteen story desks in the CMS, seasonal editions, the design archive, the recorded reel |

</details>

<br/>

<br/>

## Key decisions

| | Decision | Why, in one line |
|:--|:--|:--|
| [0001](docs/decisions/0001-spa-with-one-route-list.md) | An SPA with one shared route list | The app and the Worker can't disagree about what is a page |
| [0002](docs/decisions/0002-shape-html-at-the-edge.md) | Shape the HTML at the edge, not with an SSR framework | Crawlers get real pages while readers keep a fast SPA |
| [0003](docs/decisions/0003-one-cache-generation.md) | One cache generation for all content | A publish moves the whole site without a purge list |
| [0004](docs/decisions/0004-editions-are-never-overwritten.md) | Editions are never overwritten | Archives stay true and week-over-week moves are real |
| [0005](docs/decisions/0005-view-counts-in-a-durable-object.md) | View counts in a Durable Object | KV's daily write cap took down submissions once |
| [0006](docs/decisions/0006-csp-report-only-first.md) | CSP in report-only mode first | Learn what would break before blocking anything |
| [0007](docs/decisions/0007-merging-is-releasing.md) | Merging is releasing, and only a person merges | Green checks don't mean a change is right |
| [0008](docs/decisions/0008-ship-only-finished-work.md) | Ship only finished work, archive instead of delete | Readers never see a placeholder, and nothing is lost |
| [0009](docs/decisions/0009-showcase-recorded-from-the-live-site.md) | The showcase is recorded from the live site | What a visitor sees in the demo is exactly what readers get |

<br/>

## Status

Live at [kazimagazine.com](https://kazimagazine.com) and updated daily. **Shipped:** genre and tag hubs, the Alternative lane, Gaming, KAZI Heat and Certified with frozen editions, the digital cover archive, the submissions portal, Apple Music lanes, server-shaped SEO for every route, sponsor slots ready to switch on, and the recorded reel.

**Next:** public hub pages for the newer story desks in the CMS (Global, R&amp;B, EDM, Country, Food &amp; Nightlife), enforcing the CSP once its logs are quiet, and author pages.

<br/>

## Go deeper

| | |
|:--|:--|
| [**The platform**](docs/case-study/00-the-platform.md) | Desks, hubs, editions and how one set of parts carries every beat |
| [**Product tour**](docs/case-study/01-product-tour.md) | Every surface, what it does and why |
| [**Architecture**](docs/case-study/02-architecture.md) | The SPA, the Worker, the CMS, caching, routing and the life of a request |
| [**Editorial and sponsors**](docs/case-study/03-editorial-and-sponsors.md) | Formats, editions, the ethics rules and where partners appear |
| [**Security and reliability**](docs/case-study/04-security.md) | Threats, what stops each one, and the incidents that shaped them |
| [**Design system**](docs/case-study/05-design-system.md) | Tokens, type, motion and the rules |
| [**Engineering**](docs/case-study/06-engineering.md) | Quality gates, testing, docs and how the work is run |
| [**SEO and performance**](docs/case-study/07-seo-and-performance.md) | Crawler text, structured data, sitemaps, phone LCP |
| [**Decision records**](docs/decisions/README.md) | Nine decisions, with the options weighed |

<br/>

<div align="center">

**Built by [shahzada-shah](https://github.com/shahzada-shah)**

<!-- Add your links here, for example:
[Portfolio](https://example.com) · [LinkedIn](https://www.linkedin.com/in/your-handle) · [Email](mailto:you@example.com)
-->

<sub>KAZI and the KAZI mark are the author's. Every screenshot and recording shows published pages of kazimagazine.com.</sub>

</div>
