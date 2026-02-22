# Supported Providers

ClawAPI supports all providers in OpenClaw's model catalog — 22 cloud providers, 1 OAuth provider, and 3 local providers.

## Cloud Providers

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
| **Together AI** | — | Kimi K2.5, Llama, Qwen, etc. |
| **Venice AI** | — | Privacy-focused AI |
| **Qwen (Alibaba)** | — | Qwen coding models |
| **Volcengine (Doubao)** | — | ByteDance's Doubao models |
| **BytePlus** | — | ByteDance international |
| **Qianfan (Baidu)** | — | DeepSeek, ERNIE models |
| **Xiaomi (MiMo)** | — | MiMo coding models |
| **LiteLLM** | — | Self-hosted proxy (localhost:4000) |

## OAuth Providers (No API Key Required)

| Provider | Auth Method | Example Models |
|----------|-----------|----------------|
| **OpenAI Codex** | OAuth (ChatGPT Plus) | GPT-5.3 Codex |

OpenAI Codex uses your **ChatGPT Plus subscription** ($20/mo) instead of per-token API billing — the cheapest way to code with AI. Set it up via the Add Provider wizard; a Terminal window handles the OAuth sign-in.

**Note:** OAuth covers chat and coding completions only. For vision, image analysis, and embeddings, OpenClaw falls back to the next provider in your priority list. Make sure you have a funded API key provider (like Anthropic) as a fallback.

## Local Providers (No API Key Required)

| Provider | API Endpoint | Example Models |
|----------|-------------|----------------|
| **Ollama** | `localhost:11434` | Llama, Mistral, Gemma, Phi, etc. |
| **LM Studio** | `localhost:1234` | Any GGUF model loaded in LM Studio |
| **LiteLLM** | `localhost:4000` | Any model configured in LiteLLM proxy |

Local providers run AI models on your own hardware — completely private, no cloud, no API key needed. ClawAPI auto-discovers loaded models from each provider's local API.

## Provider Health Checks

ClawAPI monitors the health of your providers:

- **Green dot** — Provider responded successfully during real usage
- **Yellow dot** — Provider is unreachable (network error, timeout)
- **Red dot** — API key is invalid, expired, or quota is exhausted
- **No dot** — Not yet checked (no usage data)

Health is tracked **passively** from real proxy traffic — no extra API calls, no token cost. You can also click **Check All** in the Providers tab to manually verify all keys using free GET /models endpoints (zero tokens consumed).

## Custom Providers

| **Custom** | *Any format* | Add your own provider |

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
