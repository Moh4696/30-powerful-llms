# 2. DeepSeek

**License:** MIT · **Origin:** DeepSeek (China) · **Self-host:** ✅ (distills) / datacenter (full)

## Description
Reasoning-heavy family that returns an explicit chain-of-thought before its final answer — great for math, logic, and step-by-step problems. The headline model **R1** is a 671B Mixture-of-Experts (datacenter only, ~370 GB even quantized).

> ⚠️ The small `deepseek-r1:7b` / `14b` tags you see in Ollama are **distillations** of Qwen and Llama fine-tuned on R1's reasoning traces — not the real 671B model. They're still excellent, just know what you're running.

**Practical pick:** R1 distill 14B (mid) or 32B (power). The full V4/R1 is datacenter-class.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| R1 distill 1.5B | ~2 GB | Any laptop | Tiny reasoning |
| R1 distill 7B/8B | ~5–6 GB | 8GB laptop | Entry reasoning |
| **R1 distill 14B** | ~10 GB | 16GB laptop, RTX 3060 | **Mid — sweet spot** |
| **R1 distill 32B** | ~20 GB | RTX 3090/4090, 32GB Mac | **Power** |
| R1 distill 70B | ~43 GB | 2×24GB GPU, 64GB Mac | Workstation |
| Full R1 671B MoE | ~370 GB+ | Datacenter / multi-node | Flagship |

## How to install

**Ollama (distills):**
```bash
ollama run deepseek-r1:14b   # mid
ollama run deepseek-r1:32b   # power
```

**Hugging Face / transformers:**
```python
m = "deepseek-ai/DeepSeek-R1-Distill-Qwen-14B"
```
For the full R1, use vLLM or SGLang on a multi-GPU node — not consumer hardware.
