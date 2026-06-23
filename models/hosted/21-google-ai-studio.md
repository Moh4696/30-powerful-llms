# 21. Google AI Studio (Gemini)

**Type:** Free hosted API + chat UI · **Hardware needed:** None

## Description
The best free access to a **frontier closed model**. Gemini in AI Studio gives ~**1,500 requests/day** on Gemini Flash, **no credit card**, and **no expiry** (the quota resets daily — it's not a trial). 1M-token context, handles images and PDFs natively.

> ⚠️ **Privacy:** free-tier prompts may be used to train Google's models. Keep sensitive data off it.

## PC requirements
None — runs in your browser or via API. Any device with internet works.

## How to set up
1. Go to **[aistudio.google.com](https://aistudio.google.com)** and sign in with a Google account.
2. Click **Get API key** → create a key.
3. Use the chat UI directly, or call the API:

```bash
pip install google-genai
```
```python
from google import genai
client = genai.Client(api_key="YOUR_KEY")
resp = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Explain LLM quantization in one paragraph."
)
print(resp.text)
```

**Free tier:** ~1,500 req/day on Flash models; limits vary by model and shift over time — check the current quota page.
