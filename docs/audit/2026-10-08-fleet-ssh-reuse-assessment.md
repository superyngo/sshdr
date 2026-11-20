# Fleet SSH-layer reuse assessment
Status: Resolved (2026-10-08)

Moved on 2026-11-20 from §4 of
[`../reference/server-client-remote.md`](../reference/server-client-remote.md), where it was
written on 2026-10-07 and last revised on 2026-10-08 (`950dfabe`, ADR 0004); the text below is
unchanged. Section references (§3, §3.2) point into that reference file. **Fleet** was deferred
by [ADR 0006](../adr/0006-tui-desktop-as-separate-client.md); the open question is BACKLOG
Watching B9.

## 對 sshdr Fleet 的意涵

依 [ADR 0004](../adr/0004-fleet-registered-machines-with-connect-time-tiers.md)，**Host** 一律經 `machine add` 登錄，連線時判定 **Tier**。**Server Tier** 主機適用 §3 的全部機制；**Fleet Operation** 在所有 Tier 都只走一套 SSH 實作，可以重用下表的 SSH 層：

| 可重用 | 位置 |
|---|---|
| Managed SSH config、ControlMaster 共用、keepalive | `remote/attach.rs::write_managed_ssh_config`、`apply_managed_ssh_options`；`platform::shared_ssh_control_path` |
| SSH 子程序執行、逾時、錯誤分類（auth、host key） | `remote/attach.rs::RemoteSsh`、`wait_with_output_timeout`；`remote.rs::is_remote_auth_error`、`is_remote_host_key_error` |
| 遠端 OS/arch 偵測 | `remote/attach.rs::detect_remote_platform` |
| Profile catalog 的原子寫入、label/id 解析 | `client/endpoint/catalog.rs`、`cli/target.rs::resolve_machine` |

只適用於已安裝 herdr 的機器（不能用在 Host）：`remote-client-bridge`、`remote-api-bridge`、server 生命週期與 handoff、endpoint 握手、pane surface、`server.ssh_agent.register`。

Fleet 的執行邏輯放在哪裡仍是開放決策，記錄在 [`../plan/BACKLOG.md`](../plan/BACKLOG.md) B9。
