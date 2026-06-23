# 30. Together AI

**Type:** Hosted open models (signup credits + some free models) · **Hardware needed:** None

## Description
A broad catalog of open models served fast, plus **~$1–25 in signup credits**. There are some free models, but the credits are a **trial, not a permanent free tier** — budget accordingly once they run out.

## PC requirements
None.

## How to set up
1. Sign up at **[together.ai](https://together.ai)** (or api.together.xyz) for signup credits.
2. Create an API key in the dashboard.
3. OpenAI-compatible:

```bash
pip install together
```
```python
from together import Together
client = Together(api_key="YOUR_KEY")
resp = client.chat.completions.create(
    model="meta-llama/Llama-3.3-70B-Instruct-Turbo",
    messages=[{"role": "user", "content": "List 3 fast open models."}],
)
print(resp.choices[0].message.content)
```

**Free tier:** ~$1–25 signup credit + select free models; treat the credit as a trial.
