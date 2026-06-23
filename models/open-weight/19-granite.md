# 19. Granite (IBM)

**License:** Apache 2.0 · **Origin:** IBM (USA) · **Self-host:** ✅

## Description
IBM's enterprise/RAG-focused family. Includes small **long-context MoE variants (1B–3B)** tuned for low latency, plus 8B–70B dense models. Designed for business workloads (retrieval, summarization, tool use) and runs on **Apple Silicon down to 16GB**.

**Practical pick:** Granite 8B (entry); larger variants for enterprise deployments.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Granite 1B–3B (MoE) | 2–4 GB | Mini PC, phone | Low-latency RAG / edge |
| **Granite 8B** | ~6 GB | 8–16GB laptop, M-series 16GB | **Entry / RAG** |
| Granite 20B–34B | ~13–20 GB | RTX 3090/4090 | Enterprise power |
| Granite 70B | ~40 GB | Multi-GPU / 64GB Mac | Workstation |

## How to install

**Ollama:**
```bash
ollama run granite3.3:8b
```

**Hugging Face / transformers:**
```python
m = "ibm-granite/granite-3.3-8b-instruct"
```
