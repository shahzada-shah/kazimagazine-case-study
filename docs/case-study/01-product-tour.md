# Product tour

Every reader-facing surface, what it does and why it is built that way.

## The header

A command bar. On desktop it is a full bar that becomes a floating pill when you scroll, with a search palette on `Ctrl K` / `⌘K` and a network menu for the wider KAZI family. On phones the menu and search open as a sheet under a header that never moves, which fixed a flicker caused by the body scroll lock. A ticker runs above it with copy that changes with the month.

## The homepage

One ordered list of sections in code. Moving an entry reorders the page, a flag hides it and a site switch keeps its code out of the bundle. Retired sections are archived with restore steps instead of deleted. Today the page opens on the digital cover hero (cover stories on the left, the current cover on the right), then the Heat chart, the Apple Music lanes, Certified, a call for submissions and a standards banner.

## KAZI Heat

A weekly Top 10 of New York hip-hop artists, placed on a map of the boroughs. Each edition is its own document, so the move column (up, down, new) compares against last week's frozen edition. Desktop rows light up the map on hover and pin a card with the reason the artist made the list; phones filter by borough with a short crossfade.

## Certified

A monthly board of RIAA plaques. Editors fill one document a month in the Studio, and every month stays readable in its archive.

## Stream what's trending

Three lanes (Underground, Rising, Mainstream) of twelve covers each, from Apple Music. Playback only goes through MusicKit JS with a short-lived token signed by the Worker. Covers are never altered and the official badge is used as supplied.

## Stories

A story opens on its hero photo with the credit under it, then the body in Crimson Text with embeds for YouTube, Spotify, Instagram, X and TikTok behind click-to-load facades with fixed heights, so nothing jumps. Tags link to their hubs.

## Digital covers

Long-form cover stories with their own layouts, and an archive you can spin: the covers sit on a 3D ring that defers its cards until the section is reached.

## Submissions

A free portal for artists. The page says plainly that KAZI never charges for coverage. The form validates every field, the Worker rate-limits it and the staff email escapes every value.

## Code of Ethics

How the magazine works: no paid placements, a public list of businesses selling fake KAZI placements (facts only), the removal policy and the independence statement.

## The showcase

[The reel](../readme/kazi-reel.mp4) is a one-minute recording of this tour, recorded on the live site on a desktop and a phone side by side. See [ADR 0009](../decisions/0009-showcase-recorded-from-the-live-site.md).
