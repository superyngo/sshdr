# Architecture Decision Records

One file per decision that was expensive to reach and would be expensive to reverse. An ADR
records *why* and which alternatives were rejected; it is a historical record, never edited.
Current behavior lives in [`../reference/`](../reference/README.md).

| # | Decision | Status |
|---|---|---|
| [0001](0001-fork-branch-model.md) | `master` mirrors Upstream; `main` is the Mainline and default branch | Implemented (2026-10-06) |
| [0002](0002-docs-layout-coexists-with-upstream.md) | sshdr docs layout coexists with Upstream-owned docs and root files | Implemented (2026-10-06) |
| [0003](0003-fleet-hosts-are-machines.md) | Every Fleet Host is a herdr Machine; Fleet Operations run through herdr Servers | Superseded by 0004 |
| [0004](0004-fleet-registered-machines-with-connect-time-tiers.md) | Fleet Hosts are registered Machines; Tier (SSH or Server) detected on each connection; one SSH implementation of Fleet Operations | Implemented (2026-10-25) |
| [0005](0005-sync-now-hard-fork-later.md) | Keep syncing Upstream; rename to sshdr in one pass at a later hard-fork point | Implemented (2026-10-08) |
| [0006](0006-tui-desktop-as-separate-client.md) | sshdr becomes a TUI Desktop: a separate Client (`herdr desk`) whose Terminal Windows are local Server panes; Fleet and Remote Backup deferred | Implemented (2026-10-25) |
| [0007](0007-desktop-tasks-are-workspaces.md) | Desktop Tasks are workspaces, Terminal Windows are tabs, and remote Server Tier tabs open as their own Windows over SSH | Implemented (2026-10-25) |
| [0008](0008-desktop-windows-are-workspaces.md) | Desktop Tasks are Machines and Terminal Windows are workspaces with a tab strip; the shown tab follows `tab focus` | Implemented (2026-10-25) |
| [0009](0009-files-is-one-app-task.md) | Files is one App whose windows share one Task; view and sort are Client state in `desk.json` | Implemented (2026-10-26) |
| [0010](0010-working-records-may-be-in-traditional-chinese.md) | Working records and reference may be written in Traditional Chinese; glossary, `CONTEXT.md`, and folder indexes stay English | Implemented (2026-11-20) |
| [0011](0011-gitignore-admits-memo-and-note.md) | `.gitignore` also whitelists `docs/memo/` and `docs/note/` under Upstream's `/docs/*` rule | Implemented (2026-11-20) |
| [0012](0012-agents-keeps-upstream-herdr-guidance-verbatim.md) | `AGENTS.md` keeps Upstream herdr's guidance verbatim below the sshdr index, so Upstream merges stay clean | Implemented (2026-12-10) |

Partial supersessions: 0002 §2 superseded by 0012; 0002 §4 superseded by 0011; 0006 §2, §4 superseded by 0007; 0007 §1, §2, §4 superseded by 0008; 0008 §1 superseded by 0009.

Not built: 0004 §3 (one SSH implementation of Fleet Operations) and §5 (Fleet data file), deferred by 0006 (BACKLOG Watching B1, B10).
