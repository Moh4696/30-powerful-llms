# 7. Baichuan

**License:** Mixed — check the specific model card · **Origin:** Baichuan Intelligence (China) · **Self-host:** ✅

## Description
Chinese open-weight family with an enterprise focus. Strong on Chinese-language tasks. Licensing varies model-to-model — **always read the specific model card** before commercial use.

**Practical pick:** 7B–13B class for the mid tier.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Baichuan 7B | ~5 GB | 8GB laptop | Entry |
| Baichuan 13B | ~9 GB | 16GB laptop, RTX 3060 | Mid |
| Larger variants | 20 GB+ | RTX 3090/4090 | Power |

## How to install

**Hugging Face / transformers (primary route):**
```python
m = "baichuan-inc/Baichuan2-13B-Chat"   # confirm current card + license
```
Look for community GGUF builds on Hugging Face to use with Ollama (`ollama create`) or LM Studio.
