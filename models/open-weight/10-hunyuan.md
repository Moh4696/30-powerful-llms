# 10. Hunyuan (Tencent)

**License:** Mixed — verify per model · **Origin:** Tencent (China) · **Self-host:** ⚠️ depends on model

## Description
Tencent's model family. Open releases exist, but licensing is mixed — same caveat as Ernie: **confirm the specific model is openly downloadable and check its terms** before relying on it. Includes strong multimodal and large MoE variants.

**Practical pick:** Verify per-model.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Smaller open variants | ~5–13 GB | 8–16GB laptop | Entry/mid (if open) |
| Large MoE flagship | Datacenter | Multi-GPU | Server-class |

## How to install

**Check first:** read the model card's license and access terms on Hugging Face.

**Hugging Face / transformers (if open):**
```python
m = "tencent/Hunyuan-...";  # use the exact current card name
```
Look for community GGUF builds for Ollama/LM Studio on smaller open variants.
