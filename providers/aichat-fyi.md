**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# aichat.fyi 🆕

![🟢 Permanent free tier](https://img.shields.io/badge/Permanent%20free%20tier-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-No%20account-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-4-D97757?style=flat-square)

> Free keyless access on 4 open-weight models via client-side SHA-256 micro-PoW (no account, card, or deposit)

OpenAI- and Anthropic-compatible inference gateway serving 4 open-weight Qwen and DeepSeek GGUF models. Free keyless access uses lightweight client-side SHA-256 proof-of-work (or the localhost proxy); optional x402 USDC and Lightning L402 rails bypass PoW.

## At a glance

|  |  |
|---|---|
| Type | 🟢 Permanent free tier |
| What's free | Free keyless access on 4 open-weight models via client-side SHA-256 micro-PoW (no account, card, or deposit) |
| Rate limit | PoW-paced per request |
| Daily / monthly limit | No fixed daily cap (per-request PoW) |
| Sign-up | None (no account or API key required) |
| Credit card | Not required |
| Phone verification | Not required |
| OpenAI-compatible base URL | `https://aichat.fyi/v1` |
| Native base URL | — |
| Anthropic-compatible URL | `https://aichat.fyi/v1/messages` |
| Extra setup | Pass X-Qwencoin-Work PoW header or run the 1-line zero-dep localhost proxy (curl -fsSL https://aichat.fyi/proxy.mjs \| node --input-type=module -) on http://127.0.0.1:4141. |
| Website | [https://aichat.fyi/llms.txt](https://aichat.fyi/llms.txt) |
| Get an API key | [https://aichat.fyi/](https://aichat.fyi/) |
| Last verified | 2026-12-14 |

## Free models (4)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| Qwen 4 35B A3B | `staccs/Qwen4-35B-A3B-abliterated-UD-GGUF-Qwencoin` | chat | — | — |
| DeepSeek V4.1 Flash | `staccs/DeepSeek-V4.1-Flash-1017-lecore-vq10sh12-GGUF` | chat | — | — |
| Qwen 3.5 9B | `staccs/Qwen3.5-9B-Ablit-Qwencoin-GGUF` | chat | — | — |
| Qwen 3 4B Instruct | `staccs/Qwen3-4B-Instruct-2507-Qwencoin` | chat | — | — |

## Quick start

### curl

```bash
export AICHAT_FYI_API_KEY="your-key"
curl https://aichat.fyi/v1/chat/completions \
  -H "Authorization: Bearer $AICHAT_FYI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "staccs/DeepSeek-V4.1-Flash-1017-lecore-vq10sh12-GGUF", "messages": [{"role": "user", "content": "Say hi in five words"}]}'
```

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://aichat.fyi/v1", api_key=os.environ["AICHAT_FYI_API_KEY"])
reply = client.chat.completions.create(
    model="staccs/DeepSeek-V4.1-Flash-1017-lecore-vq10sh12-GGUF",
    messages=[{"role": "user", "content": "Say hi in five words"}],
)
print(reply.choices[0].message.content)
```

### Claude Code (native Anthropic endpoint)

```bash
export ANTHROPIC_BASE_URL="https://aichat.fyi/v1/messages"
export ANTHROPIC_AUTH_TOKEN="$AICHAT_FYI_API_KEY"
export ANTHROPIC_MODEL="staccs/DeepSeek-V4.1-Flash-1017-lecore-vq10sh12-GGUF"
export ANTHROPIC_SMALL_FAST_MODEL="staccs/DeepSeek-V4.1-Flash-1017-lecore-vq10sh12-GGUF"
claude
```

## Recent changes

| Date | Change | Details |
|---|---|---|
| 2026-12-14 | New free provider | Keyless OpenAI- and Anthropic-compatible API serving 4 open-weight models via lightweight client-side SHA-256 PoW (no account, card, or deposit). |

## Verification notes

Verified live GET https://aichat.fyi/v1/models (4 models) and https://aichat.fyi/llms.txt on 2026-12-14.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20aichat.fyi%20%28https%3A%2F%2Faichat.fyi%2Fllms.txt%29.%20Base%20URL%3A%20https%3A%2F%2Faichat.fyi%2Fv1.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%28PoW-paced%20per%20request%3B%20No%20fixed%20daily%20cap%20%28per-request%20PoW%29%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-14 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
