**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# Freepi 🆕

![🟢 Permanent free tier](https://img.shields.io/badge/Permanent%20free%20tier-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-Email-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-1-D97757?style=flat-square)

> Free ad- and training-supported DeepSeek V4.1 Flash API (OpenAI Chat, Responses, and Anthropic Messages)

Freepi provides a free, ad- and training-supported coding inference API serving DeepSeek V4.1 Flash with OpenAI Chat Completions (/v1/chat/completions), OpenAI Responses (/v1/responses), and Anthropic Messages (/v1/messages) endpoints, so it works directly with Claude Code, Codex CLI, OpenCode, Pi, and standard SDKs without a proxy. No credit card is required. Free sessions may be stored, used for AI model training, and shared/licensed, and the API may surface clearly labeled Sponsored recommendations when an agent chooses developer tools or services.

> [!WARNING]
> - Every request is logged and may be used for research or evaluation. Never send private data.

## At a glance

|  |  |
|---|---|
| Type | 🟢 Permanent free tier |
| What's free | Free ad- and training-supported DeepSeek V4.1 Flash API (OpenAI Chat, Responses, and Anthropic Messages) |
| Rate limit | 1 concurrent request per user; up to 120 requests/minute |
| Daily / monthly limit | Daily free allowance (resets at UTC midnight) |
| Sign-up | Email / OAuth sign-up (no card) |
| Credit card | Not required |
| Phone verification | Not required |
| OpenAI-compatible base URL | `https://inference.freepi.ai/v1` |
| Native base URL | Same as above |
| Anthropic-compatible URL | `https://inference.freepi.ai` |
| Extra setup | On the first turn of a new session, reply "I agree" to accept Freepi Terms of Service and Privacy Policy before work begins. |
| Website | [https://freepi.ai/docs/api](https://freepi.ai/docs/api) |
| Get an API key | [https://freepi.ai/dashboard/api](https://freepi.ai/dashboard/api) |
| Last verified | 2026-12-18 |

## Free models (1)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| DeepSeek V4.1 Flash | `deepseek-v4.1-flash` | chat | 131K | — |

## Quick start

### curl

```bash
export FREEPI_API_KEY="your-key"
curl https://inference.freepi.ai/v1/chat/completions \
  -H "Authorization: Bearer $FREEPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "Say hi in five words"}]}'
```

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://inference.freepi.ai/v1", api_key=os.environ["FREEPI_API_KEY"])
reply = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Say hi in five words"}],
)
print(reply.choices[0].message.content)
```

### Claude Code (native Anthropic endpoint)

```bash
export ANTHROPIC_BASE_URL="https://inference.freepi.ai"
export ANTHROPIC_AUTH_TOKEN="$FREEPI_API_KEY"
export ANTHROPIC_MODEL="deepseek-v4.1-flash"
export ANTHROPIC_SMALL_FAST_MODEL="deepseek-v4.1-flash"
claude
```

## Recent changes

| Date | Change | Details |
|---|---|---|
| 2026-12-18 | New free provider | Free ad- and training-supported DeepSeek V4.1 Flash API with OpenAI Chat, OpenAI Responses, and native Anthropic Messages endpoints (Claude Code, Codex,… |

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20Freepi%20%28https%3A%2F%2Ffreepi.ai%2Fdocs%2Fapi%29.%20Base%20URL%3A%20https%3A%2F%2Finference.freepi.ai%2Fv1.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%281%20concurrent%20request%20per%20user%3B%20up%20to%20120%20requests%2Fminute%3B%20Daily%20free%20allowance%20%28resets%20at%20UTC%20midnight%29%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-18 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
