# Security

## Keychain Storage

ClawAPI uses the macOS Keychain to store all API keys:

- Keys are encrypted at rest by macOS using hardware-backed encryption
- No API key is ever written to disk in plain text
- Keys are only synced to OpenClaw's `auth-profiles.json` when a provider is enabled
- Disabling or deleting a provider removes the key from OpenClaw's config
- The Keychain service identifier is `com.clawapi.shared`

## Touch ID

ClawAPI uses Touch ID to protect sensitive operations:

- **Adding a provider** — Touch ID required before saving an API key to the Keychain
- **Deleting a provider** — Touch ID required before removing the provider and its key
- **Admin key operations** — Touch ID required for saving or removing admin/billing keys

On Macs without Touch ID, the system prompts for your login password instead.

After a successful authentication, macOS caches the result for approximately 5 minutes. During this window, subsequent operations proceed without re-prompting.

## Code Signing & Notarization

- The app is signed with **Apple Developer ID**
- **Hardened runtime** is enabled
- The app is **notarized by Apple** — no Gatekeeper warnings
- Notarization is verified and stapled to every release

## Config Safety

ClawAPI protects against config corruption:

- **JSON validation** — Data is validated before writing to `openclaw.json` or `auth-profiles.json`. Invalid JSON is rejected and the old file is preserved.
- **Automatic backups** — A `.bak` copy is created before every write. If something goes wrong:
  ```bash
  cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json
  ```
- **Error visibility** — A red banner appears in the Providers tab when a write fails, so errors are never silent.

## Data Storage

| What | Where |
|------|-------|
| Provider configurations | `~/Library/Application Support/ClawAPI/policies.json` |
| Audit log | `~/Library/Application Support/ClawAPI/audit.json` |
| Pending requests | `~/Library/Application Support/ClawAPI/pending.json` |
| API keys | macOS Keychain (service: `com.clawapi.shared`) |
| OpenClaw model config | `~/.openclaw/openclaw.json` |
| OpenClaw auth profiles | `~/.openclaw/agents/main/agent/auth-profiles.json` |
| App preferences | macOS UserDefaults |

## No Proxy

ClawAPI does **not** proxy API requests. It only manages configuration files. OpenClaw talks directly to provider APIs using your keys — there is no intermediary.
