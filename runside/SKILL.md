---
name: runside
description: Help developers set up, pair, configure capability locks, and troubleshoot local or remote macOS, Linux, and Windows machines with Runside without SSH.
---

# Runside Setup & Troubleshooting Skill

Use this skill when a user wants to run, pair, configure, or troubleshoot **Runside** (`runside-daemon` / `runside` CLI, Runside Desktop, Runside Mobile, or Cloud Web).

## Core Principles

1. **Local-First & Zero-Account by Default:** Direct Local IPC, LAN/Tailscale pairing, and anonymous end-to-end encrypted relay channels never require a Runside Cloud account.
2. **Never Arbitrary Remote Shell:** Runside executes only typed, allowlisted `SafeAction` variants (`tail_logs`, `stop_process`, `restart_server`, `clean_cache`, `open_preview`) signed by a paired Ed25519 key. Never suggest exposing a raw shell or disabling signature verification.
3. **Host-Side Safety Locks:** Every daemon starts with `read_only: true`, `allow_actions: false`, and `allow_preview_tunnels: false` in `daemon-config.json`. Changing capabilities, creating pairing sessions, and revoking devices are accepted **strictly over Local IPC** and never over remote peer connections.

---

## Step 1: Start & Inspect the Local Daemon

On laptops and workstations, Runside Desktop launches the bundled `runside-daemon` sidecar automatically. On headless Linux/macOS/Windows dev boxes, use the `runside` CLI:

```bash
# Start the daemon (default subcommand)
runside serve

# Start in strict local/LAN-only mode (never connects to the cloud relay)
runside serve --direct-only

# Inspect local machine identity, capability flags, CPU/memory, and discovered dev servers
runside status
```

### Default Data Directories & Local IPC Paths

`runside-daemon` keeps its identity seed, `daemon-config.json`, `client-identity.json`, and server logs in user-private storage (`0700` dir / `0600` files on Unix; Windows named pipes reject remote SMB clients):

| Platform | Default Data Directory | Default Local IPC Endpoint |
| :--- | :--- | :--- |
| **macOS** | `$HOME/Library/Application Support/Runside` | `$HOME/Library/Application Support/Runside/runside.sock` |
| **Linux** | `$XDG_STATE_HOME/runside` (or `$HOME/.local/state/runside`) | `$XDG_RUNTIME_DIR/runside/runside.sock` (fallback in data dir) |
| **Windows** | `%LOCALAPPDATA%\Runside` | `\\.\pipe\runside-ipc-<16-hex-hash>` |

### Supported Environment Overrides

- `RUNSIDE_DATA_DIR` — Override the config, identity, and logs directory.
- `RUNSIDE_IPC_PATH` — Override the Local IPC socket or Windows Named Pipe path.
- `RUNSIDE_PEER_PORT` — Override the Direct LAN/VPN WebSocket port (defaults to `45821`, falling back to an ephemeral port if unavailable).
- `RUNSIDE_RELAY_URL` — Override the E2EE relay base URL (defaults to `wss://api.runside.dev/relay/v1`).
- `RUNSIDE_SCAN_ROOTS` — Colon-separated (semicolon-separated on Windows) custom roots for developer disk cache scans.
- `RUST_LOG` — Control daemon log verbosity (defaults to `info`).

---

## Step 2: Zero-Account Device Pairing

Generate a short-lived QR pairing session (`runside://pair?v=1&p=...`) from Runside Desktop (**Pair Device**) or the CLI:

```bash
# Default pairing (300s TTL, LAN/VPN direct + anonymous E2EE relay fallback)
runside pair

# Custom TTL (60..=900 seconds) or LAN/Tailscale-only without relay hints
runside pair --ttl-secs 180 --direct-only

# Join a host from another machine via CLI
runside pair --join "runside://pair?v=1&p=<base64url-payload>"
```

---

## Step 3: Capability Locks & Safe Actions

Remote peers are governed by `CapabilityPolicy` in `daemon-config.json` (editable only via Local IPC / Runside Desktop):

- `read_only: true` (default) — Blocks all mutating actions and localhost previews for remote peers; `tail_logs` remains available.
- `allow_actions: true` (with `read_only: false`) — Allows signed `stop_process`, `restart_server`, and allowlisted `clean_cache` (which supports `dry_run: true` and accepts only opaque scan `target_id` values).
- `allow_preview_tunnels: true` (with `read_only: false`) — Allows time-limited (`60..=3600s`) loopback-only `open_preview` HTTP proxy sessions bound to the requesting peer's public key.

---

## Step 4: Troubleshooting Checklist

- **Cannot reach host from phone/remote machine:** Check `runside status` to confirm the daemon is running. On restrictive firewalls, verify outbound WebSocket access to `wss://api.runside.dev/relay/v1` (unless paired with `--direct-only`, which requires direct LAN or Tailscale reachability on the peer port).
- **`capability_denied` on remote action:** Confirm `read_only` is `false` and the matching capability (`allow_actions` or `allow_preview_tunnels`) is enabled locally on the host machine.
- **Admin commands over the network:** Pairing creation, device revocation, and capability changes are accepted strictly over Local IPC on the host machine (via Runside Desktop or local CLI), never over remote peer connections.
- **Socket permission errors on Unix:** Ensure the data directory is owned by the current user with `0700` permissions and `runside.sock` is `0600`.
- **More docs:** See [runside.dev/docs/](https://runside.dev/docs/).
