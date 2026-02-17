# Supported Providers

ClawAPI supports all providers in OpenClaw's model catalog.

## Provider List

| Provider | Key Format | Example Models |
|----------|-----------|----------------|
| **OpenAI** | `sk-...` | GPT-5, GPT-4.1, o3, o4-mini |
| **Anthropic** | `sk-ant-...` | Claude Opus 4, Sonnet 4.5, Haiku |
| **xAI** | `xai-...` | Grok 4, Grok 4 Fast |
| **Google AI** | `AIza...` | Gemini 2.5 Pro, Gemini 2.5 Flash |
| **Groq** | `gsk_...` | Llama, Mixtral (fast inference) |
| **Mistral** | — | Mistral Large, Codestral |
| **OpenRouter** | `sk-or-...` | Access to 100+ models |
| **Cerebras** | — | Fast inference |
| **Kimi (Moonshot)** | — | Moonshot models |
| **MiniMax** | — | MiniMax models |
| **Z.AI (GLM)** | — | GLM models |
| **OpenCode Zen** | — | Zen models |
| **Vercel AI** | — | Vercel-hosted models |
| **HuggingFace** | `hf_...` | Open-source models |
| **Ollama** | *No key needed* | Local models (Llama, Mistral, etc.) |
| **Custom** | *Any* | Add your own provider |

## Adding a Custom Provider

If your provider isn't in the list:

1. Click `+` in the toolbar
2. Select **Custom** at the bottom of the provider list
3. Fill in:
   - **Name** — Display name for the provider
   - **Scope** — Unique identifier (e.g., `my-provider`)
   - **API Key** — Your key
   - **Allowed Domains** — The provider's API domain(s)
   - **Credential Type** — How the key is sent (Bearer Token, Custom Header, etc.)

## Key Formats

Each provider expects a specific key format. The placeholder text in the key field shows the expected prefix. If your key doesn't match the expected format, it will still be accepted — the format hint is just for guidance.
