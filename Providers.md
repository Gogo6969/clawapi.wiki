# Providers Tab

The Providers tab is the main screen. It shows all your connected providers as a list.

## Adding a Provider

Click the `+` button in the toolbar to open the Add Provider wizard:

1. **Pick a Service** — Search or scroll through 15+ providers. Select one, or choose "Custom" for unlisted providers.
2. **Enter Your Key** — Paste your API key. The placeholder text shows the expected format (e.g., `sk-...` for OpenAI). Toggle visibility with the eye icon.
3. **Authenticate** — Touch ID (or password on Macs without Touch ID) to authorize the Keychain save.
4. **Advanced Settings** (optional):
   - **Connection ID** — Custom scope name (usually auto-filled)
   - **Allowed Domains** — Restrict which domains can use this key
   - **Credential Type** — Bearer Token, Custom Header, Cookie, or Basic Auth
   - **Approval Mode** — Auto, Manual, or Pending
   - **Task Tags** — Tag this provider for specific tasks (research, coding, chat, etc.)
5. **Done** — A success screen confirms your key is stored. The provider is automatically enabled and synced.

## Provider Priority

The order of providers in the list determines priority:

- **#1** is the **primary** provider — its model becomes OpenClaw's default
- **#2, #3, etc.** become **fallbacks** — used if the primary is unavailable

To reorder, **drag and drop** a provider row to a new position.

## Enabling and Disabling

Each provider has an **ENABLED / DISABLED** button on the right:

- **Enabled** (green) — The provider is active, its key is synced to OpenClaw
- **Disabled** (red) — The provider is inactive, its key is removed from OpenClaw's config

Disabling a provider does **not** delete your API key from the Keychain — it just stops OpenClaw from using it.

## Approval Modes

Right-click a provider (or click the `...` menu) to set its approval mode:

- **Auto-Approve** (bolt icon) — Requests are forwarded immediately. Best for normal use.
- **Require Approval** (hand icon) — Every request needs your explicit OK.
- **Queue / Pending** (clock icon) — Requests are queued for batch review.

## Deleting a Provider

Right-click and select **Delete Provider**, or use the `...` menu. You'll need to authenticate with Touch ID (or password). This removes:

- The provider from your list
- The API key from the Keychain
- The synced key from OpenClaw's auth-profiles

## Sync Error Banner

If ClawAPI fails to write to OpenClaw's config files, a **red error banner** appears at the top of the Providers tab. It shows what went wrong and auto-dismisses after 10 seconds. You can also dismiss it manually.

## Config Safety

ClawAPI validates JSON before writing and creates a `.bak` backup before every config write. If something goes wrong, you can restore:

```bash
cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json
```
