# 16. Nemotron (NVIDIA)

**License:** Open-weight (NVIDIA open model license, verify per model) · **Origin:** NVIDIA (USA) · **Self-host:** ✅

## Description
NVIDIA's family tuned for **efficient inference**. The Nemotron 3 line uses **hybrid architectures** (Mamba/SSM layers mixed with attention) to cut memory and boost throughput. Often built by refining Llama/Qwen bases with NVIDIA's data and alignment.

**Practical pick:** Varies by size — mid tier on consumer GPUs, larger variants are datacenter.

## PC / RAM recommendations (quantized Q4)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Nemotron Nano (~4–8B) | ~5–6 GB | 8GB laptop | Entry, efficient |
| Nemotron Super (~30–49B) | ~20–30 GB | RTX 3090/4090 / 2 GPU | Power |
| Nemotron Ultra (70B+) | 40 GB+ | Multi-GPU / datacenter | Flagship |

## How to install

**Ollama:**
```bash
ollama run nemotron       # check library for current tags
```

**Hugging Face / transformers:**
```python
m = "nvidia/Llama-3.1-Nemotron-70B-Instruct"   # or current Nemotron-3 card
```
NVIDIA also serves these via NIM (see hosted platform #29).
