# Ollama (Local Models)

[Ollama](https://ollama.com) runs AI models locally on your Mac — no API key needed, no cloud, completely private.

## Setup

1. [Install Ollama](https://ollama.com) and pull a model:
   ```bash
   ollama pull llama3.2:3b
   ```
2. In ClawAPI, click `+` and select **Ollama**
3. No key is needed — just click Save
4. The model dropdown shows all models available in your local Ollama installation

## Notes

- Ollama providers are marked as **Local** instead of showing "Secret stored"
- No Touch ID prompt since there's no API key to protect
- Works completely offline
- Models run on your hardware — performance depends on your Mac's capabilities
- Ollama must be running for OpenClaw to use local models

## Combining with Cloud Providers

You can use Ollama alongside cloud providers. Set your priority order so that:
- Ollama is #1 for local/offline use, with a cloud provider as fallback
- Or a cloud provider is #1 with Ollama as a free fallback

Reorder providers by dragging rows in the Providers tab.
