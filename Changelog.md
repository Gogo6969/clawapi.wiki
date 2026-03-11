# Changelog

All notable changes to ClawAPI.

---

## v1.10.0 — Agents Tab (2026-03-10)

### Added
- **Agents tab** — full agent management built into ClawAPI
- Two-step agent creation wizard (configure + choose model) with field help tooltips
- Agent detail/edit sheet for all settings (workspace, sandbox, tools, group chat, bindings)
- Per-agent model selection — each agent can use its own model or inherit the global default
- Channel binding management — add/remove bindings per agent
- Identity sync — agent name and emoji auto-synced to OpenClaw dashboard
- FAQ section on agent creation

### Fixed
- Provider model picker width (clipped text on narrow windows)
- Agent ID auto-generates from name (kebab-case) with manual override via @FocusState
- Emoji stored via OpenClaw identity block (proper schema compliance, no longer breaks openclaw CLI)

---

## v1.9.4 (2026-03-08)

### Added
- Amazon Bedrock, Azure OpenAI, Google Vertex AI, Google Antigravity providers (38 total)
- GPT-5.4 and GPT-5.4 Pro in OpenAI model picker
- Gemini 3.1 Flash Lite in Google AI model picker

---

## v1.9.3 (2026-02-26)

### Fixed
- Sub-model picker not loading in release .app bundle

---

## v1.9.2 (2026-02-25)

### Fixed
- Build and release pipeline fixes

---

## v1.9.1 (2026-02-23)

### Added
- Auto key validation on launch (free, zero tokens consumed)
- UI polish and refinements

---

## v1.9.0 (2026-02-22)

### Added
- Major provider and sync improvements

---

## v1.8.5 — Sync Tab Redesign (2026-02-22)

### Changed
- Redesigned Sync tab with clearer model and fallback display

---

## v1.8.0 — OAuth Support (2026-02-20)

### Added
- OpenAI Codex OAuth support (use ChatGPT Plus subscription)
- Auto-adopt existing OAuth profiles from OpenClaw
- OAuth setup wizard and cost banner

---

## v1.7.0 (2026-02-19)

### Added
- Auto-update checker
- Touch ID keychain protection
- Clean provider syncing overhaul
