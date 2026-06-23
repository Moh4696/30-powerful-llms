# 17. OLMo (Allen AI)

**License:** Apache 2.0 · **Origin:** Allen Institute for AI / Ai2 (USA) · **Self-host:** ✅

## Description
One of only a couple of **truly open-source** families: Ai2 releases the weights **plus** the training code, the training data, and intermediate checkpoints — fully reproducible. Research-grade and competitive for its size, though it trails Qwen/DeepSeek on raw leaderboard scores. Largest is ~32B.

**Practical pick:** OLMo 2 7B / 13B (entry/mid).

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| **OLMo 2 7B** | ~5 GB | 8GB laptop | **Entry** |
| **OLMo 2 13B** | ~9 GB | 16GB laptop, RTX 3060 | **Mid** |
| OLMo 2 32B | ~20 GB | RTX 3090/4090 | Power |

## How to install

**Ollama:**
```bash
ollama run olmo2
```

**Hugging Face / transformers:**
```python
m = "allenai/OLMo-2-1124-13B-Instruct"
```
Great choice if you care about transparency, reproducibility, or studying how a model was trained.
