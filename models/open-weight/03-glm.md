# 3. GLM / ChatGLM (Z.ai / Zhipu)

**License:** MIT · **Origin:** Z.ai / Zhipu AI (China) · **Self-host:** ✅ (Edge) / datacenter (flagship)

## Description
GLM-5.x leads several open **coding** rankings and is one of the strongest open agentic-coding families. The architecture spans a large MoE flagship (744B class, datacenter-only) down to smaller **GLM-Edge** variants designed for consumer hardware.

**Practical pick:** GLM-Edge for entry/mid on your own machine; the flagship is datacenter (use a hosted route for it).

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| GLM-Edge 1.5B | ~2 GB | Phone, mini PC | Edge |
| GLM-Edge 4B | ~3–4 GB | Any laptop | Light assistant |
| GLM 9B class | ~6 GB | 8GB laptop | Entry chat/code |
| GLM 32B class | ~20 GB | RTX 3090/4090 | Power coding |
| GLM-5.x 744B MoE | 400 GB+ | Datacenter / multi-GPU | Flagship coding |

## How to install

**Ollama:**
```bash
ollama run glm4          # check the library for current GLM tags
```

**Hugging Face / transformers:**
```python
m = "THUDM/glm-4-9b-chat"   # or the current GLM-Edge / GLM-4.x card
```
Search "GLM" or "ChatGLM" in LM Studio for ready-made GGUF builds.
