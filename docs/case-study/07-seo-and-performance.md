# SEO and performance

## What a crawler gets

The site is an SPA, but no crawler has to run it. The Worker shapes every HTML response:

- a per-page title, description, canonical and Open Graph image (cropped around the editor's hotspot)
- JSON-LD: `NewsMediaOrganization` on the homepage, `NewsArticle` on stories with `ImageObject` photos (and `creditText` when there is a credit), `CollectionPage` and `BreadcrumbList` on hubs
- a plain-text copy of the page inside `#root`: the story with its tags as links, the homepage with the Heat chart, each hub with its list
- real status codes: 404 with `noindex` for unknown pages and missing stories, 410 for removed pages, 301 in one hop for old URLs

## Sitemaps and feeds

`/sitemap.xml` and `/news-sitemap.xml` are built in the Worker and cached at the edge for an hour. On December 12, 2026 the sitemap listed 757 URLs, 694 of them stories. `lastmod` uses editorial dates only, so a page view never makes a page look updated. Tag lists join the sitemap once they have a story.

## Phone speed

Search Console rated every phone URL poor on LCP in November. The cause was the hero photo: it waited for the app to boot. The fix:

1. The Worker adds a `preload` for the exact hero photo each story and the homepage open on, with the same widths, crop and `sizes` as the app, read from one shared file.
2. Phones skip the desktop intro and the desktop-only homepage photo.
3. The photo blurs in over 0.4 s, and the small loading mark shows only if the page is still loading after 0.6 s.

Measured live afterwards: phone LCP about 0.7 s on the homepage under normal conditions, about 1.0 s on a story. Time to first byte from the edge is about 80 ms.

## Caching

| What | Cached for |
|:--|:--|
| Hashed assets | a year, immutable |
| `/content` images | a day, with stale-while-revalidate |
| Sanity lookups for SEO | 5 minutes at the edge, keyed on the content generation |
| Sitemaps and RSS | an hour at the edge, keyed on the content generation |
