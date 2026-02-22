# Providers Tab

The Providers tab is the main screen. It shows all your connected providers as a list.

## Adding a Provider

Click the `+` button in the toolbar to open the Add Provider wizard:

1. **Pick a Service** — Search or scroll through 25+ providers. Select one, or choose "Custom" for unlisted providers.
2. **Enter Your Key** — Paste your API key. The placeholder text shows the expected format (e.g., `sk-...` for OpenAI). Toggle visibility with the eye icon.
3. **Authenticate** — Touch ID (or password on Macs without Touch ID) to authorize the Keychain save.
4. **Advanced Settings** (optional):
   - **Connection ID** — Custom scope name (usually auto-filled)
   - **Allowed Domains** — Restrict which domains can use this key
   - **Credential Type** — Bearer Token, Custom Header, Cookie, or Basic Auth
   - **Approval Mode** — Auto, Manual, or Pending
   - **Task Tags** — Tag this provider for specific tasks (research, coding, chat, etc.)
5. **Done** — A success screen confirms your key is stored. The provider is automatically enabled and synced.

## Provider Priority & Fallback Chain

The order of providers in the list determines the **fallback chain**:

- **#1** is the **primary** provider — its model becomes OpenClaw's default
- **#2, #3, etc.** become **fallbacks** — used if the primary can't handle a request (quota exceeded, feature not supported, etc.)

To reorder, **drag and drop** a provider row to a new position.

**Why this matters:** Some features like **vision/image analysis** and **embeddings** aren't supported by every provider. For example, OpenAI Codex (OAuth) covers chat/coding but not vision. If Codex is #1, put a vision-capable provider with API credits (like Anthropic) at #2 so OpenClaw can fall back to it for image analysis.

## OAuth Providers (e.g. OpenAI Codex)

Some providers use **OAuth** instead of API keys. Click `+` and select an OAuth provider (e.g. OpenAI Codex). A Terminal window opens to guide you through the sign-in.

OAuth providers appear in your Providers list just like API key providers — you can reorder, enable/disable, and select sub-models. The key difference: OAuth tokens are managed by OpenClaw, not the macOS Keychain.

**Limitations:** OAuth typically covers chat and coding completions only. Vision, image analysis, and embeddings may require a separate API key provider as a fallback.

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

## Health Status Dots

Each provider shows a colored dot next to its name indicating API key health:

- **Green** — API key is valid. Verified via a free GET /models call (zero tokens consumed).
- **Blue** — OAuth connected. An OAuth profile exists in OpenClaw. Note: this only confirms the profile is configured — it does not verify remaining credits.
- **Yellow** — Unreachable. The provider had a network error or timeout.
- **Red** — Dead. The key is invalid (401/403), payment required (402), or quota exhausted (429).
- **Gray** — Not yet verified. Click **Check All** or make a request through this provider.

Hover over any dot to see a detailed tooltip instantly.

Health is derived **passively** from real proxy traffic — ClawAPI observes the HTTP status codes that come back when OpenClaw uses your providers. No extra API calls are made, so there is zero token cost.

### Manual Check

Click the **Check All** button (blue capsule in the search bar) to verify all enabled providers at once. This uses free GET /models endpoints — **no tokens or credits are consumed**. It only checks whether each API key is accepted by the provider.

For **local providers** (Ollama, LM Studio, LiteLLM), Check All verifies the server is running and reachable.

For **OAuth providers** (OpenAI Codex), Check All verifies the OAuth profile exists — it does not verify credits or token validity (shown as a blue dot).

## Key Identification

Each provider with an API key shows the **last 4 characters** of the stored key (e.g., `···a1b2`) next to the lock icon. This helps you verify the correct key is stored without exposing the full key. OAuth providers show "OAuth" and local providers show "Local" instead.

## Sync Error Banner

If ClawAPI fails to write to OpenClaw's config files, a **red error banner** appears at the top of the Providers tab. It shows what went wrong and auto-dismisses after 10 seconds. You can also dismiss it manually.

## Config Safety

ClawAPI validates JSON before writing and creates a `.bak` backup before every config write. If something goes wrong, you can restore:

```bash
cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json
```
