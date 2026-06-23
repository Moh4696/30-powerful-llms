# 25. GitHub Models

**Type:** Free hosted API (development) · **Hardware needed:** None

## Description
Free for **development** within rate limits, with a mixed catalog (OpenAI, Llama, Mistral, DeepSeek, and more). Best if you already live in the GitHub / Copilot workflow — you authenticate with a GitHub token and experiment right from the Marketplace playground or your code.

## PC requirements
None.

## How to set up
1. Go to **[github.com/marketplace/models](https://github.com/marketplace/models)**.
2. Pick a model → try it in the playground, or generate a **personal access token** (classic, with `models` permission).
3. OpenAI-compatible endpoint:

```python
from openai import OpenAI
client = OpenAI(
    base_url="https://models.inference.ai.azure.com",
    api_key="YOUR_GITHUB_TOKEN",
)
resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello from GitHub Models"}],
)
print(resp.choices[0].message.content)
```

**Free tier:** intended for dev/experimentation; rate-limited per model tier. Not for production traffic.
