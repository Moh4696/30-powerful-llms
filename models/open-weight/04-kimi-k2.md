# 4. Kimi K2 (Moonshot)

**License:** Modified MIT · **Origin:** Moonshot AI (China) · **Self-host:** datacenter only

## Description
Frontier-grade coding model built on a **trillion-parameter MoE** (~32B active params per token). Genuinely competitive with the best closed models on agentic coding, but it needs serious hardware to self-host (~550 GB+ even quantized).

**Practical pick:** Datacenter / multi-GPU only. For casual use, run it through a free hosted route (e.g. Groq or OpenRouter list Kimi).

## PC / RAM recommendations

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| Kimi K2 (1T MoE) | ~550 GB+ | Multi-GPU server / multi-node | Frontier coding |
| Community quants | 250 GB+ | High-end multi-GPU | Still server-class |

> 💡 There is no realistic consumer-hardware path for K2. Don't plan around running it on a laptop.

## How to install

**Hosted (recommended):** use Groq, OpenRouter (`:free` or paid), or Moonshot's own API.

**Self-host (server):** download weights from Hugging Face (`moonshotai/Kimi-K2-Instruct`) and serve with vLLM or SGLang across multiple GPUs. Expect significant setup.
