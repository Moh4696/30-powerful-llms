# 27. Mistral (La Plateforme)

**Type:** Free hosted API (developer/experiment tier) · **Hardware needed:** None

## Description
Mistral's own API platform with a free developer/experiment tier — direct access to Mistral's hosted models (including the latest that aren't open-weight).

> ⚠️ **Catch:** the **Experiment tier requires opting into training** to unlock the ~1B-tokens/month free quota. If you don't want your data used for training, this tier isn't for you.

## PC requirements
None.

## How to set up
1. Sign up at **[console.mistral.ai](https://console.mistral.ai)**.
2. Accept the Experiment tier terms (note the training opt-in) and create an API key.
3. OpenAI-compatible:

```bash
pip install mistralai
```
```python
from mistralai import Mistral
client = Mistral(api_key="YOUR_KEY")
resp = client.chat.complete(
    model="mistral-small-latest",
    messages=[{"role": "user", "content": "Write a haiku about France."}],
)
print(resp.choices[0].message.content)
```

**Free tier:** ~1B tokens/month on the Experiment tier (training opt-in required).
