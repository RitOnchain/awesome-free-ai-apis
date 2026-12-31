**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# NexRoute 🆕

![🟢 Permanent free tier](https://img.shields.io/badge/Permanent%20free%20tier-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-Email-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-27-D97757?style=flat-square)

> Permanent free tier on 2 models (granite-4.0-h-micro, bge-base-en-v1.5), 10,000 tokens and 20 requests a day by e-mail, 30,000 and 60 with Telegram linked (no card)

Commercial OpenAI-compatible API gateway and aggregator for open-weight models (chat, embeddings, image generation, text-to-speech and audio transcription) with its own billing and limits, 27 models. The permanent free tier covers granite-4.0-h-micro and bge-base-en-v1.5 with a daily quota by e-mail, tripled when a Telegram account is linked; past the quota a free model is served for the balance if there is one, else the API answers 429 until the reset. New accounts also get $0.30 once after linking Telegram, one credit per Telegram account. A key makes 3 requests/second before the first top-up and 30 after it. Top-ups are crypto only (USDT).

## At a glance

|  |  |
|---|---|
| Type | 🟢 Permanent free tier |
| What's free | Permanent free tier on 2 models (granite-4.0-h-micro, bge-base-en-v1.5), 10,000 tokens and 20 requests a day by e-mail, 30,000 and 60 with Telegram linked (no card) |
| Rate limit | 1 request/second per key, one request at a time, on the free tier; 3 requests/second per key before a top-up, 30 after |
| Daily / monthly limit | Free tier: 10,000 tokens and 20 requests a day by e-mail, 30,000 tokens and 60 requests with a Telegram account linked; resets at 00:00 UTC; max_tokens up to 512; plus a one-time $0.30 credit for linking Telegram |
| Sign-up | Email / account sign-up (no card, no phone); linking Telegram raises the daily quota |
| Credit card | Not required |
| Phone verification | Not required |
| OpenAI-compatible base URL | `https://nexroute.run/v1` |
| Native base URL | — |
| Anthropic-compatible URL | — |
| Extra setup | Optional: link a Telegram account in the dashboard for a larger daily quota and a one-time $0.30 credit |
| Website | [https://nexroute.run/](https://nexroute.run/) |
| Get an API key | [https://nexroute.run/register](https://nexroute.run/register) |
| Last verified | 2026-12-31 |

## Free models (27)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| aura-2-en | `aura-2-en` | speech | — | — |
| aura-2-es | `aura-2-es` | speech | — | — |
| nova-3 | `nova-3` | transcription | — | — |
| whisper | `whisper` | transcription | — | — |
| Whisper Large v3 Turbo | `whisper-large-v3-turbo` | transcription | — | — |
| Gemma SEA-LION v4 27B | `gemma-sea-lion-v4-27b-it` | chat | — | — |
| Granite 4.0 H Micro | `granite-4.0-h-micro` | chat | — | — |
| Llama 3.3 70B Instruct FP8 Fast | `llama-3.3-70b-instruct-fp8-fast` | chat | — | — |
| phonellm-mini-alpha-2 | `phonellm-mini-alpha-2` | chat | — | — |
| bge-base-en-v1.5 | `bge-base-en-v1.5` | embedding | — | — |
| bge-large-en-v1.5 | `bge-large-en-v1.5` | embedding | — | — |
| BGE-M3 (embeddings) | `bge-m3` | embedding | — | — |
| bge-small-en-v1.5 | `bge-small-en-v1.5` | embedding | — | — |
| embeddinggemma-2 | `embeddinggemma-2` | embedding | — | — |
| plamo-embedding-1b | `plamo-embedding-1b` | embedding | — | — |
| Qwen3 Embedding 0.6B | `qwen3-embedding-0.6b` | embedding | — | — |
| FLUX.1 Schnell | `flux-1-schnell` | image | — | — |
| FLUX.2 Dev (image) | `flux-2-dev` | image | — | — |
| flux-2-klein-4b | `flux-2-klein-4b` | image | — | — |
| flux-2-klein-9b | `flux-2-klein-9b` | image | — | — |
| Gemma 4 26B A4B IT | `gemma-4-26b-a4b-it` | chat | — | — |
| GLM-4.7-Flash | `glm-4.7-flash` | chat | 131K | — |
| GPT-OSS 120B | `gpt-oss-120b` | chat | — | — |
| GPT-OSS 20B | `gpt-oss-20b` | chat | — | — |
| qwen2.5-coder-32b-instruct | `qwen2.5-coder-32b-instruct` | chat | — | — |
| Qwen3.8 27B | `qwen3.8-27b` | chat | — | — |
| Llama 4 Scout 17B 16E Instruct | `llama-4-scout-17b-16e-instruct` | chat | — | ✅ |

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
| 2026-12-31 | Free models added | Permanent free tier launched: granite-4.0-h-micro and bge-base-en-v1.5, 10,000 tokens and 20 requests a day by e-mail (30,000 and 60 with a Telegram account… |
| 2026-12-24 | New free provider | $0.30 one-time credit for linking a Telegram account (no card); 3 requests/second per key; OpenAI-compatible gateway for open-weight models. |

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20NexRoute%20%28https%3A%2F%2Fnexroute.run%2F%29.%20Base%20URL%3A%20https%3A%2F%2Fnexroute.run%2Fv1.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%281%20request%2Fsecond%20per%20key%2C%20one%20request%20at%20a%20time%2C%20on%20the%20free%20tier%3B%203%20requests%2Fsecond%20per%20key%20before%20a%20top-up%2C%2030%20after%3B%20Free%20tier%3A%2010%2C000%20tokens%20and%2020%20requests%20a%20day%20by%20e-mail%2C%2030%2C000%20tokens%20and%2060%20requests%20with%20a%20Telegram%20account%20linked%3B%20resets%20at%2000%3A00%20UTC%3B%20max_tokens%20up%20to%20512%3B%20plus%20a%20one-time%20%240.30%20credit%20for%20linking%20Telegram%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-31 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
