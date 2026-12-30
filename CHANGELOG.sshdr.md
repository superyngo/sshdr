# sshdr Changelog

Changes made in sshdr on top of herdr. Upstream herdr changes are in `CHANGELOG.md`.

## [Unreleased]

### 2026-12-30

- docs: update to repo-guides 5.13.0 (instructions v10: the pins name the pace the owner may set, `conduct.pace`; no new MUST; new SHOULD `docs.working-preferences`, `conduct.pace`)

### 2026-12-29

- docs: update to repo-guides 5.11.0 (version stamps only; no new MUST, no template hunk applies; new SHOULD `conduct.route-work`)

### 2026-12-26

- docs: update to repo-guides 5.7.1 (version stamps only; `docs.rewrite-compare` and `docs.adapted-source` apply to later changes)
- docs: the entries of 2026-12-11 to 2026-12-25 move here from `CHANGELOG.md`, which is upstream's text again (ADR 0002)
- docs: update to repo-guides 5.6.1 (instructions v9): facts about the host or another repo are found through the host index

### 2026-12-25

- docs: re-pin to repo-guides 5.4.0 (instructions v8): the `conduct.approve-change` pin exempts the in-repo records `conduct.record-now` requires; no new MUST, no hunk skipped

### 2026-12-17

- docs: re-pin to repo-guides 5.2.0 (5.1.2 nest-only, 5.1.3 work-only, 5.2.0 new SHOULDs conduct.sync-on-touch/conduct.backup-ledger — none apply here, no new MUST, no template change)

### 2026-12-16

- docs: re-pin to repo-guides 5.1.1 (5.1.0 new SHOULDs docs.backlog-archive/docs.changelog-window/docs.summary-line; 5.1.1 a procedure wording fix): no new MUST, instructions stays v7; BACKLOG Done has 20 rows (>10, docs.backlog-archive due, not split); repo cuts releases so changelog-window n/a
- docs: `docs.backlog-archive` applied — BACKLOG Done kept its 10 most recent rows (ranked by each row's closing commit date); the other 10 moved verbatim, order kept, to [docs/plan/BACKLOG-done.md](docs/plan/BACKLOG-done.md); `docs/plan/README.md` now names it

### 2026-12-11

- docs: re-pin to repo-guides 5.0.0 (instructions v7; 5.0.0 changes only the work profile): CONTEXT gains `VCS: git`; changelog heading converted to `## [Unreleased]`. Skipped instructions v7 hunks: H1 (work MUST rules in the precedence line), H2/H3 (`VCS: none` readings)

### 2026-12-10

- docs: adopt repo-guides 4.0.0, replacing the frozen repo-docs: `Guide: repo-guides 4.0.0` in
  `CONTEXT.md`; the sshdr part of `AGENTS.md` becomes the v6 index (pinned MUST rules, `## This
  repo` with the fork rules and `Overrides:` lines for `docs.changelog` (ADR 0002) and
  `docs.language` (ADR 0010)); the `# herdr` part stays byte-identical (ADR 0012); `CLAUDE.md`
  is `@AGENTS.md`.
- docs: `Overrides: docs.tmp` keeps the `docs/tmp/` sweep at each Upstream sync (repo-guides 4.1.0 sets monthly for repos without releases).

### 2026-11-20

- docs: align with repo-docs rules (profile, status lines, indexes): `Profile: dev` in
  `CONTEXT.md`; every spec, plan, and audit carries an exact `Status:` on line 2 (`Shipped`,
  `Resolved`, `In progress`, `Draft`); folder indexes list those values with English summaries;
  ADR index uses `Implemented (date)` / `Superseded by NNNN` with partial supersessions in a note;
  ADR 0010 lets working records and reference be written in Traditional Chinese.
- docs: repo-docs wave B (backlog, agent file, scratch, reference): `BACKLOG.md` takes the
  living-backlog columns (Opened, Verified, Closed by, Fallback, Why not now, Trigger, Re-read),
  Done rows cite commit hashes, B3 cites the grep instead of stale counts, V2 points at
  `platform::enable_virtual_terminal_input`; `reference/server-client-remote.md` §4 (Fleet reuse
  assessment) moves to `audit/2026-10-08-fleet-ssh-reuse-assessment.md` and the file drops its
  `bbb69a07` pin (symbols re-verified); ADR 0011 and `.gitignore` admit `docs/memo/` and
  `docs/note/`; `AGENTS.md` overrides herdr's `.local/prd/` rule; `docs/tmp/` is swept at each
  Upstream sync; plan and audit indexes note dead scratch citations and the spike branches.

### 2026-10-27

- feat: desk files copy between machines (Files F5c): paste or drop across Machines copies through
  tar with progress in the status bar; Esc cancels and leaves nothing behind.
- feat: desk files operations on remote machines (Files F5b): paste, rename, new folder, trash
  (macOS and freedesktop), permanent delete, undo, Copy path, and dropping paths on a pane now
  work on a remote Machine as on Local.
- feat: desk files browse remote machines (Files F5a): double click a remote Machine to browse
  its folders over ssh; Open in terminal works there; Windows Machines report not supported.

### 2026-10-26

- feat: desk files drag and drop (Files F3c): drag the selection onto a folder or another
  Files window to move it (Ctrl at the drop copies), or onto a pane to type its quoted paths.
- feat: desk files clipboard, rename, new folder and trash (Files F3b): cut, copy, paste with
  ` (2)` names, rename, new folder, trash, Shift+Del permanent delete after a confirmation,
  Copy path over OSC 52, undo of moves and renames; operations run off the UI thread.
- feat: desk files multi-select (Files F3a): Shift+click range, Ctrl+click or Space toggle,
  `^A`, Esc, box select from empty list space; status bar shows the count and size.
- feat: desk files grid view (Files F2): View › List or Grid, saved with the view; arrow keys
  move across cells, the list scrolls by cell rows.
- feat: desk native windows scroll on both axes (B32): Files list scrollbars and sideways
  scrolling, scrolling menus; Terminal Windows unchanged.
- feat: desk files window replaces the machines folder (Files F1): ribbon, breadcrumbs, filter,
  sortable list, status bar, background listing with change polling, Open in terminal, one
  **Files** **Task**; view defaults and open windows saved in `desk.json`.
- docs: backlog files column widths and window scrolling (B31, B32).

### 2026-10-25

- docs: record the desk files design: spec `2026-10-25-desk-files.md` (ribbon, list and grid,
  sort, status bar, view state in `desk.json`, Terminal Window interplay), ADR 0009 (Files is one
  App with one Task; closes B27).
- docs: record disabled actions in the fork (B4): GitHub Actions turned off for
  `superyngo/sshdr`; workflow files unchanged; `gh` defaults to the fork.
- feat: desk drags pane dividers to resize splits (B28): `layout.set_split_ratio`, sent every
  33 ms and on release off the UI thread, on Local and remote **Machines**.
- feat: desk start menu drops new window (`Ctrl+\ n` stays).
- feat: desk machine menus are the same for server and ssh: Connect when not connected; Show
  windows, New window, Disconnect when connected, whichever tier; Open ssh window is gone;
  disconnecting an ssh machine closes its ssh windows after asking; ssh machines reconnect on start.
- feat: desk machines folder offers new window (B29) on Local and connected machines.
- feat: desk side taskbar collapses like the herdr sidebar (B30): `«`/`»`, `Ctrl+\ b`, or the
  taskbar menu; the state is saved.
- feat: desk drops the machines desktop icon (B24); the Machines Folder opens from Start.
- feat: desk windows are workspaces and tasks are machines (B25, ADR 0008): one Taskbar button
  per machine; each window is a workspace with a tab strip (click shows a tab for every client,
  `+` adds one, `×` closes one); `[×]` closes the workspace after asking when it has several tabs.
  Window positions saved by earlier builds are not reused.
- feat: desk shows split panes inside a tab (B26) as the server lays them out; clicking a pane
  focuses it.
- feat: client shows ssh tier machines without retrying (B12): hosts where SSH works but no
  usable herdr server exists show a grey `○ ssh` and reconnect only on a click, catalog reload,
  or restart; auth and host-key failures stay `! error`.
- feat: `machine add --ssh-only` saves a host without herdr setup (B11) in sshdr's
  `client/ssh-machines.json`; a failed setup with working SSH suggests it; `machine list`
  (`ssh_only`), `rename`, and `remove` include these machines.
- feat: desk lists ssh-only machines in the Machines Folder; their Tier is detected on connect.
- feat: desk Taskbar on any screen edge (B21): drag its empty space or use its right-click menu;
  resize it by dragging the thin line beside it (1–4 rows, 12–40 columns); saved in `desk.json`.
- feat: desk follows server events instead of polling (B23): one `events.subscribe` stream per
  Server, local over the API socket and remote over `ssh -W`; an idle desk starts no `herdr`
  processes, a quiet Machine is pinged every 3 s.
- feat: desk saves `desk.json` 1 s after the layout settles, so a killed desk keeps its layout.
- feat: desk Machines Folder (B15): `▣ Machines` icon and Start Menu entry list Local and saved
  Machines with their Tier; Server Tier Machines add their Tasks and windows over SSH, SSH Tier
  opens an `ssh` window, Attention shows `! auth`; connected Machines reconnect on start.
- feat: desk targets for local and remote Machines: per-Machine polling with a 5 s timeout
  (`! offline`), windows kept and reattached in place across stream loss, at most 8 streams per
  ControlMaster with the master started before its streams.
- docs: plan b15 machines folder (desktop icon, per-Machine Tier, remote Tasks, stream budget,
  windows kept across disconnects).
- docs: backlog adds the owner's Desktop suggestions: minimize into Taskbar groups, right-click
  rename menus, and New/Quit under the Start Menu (B14); hierarchy mapping decision (B20); movable,
  resizable Taskbar (B21).
- docs: ADR 0007 maps the Desktop onto herdr: Tasks are workspaces, Terminal Windows are tabs
  (root pane), and remote Server Tier tabs open as their own Windows over SSH (amends ADR 0006
  decisions 2 and 4); glossary adds Task and Minimize; backlog closes B20, updates B14 and B15,
  adds the B22 remote-stream spike.
- docs: plan B14 desk shell: Tasks from workspaces, Windows from tab root panes, Taskbar,
  Start Menu, Minimize, context-menu rename, and `desk.json` window state; adds optional
  `root_pane_id` to `TabInfo`; Windows stays in V2.
- feat: `herdr desk` client from the B13 spike lands on branch `b14-desk-shell`: overlapping
  terminal windows over `terminal session control` streams; Windows VT console input moves to
  `crate::platform::enable_virtual_terminal_input`.
- feat: desk Tasks and windows come from the server: every workspace is a Task on the Taskbar
  (label and window count, click raises its top window), every tab a window on its root pane
  (title notes extra panes); a 1 s poll follows tabs created, renamed, or closed elsewhere.
  `TabInfo` gains optional `root_pane_id` (API schema regenerated).
- feat: desk windows minimize (`[_]`, Ctrl+\ `z`) into their Task; a left click on a Task lists
  its windows (minimized ones marked) and restores the chosen one; right-click menus on window
  titles (rename, minimize, maximize, close) and Task buttons (rename, new window, minimize or
  restore all, close task with confirmation); renames write back with `tab rename` /
  `workspace rename`. Menu and dialog ported from wens-tui-lab.
- feat: desk Start Menu: a `⊞ Start` button at the left of the Taskbar opens New window, New
  task (`workspace create`), Tile all, and Quit desk; replaces the spike's New/Tile/Quit buttons.
- feat: desk saves window position, size, maximize, minimize, and stacking order to
  `desk.json` in the Session data directory on quit and restores them on the next start;
  windows without saved state open stacked on top.
- docs: record B14 desk shell results (per-step live checks, 1 vs 15 window cost against B13)
  in the plan; add `docs/reference/desk.md`; backlog moves B14 to Done and adds B23 (save on
  change, event-driven sync).
- docs: plan B22 remote desk spike (desk over SSH against omarchy in an isolated Session,
  shared ControlMaster, latency, stream cost, disconnect, Attention).
- docs: record B22 remote desk spike results: remote windows over SSH work against herdr 0.9.5
  (+13 ms typing latency, ~25 KiB/s per master); sshd `MaxSessions` 10 caps streams per
  ControlMaster, disconnects drop window geometry, polls need a timeout. Backlog closes B22 and
  carries the findings into B15.

### 2026-10-24

- docs: ADR 0006 turns sshdr into a TUI Desktop built as a separate Client (`herdr desk`) whose
  Terminal Windows are local Server panes; assessment in
  `docs/audit/2026-10-24-desktop-env-assessment.md`; glossary rewrites sshdr and adds Desktop terms;
  backlog defers Fleet and Remote Backup (B1, B2, B5, B9, B10), rescopes B8, adds B13-B19.
- docs: B13 desk spike plan (`docs/plan/2026-10-24-b13-desk-spike.md`).
- docs: B13 desk spike results (`docs/audit/2026-10-24-b13-desk-spike.md`): terminal windows over
  session streams work on macOS (code on branch `spike/b13-desk`); backlog closes B13 and V1, adds V2
  (Windows run), and carries spike findings into B14.

### 2026-10-08

- docs: ADR 0004 supersedes 0003: Fleet Hosts are registered Machines with a connect-time Tier
  (SSH or Server), one SSH implementation of Fleet Operations, on-demand connections; glossary adds
  Tier and rewrites Machine/Host/Fleet/Fleet Operation; backlog re-scopes B1/B3/B5/B8/B9, adds
  B10-B12.
- docs: ADR 0005 keeps syncing Upstream and defers the sshdr rename to a later hard-fork point;
  backlog B3 now tracks the hard-fork criteria.
- docs: backlog sequences B8 (TUI/component design) before B1 and B9.

### 2026-10-07

- docs: audit herdr TUI components and their modularity (`docs/audit/2026-10-07-tui-components.md`);
  backlog B8 tracks the resulting strategy decision.
- docs: reference for server/client responsibilities and remote connection paths
  (`docs/reference/server-client-remote.md`); glossary adds Bridge, Shell Snapshot, Pane Surface;
  backlog B9 tracks where Fleet runtime lives.
- merge: sync Upstream to `a124eed7` (pane key encoding routed through libghostty, #5017).
- docs: draft TUI Component Kit requirements (`docs/spec/2026-10-07-tui-component-kit.md`);
  glossary adds Component Kit; backlog records the every-Host-is-a-Machine decision (B6) and the
  unverified sync build (V1).
- docs: ADR 0003 makes every Fleet Host a herdr Machine; glossary Fleet/Host/Group/Fleet Operation
  rewritten; backlog B1/B5/B9 re-scoped, B6 done.

### 2026-10-06

- docs: bootstrap sshdr fork documentation layout (`CONTEXT.md`, glossary, ADRs 0001–0002,
  backlog, upstream sync procedure); `main` becomes the Mainline and `master` mirrors Upstream.
