**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# Poolside 🆕

![🟢 Permanent free tier](https://img.shields.io/badge/Permanent%20free%20tier-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-Email-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-3-D97757?style=flat-square)

> Free developer access via Poolside Platform (limited time)

Poolside trains its own Laguna family of open-weight coding models (Laguna S 2.1, XS 2.1 and M.1) and serves them from its own OpenAI-compatible endpoint. Poolside Platform offers free developer access for a limited time; exact limits are not published.

> [!WARNING]
> - The provider calls this free offer limited-time. It may end without notice.
> - The provider does not publish the size of the free credit. Check your console after sign-up.
> - Some listed model IDs were not found in the provider's public model list at the last check. Call `GET /models` with your key to see what is live.

## At a glance

|  |  |
|---|---|
| Type | 🟢 Permanent free tier |
| What's free | Free developer access via Poolside Platform (limited time) |
| Rate limit | Not published |
| Daily / monthly limit | Free developer access (amount not published) |
| Sign-up | Poolside Platform sign-in (no card) |
| Credit card | Not required |
| Phone verification | Not required |
| OpenAI-compatible base URL | `https://inference.poolside.ai/v1` |
| Native base URL | — |
| Anthropic-compatible URL | — |
| Extra setup | Free access is via Poolside Platform API keys for the hosted inference endpoint. |
| Website | [https://poolside.ai/models](https://poolside.ai/models) |
| Get an API key | [https://platform.poolside.ai/](https://platform.poolside.ai/) |
| Last verified | 2026-12-11 |

## Free models (3)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| Laguna S 2.1 | `poolside/laguna-s-2.1` | chat | 1M | — |
| Laguna XS 2.1 | `poolside/laguna-xs-2.1` | chat | 256K | — |
| Laguna M.1 | `poolside/laguna-m.1` | chat | 256K | — |

## Quick start

### curl

```bash
export POOLSIDE_API_KEY="your-key"
curl https://inference.poolside.ai/v1/chat/completions \
  -H "Authorization: Bearer $POOLSIDE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "poolside/laguna-s-2.1", "messages": [{"role": "user", "content": "Say hi in five words"}]}'
```

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://inference.poolside.ai/v1", api_key=os.environ["POOLSIDE_API_KEY"])
reply = client.chat.completions.create(
    model="poolside/laguna-s-2.1",
    messages=[{"role": "user", "content": "Say hi in five words"}],
)
print(reply.choices[0].message.content)
```

### Claude Code

No native Anthropic endpoint. Put a translation proxy in front of the OpenAI endpoint above: see [Claude Code with free models → Option B](../guides/claude-code-with-free-models.md#option-b-any-openai-compatible-provider-through-a-proxy).

## Recent changes

| Date | Change | Details |
|---|---|---|
| 2026-12-11 | New free provider | Free developer access via Poolside Platform for its own hosted inference endpoint (limited time; limits not published). |

## Verification notes

Official docs (checked 2026-12-11): API overview lists hosted base URL https://inference.poolside.ai/v1 and API-key auth via Poolside Platform; quickstart and log-in pages describe Use Poolside Platform for free for fast, free developer access. Supported-models page lists Laguna S 2.1 (1M context), XS 2.1 and M.1 (256K). Rate limits and free quota amounts are not published on the docs pages checked.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20Poolside%20%28https%3A%2F%2Fpoolside.ai%2Fmodels%29.%20Base%20URL%3A%20https%3A%2F%2Finference.poolside.ai%2Fv1.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%28Not%20published%3B%20Free%20developer%20access%20%28amount%20not%20published%29%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-11 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
