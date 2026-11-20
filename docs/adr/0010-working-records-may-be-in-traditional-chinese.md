# 0010 — Working records and reference may be written in Traditional Chinese

Date: 2026-11-20

## Context

repo-docs 4 asks for every document under `docs/` to be written in English, and says a repo that
chooses another doc language records it in an ADR; repo-docs 15 requires an ADR for any deviation
from the repo-docs rules. Most of sshdr's working records are written in Traditional Chinese — the
plans and audits from 2026-10-24 and 2026-10-25, both 2026-10-07 drafts
(`spec/2026-10-07-tui-component-kit.md`, `audit/2026-10-07-tui-components.md`) — and so is
`reference/server-client-remote.md`. The owner reads and writes Traditional Chinese, and the shipped
records are frozen (repo-docs 8), so their language cannot be changed after the fact. On
2026-11-19 the owner decided to keep the Chinese documents and record that choice rather than
translate them.

## Decision

Deviate from repo-docs 4 (recorded under repo-docs 15):

1. Working records in `docs/spec/`, `docs/plan/`, `docs/debug/`, and `docs/audit/`, and files in
   `docs/reference/`, may be written in Traditional Chinese. Existing Chinese files stay as written.
2. These stay in English: `docs/reference/glossary.md`, root `CONTEXT.md`, and the folder
   `README.md` indexes (`docs/{reference,adr,spec,plan,debug,audit}/README.md`).
3. Chinese text uses glossary terms in their English form (for example **Server**, **Machine**,
   **Terminal Window**), so every term stays greppable across languages.
4. The `Status:` line and its values stay in English in every record.

## Alternatives rejected

- **Translate every Chinese document to English**: frozen records may not be rewritten
  (repo-docs 8), and translating the living ones costs effort without serving the owner, who is
  the main reader.
- **Keep English companions beside the Chinese files**: two copies of the same content drift apart.
