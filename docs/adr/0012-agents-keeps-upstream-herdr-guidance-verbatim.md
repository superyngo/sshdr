# 0012 — `AGENTS.md` keeps Upstream herdr's guidance verbatim below the sshdr index

Date: 2026-12-10

## Context

repo-guides `docs.instruction-index` (MUST) says the agent instruction file is an index: entry,
`Guide:`/`Profile:`, every MUST conduct rule pinned, "follow the profile conduct", then repo rules
one line each, with facts living in `docs/reference/`. That reads as the whole file.

`AGENTS.md` is an Upstream-owned root file: its `# herdr` part (about 330 lines of project
guidance — scope, testing, commit style, code conventions, the External contributor guardrail) is
written and changed by herdr, and every Upstream sync brings a new copy. sshdr's own part is a
short section at the top ([ADR 0002](0002-docs-layout-coexists-with-upstream.md) decision 2).
The owner approved on 2026-12-10 that the `# herdr` part stays byte-identical so Upstream merges
stay clean (wensdev `docs/plan/2026-12-10-migrate-repo-docs-repos.md`, T24).

## Decision

Deviate from `docs.instruction-index`:

1. The part of `AGENTS.md` above `# herdr` — the header, the pinned MUST rules, and
   `## This repo` — follows `docs.instruction-index` (template v6 @ 4.0.0, dev profile).
2. The `# herdr` part stays as Upstream writes it, byte-identical, and is never rewritten into
   the index or moved to `docs/reference/`. Its facts and conventions stay where Upstream keeps
   them.
3. The sshdr part takes precedence over the `# herdr` part wherever they conflict (for example
   `.local/prd/`, or the workflows the sshdr owner does not follow); `## This repo` names each
   such override.

## Alternatives rejected

- **Rewrite the herdr guidance as index lines**: every Upstream sync conflicts in a file
  Upstream owns, and the rewritten lines would drift from herdr's text.
- **Move the herdr guidance to `docs/reference/`**: same sync conflicts, and the text would no
  longer be Upstream's.
