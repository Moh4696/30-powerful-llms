# 11. Llama (Meta)

**License:** Meta Community License (open-weight, not OSI open-source) · **Origin:** Meta (USA) · **Self-host:** ✅

## Description
The most-downloaded open family overall and the ecosystem default — almost every tool supports it. It's open-weight but **not** OSI open-source: the Meta community license adds a **700M-monthly-active-user cap** that only matters for very large products. Llama 4 Scout offers a **10M-token context** window.

**Practical pick:** Llama 3.x 8B (entry) up to 70B (workstation); Scout is a ~55 GB MoE.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| **Llama 3.x 8B** | ~5.5 GB | 8GB laptop, base Mac | **Entry — best default** |
| Llama 3.x 70B | ~40–43 GB | 2×24GB GPU, 64GB Mac | Workstation power |
| Llama 4 Scout (MoE) | ~55 GB | High-end workstation | 10M context |
| Llama 4 Maverick (MoE) | 200 GB+ | Multi-GPU / datacenter | Flagship |

## How to install

**Ollama:**
```bash
ollama run llama3.1:8b    # entry
ollama run llama3.3:70b   # workstation
```

**Hugging Face / transformers** (requires accepting the license on the model page):
```python
m = "meta-llama/Llama-3.1-8B-Instruct"
```
