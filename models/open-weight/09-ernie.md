# 9. Ernie (Baidu)

**License:** Mixed — verify per model · **Origin:** Baidu (China) · **Self-host:** ⚠️ depends on model

## Description
Baidu's flagship family. Some releases are openly downloadable, others are API-only — licensing is mixed. **Confirm the current flagship is actually downloadable** before planning a project around it; don't assume the headline model is open.

**Practical pick:** Verify per-model. Smaller variants land in the entry/mid tier when open.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Smaller open variants | ~5–10 GB | 8–16GB laptop | Entry/mid (if open) |
| Flagship MoE | Datacenter | Multi-GPU | API-only in practice |

## How to install

**Check first:** look up the exact model on Hugging Face and read its license + access terms.

**Hugging Face / transformers (if open):**
```python
m = "baidu/ERNIE-4.5-...";  # use the exact current card name
```
If only an API is offered, use Baidu's Qianfan platform instead of self-hosting.
