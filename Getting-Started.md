# Getting Started

## First Launch

When you first open ClawAPI, you will see:

1. **Connection Mode** — Choose between **Local** (OpenClaw on this Mac) or **Remote (SSH)** (OpenClaw on a VPS). Most users should pick Local. You can change this later in Settings.

2. **Welcome Screen** — A quick tour explaining what ClawAPI does:
   - Switch AI models with one click
   - Store keys securely in the macOS Keychain
   - Save money by picking the right model for each task
   - Everything syncs to OpenClaw automatically

3. **Get Started** — A grid of all supported providers. Tap one to add it.

## Adding Your First Provider

1. Pick a provider from the Get Started grid (or click `+` in the toolbar anytime)
2. Paste your API key in the text field
3. Click **Save to Keychain**
4. Authenticate with **Touch ID** (or your login password on Macs without Touch ID)

That's it. Your provider is now connected, enabled, and synced to OpenClaw.

## What Happens Behind the Scenes

When you add a provider:

1. Your API key is stored in the **macOS Keychain** (encrypted, never on disk)
2. ClawAPI writes the key into OpenClaw's `auth-profiles.json`
3. The provider's default model is set as the active model in `openclaw.json`
4. OpenClaw can now use this provider directly — no proxy, no middleware

## Next Steps

- [[Model Switching]] — Learn how to switch between models and providers
- [[Providers]] — Manage your provider list, priorities, and approval modes
- [[Sync Tab]] — Verify what's currently synced to OpenClaw
