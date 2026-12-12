# 0006. CSP in report-only mode first

## Context

The site embeds YouTube, Spotify, Instagram, X, TikTok and Apple Music. An enforced policy written by hand would break an embed somewhere.

## Decision

Ship the Content Security Policy as report-only. Browsers post would-be violations to `/api/csp-report`, which logs them at the edge. Enforce once the logs are quiet.

## Options weighed

- Enforce at once: real breakage for readers.
- No CSP: no visibility at all.

## Consequences

Every new embed or CDN means adding a host to one file. Enforcing is a one-word change to the header name.

## Where it lives

`workers/csp.ts`
