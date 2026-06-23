# 15. Phi (Microsoft)

**License:** MIT · **Origin:** Microsoft (USA) · **Self-host:** ✅

## Description
Small but punchy reasoning models (~1.5B–14B) built on a "quality data over quantity" philosophy — they punch well above their parameter count. **Phi-4-mini** runs on a mini PC **without a discrete GPU**, making it one of the most accessible capable models around.

**Practical pick:** Phi-4 / Phi-4-mini, entry tier.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Phi-4-mini (~3.8B) | ~3 GB | Mini PC, no GPU needed | Edge reasoning |
| **Phi-4 (~14B)** | ~9–10 GB | 16GB laptop, RTX 3060 | **Strong small reasoner** |

## How to install

**Ollama:**
```bash
ollama run phi4
ollama run phi4-mini
```

**Hugging Face / transformers:**
```python
m = "microsoft/phi-4"
```
