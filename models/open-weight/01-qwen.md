# 1. Qwen (Alibaba)

**License:** Apache 2.0 · **Origin:** Alibaba (China) · **Self-host:** ✅

## Description
The most versatile open family available. Qwen ships everything from 0.6B edge models you can run on a phone up to 200B+ MoE flagships. Strong multilingual support and a toggleable "thinking mode" that trades speed for deeper reasoning. It's consistently near the top of open leaderboards and is the default starting point for most self-hosters.

> ⚠️ The newest **Qwen3.7 Plus/Max** went closed/API-only. The **Qwen3 / 3.5 / 3.6** lines stay open-weight.

**Practical pick:** Qwen3 8B (entry, ~5.5 GB) or the 27B dense / 32B (power, ~18 GB on a 24GB GPU).

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Qwen3 0.6B–1.7B | 1–2 GB | Phone, Raspberry Pi 5 | Edge / experiments |
| Qwen3 4B | 3–4 GB | Any laptop | Light assistant |
| **Qwen3 8B** | ~5.5 GB | 8GB+ laptop, base Mac | **Best all-round entry** |
| Qwen3 14B | ~10 GB | 16GB laptop, RTX 3060 | Stronger reasoning |
| **Qwen3 27B / 32B** | ~18 GB | RTX 3090/4090, 32GB Mac | **Power tier** |
| Qwen3 200B+ MoE | 130 GB+ | Multi-GPU / datacenter | Flagship |

## How to install

**Ollama (easiest):**
```bash
ollama run qwen3:8b      # entry
ollama run qwen3:32b     # power
```

**LM Studio:** search "Qwen3" in the model browser, pick a GGUF Q4_K_M build matching your RAM, click download.

**Hugging Face / transformers:**
```python
from transformers import AutoModelForCausalLM, AutoTokenizer
m = "Qwen/Qwen3-8B"
tok = AutoTokenizer.from_pretrained(m)
model = AutoModelForCausalLM.from_pretrained(m, device_map="auto", torch_dtype="auto")
```
