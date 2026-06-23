# 14. Mistral / Devstral (Mistral AI)

**License:** Apache 2.0 (Large 3 and Small 4) · **Origin:** Mistral AI (France) · **Self-host:** ✅

## Description
Efficient, well-regarded European family. **Mistral Large 3** and **Small 4** now ship under Apache 2.0 — a shift away from earlier restrictive licensing. **Small 4** packs Devstral's agentic coding into a ~6B-active package, and **Mistral Small 24B** owns the function-calling / structured-JSON niche.

**Practical pick:** Mistral Small (entry/mid); Devstral for agentic coding.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Mistral 7B | ~5 GB | 8GB laptop | Entry |
| Mistral Small 4 (~6B active) | ~6–8 GB | 8–16GB laptop | Agentic coding (Devstral) |
| **Mistral Small 24B** | ~15 GB | 16–24GB GPU | **Function calling / JSON** |
| Mistral Large 3 | Datacenter | Multi-GPU | Flagship |

## How to install

**Ollama:**
```bash
ollama run mistral-small
ollama run devstral
```

**Hugging Face / transformers:**
```python
m = "mistralai/Mistral-Small-24B-Instruct"
```
