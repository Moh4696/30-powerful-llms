# 8. InternLM (Shanghai AI Lab)

**License:** Open releases (Apache-style, verify per model) · **Origin:** Shanghai AI Laboratory (China) · **Self-host:** ✅

## Description
Open research-grade family, strong on **reasoning and long-context** tasks. Comes in a range of sizes and is actively used in academic work. Solid all-rounder for self-hosters who want something off the beaten path.

**Practical pick:** 7B–20B class for entry to power tiers.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| InternLM 7B | ~5 GB | 8GB laptop | Entry |
| InternLM 20B | ~13 GB | 16–24GB GPU | Power reasoning |
| Long-context variants | +context overhead | Add RAM | Long documents |

## How to install

**Ollama:**
```bash
ollama run internlm2     # check library for current tags
```

**Hugging Face / transformers:**
```python
m = "internlm/internlm2_5-7b-chat"
```
