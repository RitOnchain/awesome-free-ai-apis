**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# X-APIKEY 🆕

![🟢 Permanent free tier](https://img.shields.io/badge/Permanent%20free%20tier-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-Email-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-2-D97757?style=flat-square)

> Daily check-in unlocks 100 requests/day and 3,000,000 tokens/model/day for deepseek-v4.1-flash-1017 and hy4-flash (resets 00:00 UTC+7)

X-APIKEY is an OpenAI-compatible multi-model gateway. Daily check-in at https://x-apikey.com/free-token unlocks quota for deepseek-v4.1-flash-1017 and hy4-flash (100 requests/day, 3,000,000 tokens/model/day, resets 00:00 UTC+7). Invites add +50 requests and +2,000,000 tokens per successful invite. Also offers self-serve pay-as-you-go from ~$1 USD (1 credit = 1,000 VND).

## At a glance

|  |  |
|---|---|
| Type | 🟢 Permanent free tier |
| What's free | Daily check-in unlocks 100 requests/day and 3,000,000 tokens/model/day for deepseek-v4.1-flash-1017 and hy4-flash (resets 00:00 UTC+7) |
| Rate limit | 100 requests/day; 3,000,000 tokens/model/day; invite bonus +50 requests and +2,000,000 tokens per successful invite |
| Daily / monthly limit | 100 requests/day, 3M tokens/model/day (daily check-in) |
| Sign-up | Email registration + daily Captcha check-in (no card) |
| Credit card | Not required |
| Phone verification | Not required |
| OpenAI-compatible base URL | `https://api.x-apikey.com/v1` |
| Native base URL | Same as above |
| Anthropic-compatible URL | `https://api.x-apikey.com/v1` |
| Extra setup | Complete daily check-in at https://x-apikey.com/free-token to unlock quota; auto-issued credential is shown on that page. |
| Website | [https://x-apikey.com/free-token](https://x-apikey.com/free-token) |
| Get an API key | [https://x-apikey.com/free-token](https://x-apikey.com/free-token) |
| Last verified | 2026-12-21 |

## Free models (2)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| DeepSeek V4.1 Flash 1017 | `deepseek-v4.1-flash-1017` | chat | 1M | — |
| Tencent Hy4 Flash | `hy4-flash` | chat | 1M | — |

## Quick start

### curl

```bash
export X_APIKEY_API_KEY="your-key"
curl https://api.x-apikey.com/v1/chat/completions \
  -H "Authorization: Bearer $X_APIKEY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash-1017", "messages": [{"role": "user", "content": "Say hi in five words"}]}'
```

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://api.x-apikey.com/v1", api_key=os.environ["X_APIKEY_API_KEY"])
reply = client.chat.completions.create(
    model="deepseek-v4.1-flash-1017",
    messages=[{"role": "user", "content": "Say hi in five words"}],
)
print(reply.choices[0].message.content)
```

### Claude Code (native Anthropic endpoint)

```bash
export ANTHROPIC_BASE_URL="https://api.x-apikey.com/v1"
export ANTHROPIC_AUTH_TOKEN="$X_APIKEY_API_KEY"
export ANTHROPIC_MODEL="deepseek-v4.1-flash-1017"
export ANTHROPIC_SMALL_FAST_MODEL="deepseek-v4.1-flash-1017"
claude
```

## Verification notes

Endpoint check: GET https://x-apikey.com/api/pricing returned 51 active models including deepseek-v4.1-flash-1017 and hy4-flash (1,048,576 context).

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20X-APIKEY%20%28https%3A%2F%2Fx-apikey.com%2Ffree-token%29.%20Base%20URL%3A%20https%3A%2F%2Fapi.x-apikey.com%2Fv1.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%28100%20requests%2Fday%3B%203%2C000%2C000%20tokens%2Fmodel%2Fday%3B%20invite%20bonus%20%2B50%20requests%20and%20%2B2%2C000%2C000%20tokens%20per%20successful%20invite%3B%20100%20requests%2Fday%2C%203M%20tokens%2Fmodel%2Fday%20%28daily%20check-in%29%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-21 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
