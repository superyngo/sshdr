# Audits

Point-in-time sweeps for bugs, dead code, and inconsistency. Also assessment and verification runs. Every file here is a historical record: frozen once landed, dated by when it was written,
never rewritten. Current behavior lives in [`../reference/`](../reference/README.md).

## In progress

- [2026-10-07-tui-components.md](2026-10-07-tui-components.md) — `Draft` — TUI component inventory and modularization assessment; awaiting a decision (§7)

## Landed

| Date | Document | Status |
|---|---|---|
| 2026-10-25 | [2026-10-25-b22-remote-desk-spike.md](2026-10-25-b22-remote-desk-spike.md) — B22 remote Terminal Window spike results: feasible; `MaxSessions`, disconnects, and timeouts left to B15 | Resolved (2026-10-25) |
| 2026-10-24 | [2026-10-24-b13-desk-spike.md](2026-10-24-b13-desk-spike.md) — B13 Desktop spike results: macOS passed, Windows unverified (BACKLOG V2) | Resolved (2026-10-24) |
| 2026-10-24 | [2026-10-24-desktop-env-assessment.md](2026-10-24-desktop-env-assessment.md) — TUI Desktop conversion assessment; decided by [ADR 0006](../adr/0006-tui-desktop-as-separate-client.md) | Resolved (2026-10-24) |
| 2026-10-08 | [2026-10-08-fleet-ssh-reuse-assessment.md](2026-10-08-fleet-ssh-reuse-assessment.md) — Which herdr SSH-layer pieces **Fleet** can reuse; moved from `reference/server-client-remote.md` §4 on 2026-11-20 (BACKLOG B9) | Resolved (2026-10-08) |

The spike scripts the B13 and B22 audits cite are committed on unmerged branches kept on `origin`:
`spike/b13-desk` (`scripts/spike-b13/`) and `spike/b22-remote-desk` (`scripts/spike/`). Deleting
those branches would leave both audits without their scripts.
