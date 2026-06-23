# 18. Falcon (TII, UAE)

**License:** Falcon license (based on Apache 2.0) — free under $1M revenue, 10% royalty above · **Origin:** Technology Innovation Institute (UAE) · **Self-host:** ✅

## Description
**Falcon-H1** uses a **hybrid SSM + attention** design with a **256K context** across all sizes (1B–34B). Efficient and long-context-capable. The license is generous for individuals and small businesses but charges a royalty once your revenue passes $1M.

**Practical pick:** Falcon-H1 7B–34B (entry to power).

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Falcon-H1 1B–3B | 2–4 GB | Phone, any laptop | Edge, 256K context |
| **Falcon-H1 7B** | ~5 GB | 8GB laptop | **Entry** |
| Falcon-H1 13B | ~9 GB | 16GB laptop | Mid |
| **Falcon-H1 34B** | ~20 GB | RTX 3090/4090 | **Power** |

## How to install

**Ollama:**
```bash
ollama run falcon3       # check library for Falcon-H1 tags
```

**Hugging Face / transformers:**
```python
m = "tiiuae/Falcon-H1-7B-Instruct"
```
