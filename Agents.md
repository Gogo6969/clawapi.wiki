# Agents

The **Agents** tab lets you create, edit, and manage OpenClaw agents directly from ClawAPI.

## What Is an Agent?

An agent is an independent AI worker in OpenClaw with its own model, workspace, and channel bindings. The "main" agent is created automatically when you first set up OpenClaw. You can add more agents for different tasks, channels, or teams.

## Creating an Agent

Click the **+** button in the Agents tab toolbar. A two-step wizard guides you:

### Step 1 — Configure

| Field | Description |
|-------|-------------|
| **Agent Name** | Display name shown in the agent list and logs |
| **Agent ID** | Auto-generated from the name (kebab-case). Becomes the directory name under `~/.openclaw/agents/`. Cannot be changed after creation |
| **Emoji** | Avatar icon shown next to the agent name in ClawAPI |
| **Workspace Path** | Working directory where this agent runs commands. Defaults to `~/.openclaw/workspace` |

### Step 2 — Choose Model

| Field | Description |
|-------|-------------|
| **Use default model** | When ON, the agent inherits Provider #1's model from the Providers tab |
| **Model picker** | When "Use default model" is OFF, pick a specific model from the catalog or type any model ID manually |

Every field has a **?** help button with a detailed explanation.

## Editing an Agent

Click an agent row to open the detail sheet. You can edit:

- **Name and emoji**
- **Model** — switch between default and custom
- **Workspace path**
- **Default agent** toggle (only one agent can be default)
- **Max concurrent sessions**
- **Sandbox mode** (off / non-main branches / all)
- **Tools allow/deny lists**
- **Group chat** settings (require @mention, mention patterns)
- **Channel bindings** (add/remove per agent)

## Identity Sync

When you create or edit an agent in ClawAPI, the agent's **name and emoji are automatically synced** to OpenClaw's identity system. This means the correct name appears in the OpenClaw dashboard and in conversation logs — no manual setup needed.

## Per-Agent Models

Each agent can use its own model. A research agent might use a reasoning model while a chat agent uses a fast, cheap one. When an agent has a custom model (different from the global default), a blue info icon appears on its row.

## Channel Bindings

Channel bindings route messages from specific platforms (Telegram, Slack, Discord, etc.) to a specific agent. Without bindings, all messages go to the default agent.

- Each binding needs a **channel** (platform name) and optionally an **Account ID** (for multiple bot accounts on one platform)
- An agent without bindings and not set as default won't receive direct channel messages, but can still be used as a **sub-agent**

## Sub-Agents

Any agent can be spawned as a sub-agent by another agent using:

```
/subagents spawn research-bot "Summarize competitor pricing"
```

Or in natural language: "Use the research bot to look up pricing."

Sub-agents get their own session and announce results back when done. With `maxSpawnDepth: 2`, you can build team patterns: main agent → orchestrator → parallel workers.

## Deleting an Agent

Right-click an agent row and select Delete. The agent is removed from the config. Session history and files on disk are preserved under `~/.openclaw/agents/<id>/`.
