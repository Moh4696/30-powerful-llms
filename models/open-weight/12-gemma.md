# 12. Gemma (Google)

**License:** Gemma license (open-weight, restricts fine-tuning competing models) · **Origin:** Google (USA) · **Self-host:** ✅

## Description
Built to run well on **modest hardware**. Gemma 3/4 add vision and tool calling. Gemma 4's 12B fits comfortably in 16GB, and the 26B MoE reportedly hits ~85 tok/s on consumer hardware. The license restricts using outputs to train competing models — **read it** if that matters to you.

**Practical pick:** Gemma 4 12B (mid) or 26B (power).

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Gemma 1B–4B | 2–4 GB | Phone, any laptop | Edge / light |
| **Gemma 4 12B** | ~9–10 GB | 16GB laptop | **Mid — fits 16GB** |
| **Gemma 4 26B (MoE)** | ~16–18 GB | RTX 3090/4090, 32GB Mac | **Power, ~85 tok/s** |
| Gemma 27B dense | ~18 GB | 24GB GPU | Power |

## How to install

**Ollama:**
```bash
ollama run gemma3:12b
ollama run gemma3:27b
```

**Hugging Face / transformers** (accept license on the page):
```python
m = "google/gemma-3-12b-it"
```
