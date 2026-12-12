# Security and reliability

## Threats and what stops them

| Threat | What stops it | How it is checked |
|:--|:--|:--|
| Spam or abuse of the submissions form | Same-origin only (no wildcard CORS), a 32 KB body cap, strict field validation, http(s) links only, every value escaped in the staff email | Unit tests on the validator |
| Floods of submissions | 3 a minute per IP (platform rate limiter), 5 a day per IP and 150 a day site-wide (KV counters that fail open) | Unit tests, live burst test |
| Draining the Apple Music token or lanes | A 12-hour signed token locked to the site's origin; a shared Durable Object limiter keyed on the client IP (30 a minute for tokens, 60 for lanes) with 429 and `Retry-After`; a dashboard rule as a backstop | Live burst test: requests past the limit were blocked |
| Script injection through an embed or CDN | A report-only Content Security Policy; violations are posted to `/api/csp-report` and logged at the edge | Unit tests on the policy, logs reviewed before enforcing |
| Clickjacking, downgrade, MIME sniffing | HSTS, `nosniff`, Referrer-Policy and X-Frame-Options on every response | Checked on live responses |
| A forged revalidation call | Bearer secret; the endpoint answers 404 until the secret exists | Code review |
| Leaked secrets | Secrets live only in the Worker's encrypted settings; the browser bundle carries only the public CMS IDs | Review |
| Crawlers indexing junk | 404 with `noindex` for unknown paths and missing stories, 410 for removed pages, one-hop 301s for old URLs | Unit tests on the route list and redirects |

## Platform rules as tests

Some rules are not security in the usual sense but would hurt the magazine if broken, so they are tests too:

- Apple Music wording and playback rules (the official badge, playback only through MusicKit JS, no preview URLs, no possessives).
- The Code of Ethics page served to crawlers must match the page in the app word for word.
- Ended partnerships stay removed: their pages answer 410 and their marks are gone.

## Incidents that shaped the design

**Submissions failing with error 1101 (November 25).** The free plan allows 1,000 KV writes a day for the whole account. A page-view counter wrote to KV on every view, spent the quota, and the submissions cap then threw on its own write. The fix moved views to a Durable Object with SQLite and made the KV caps fail open, so a spent quota logs and lets the submission through. [ADR 0005](../decisions/0005-view-counts-in-a-durable-object.md)

**Soft 404s (November 10).** Search Console's renderer sometimes could not reach the CMS, and the app then showed "Article not found" on real stories. Crawlers now get a plain-text copy of each story in the HTML, and the app only says not found when the CMS answers that the story does not exist.

**Missing `creditText` (November 7).** Photo license metadata went out on uncredited photos, which Search Console flags. Now an uncredited photo carries no rights fields at all, and credited photos keep them all.

**Header flicker on phones (November 6).** Locking the body scroll pinned the page, so scroll position read as zero and the header undocked behind the menu. The menu and search now open as a sheet under a header that does not move.

**Phone LCP rated poor (November 12).** See [SEO and performance](07-seo-and-performance.md).
