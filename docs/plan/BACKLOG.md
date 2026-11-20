# Backlog
Status: In progress

The one living record of open sshdr work. Rows move to **Done** with the commit that closed them
and are never deleted. Evidence is file + symbol, never a line number. `Verified` is the date the
row was last checked against the tree — not when it was opened.

## Open

| ID | Opened | Verified | Pri | Finding | Evidence | Effort | Acceptance |
|---|---|---|---|---|---|---|---|
| B3 | 2026-10-06 | 2026-11-20 | P2 | Decide the hard-fork point (criteria or milestone) at which Upstream sync stops and everything is renamed to sshdr in one pass (ADR 0005). Rename scope: every `herdr` and `HERDR_*` name under `src/` (measure with `rg -o -i herdr src \| wc -l` and `rg -o -N --no-filename 'HERDR_[A-Z0-9_]+' src \| sort -u \| wc -l`), `herdr.dev` update and remote-install URLs | `Cargo.toml`; `src/session.rs`; `src/update.rs`; `src/remote/attach.rs`; ADR 0005 | L | Hard-fork criteria recorded; rename plan in `docs/plan/` |
| B7 | 2026-10-06 | 2026-11-20 | P3 | Add an sshdr fork notice to root `README.md` | `README.md` | S | README states fork purpose and links `CONTEXT.md` |
| B8 | 2026-10-07 | 2026-10-24 | P1 | Rescoped by ADR 0006 (2026-10-24): design the **Desktop**'s own component set (hit map, menu, window/**Snap** geometry, list, dialog), lifted from `~/repos/wens-tui-lab` (`desk.rs`, `hitmap.rs`, `menu.rs`, `geom.rs`). The shell-overlay hook-point constraint (spec R10) no longer applies because the **Desktop** is a separate **Client** | `docs/spec/2026-10-07-tui-component-kit.md` (Draft); `docs/audit/2026-10-24-desktop-env-assessment.md`; ADR 0006 | M | Component spec for the **Desktop** approved |
| B16 | 2026-10-24 | 2026-10-24 | P1 | P3 local file manager (spec `2026-10-25-desk-files.md` F1–F4): multi-select, drag-and-drop, cut/copy/paste, **File Clipboard**, text clipboard, **File Associations**. Landed: F1 window replaces the **Machines Folder** `fdaaebb0`, F2 Grid `a707aafd`, F3a selection `837fe28a`, F3b clipboard, rename, new folder and trash `04fb6504`, F3c drag and drop `124ba9f8` | `selection.rs`; `platform::read_clipboard_text`; herdr-sidebar `actions.rs` (single editor command only) | L | Unit and pty-driven tests; depends on B14 |
| B17 | 2026-10-24 | 2026-10-24 | P1 | P4 remote file manager (spec `2026-10-25-desk-files.md` F5): SSH file layer over the managed OpenSSH config (a subset of sshi `cp`), copy between **Machines**, progress, conflicts, cancel; Windows hosts. Landed: F5a browse remote **Machines** `93c118a3`, F5b operations on remote **Machines** `38cf9e4d`, F5c copy between **Machines** `df0546b5`. Left: Windows hosts, a Replace/Skip conflict dialog | `src/remote/attach.rs` `RemoteSsh`, `write_managed_ssh_config`; `~/repos/sshi`; ADR 0004, 0006 | L | Verified against real remote **Machines**; depends on B16 |
| B18 | 2026-10-24 | 2026-10-24 | P2 | P5 **App** model: herdr plugin manifest plus **Desktop** fields (icon, **Start Menu** entry, **File Associations**, window placement) | `src/api/schema/plugins.rs`; `src/app/api/plugins/`; ADR 0006 | M | Sample **App** installs and launches from the **Start Menu**; depends on B14 |
| B19 | 2026-10-24 | 2026-10-24 | P3 | Touch layout for the **Desktop** (tap = press + release; no drag, right-click, or long-press) | `~/repos/wens-tui-lab/src/mobile.rs`; tui-components contract C12; ADR 0006 | L | Spec approved; after the first release |
| B31 | 2026-10-26 | 2026-10-26 | P3 | Evaluate resizable column widths in the **Files** list view (drag a header edge; saved with the view) | spec `2026-10-25-desk-files.md` Views; `src/cli/desk/files/` | M | Decision recorded; if accepted, dragging a header edge resizes the column and the width survives restart |

## Pending verification

Landed, but the check needs a platform or pipeline not available locally.

| ID | Item | Closed by | Verifies when | Fallback |
|---|---|---|---|---|
| V2 | `herdr desk` on Windows: the VT-input path (`src/platform/windows.rs` `enable_virtual_terminal_input`, called from `src/cli/desk/app.rs`) has never compiled or run (B13 skipped Windows) | `a6afd15f` | `just setup-windows-cross` (owner accepts the Microsoft SDK license), `just windows-lint`, then a run on ezpad | Open a row for the failure; `herdr desk` stays unsupported on Windows until it closes |

## Awaiting external

Blocked on a person or third party. **Not counted as open** — no amount of local work closes it.

None.

## Watching

Known, deliberately not scheduled — each with the reason it is not a defect *yet*, the **trigger**
that would promote it to Open, and the date it was last re-read.

| ID | Item | Evidence | Why not now | Trigger | Re-read |
|---|---|---|---|---|---|
| B1 | Spec **Fleet Operations** (check, run, exec, cp, sync, snapshots) as one SSH implementation for every **Tier** over the managed OpenSSH config and ControlMaster (ADR 0004). The `cp` subset moves to B17 | `~/repos/sshi` `src/commands/`, `ConcurrencyLimiter`; `src/remote/attach.rs` `write_managed_ssh_config`, `RemoteSsh`; ADR 0004 | **Fleet** deferred by ADR 0006 until it returns as an **App** | Owner schedules **Fleet** as an **App** (after B18) | 2026-11-20 |
| B2 | Spec **Remote Backup** derived from bkp (where archives live, pull vs. on-host tar, prune/restore over SSH) | `~/repos/bkp` `src/prune.rs`, `src/archive.rs` | **Remote Backup** deferred by ADR 0006 until it returns as an **App** | Owner schedules **Remote Backup** as an **App** (after B18) | 2026-11-20 |
| B5 | Reconcile dependencies after ADR 0004: `russh`/`russh-sftp`/`SessionPool` likely dropped (transport is managed OpenSSH); still check `unicode-width` 0.1 vs 0.2, `chrono` vs `time`, `rusqlite` | sshi and herdr `Cargo.toml` | No sshi code is ported yet, so nothing conflicts | First sshi module ported into sshdr (B1 or B2 work starts) | 2026-11-20 |
| B9 | Decide where **Fleet** dispatch and aggregation live: in the **Client**, in the local **Server** (survives detach, reachable from CLI), or the CLI only | `docs/audit/2026-10-08-fleet-ssh-reuse-assessment.md`; AGENTS.md runtime/client boundary guardrail; ADR 0004 | Only matters once **Fleet** is built (ADR 0006) | B1 promoted to Open | 2026-11-20 |
| B10 | Store **Fleet** data (**Groups**, shell type) in an sshdr-owned file keyed by profile id, not in `endpoints.json` | `src/client/endpoint/catalog.rs` `deny_unknown_fields`; ADR 0004 | No **Fleet** data exists yet (ADR 0006) | B1 promoted to Open | 2026-11-20 |

## Done

| ID | Finding | Closed by |
|---|---|---|
| B32 | Overflow scrolling in **Native Windows**: **Files** list scrolls on both axes (wheel, Shift+wheel, scrollbar click and drag), long menus scroll; Terminal Windows keep herdr's scrollback | `822b1b42` |
| B27 | **Native Windows** on the **Taskbar**: **Files** is one **App** with one **Task** (ADR 0009) | `c33213e3` |
| B4 | **Upstream** workflows disabled in the fork: Actions off in `superyngo/sshdr` settings, files unchanged | `bedba579` |
| B28 | Drag a divider between panes in a **Terminal Window** to change the split ratio | `8a0bbc34` |
| B29 | **Machines Folder** right-click menu offers New window on Local and connected **Server Tier** **Machines** | `ae00e418` |
| B30 | A left or right **Taskbar** collapses to 4 columns (`«`/`»`, `^\ b`, menu Collapse/Expand) like herdr's compact sidebar; saved in `desk.json` | `1ba1efbe` |
| B24 | Dropped the `▣ Machines` desktop icon; the **Machines Folder** opens from the **Start Menu** | `6b7f421a` |
| B25 | **Desktop** re-mapped to herdr's hierarchy (ADR 0008): **Task** = **Machine**, **Terminal Window** = workspace with a tab strip (`tab focus`, `+`, `×`, rename), `[×]` closes the workspace; plan `2026-10-25-b24-b25-desk-hierarchy.md` | `dced6625` |
| B26 | A tab's split panes show inside its window as the **Server** lays them out; click focuses a pane (`pane.focus`); dividers not draggable yet | `c51acb41` |
| B12 | herdr **Client** marks hosts where SSH works but no usable **Server** exists as `SshTier` (`○ ssh`, grey), retried only on demand; **Attention** keeps auth/host-key failures; plan `2026-10-25-b12-client-ssh-tier.md` | `aab43660` |
| B11 | `machine add --ssh-only` saves hosts without herdr setup to sshdr's `client/ssh-machines.json` (herdr clients never connect to them); a failed setup with working SSH suggests it; `list`/`rename`/`remove` and the **Machines Folder** include them, **Tier** still detected on connect; plan `2026-10-25-b23-b21-b11-desk-followups.md` | `22d9c0a3` |
| B21 | Movable **Taskbar**: drag its empty space to any screen edge or use its right-click menu; drag the thin line beside it (or Larger/Smaller) for 1–4 rows or 12–40 columns; saved as `taskbar` in `desk.json`; plan `2026-10-25-b23-b21-b11-desk-followups.md` | `2f342532` |
| B23 | **Desktop** follows `events.subscribe` (local socket, remote `ssh -W`) instead of the 1 s poll, pings a quiet **Machine** every 3 s, and saves `desk.json` 1 s after the layout settles; plan `2026-10-25-b23-b21-b11-desk-followups.md` | `71506500` |
| B15 | P1 **Machines Folder**: desktop icon and Start Menu entry, list of Local and saved **Machines** with **Tier** status; **Server Tier** Tasks and windows over SSH (≤8 streams per ControlMaster, 5 s poll timeout, windows kept and reattached across disconnects); **SSH Tier** opens `ssh`; **Attention** shows `! auth`; connected **Machines** reconnect on start. Plan `2026-10-25-b15-machines-folder.md`, reference `docs/reference/desk.md` | `bd93fccf` |
| B22 | Spike: remote **Terminal Windows** over SSH on omarchy (herdr 0.9.5): works; limits found (sshd `MaxSessions` 10, windows lost on disconnect, no poll timeout); results `docs/audit/2026-10-25-b22-remote-desk-spike.md`, code on `spike/b22-remote-desk` | `e19c6a1e` |
| B14 | P1 **Desktop** shell: **Tasks** from workspaces, **Terminal Windows** on tab root panes, **Taskbar**, **Start Menu**, **Minimize**, right-click rename, saved layout; plan `2026-10-25-b14-desk-shell.md`, reference `docs/reference/desk.md` | `a1087176` |
| B20 | **Desktop** hierarchy: **Task** = workspace, **Terminal Window** = tab (root pane), remote **Server Tier** tabs open as their own **Windows** over SSH (ADR 0007) | `f77c7059` |
| B13 | P0 spike: **Terminal Windows** over `terminal session control` streams; interaction, reattach, and 1 vs 15 window cost verified on macOS; Windows skipped (V2) | `c87a60d7` |
| V1 | Upstream sync `a124eed7` verified: `just check` on `main` passes except `windows-lint` (no SDK); maintenance tests need Python 3.11+ (`just --set python`) | `c87a60d7` |
| B6 | Machine/Host relation: every **Host** is a **Machine** (ADR 0003, superseded by ADR 0004) | `a9bf8008` |
