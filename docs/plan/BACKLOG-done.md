# Backlog — Done archive

Older Done rows moved verbatim from [BACKLOG.md](BACKLOG.md) (`docs.backlog-archive`), order kept.

| ID | Finding | Closed by |
|---|---|---|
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
