# 0001. An SPA with one shared route list

## Context

The magazine is a React single-page app with its own small route matcher. Pages were once listed twice, in the app and in the Worker, and a page added to one side only became a 404 for Google or a soft 404 in Search Console.

## Decision

Keep the SPA and a hand-written matcher, and keep the list of pages in one module that both the app and the Worker import.

## Options weighed

- A routing library: more weight, and the Worker still needs its own list.
- A meta-framework with file routes: a rewrite of a shipped site for a problem one shared list solves.

## Consequences

Adding a page means one line in the list plus the page branch. A unit test checks the list. Unknown paths are a real 404 on both sides.

## Where it lives

`src/lib/siteRoutes.ts`, `App.tsx`, `workers/seo.ts`
