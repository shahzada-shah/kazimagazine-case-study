# 0009. The showcase is recorded from the live site

## Context

Recruiters, hiring managers and sponsors should see the magazine working in a minute, without an account. The first version redrew the site as a scripted mock-up with invented artists. It played well, but it looked like a template, showed screens the live site doesn't have, and lost what makes KAZI recognisable: the cover photography, the Heat map and the album art.

## Decision

The showcase is a [one-minute reel](../readme/kazi-reel.mp4) of screen recordings of the published site: each feature on a desktop and on a phone, side by side. The README stills and GIFs are frames from the same recordings.

## Options weighed

- A scripted mock-up driven by the clock: deterministic, but not the real product, and it drifts from it.
- Embedding the live pages: needs the CMS and the network on every visit, and can't be paused or captured frame by frame.
- Recordings: exact, light (7.5 MB for the reel) and reproducible with a recording script kept in the private code. They go stale when the design changes, so they are re-recorded with it.

## Consequences

What a visitor sees is what readers get. When a recorded feature changes, its chapter is re-recorded in the same pull request.

## Where it lives

The reel and its frames are in `docs/readme/`. The recording script lives in the private code.
