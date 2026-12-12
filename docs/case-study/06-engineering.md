# Engineering

## Numbers

| | |
|:--|:--|
| Merged pull requests | 122, from July 31 to December 9, 2026 (105 since October 27) |
| Commits | 757 since April 12, 2026 |
| Own TypeScript | about 58,000 lines in `src/` and `workers/`, excluding static data files; 4,700 more in the Studio |
| Unit tests | 592 in 60 suites (Vitest) |
| Browser tests | Playwright smoke tests for the homepage shell, the 404 page and the submissions portal |
| Docs | 49 subsystem docs, plus decision records |
| Runtime dependencies | 9 |

## Quality gates

Every pull request runs, in CI:

1. `eslint .` with **zero errors** allowed. The experimental React Compiler rules are warnings, kept visible as a backlog.
2. `vitest run`, the unit suite.
3. `tsc -b && vite build`: a strict typecheck of the app *and* the Worker, then the production build. The build must report zero ineffective dynamic imports.
4. Playwright smoke tests against a production build.

CI does not gate the deploy (every push to `main` deploys), so the gates run locally before a pull request and nobody merges red.

## What gets tested

Pure logic is tested, and logic is kept pure so it can be: route lists, redirects, SEO copy, sitemap XML, JSON-LD, submission validation, rate limits, view-count filtering, edition dates, chart moves, tag spellings, embed URLs, image crops, the showcase timeline. Rules that must never break, like platform wording or a removed partner, are tests too.

## Working with coding agents

I set the direction, the design rules and the review bar, and reviewed and merged every change. Much of the implementation was done by AI coding agents, working like a team with a lead:

- **A rules file read first.** `CLAUDE.md` and `AGENTS.md` hold the stack, how to add a route, the Worker's rules, the KV write budget, the design tokens and the gotchas. Taste becomes a written rule ("sizes only from the scale", "never write KV per request").
- **A doc per subsystem**, updated in the same pull request.
- **Branch lanes** (`feature/`, `fix/`, `design/`, `docs/`, `chore/`, `content/`) and one goal per pull request, with a localhost preview and screenshots before review.
- **Dry runs before data changes.** CMS migrations run as a dry run with a diff and a backup, then one transaction on an explicit OK.
- **Only a person merges.** Merging is a production release ([ADR 0007](../decisions/0007-merging-is-releasing.md)).

## Stack

React 19 · TypeScript (strict) · Vite 8 · Tailwind CSS v4 · Sanity v5 (GROQ, Portable Text, image URLs) · Cloudflare Workers, Durable Objects, KV, static assets and Workers Builds · Resend · Apple MusicKit JS · three.js · lottie-web · Vitest · Playwright.
