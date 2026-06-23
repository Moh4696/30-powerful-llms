# 20. Command R (Cohere)

**License:** Non-commercial (CC-BY-NC) — free to use & experiment, **not** free for business · **Origin:** Cohere (Canada) · **Self-host:** ✅ (personal/research)

## Description
Open-weight family with strong **enterprise RAG** capabilities and excellent tool/function calling. The catch: the license is **non-commercial** — fine for personal projects and research, but you need a commercial license from Cohere to use it in a business. The tiny **Aya 3.35B** (also CC-BY-NC) covers 70+ languages.

**Practical pick:** Great for personal/research; obtain a commercial license otherwise.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Aya 3.35B | ~3 GB | Any laptop | 70+ language, multilingual |
| Command R 35B | ~20–22 GB | RTX 3090/4090, 32GB Mac | Power RAG |
| Command R+ 104B | ~60 GB+ | Multi-GPU / workstation | Flagship enterprise RAG |

## How to install

**Ollama:**
```bash
ollama run command-r
ollama run command-r-plus
```

**Hugging Face / transformers:**
```python
m = "CohereForAI/c4ai-command-r-v01"
```
> ⚖️ Remember: non-commercial only without a paid Cohere license.
