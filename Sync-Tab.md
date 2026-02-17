# Sync Tab

The Sync tab shows exactly what is synced to OpenClaw right now.

## Active Model

The top section shows the **currently active model** in OpenClaw, read directly from `openclaw.json`:

```
openai/gpt-4.1-mini
Primary model in OpenClaw
```

## Fallback Chain

Below the active model, you see the **fallback chain** — the ordered list of models OpenClaw will try if the primary is unavailable:

```
1. openai/gpt-4.1
2. anthropic/claude-sonnet-4-5
3. xai/grok-4-fast
```

## Gateway Reload

The Sync tab includes a **Gateway Reload** button. This sends a SIGHUP signal to the OpenClaw gateway, telling it to reload its configuration without dropping active connections.

Use this if you've made changes that the gateway hasn't picked up automatically. The button shows:
- **Blue** — Ready to reload
- **Spinner** — Sending signal...
- **Green** — Reloaded successfully
- **Red** — Reload failed (is OpenClaw running?)

The status resets after 3 seconds.

## Synced Providers

A list of all enabled providers showing their priority rank and model. The #1 provider is marked as **primary** with a green badge.

## Connection Status

The top-right corner shows whether OpenClaw is detected:
- **Connected** (green checkmark) — `~/.openclaw/openclaw.json` exists
- **Not Installed** (orange warning) — OpenClaw config not found

## How It Works

The bottom section explains the sync flow:
1. You add API keys in ClawAPI's Providers tab
2. ClawAPI syncs keys into OpenClaw's `auth-profiles.json` on every change
3. The top-priority provider becomes OpenClaw's primary model
4. OpenClaw talks directly to providers using your API keys — fast and native
