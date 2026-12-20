**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# CLōD 🆕

![🟢 Permanent free tier](https://img.shields.io/badge/Permanent%20free%20tier-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-Email-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-3-D97757?style=flat-square)

> 3 free text models, plus free daily images and videos

OpenAI-compatible API for text, image and video models, run by LōD Technologies. The free text models are Gemma 4 31B, Qwen 3.5 9B and Trinity Mini, and they support tool calling. Free requests are never billed: at the daily limit the API returns an error. Paid usage is prepaid, with top-ups from $5. Also offers a remote MCP server at https://api.clod.io/mcp.

## At a glance

|  |  |
|---|---|
| Type | 🟢 Permanent free tier |
| What's free | 3 free text models, plus free daily images and videos |
| Rate limit | Each free request can use up to 8,000 input and 2,000 output tokens |
| Daily / monthly limit | 50 requests and 200K tokens/day on free text models; 5 free images/day and 3 free videos/day |
| Sign-up | Email / account sign-up (no card) |
| Credit card | Not required |
| Phone verification | Not required |
| OpenAI-compatible base URL | `https://api.clod.io/v1` |
| Native base URL | — |
| Anthropic-compatible URL | — |
| Extra setup | None |
| Website | [https://clod.io/free-cheap-ai](https://clod.io/free-cheap-ai) |
| Get an API key | [https://app.clod.io](https://app.clod.io) |
| Last verified | 2026-12-20 |

## Free models (3)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| Gemma 4 31B | `clod/gemma-4-31b-it` | chat | 256K | ✅ |
| Qwen 3.5 9B | `clod/qwen3p5-9b` | chat | 262K | ✅ |
| Trinity Mini | `clod/trinity-mini` | chat | 128K | — |

## Quick start

### curl

```bash
export CLOD_API_KEY="your-key"
curl https://api.clod.io/v1/chat/completions \
  -H "Authorization: Bearer $CLOD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "clod/gemma-4-31b-it", "messages": [{"role": "user", "content": "Say hi in five words"}]}'
```

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://api.clod.io/v1", api_key=os.environ["CLOD_API_KEY"])
reply = client.chat.completions.create(
    model="clod/gemma-4-31b-it",
    messages=[{"role": "user", "content": "Say hi in five words"}],
)
print(reply.choices[0].message.content)
```

### Claude Code

No native Anthropic endpoint. Put a translation proxy in front of the OpenAI endpoint above: see [Claude Code with free models → Option B](../guides/claude-code-with-free-models.md#option-b-any-openai-compatible-provider-through-a-proxy).

## Recent changes

| Date | Change | Details |
|---|---|---|
| 2026-12-20 | New free provider | 3 free text models (Gemma 4 31B, Qwen 3.5 9B, Trinity Mini) with 50 requests and 200K tokens/day, no card; 5 free images and 3 free videos/day. |

## Verification notes

https://clod.io/free-cheap-ai (2026-12-20) states: no payment or card required; free text models 50 requests and 200K tokens per day; 5 free images and 3 free videos per day.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20CL%C5%8DD%20%28https%3A%2F%2Fclod.io%2Ffree-cheap-ai%29.%20Base%20URL%3A%20https%3A%2F%2Fapi.clod.io%2Fv1.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%28Each%20free%20request%20can%20use%20up%20to%208%2C000%20input%20and%202%2C000%20output%20tokens%3B%2050%20requests%20and%20200K%20tokens%2Fday%20on%20free%20text%20models%3B%205%20free%20images%2Fday%20and%203%20free%20videos%2Fday%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-20 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
