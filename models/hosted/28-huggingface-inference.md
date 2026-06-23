# 28. Hugging Face Inference

**Type:** Free hosted API (serverless) · **Hardware needed:** None

## Description
Access to **thousands** of models through one API. Serverless inference is limited to models **under ~10GB**, with tight rate limits and occasional cold-start latency. Best for **trying unusual or brand-new models** the day they drop, rather than for steady production traffic.

## PC requirements
None.

## How to set up
1. Sign up at **[huggingface.co](https://huggingface.co)**.
2. Create an access token under **Settings → Access Tokens**.
3. Use the Inference client (OpenAI-compatible router):

```bash
pip install huggingface_hub
```
```python
from huggingface_hub import InferenceClient
client = InferenceClient(token="YOUR_HF_TOKEN")
resp = client.chat_completion(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[{"role": "user", "content": "Recommend a small open LLM."}],
)
print(resp.choices[0].message.content)
```

**Free tier:** rate-limited serverless calls on smaller models; larger models need a paid Inference Endpoint.
