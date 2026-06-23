# 22. Groq

**Type:** Free hosted API · **Hardware needed:** None

## Description
The **fastest** free option. Groq runs open-weight models (Llama, Qwen, Kimi, gpt-oss) on custom **LPU** hardware at **300+ tokens/sec** — noticeably faster than anything else on this list. Concrete, published caps (e.g. ~30 req/min, ~1,000/day on a 70B model) and a clearer **no-training policy**.

## PC requirements
None.

## How to set up
1. Sign up at **[console.groq.com](https://console.groq.com)**.
2. Create an API key under **API Keys**.
3. It's OpenAI-API compatible:

```bash
pip install groq
```
```python
from groq import Groq
client = Groq(api_key="YOUR_KEY")
resp = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Why are LPUs fast for inference?"}],
)
print(resp.choices[0].message.content)
```

**Free tier:** generous req/min and req/day caps that vary per model — see the rate-limits page in the console.
