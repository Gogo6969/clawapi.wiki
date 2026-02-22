# Troubleshooting

## "ClawAPI can't be opened" after install

This shouldn't happen with v1.5.0+ (signed and notarized). If it does:

```bash
xattr -cr /Applications/ClawAPI.app
```

## Model didn't change in OpenClaw

- Make sure you started a **new session** — type `/new` in the chat
- Check the **Sync tab** to verify the correct model is active
- Existing sessions always keep their original model
- Try clicking **Gateway Reload** in the Sync tab

## Keychain keeps asking for password

When macOS shows the Keychain password dialog, click **Always Allow** (not just "Allow"). This grants ClawAPI permanent access to the key and prevents future prompts.

## Touch ID not prompting

- Touch ID caches authentication for ~5 minutes. Wait and try again.
- On Macs without Touch ID, you'll get a password prompt instead — this is normal.

## OpenClaw shows "Not Installed"

ClawAPI looks for `~/.openclaw/openclaw.json`. Make sure:
- OpenClaw is installed
- OpenClaw has been run at least once to create its config directory

## SSH connection fails

- Verify your SSH key path is correct
- Make sure the SSH key has no passphrase (or use `ssh-add` first)
- Check that the remote user has read/write access to the OpenClaw directory
- Use the **Test Connection** button in Settings to diagnose

## Provider shows "No secret"

The API key wasn't saved to the Keychain. Edit the provider and re-enter your key. Make sure you approve the Touch ID / password prompt.

## Health dot stays gray after Check All

If a provider's dot stays gray after clicking Check All:

- **Keychain prompt denied** — macOS may have shown a Keychain access dialog that was denied or timed out. Restart ClawAPI and try again, making sure to click **Always Allow** on the Keychain dialog.
- **Key not stored** — The provider shows "No secret" instead of `···xxxx`. Re-add your API key.
- **OAuth provider** — OAuth providers show a **blue** dot (not green) because ClawAPI can only verify the profile exists, not whether credits remain.

## Health dot is red — "Invalid API key"

The API key stored in your Keychain was rejected by the provider (HTTP 401/403). This means the key has been revoked, expired, or was entered incorrectly. Check the last 4 characters shown (e.g., `···a1b2`) to verify it matches your expected key, then re-enter a valid key if needed.

## Sync failed (red banner)

A red error banner in the Providers tab means ClawAPI couldn't write to OpenClaw's config. Common causes:

- The `~/.openclaw/` directory doesn't exist
- File permissions prevent writing
- The config file is locked or corrupted

To recover from a corrupt config:

```bash
cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json
```

## Gateway Reload failed

The Gateway Reload button in the Sync tab sends a SIGHUP signal to the OpenClaw gateway process. If it fails:

- Make sure OpenClaw is actually running
- Check if the gateway process is active: `pgrep -f openclaw-gateway`
- Try restarting OpenClaw manually

## Vision/image analysis not working

If OpenClaw says it can't analyze images (quota/billing limit), the issue is usually your fallback chain:

- **OpenAI Codex (OAuth)** covers chat/coding but **not** vision or embeddings
- **OpenAI API key** without credits will return 429 errors for vision calls

**Fix:** In ClawAPI's Providers tab, drag a provider with API credits and vision support (like **Anthropic**) to position **#2**. This ensures OpenClaw falls back to it for image analysis.

## Memory search / embeddings failing

If memory search returns errors, the embedding model may be hitting quota limits:

- **Default:** OpenClaw uses OpenAI's `text-embedding-3-small` which requires a funded API key
- **Fix:** Switch to local embeddings in `~/.openclaw/openclaw.json`:
  ```json
  { "agents": { "defaults": { "memorySearch": { "provider": "local" } } } }
  ```
  Then run: `openclaw gateway restart && openclaw memory index --force`

## App won't launch after update

If ClawAPI crashes or won't open after an update:

1. Check Console.app for crash logs
2. Try removing preferences: `defaults delete com.clawapi.app`
3. Re-download from the [Releases page](https://github.com/Gogo6969/clawapi/releases)

Your API keys and provider configurations are stored separately and won't be affected.
