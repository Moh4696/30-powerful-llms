# 24. OpenRouter

**Type:** Free hosted API (aggregator) · **Hardware needed:** None

## Description
The widest variety through a **single key**. OpenRouter routes to hundreds of models from many providers, including **25+ permanently free models** (filter with the `:free` suffix). No credit card needed for the free models, plus automatic failover routing if a provider is down. Clear no-training option.

## PC requirements
None.

## How to set up
1. Sign up at **[openrouter.ai](https://openrouter.ai)**.
2. Create a key under **Keys**.
3. Fully OpenAI-compatible — just change the base URL:

```python
from openai import OpenAI
client = OpenAI(base_url="https://openrouter.ai/api/v1", api_key="YOUR_KEY")
resp = client.chat.completions.create(
    model="deepseek/deepseek-r1:free",   # note the :free suffix
    messages=[{"role": "user", "content": "Give me 3 uses for a local LLM."}],
)
print(resp.choices[0].message.content)
```

**Free tier:** the `:free` models are rate-limited (per-minute and per-day); paid models bill per token. Browse the model list and filter by `:free`.
