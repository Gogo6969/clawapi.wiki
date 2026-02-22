# Model Switching

## Switching Models

Each provider row in the Providers tab has a **model dropdown** (CPU icon). Click it to see all available models for that provider.

For example, under OpenAI you might see:
- gpt-5.2
- gpt-5.1
- gpt-4.1
- gpt-4.1-mini
- o3
- o4-mini

Select a model and it becomes the active model. If this is your #1 priority provider, it also becomes OpenClaw's primary model.

## Important: Start a New Session

After switching models, you need to start a **new session** in OpenClaw. Existing chat sessions continue using their original model.

Type `/new` in the OpenClaw chat to start a fresh session with the new model.

A popup will remind you of this each time you switch. You can check **"Don't show this again"** if you prefer.

## The Popup Only Shows on Actual Changes

If you open the model dropdown but select the same model that's already active, no popup is shown — it only triggers when the model actually changes.

The popup also triggers when you **drag and drop** providers to change the priority order, since that changes which model is primary.

## Verifying the Active Model

Go to the **Sync** tab to see exactly which model OpenClaw is using. This reads directly from `openclaw.json` — it's the authoritative source.

> **Tip:** AI models sometimes claim to be a different model than they actually are. Always trust the Sync tab over what the model says about itself.

## Fallback Chain for Vision & Embeddings

The provider priority order is also the **fallback chain**. When the primary model can't handle a request (e.g., vision/image analysis, embeddings), OpenClaw tries the next provider in the list.

This is especially important with **OAuth providers** like OpenAI Codex. OAuth covers chat/coding but not API-only features like vision or embeddings. Make sure a funded API key provider (like Anthropic) is high in your fallback chain — ideally at #2.

**Example setup:**
1. OpenAI Codex (OAuth) — cheapest for coding ($20/mo ChatGPT Plus)
2. Anthropic — handles vision, image analysis, and other API features
3. Other providers as additional fallbacks

## Tips

1. **Switch models** using the dropdown in the Providers tab
2. **Reorder providers** by dragging rows — the #1 provider becomes primary
3. **Start a new session** after switching: type `/new` in the OpenClaw chat
4. **Verify the active model** in the Sync tab
5. **Existing sessions keep their model** — switching only affects new sessions
6. **Vision/image analysis failing?** Move a vision-capable provider (Anthropic, OpenAI with API credits) higher in the fallback chain
