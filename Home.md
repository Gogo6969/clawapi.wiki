# ClawAPI Wiki

**ClawAPI** is a native macOS app that lets you switch AI models and securely manage API keys for [OpenClaw](https://openclaw.app).

Supports OpenAI, Anthropic, Google, xAI, Groq, Mistral, Ollama, and 25+ more providers. All keys stored in the macOS Keychain — never on disk.

---

## Demo

[![ClawAPI Demo](https://img.youtube.com/vi/py5JlKiTWLo/maxresdefault.jpg)](https://youtu.be/py5JlKiTWLo?si=oa-VG6WXVYfqIGyR)

▶️ **[Watch the full demo on YouTube](https://youtu.be/py5JlKiTWLo?si=oa-VG6WXVYfqIGyR)**

---

## Quick Links

- [[Installation]]
- [[Getting Started]]
- [[Providers]]
- [[Agents]]
- [[Model Switching]]
- [[Sync Tab]]
- [[Activity & Logs]]
- [[Usage & Billing]]
- [[Settings & SSH]]
- [[Security]]
- [[Ollama (Local Models)]]
- [[Troubleshooting]]
- [[Supported Providers]]
- [[Features]]
- [[Changelog]]
- [[Building from Source]]

---

## How It Works

1. **Add a Provider** — Click `+` in the toolbar, pick a provider, paste your API key
2. **Pick a Model** — Use the dropdown next to each provider to choose a sub-model
3. **Done** — ClawAPI syncs everything to OpenClaw automatically

ClawAPI writes your API keys into OpenClaw's `auth-profiles.json` and sets the active model in `openclaw.json`. No proxy, no middleware — OpenClaw talks directly to provider APIs using your keys.

---

## Requirements

- macOS 14.0 or later (Apple Silicon or Intel)
- [OpenClaw](https://openclaw.app) installed
- API key from at least one supported provider (or Ollama running locally)

---

## Support Development

ClawAPI is free and open source. If you find it useful:

**Bitcoin:** `bc1qzu287ld4rskeqwcng7t3ql8mw0z73kw7trcmes`

---

**GitHub:** [github.com/Gogo6969/clawapi](https://github.com/Gogo6969/clawapi) | **Website:** [clawapi.app](https://clawapi.app) | **OpenClaw:** [openclaw.app](https://openclaw.app)
