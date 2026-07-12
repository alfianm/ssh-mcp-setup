# ssh-mcp-setup

Portable installer for **SSH MCP** (`@uarlouski/ssh-mcp-server`) on **Cursor** and **Codex**.

One config, two apps — no more copy-pasting `mcp.json` / `config.toml` by hand.

## Why

`@uarlouski/ssh-mcp-server` only supports **SSH private keys** (`privateKeyPath`).  
Password-only servers crash the MCP process. This tool keeps a clean key-based config and wires Cursor + Codex to it.

## Quick start

```bash
# from this repo
./bin/ssh-mcp-setup install          # Cursor + Codex
./bin/ssh-mcp-setup add \
  --name vps-prod \
  --host 203.0.113.10 \
  --user root \
  --key ~/.ssh/id_ed25519
./bin/ssh-mcp-setup doctor
```

Then reload MCP in Cursor (Settings → MCP) and/or restart Codex.

### Optional: put CLI on PATH

```bash
mkdir -p ~/.local/bin
ln -sf "$(pwd)/bin/ssh-mcp-setup" ~/.local/bin/ssh-mcp-setup
```

## Commands

| Command | What it does |
|---|---|
| `init` | Create `~/.config/ssh-mcp/config.json` from template |
| `install [--all\|--cursor\|--codex]` | Register MCP (default: both apps) |
| `add --name --host --user --key [--port]` | Add/update a server |
| `list` | Show configured servers |
| `doctor` | Validate config, keys, MCP boot |
| `path` | Print config / Cursor / Codex paths |
| `import-legacy [PATH]` | Import old `~/.config/ssh-mcp-config.cursor.json` |

## Where files live

| File | Purpose |
|---|---|
| `~/.config/ssh-mcp/config.json` | Shared SSH servers config |
| `~/.cursor/mcp.json` | Cursor MCP entry (`mcpServers.vps`) |
| `~/.codex/config.toml` | Codex MCP entry (`[mcp_servers.vps]`) |

Override with env vars if needed:

- `SSH_MCP_CONFIG_PATH`
- `CURSOR_MCP_PATH`
- `CODEX_CONFIG_PATH`
- `SSH_MCP_SERVER_NAME` (default `vps`)

## Config shape

```json
{
  "allowedCommands": ["ls", "cat", "grep", "docker", "systemctl", "tail", "df", "nginx", "uptime", "hostname"],
  "servers": {
    "vps-prod": {
      "host": "203.0.113.10",
      "username": "root",
      "privateKeyPath": "~/.ssh/id_ed25519"
    }
  }
}
```

Optional: `"port": 2272`

## Migrating this machine

If you already use the Cursor-only config from earlier:

```bash
./bin/ssh-mcp-setup import-legacy ~/.config/ssh-mcp-config.cursor.json
./bin/ssh-mcp-setup install
./bin/ssh-mcp-setup doctor
```

## Requirements

- `bash`, `python3`, `npx` (Node.js)
- SSH private key files that exist on disk
- Public key installed on the remote (`authorized_keys`)

## Security notes

- Do **not** commit real hosts/keys/passwords into this repo
- Prefer dedicated deploy keys per server
- Keep `~/.config/ssh-mcp/config.json` private (`chmod 600` recommended)
