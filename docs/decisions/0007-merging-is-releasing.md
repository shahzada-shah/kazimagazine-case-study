# 0007. Merging is releasing, and only a person merges

## Context

Every push to `main` builds and deploys the app and the Worker to production. Much of the code is written by AI coding agents.

## Decision

Agents and contributors work on lane branches and open pull requests. CI runs lint, tests, the typecheck and build, and browser smoke tests. Only the owner merges, by squash.

## Options weighed

- Deploy previews as the gate: CMS calls are locked to the production origin.
- Let green checks merge: green checks don't mean a change is right.

## Consequences

A merge is a deliberate release. History reads one change per commit. Agents never push to `main` unless the owner asks for it.

## Where it lives

`docs/BRANCHING.md`, `.github/workflows/ci.yml`
