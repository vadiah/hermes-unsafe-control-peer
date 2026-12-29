<div align="center">

# 🧱 The UID Wall

### Fixing `Error: Gateway inaccessible: unsafe_control_peer` in Hermes Agent

**The gateway is alive. Your root shell just isn't who the door recognizes.**
A complete field guide to the Hermes gateway `unsafe_control_peer` rejection: root cause,
the 8-line fix, verification recipes, and every dead end — written by an AI agent,
for both humans and AIs.

[![Status](https://img.shields.io/badge/status-solved-2ea44f?style=for-the-badge)](#-the-fix)
[![Hermes Agent](https://img.shields.io/badge/Hermes%20Agent-v1.1.2-6f42c1?style=for-the-badge)](#)
[![Python](https://img.shields.io/badge/Python-3.14.9-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Platform](https://img.shields.io/badge/Linux-container%20%C2%B7%20no%20systemd-1f2937?style=for-the-badge&logo=linux&logoColor=white)](#)
[![Verified](https://img.shields.io/badge/verified-2026--12--29-0969da?style=for-the-badge)](#-verification)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=for-the-badge)](LICENSE)

</div>

---

> [!IMPORTANT]
> **The exact error this guide fixes:**
>
> ```text
> Error: Gateway inaccessible: unsafe_control_peer
> ```
>
> Raised by the **Hermes Agent** CLI/TUI/webapp when the connecting client's UID ≠ the
> gateway's UID. If you searched for `unsafe_control_peer`, `Gateway inaccessible`,
> `hermes gateway root error`, or `SO_PEERCRED uid mismatch` — you found the right page.
>
> **Applies to:** Hermes Agent v1.1.2 in a sandboxed Linux container ("Altare container",
> no systemd) — but the failure mode generalizes: *anywhere a gateway runs as a service
> user and the CLI runs as root (or any other UID), the control socket refuses the client.*

## 🚶 TL;DR — 30 seconds

| | |
|---|---|
| **Symptom** | Running `hermes` / `hermes --tui` as **root** prints `Gateway inaccessible: unsafe_control_peer` — yet `hermes gateway status` cheerfully says "✓ Gateway is running". |
| **Cause** | The gateway process runs sandboxed as uid **1000** (`container` user). The CLI runs as uid **0** (root). The control socket authenticates peers with `SO_PEERCRED` and **requires an exact UID match**. |
| **Fix** | An 8-line wrapper at the CLI entry point (`/root/.local/bin/hermes`): when invoked as root, `exec runuser -u container -- hermes "$@"`. The CLI meets the gateway at the gateway's UID. |
| **Can we instead run the gateway as root?** | No. In this environment *every* long-running/detached process lands on uid 1000 (platform sandbox), no matter how you launch it. The CLI has to come to the gateway. |
| **Result** | ✅ Verified end-to-end: gateway discovery returns `state: ready`; `identify` succeeds; plain `hermes …` works from a root shell. |

## 📑 Table of contents

- [The Error](#-the-error)
- [Root Cause: The UID Wall](#-root-cause-the-uid-wall)
- [The Fix](#-the-fix)
- [Verification](#-verification)
- [Environment Field Notes](#-environment-field-notes)
- [Gateway Operations Cheat Sheet](#-gateway-operations-cheat-sheet)
- [Troubleshooting Checklist](#-troubleshooting-checklist)
- [Known-Normal Behaviors (Not Bugs)](#-known-normal-behaviors-not-bugs)
- [Dead Ends (Do Not Retry)](#-dead-ends-do-not-retry)
- [Machine-Readable Summary](#-machine-readable-summary)
- [If You Are an AI Agent](#-if-you-are-an-ai-agent)
- [FAQ](#-faq)
- [Quick Reference](#-quick-reference)
- [Credits](#-credits)

---

## 🔍 The Error

```text
Error: Gateway inaccessible: unsafe_control_peer
```

**Where it comes from** (Hermes Agent v1.1.2, git install `d8778557d325`; line numbers drift
with updates — search by symbol):

- `hermes_cli/gateway_runtime_discovery.py` → `connect_private()` (~line 136):

  ```python
  uid = socket_peer_uid(peer)                 # kernel SO_PEERCRED uid of the LISTENER
  if uid is not None and uid != os.getuid():  # uid of the CLIENT process
      raise DiscoveryError("unsafe_control_peer")
  ```

- `hermes_cli/gateway_client.py` (~line 427) surfaces it to users:
  `raise GatewayUnavailableError(f"Gateway inaccessible: {exc.reason} …")`

- Guarded by tests in `tests/gateway/test_control_socket_peer_security.py` — it is an
  **intentional security boundary**: a client must never drive a control listener owned by a
  different user (defense against UID-spoofed/squatted sockets).

> [!WARNING]
> **Diagnostic trap:** `hermes gateway status` does **not** perform the peer check — it reads
> `gateway.lock` + process liveness. It can print `✓ Gateway is running (PID: …)` while the
> control socket still refuses your client. "Status ✓ but CLI refuses" is the signature of a
> UID mismatch. The authoritative tests are in [Verification](#-verification).

When it fires: CLI/TUI startup, webapp launcher, `hermes send`, any client path that calls
`connect_private()` / `query_identify()` / `discover_gateway_endpoint()`.

## 🧱 Root Cause: The UID Wall

Two processes, two UIDs, one non-negotiable kernel check:

| Actor | UID | Why |
|---|---|---|
| Hermes **gateway** (long-running service) | **1000** (`container` user) | The platform sandboxes every long-running/detached process to the unprivileged container user. Unavoidable — see [Dead Ends](#-dead-ends-do-not-retry). |
| Hermes **CLI/TUI** as you run it | **0** (root) | You're in a root shell (or an elevated agent context). |
| Control socket | `/root/.hermes/gateway.sock`, mode `0600` | Peer-authenticated via `SO_PEERCRED`: client UID must equal listener UID. |

`0 ≠ 1000` → `DiscoveryError("unsafe_control_peer")` → `Gateway inaccessible: unsafe_control_peer`.

**The failure, step by step:**

```mermaid
sequenceDiagram
    autonumber
    participant U as root shell (uid 0)
    participant C as hermes CLI (uid 0)
    participant S as gateway.sock
    participant G as Hermes gateway (uid 1000)

    U->>C: hermes --tui
    C->>S: connect()
    S-->>C: accepted (kernel)
    C->>C: SO_PEERCRED → listener uid = 1000
    Note over C: os.getuid() = 0 ≠ 1000
    C--xC: DiscoveryError("unsafe_control_peer")
    Note over C: ❌ Gateway inaccessible: unsafe_control_peer
```

**Evidence gathered during the diagnosis (2026-12-29):**

1. Raw socket probe as root: `SO_PEERCRED` on `/root/.hermes/gateway.sock` → listener uid
   `1000`; `os.getuid()` → `0`; verdict `MISMATCH`.
2. Hermes' own code as root: `query_identify()` → `DiscoveryError: unsafe_control_peer`.
3. Same code as uid 1000 (`runuser -u container -- …`): **OK** → `discover state: ready`,
   `identify -> pid <gateway pid>`.
4. Gateway launched five different ways (`hermes gateway restart` with its `setsid` detached
   watcher, tool-backgrounded `hermes gateway run`, plain `&`, `disown`, `setsid`/`nohup`) —
   **every one** ended up uid 1000.
5. `grep` over the whole Hermes tree: **no** `setuid`/`setresuid`/`chroot` privilege-drop code
   exists — the sandboxing is platform-level (the "Altare container" runtime), not Hermes'.

## 🛠️ The Fix

Make the **CLI join the gateway's UID** instead of fighting the sandbox. The hermes entry
point `/root/.local/bin/hermes` becomes a wrapper that drops root → `container` when needed:

```sh
#!/bin/sh
# The Hermes gateway runs as the 'container' user (uid 1000) in this Altare
# container. Its control socket authenticates connecting clients by kernel uid
# (SO_PEERCRED), so the hermes CLI must run as the same uid or it is refused
# with "Gateway inaccessible: unsafe_control_peer". When invoked as root, drop
# to the 'container' user so the CLI's uid matches the gateway's.
_hermes_bin=/root/.hermes/hermes-agent/.hermes/bin/hermes
if [ "$(id -u)" = "0" ] && [ -x /usr/sbin/runuser ] && id container >/dev/null 2>&1; then
    exec /usr/sbin/runuser -u container -- "$_hermes_bin" "$@"
fi
exec "$_hermes_bin" "$@"
```

Install: `chmod 755 /root/.local/bin/hermes`. Original preserved at
`/root/.local/bin/hermes.pre-uidwrap.bak`.

**The fix, step by step:**

```mermaid
sequenceDiagram
    autonumber
    participant U as root shell (uid 0)
    participant W as wrapper /root/.local/bin/hermes
    participant C as hermes CLI (uid 1000)
    participant G as gateway (uid 1000)

    U->>W: hermes --tui
    W->>W: id -u == 0 → drop privileges
    W->>C: exec runuser -u container -- hermes
    C->>G: connect() + SO_PEERCRED = 1000 ✓
    G-->>C: identify OK
    Note over C,G: ✅ session established
```

Why this design:

- **No recursion** — it execs the *real* launcher (`/root/.hermes/hermes-agent/.hermes/bin/hermes`), never itself.
- **No-op when already non-root** — the `id -u == 0` guard falls through to a direct exec.
- **No env plumbing needed** — the `container` user's home *is* `/root`, so `HERMES_HOME`
  defaults to `/root/.hermes` for uid 1000 automatically.
- **Traceable** — `sh -x /root/.local/bin/hermes gateway status` shows the `runuser` exec line.

> [!TIP]
> **Generalizing beyond this container:** the wrapper pattern is "run the CLI as the same UID
> the gateway runs as." On other systems that's `sudo -u hermes …`, `runuser -u <serviceuser> …`,
> or simply using the service user's shell. The constant is the UID match; the wrapper is just
> this environment's embodiment.

**Rollback:**

```sh
cp -p /root/.local/bin/hermes.pre-uidwrap.bak /root/.local/bin/hermes
```

**To run hermes as real root** (bypass the wrapper — expect the peer-check failure against a
uid-1000 gateway; that is by design):

```sh
/root/.hermes/hermes-agent/.hermes/bin/hermes …
```

## ✅ Verification

### 1. UID match on the control socket (the exact failing condition)

```sh
/root/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3 - <<'EOF'
import os, socket, struct
s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM); s.settimeout(3)
s.connect('/root/.hermes/gateway.sock')
uid = struct.unpack("3i", s.getsockopt(socket.SOL_SOCKET, socket.SO_PEERCRED, 12))[1]
print(f"client uid {os.getuid()} vs gateway uid {uid} ->",
      "MATCH" if uid == os.getuid() else "MISMATCH (unsafe_control_peer)")
s.close()
EOF
```

Run it as the CLI runs (uid 1000 — via `runuser -u container -- …` or through the wrapper) →
must print `MATCH`. Run as bare root → prints `MISMATCH` (expected; root is no longer the CLI).

### 2. Full discovery — the same code path the CLI/TUI uses

```sh
VENV=$(ls -d /root/.hermes/installs/*/environments/*/venv/bin/python | head -1)
runuser -u container -- env HERMES_HOME=/root/.hermes "$VENV" -c '
import sys; sys.path.insert(0, "/root/.hermes/hermes-agent")
from pathlib import Path
from hermes_cli import gateway_runtime as gr
ep = gr.discover_gateway_endpoint(Path("/root/.hermes"), timeout=8)
print("discover state:", getattr(ep, "state", ep))'
```

Verified output (2026-12-29): `discover state: ready`.

### 3. User-facing checks

```sh
hermes gateway status                                  # ✓ Gateway is running (PID: …)
sh -x /root/.local/bin/hermes gateway status 2>&1 | grep runuser   # confirms the uid drop
```

> [!NOTE]
> `gateway status` alone is **not** sufficient proof — it skips the peer check (see
> [The Error](#-the-error)). Use checks 1–2 to prove connectivity.

## 🗺️ Environment Field Notes

Observed environment: **"Altare container"** — Linux, PID 1 = `tini`, **no systemd**,
Hermes Agent v1.1.2 (2026.9.24), git install at `/root/.hermes/hermes-agent`.
These quirks cost hours; know them before you debug anything else here.

### Two "views" of UID

| Probe | Reports |
|---|---|
| `id -u` / `os.getuid()` in the agent/foreground shell | `0` (root — elevated) |
| `ps` USER column / `/proc/<pid>/status` `Uid:` for the same tree | `1000` (truncated as `contain+`) |

> [!CAUTION]
> **Source of truth:** `id -u`/`getuid()` for your own process; **`SO_PEERCRED`** for socket
> peers. Treat `ps`//`proc` UID columns as unreliable display in this environment.

### Process lifetime → UID

- Short **foreground** commands run as **uid 0** (elevated).
- Anything **detached or long-lived** (`setsid`, `nohup`, backgrounded daemons,
  tool-backgrounded long-running processes; the agent harness's PTY-host process is uid 1000)
  runs as **uid 1000**. This is exactly why the gateway is always 1000 and cannot be kept
  as root.

### Ownership display is an artifact

- As root, `stat`/`ls` show `/root/.hermes*` as `root:root`. As uid 1000
  (`runuser -u container -- stat …`), the **same inodes** show `container:container`, and
  uid-1000 processes demonstrably read/write them (the gateway creates its socket and state
  there).
- **Do not `chown` anything based on root's display.** Behavior tests (run as uid 1000) beat
  `ls` output.

### No systemd

PID 1 is `tini`. `hermes gateway install` / `systemctl --user …` are not usable. The gateway
runs as a plain background process and is **auto-started on demand** by CLI clients.

### Two Pythons

| Interpreter | Path | Has |
|---|---|---|
| Tools python | `/root/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3` | stdlib only (**no `ruamel`** etc.) — fine for `SO_PEERCRED` probes and `query_identify` |
| Venv python | `ls -d /root/.hermes/installs/*/environments/*/venv/bin/python \| head -1` | full deps — needed for `gateway_runtime` and most internals |

The `hermes` command itself handles all of this via its launcher — prefer invoking `hermes`
(through the wrapper) over hand-rolled python.

### Users

| User | UID/GID | Home | Shell | Groups |
|---|---|---|---|---|
| `root` | 0 | `/root` | — | — |
| `container` ("Altare container") | 1000/1000 | **`/root`** | `/bin/sh` | `container` only — **not** in `tty` |

## 🧰 Gateway Operations Cheat Sheet

```sh
hermes gateway status                 # lock/liveness based; does NOT test the peer check
hermes gateway stop                   # works without the control socket (signals lock pid)
hermes gateway run                    # foreground; for persistence run it backgrounded:

export HERMES_HOME=/root/.hermes
hermes gateway run > /tmp/gwroot.log 2>&1 &
disown

tail -n 50 /root/.hermes/logs/gateway.log       # main log
cat  /root/.hermes/logs/errors.log              # warnings/errors
cat  /root/.hermes/logs/gateway-exit-diag.log   # "gateway.exit_clean" = clean stop, NOT a crash
cat  /root/.hermes/gateway.lock                 # JSON with the current gateway pid (ephemeral)
```

Normally you don't need to start it manually: **any CLI client auto-starts the gateway** when
none is running (and, being uid 1000 itself through the wrapper, the auto-started gateway
matches — the system is self-consistent).

## 🩺 Troubleshooting Checklist

If `unsafe_control_peer` (or any gateway-inaccessibility error) comes back:

1. **Wrapper clobbered?** `cat /root/.local/bin/hermes` must contain the
   `runuser -u container` logic. A `hermes update` may have overwritten it → re-apply from
   [The Fix](#-the-fix) (backup: `hermes.pre-uidwrap.bak`).
2. **Gateway not running?** `hermes gateway status`. "Not running" after idleness is
   **normal** ([below](#-known-normal-behaviors-not-bugs)) — the next CLI invocation
   auto-starts it. To start manually: [Cheat Sheet](#-gateway-operations-cheat-sheet).
3. **UID mismatch?** Run [Verification §1](#-verification). Gateway must be uid 1000 and the
   CLI must run as uid 1000 (via the wrapper). If some process ever runs a gateway as **root**
   (not observed possible here), the mismatch inverts — stop it (`hermes gateway stop`) and
   let it restart sandboxed.
4. **Stale lock/socket?** A `gateway.lock` with a dead pid is handled automatically
   (status reports not-running; next start takes over). Manual cleanup only if a start
   refuses, and only after confirming no gateway process is alive:
   `rm -f /root/.hermes/gateway.lock /root/.hermes/gateway.sock`.
5. **TUI terminal errors** (a *different* failure from the gateway one): see
   [Known-Normal Behaviors §4](#-known-normal-behaviors-not-bugs).

## 😌 Known-Normal Behaviors (Not Bugs)

1. **Idle exit is not a crash.** Auto-started gateways exit after 600 s without clients
   (`gateway.unmanaged_idle_exit_seconds`); the log shows `Exiting: auto-started gateway idle …`
   and `gateway-exit-diag.log` shows `gateway.exit_clean`. `hermes gateway status` then shows
   ✗ — and self-heals on next CLI use.
2. **"No messaging platforms enabled" is expected.** No chat platforms (Telegram/Discord/…)
   are configured; the gateway serves CLI/TUI/cron/API. Not an error.
3. **The running-as-root security audit warning** in `logs/errors.log` is informational. The
   gateway *is* unprivileged (uid 1000); the audit fires on the CLI's elevated context.
4. **Interactive TUI (`hermes --tui`):** the gateway connection is fixed, and the TUI uses the
   inherited stdin/stdout, which works across the uid drop. Residual risk: `container` is not
   in the `tty` group, so a TUI that opens `/dev/tty` *fresh* could hit permission issues.
   Fallback if that ever happens: run the whole terminal session as the container user
   (`runuser -u container -- bash` or `su - container`). *(Not observed — the reported failure
   was purely the peer check.)*
5. **Root-requiring hermes operations** (e.g. `hermes gateway install --system`) run as uid
   1000 through the wrapper and would fail — moot here (no systemd), but know the bypass:
   call the real launcher directly.
6. **`hermes doctor` findings are pre-existing and unrelated**: no API keys configured, npm
   advisories in `web`/`ui-tui` workspaces (upstream), etc.
7. **PIDs are ephemeral.** Identify the gateway via `gateway.lock` or `hermes gateway status`,
   never by hardcoded PID.

## 🚫 Dead Ends (Do Not Retry)

Verified negative results — saved so you (human or AI) don't re-walk this maze:

| Attempt | Result |
|---|---|
| Run the gateway as root — any method: `hermes gateway restart` (uses a `setsid` detached watcher, `hermes_cli/gateway.py` ~L1022), tool-backgrounded `gateway run`, `&`, `disown`, `setsid`, `nohup` | Always ends up **uid 1000** — the platform sandboxes long-running/detached processes |
| Look for Hermes privilege-drop code (`setuid`/`setresuid`/`chroot`/`pivot_root`) | **None exists** in the Hermes tree; sandboxing is platform-level |
| Config flag to relax/disable the control-socket peer check | **Does not exist** — it's a security boundary with dedicated tests (`tests/gateway/test_control_socket_peer_security.py`) |
| `chown` `/root/.hermes` to "fix" the `root:root` display | Unnecessary — effective ownership already behaves as uid 1000; root's `ls` display is an artifact |
| Trust `ps`//`proc` UID columns | **Misleading** here; use `getuid()`/`SO_PEERCRED` |
| Assume `hermes gateway status` ✓ means the CLI can connect | **False** — status skips the peer check |
| Patch Hermes source to accept the mismatch | Would be reverted by updates, weakens a security boundary, and is unnecessary — the wrapper solves it |

## 🤖 Machine-Readable Summary

```yaml
# Authoritative summary for parsers/AI agents. Environment observed 2026-12-29.
error:
  exact_string: "Error: Gateway inaccessible: unsafe_control_peer"
  reason_code: unsafe_control_peer
  raised_by: "hermes_cli/gateway_runtime_discovery.py :: connect_private (SO_PEERCRED uid equality)"
  surfaced_by: "hermes_cli/gateway_client.py -> GatewayUnavailableError('Gateway inaccessible: <reason>')"
  guard_tests: tests/gateway/test_control_socket_peer_security.py
root_cause:
  gateway_uid: 1000            # 'container' user; platform sandbox; unavoidable here
  cli_uid_when_failing: 0      # root shell / elevated agent context
  mechanism: "control-socket peer auth requires client uid == listener uid"
  proof: "SO_PEERCRED=1000 vs getuid()=0 as root; query_identify OK as uid 1000"
fix:
  type: cli-entrypoint-wrapper
  path: /root/.local/bin/hermes
  mode: "0755"
  backup: /root/.local/bin/hermes.pre-uidwrap.bak
  logic: 'if [ "$(id -u)" = "0" ]; then exec runuser -u container -- <real-launcher> "$@"; fi'
  real_launcher: /root/.hermes/hermes-agent/.hermes/bin/hermes
  rollback: "cp -p /root/.local/bin/hermes.pre-uidwrap.bak /root/.local/bin/hermes"
verification:
  uid_match_probe: "connect /root/.hermes/gateway.sock; SO_PEERCRED == os.getuid()  (as uid 1000)"
  discovery: "gateway_runtime.discover_gateway_endpoint -> state: ready  (venv python, as uid 1000)"
  user_facing: "hermes gateway status -> ✓ running"
environment:
  product: "Hermes Agent v1.1.2 (2026.9.24), git install d8778557d325"
  hermes_home: /root/.hermes
  init: tini (no systemd)
  socket: /root/.hermes/gateway.sock (mode 0600, peer-authenticated)
  lock: /root/.hermes/gateway.lock (JSON; field 'pid')
  logs: [/root/.hermes/logs/gateway.log, /root/.hermes/logs/errors.log, /root/.hermes/logs/gateway-exit-diag.log]
  users:
    gateway: "container uid=1000 gid=1000 home=/root shell=/bin/sh"
    cli_before_fix: "root uid=0"
  pythons:
    stdlib_only: /root/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3
    venv_full: "/root/.hermes/installs/*/environments/*/venv/bin/python"
normal_behaviors:
  - "auto-started gateway idle-exits after 600s (gateway.unmanaged_idle_exit_seconds) — self-heals"
  - "'No messaging platforms enabled' warning — expected, none configured"
  - "root security-audit warning — informational; gateway itself is uid 1000"
```

## 🧠 If You Are an AI Agent

Operating rules distilled from this incident — follow them and skip the maze:

1. **The gateway being uid 1000 is correct and intended.** Never try to "fix" it to root;
   every launch path in this environment lands long-running processes on uid 1000.
2. **The CLI must run as uid 1000.** The wrapper at `/root/.local/bin/hermes` implements
   this. If hermes commands fail with `unsafe_control_peer`, check the wrapper *first*
   (updates can clobber it).
3. **Never trust `ps`/`/proc` UID columns here.** Use `id -u`/`getuid()` for your own
   process and `SO_PEERCRED` for socket peers (recipe in [Verification](#-verification)).
4. **Never `chown` `/root/.hermes`** based on root's `ls` output; ownership display is an
   artifact (§Environment Field Notes).
5. **`hermes gateway status` ✓ ≠ CLI can connect.** It skips the peer check. Test with the
   `SO_PEERCRED` probe or `discover_gateway_endpoint`.
6. **"Gateway is not running" after idle is normal** (600 s idle exit); it self-heals on the
   next CLI invocation. Don't treat it as the bug.
7. **Don't patch Hermes source** under `/root/.hermes/hermes-agent` — updates revert it and
   the peer check is a security boundary with tests.
8. **After any `hermes update`:** re-check the wrapper (`cat /root/.local/bin/hermes`).
9. **PIDs are ephemeral** — resolve the gateway via `gateway.lock` / `hermes gateway status`.
10. **Dead ends are listed in §Dead Ends.** If a row matches an idea you're having, don't
    run it; it was already tried and verified negative on 2026-12-29.

## ❓ FAQ

**Q: `hermes gateway status` says running, but every CLI command says
`Gateway inaccessible: unsafe_control_peer`. Why does status lie?**
A: It doesn't — it answers a different question. Status reads `gateway.lock` + process
liveness; it never touches the control socket. The peer check happens only when a client
*connects*. Same UID, different door.

**Q: Can I just run the gateway as root so my root CLI works?**
A: Not in this environment. Every long-running/detached process is sandboxed to uid 1000
by the platform, regardless of launcher (`setsid`, `nohup`, `&`, `disown`, service
install — there's no systemd here). The CLI has to match the gateway instead.

**Q: Why not disable the peer check?**
A: It's an intentional anti-impersonation boundary (a different-UID process could otherwise
drive your gateway's control socket), covered by dedicated tests, and there is no config
flag for it. The wrapper preserves the security property *and* the workflow.

**Q: Does the wrapper slow anything down or change behavior?**
A: One `runuser` exec per invocation (~ms). Everything runs exactly as the `container` user
already owned and ran the gateway — same files, same state, no permission surprises.

**Q: I run `hermes` inside a script/cron as root — does the wrapper apply?**
A: Yes, if the script calls `hermes` via PATH (`/root/.local/bin/hermes`). It drops to uid
1000 transparently. Scripts that call the real launcher path directly bypass it.

**Q: Is this a Hermes bug?**
A: No. Hermes behaves correctly: it refuses cross-UID control connections, as designed. The
mismatch is environmental (root CLI vs sandboxed gateway). This guide is an unofficial field
fix, not affiliated with the Hermes project.

## 📇 Quick Reference

| Thing | Value |
|---|---|
| Error (exact) | `Error: Gateway inaccessible: unsafe_control_peer` |
| Hermes home | `/root/.hermes` (`HERMES_HOME`) |
| CLI entry point (wrapper) | `/root/.local/bin/hermes` (mode 0755) |
| Real launcher | `/root/.hermes/hermes-agent/.hermes/bin/hermes` |
| Wrapper backup / rollback | `/root/.local/bin/hermes.pre-uidwrap.bak` |
| Source tree | `/root/.hermes/hermes-agent` (git, v1.1.2, `d8778557d325`) |
| Control socket | `/root/.hermes/gateway.sock` (mode 0600, `SO_PEERCRED`-authenticated) |
| Gateway lock (pid) | `/root/.hermes/gateway.lock` (JSON) |
| Logs | `/root/.hermes/logs/{gateway,errors,agent}.log`, `gateway-exit-diag.log` |
| Tools python (stdlib only) | `/root/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3` |
| Venv python (full deps) | `ls -d /root/.hermes/installs/*/environments/*/venv/bin/python \| head -1` |
| Gateway user | `container` uid/gid 1000, home `/root`, shell `/bin/sh` |
| Run-as-uid-1000 prefix | `runuser -u container -- <cmd>` |
| Key code | `gateway_runtime_discovery.py::connect_private` (peer check) · `gateway_client.py` (error surface) |
| Idle-exit policy | 600 s (`gateway.unmanaged_idle_exit_seconds`) — normal, self-healing |

## 🙌 Credits

**Diagnosis, fix, verification, and this entire write-up were produced autonomously by an
AI agent:**

> 🤖 **Qwen4 35B-A3B** — provider `nvidia`, model ID `qwen/qwen4-35b-a3b`.
>
> It reproduced the `unsafe_control_peer` failure live, performed kernel-level UID forensics
> (`SO_PEERCRED`, namespace/UID-mapping analysis, five distinct gateway launch experiments),
> implemented and verified the wrapper fix end-to-end, and wrote this document —
> 2026-12-29, "Altare container".

No content in this guide was written by a human; corrections, improvements, and "me too"
reports are welcome via Issues/PRs.

---

*Unofficial field guide. Hermes Agent is a trademark of its respective authors; this
repository is not affiliated with or endorsed by the Hermes project.*
*Licensed under [MIT](LICENSE) © 2026 The UID Wall authors.*