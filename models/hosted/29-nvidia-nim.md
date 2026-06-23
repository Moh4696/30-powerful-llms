# 29. NVIDIA NIM

**Type:** Hosted open models (trial-style free tier) · **Hardware needed:** None

## Description
NVIDIA's hosted catalog of open models (NIM = NVIDIA Inference Microservices) with a free tier — but it generally requires **billing setup** and leans toward **trial-style credits** rather than a permanently-free allowance. **Treat it as a trial, not permanent-free.**

## PC requirements
None to use the hosted API. (NIM can also be self-hosted as containers if you have NVIDIA GPUs.)

## How to set up
1. Sign up at **[build.nvidia.com](https://build.nvidia.com)**.
2. Pick a model, generate an API key (free starter credits).
3. OpenAI-compatible endpoint:

```python
from openai import OpenAI
client = OpenAI(base_url="https://integrate.api.nvidia.com/v1", api_key="YOUR_NVIDIA_KEY")
resp = client.chat.completions.create(
    model="meta/llama-3.1-8b-instruct",
    messages=[{"role": "user", "content": "What is a NIM microservice?"}],
)
print(resp.choices[0].message.content)
```

**Free tier:** starter credits that deplete — budget for it as a trial.
