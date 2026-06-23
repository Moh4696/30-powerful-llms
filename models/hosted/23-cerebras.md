# 23. Cerebras

**Type:** Free hosted API · **Hardware needed:** None

## Description
Like Groq, Cerebras delivers **very fast** open-weight inference — here using **wafer-scale chips** (a single giant chip instead of many GPUs). Generous free tier and a **no-training policy**. Excellent for low-latency apps and chat where speed matters.

## PC requirements
None.

## How to set up
1. Sign up at **[cloud.cerebras.ai](https://cloud.cerebras.ai)**.
2. Create an API key.
3. OpenAI-compatible SDK:

```bash
pip install cerebras-cloud-sdk
```
```python
from cerebras.cloud.sdk import Cerebras
client = Cerebras(api_key="YOUR_KEY")
resp = client.chat.completions.create(
    model="llama-3.3-70b",
    messages=[{"role": "user", "content": "Summarize wafer-scale computing."}],
)
print(resp.choices[0].message.content)
```

**Free tier:** generous token/request allowance; confirm current limits in the dashboard.
