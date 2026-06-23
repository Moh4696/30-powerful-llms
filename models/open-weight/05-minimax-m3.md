# 5. MiniMax M3

**License:** Open-weight · **Origin:** MiniMax (China) · **Self-host:** datacenter-class

## Description
Multimodal model handling **text + image + video**, with a **1M-token context** window and the MSA (MiniMax Sparse Attention) architecture. Coding-focused and built for long-context, agentic workloads.

**Practical pick:** Datacenter-class to run at full precision. Check Ollama / Hugging Face for quantized community builds before assuming you can run it locally.

## PC / RAM recommendations

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| MiniMax M3 (full) | 200 GB+ | Multi-GPU / datacenter | Multimodal + long context |
| Community quants | Varies | High-end workstation | Experimental |

## How to install

**Hosted:** MiniMax offers its own API; some aggregators list it too.

**Hugging Face:**
```python
m = "MiniMaxAI/MiniMax-M3"   # confirm exact card name; serve with vLLM/SGLang
```
Search Ollama's library and Hugging Face for community GGUF/quantized builds if you want to try it on a workstation.
