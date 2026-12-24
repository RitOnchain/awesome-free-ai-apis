**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# NexRoute 🆕

![🎁 One-time trial](https://img.shields.io/badge/One-time%20trial-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-Email-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-9-D97757?style=flat-square)

> $0.30 one-time credit for linking a Telegram account (no card)

Commercial OpenAI-compatible API gateway and aggregator for open-weight models (chat, embeddings, image generation and audio transcription) with its own billing and limits. New accounts get $0.30 after linking Telegram, one credit per Telegram account; 3 requests/second per key on the Trial tier and 30 on the Pro tier once the account has deposited $2 or more in total. Top-ups are crypto only (USDT).

## At a glance

|  |  |
|---|---|
| Type | 🎁 One-time trial |
| What's free | $0.30 one-time credit for linking a Telegram account (no card) |
| Rate limit | 3 requests/second per key on the trial tier |
| Daily / monthly limit | One-time $0.30 credit; no daily quota |
| Sign-up | Email / account sign-up, then link Telegram (no card, no phone) |
| Credit card | Not required |
| Phone verification | Not required |
| OpenAI-compatible base URL | `https://nexroute.run/v1` |
| Native base URL | — |
| Anthropic-compatible URL | — |
| Extra setup | Link a Telegram account in the dashboard to receive the credit |
| Website | [https://nexroute.run/](https://nexroute.run/) |
| Get an API key | [https://nexroute.run/register](https://nexroute.run/register) |
| Last verified | 2026-12-24 |

## Free models (9)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| GPT-OSS 120B | `gpt-oss-120b` | chat | — | — |
| GPT-OSS 20B | `gpt-oss-20b` | chat | — | — |
| GLM-4.7-Flash | `glm-4.7-flash` | chat | 131K | — |
| Qwen3.8 27B | `qwen3.8-27b` | chat | — | ✅ |
| Gemma 4 26B A4B IT | `gemma-4-26b-a4b-it` | chat | — | — |
| Llama 3.3 70B Instruct FP8 Fast | `llama-3.3-70b-instruct-fp8-fast` | chat | — | — |
| Llama 4 Scout 17B 16E Instruct | `llama-4-scout-17b-16e-instruct` | chat | — | ✅ |
| Whisper Large v3 Turbo | `whisper-large-v3-turbo` | transcription | — | — |
| FLUX.1 Schnell | `flux-1-schnell` | image | — | — |

## Quick start

### curl

```bash
export NEXROUTE_API_KEY="your-key"
curl https://nexroute.run/v1/chat/completions \
  -H "Authorization: Bearer $NEXROUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-oss-120b", "messages": [{"role": "user", "content": "Say hi in five words"}]}'
```

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://nexroute.run/v1", api_key=os.environ["NEXROUTE_API_KEY"])
reply = client.chat.completions.create(
    model="gpt-oss-120b",
    messages=[{"role": "user", "content": "Say hi in five words"}],
)
print(reply.choices[0].message.content)
```

### Claude Code

No native Anthropic endpoint. Put a translation proxy in front of the OpenAI endpoint above: see [Claude Code with free models → Option B](../guides/claude-code-with-free-models.md#option-b-any-openai-compatible-provider-through-a-proxy).

## Recent changes

| Date | Change | Details |
|---|---|---|
| 2026-12-24 | New free provider | $0.30 one-time credit for linking a Telegram account (no card); 3 requests/second per key; OpenAI-compatible gateway for open-weight models. |

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20NexRoute%20%28https%3A%2F%2Fnexroute.run%2F%29.%20Base%20URL%3A%20https%3A%2F%2Fnexroute.run%2Fv1.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%283%20requests%2Fsecond%20per%20key%20on%20the%20trial%20tier%3B%20One-time%20%240.30%20credit%3B%20no%20daily%20quota%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-24 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
