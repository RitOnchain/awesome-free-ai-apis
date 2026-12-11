**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**


# Baidu Qianfan 🆕

![🎁 One-time trial](https://img.shields.io/badge/One-time%20trial-D97757?style=flat-square) ![signup](https://img.shields.io/badge/sign--up-Phone-1F1E1D?style=flat-square) ![models](https://img.shields.io/badge/free_models-8-D97757?style=flat-square)

> 1M tokens on each of 17 preset services, 3 months

Baidu Qianfan is Baidu's model platform, home of the ERNIE family and a host for open-weight models from other labs. First activation automatically grants 1M free tokens on each of 17 preset services for 3 months (online inference only). This entry lists the services whose API IDs are confirmed on Baidu's current model list.

## At a glance

|  |  |
|---|---|
| Type | 🎁 One-time trial |
| What's free | 1M tokens on each of 17 preset services, 3 months |
| Rate limit | Per-model limits (60 RPM on most listed models) |
| Daily / monthly limit | 1M tokens per model (17 preset services), 3 months |
| Sign-up | Phone verification and real-name verification required |
| Credit card | Not required |
| Phone verification | Required |
| OpenAI-compatible base URL | `https://qianfan.baidubce.com/v2` |
| Native base URL | — |
| Anthropic-compatible URL | `https://qianfan.baidubce.com/anthropic` |
| Extra setup | Console and docs are in Chinese. API keys are bound to a V2 app (appid) in the console. |
| Website | [https://cloud.baidu.com/product-s/qianfan_home](https://cloud.baidu.com/product-s/qianfan_home) |
| Get an API key | [https://console.bce.baidu.com/iam/#/iam/apikey/list](https://console.bce.baidu.com/iam/#/iam/apikey/list) |
| Last verified | 2026-12-11 |

## Free models (8)

| Model | Model ID (send this) | Type | Context | Vision |
|---|---|---|---|---|
| ERNIE 4.5 Turbo 32K | `ernie-4.5-turbo-32k` | chat | 32K | — |
| DeepSeek V3.1 | `deepseek-v3.1-250821` | chat | — | — |
| Qwen3 235B A22B Instruct 2507 | `qwen3-235b-a22b-instruct-2507` | chat | 128K | — |
| Qwen3 30B A3B Instruct 2507 | `qwen3-30b-a3b-instruct-2507` | chat | 128K | — |
| Qwen3 Coder 30B A3B Instruct | `qwen3-coder-30b-a3b-instruct` | chat | 128K | — |
| Qwen3 Coder 480B A35B Instruct | `qwen3-coder-480b-a35b-instruct` | chat | 128K | — |
| BGE Large EN | `bge-large-en` | embedding | 1K | — |
| BGE Large ZH | `bge-large-zh` | embedding | 1K | — |

## Quick start

### curl

```bash
export BAIDU_QIANFAN_API_KEY="your-key"
curl https://qianfan.baidubce.com/v2/chat/completions \
  -H "Authorization: Bearer $BAIDU_QIANFAN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "ernie-4.5-turbo-32k", "messages": [{"role": "user", "content": "Say hi in five words"}]}'
```

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://qianfan.baidubce.com/v2", api_key=os.environ["BAIDU_QIANFAN_API_KEY"])
reply = client.chat.completions.create(
    model="ernie-4.5-turbo-32k",
    messages=[{"role": "user", "content": "Say hi in five words"}],
)
print(reply.choices[0].message.content)
```

### Claude Code (native Anthropic endpoint)

```bash
export ANTHROPIC_BASE_URL="https://qianfan.baidubce.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="$BAIDU_QIANFAN_API_KEY"
export ANTHROPIC_MODEL="ernie-4.5-turbo-32k"
export ANTHROPIC_SMALL_FAST_MODEL="ernie-4.5-turbo-32k"
claude
```

## Recent changes

| Date | Change | Details |
|---|---|---|
| 2026-12-11 | New free provider | 1M free tokens on each of 17 preset services for 3 months on first activation (online inference only). Phone and real-name verification required. |

## Verification notes

Official new-user free quota doc (updated 2026-11-11) lists 17 services at 1M tokens each for 3 months. OpenAI-compatible base URL https://qianfan.baidubce.com/v2 and Anthropic endpoint from official Qianfan docs, checked 2026-12-11. Baidu AI Cloud account registration requires a mobile number, and real-name verification is required to open services (privacy policy and user agreement).

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_to_set_it_up-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20want%20to%20use%20the%20free%20tier%20of%20Baidu%20Qianfan%20%28https%3A%2F%2Fcloud.baidu.com%2Fproduct-s%2Fqianfan_home%29.%20Base%20URL%3A%20https%3A%2F%2Fqianfan.baidubce.com%2Fv2.%20Walk%20me%20through%20getting%20a%20key%2C%20making%20my%20first%20call%20in%20Python%2C%20and%20staying%20inside%20the%20free%20limits%20%28Per-model%20limits%20%2860%20RPM%20on%20most%20listed%20models%29%3B%201M%20tokens%20per%20model%20%2817%20preset%20services%29%2C%203%20months%29.%20Also%20suggest%202%20fallback%20providers%20from%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis.)

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](../README.md)** · **[🔑 Providers](../providers/README.md)** · **[🧠 Models](../models/README.md)** · **[🤖 Claude Code](../guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](../guides/quickstart.md)** · **[💻 Local](../local/README.md)** · **[🪦 Graveyard](../changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-11 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
