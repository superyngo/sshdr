# 0011 — `.gitignore` admits `docs/memo/` and `docs/note/`

Date: 2026-11-20

## Context

Upstream's `.gitignore` ignores `/docs/*`. [ADR 0002](0002-docs-layout-coexists-with-upstream.md)
decision 4 whitelists the seven standard folders under that rule. repo-docs 2 also allows
`docs/memo/` (repo-docs 22) and `docs/note/` (repo-docs 23); with the seven-folder whitelist, a file
written to either is silently ignored and never committed.

## Decision

Supersede ADR 0002 decision 4:

1. `.gitignore` whitelists the seven standard folders plus `docs/memo/` and `docs/note/` under its
   Upstream `/docs/*` rule.
2. `docs/tmp/*-scratch/` stays ignored; the rest of `docs/tmp/` (including `docs/tmp/archive/`)
   is not.

## Alternatives rejected

- **Drop Upstream's `/docs/*` rule**: diverges from Upstream's `.gitignore` and would expose
  whatever Upstream tooling writes under `docs/`.
- **Whitelist each folder only when it is first created**: the first file written there is
  ignored without warning, which is the failure this ADR prevents.
