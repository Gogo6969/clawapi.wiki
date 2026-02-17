# Settings & SSH

Open Settings via the **gear icon** in the toolbar.

## Local Mode (Default)

ClawAPI reads and writes OpenClaw's config files directly on your Mac:
- `~/.openclaw/openclaw.json` — Model configuration
- `~/.openclaw/agents/main/agent/auth-profiles.json` — API keys

This is the default and works for most users.

## Remote / SSH Mode

If OpenClaw runs on a remote server (VPS), ClawAPI can manage it over SSH.

### Setup

1. Switch to **Remote (SSH)** in Settings
2. Fill in:
   - **Host** — Your server's IP or hostname
   - **Port** — SSH port (default: 22)
   - **User** — SSH username
   - **Key Path** — Path to your SSH private key (e.g., `~/.ssh/id_ed25519`)
   - **Remote OpenClaw Path** — Where OpenClaw lives on the server (default: `~/.openclaw`)
3. Click **Test Connection** to verify

### How It Works

- Your API keys remain in the **local macOS Keychain** on your Mac
- They are synced to the remote server's `auth-profiles.json` via SSH on every change
- Model changes update the remote `openclaw.json` via SSH
- Gateway Reload sends SIGHUP to the remote gateway process via SSH
- JSON validation and `.bak` backups work the same way on the remote server

### Requirements

- SSH key-based authentication (no password prompts)
- The SSH key should have no passphrase, or be loaded via `ssh-add`
- The remote user needs read/write access to the OpenClaw directory

### Switching Back

You can switch between Local and Remote at any time in Settings. No restart needed, no data loss. Your local PolicyStore (provider list, audit logs) is always local regardless of mode.
