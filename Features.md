# Features

Complete feature list for ClawAPI.

---

## Provider Management
- **Add providers** — click `+`, pick a provider, paste your API key
- **38+ providers** — OpenAI, Anthropic, xAI, Google, Groq, Mistral, Together AI, Ollama, and more
- **Sub-model picker** — browse the full model catalog for each provider
- **Provider health checks** — color-coded status dots (green/blue/yellow/red), manual "Check All" button (free, zero tokens)
- **Key identification** — last 4 characters of each API key shown for easy verification
- **Enable/disable** — toggle providers on and off with one click
- **Provider priority** — drag and drop to reorder the fallback chain
- **Approval modes** — auto-approve, manual approval, or queue requests per provider

## Agent Management *(New in v1.10.0)*
- **Agents tab** — create, edit, and delete OpenClaw agents
- **Creation wizard** — two-step guided setup (configure + choose model)
- **Per-agent models** — each agent can use its own model or inherit the global default
- **Identity sync** — agent name and emoji auto-synced to OpenClaw dashboard
- **Channel bindings** — route Telegram, Slack, Discord, etc. to specific agents
- **Agent settings** — workspace, sandbox mode, tool allow/deny, group chat, max concurrent sessions
- **Field help** — every field has a `?` tooltip explaining what it does

## Model Switching
- **One-click switching** — pick any model from any provider and apply instantly
- **Instant sync** — changes written to OpenClaw config files automatically
- **Fallback chain** — ordered provider list, #1 is primary, rest are fallbacks
- **Custom models** — type any model ID for models not in the catalog

## Security
- **macOS Keychain** — all API keys stored with hardware encryption
- **Never on disk** — keys only synced to OpenClaw when a provider is enabled
- **Signed and notarized** — Developer ID certificate, Apple notarization, hardened runtime

## Sync
- **Auto-sync** — provider and model changes written to OpenClaw config automatically
- **Sync tab** — view the active model and full fallback chain
- **No proxy** — OpenClaw talks directly to provider APIs using your keys

## Remote / VPS
- **SSH mode** — manage OpenClaw running on a remote server
- **One-click switch** — toggle between local and remote mode in Settings

## Activity & Logs
- **Request auditing** — full log of every approved, denied, and errored API request
- **Search and filter** — find specific events in the audit history

## Usage & Billing
- **Credit balance** — check remaining credits for providers that support it
- **Spending overview** — see billing data across providers

## Other
- **Auto-update** — built-in update checker fetches new releases from GitHub
- **OpenAI Codex OAuth** — use ChatGPT Plus subscription ($20/mo) instead of per-token billing
- **Ollama support** — local models, no API key needed
- **Built-in FAQ** — comprehensive help with field explanations
- **Open source** — MIT licensed
