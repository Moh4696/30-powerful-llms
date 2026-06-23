# 13. gpt-oss (OpenAI)

**License:** Apache 2.0 · **Origin:** OpenAI (USA) · **Self-host:** ✅

## Description
OpenAI's open-weight family. Notably, it is **not** served through the OpenAI API — you download and run it yourself. The **20B** model is widely called the "16GB sweet spot"; the **120B** needs roughly 60–65 GB. Strong general reasoning with a permissive Apache 2.0 license.

**Practical pick:** gpt-oss 20B (mid/power); 120B is datacenter/workstation.

## PC / RAM recommendations (quantized)

| Variant | RAM/VRAM | Hardware | Use case |
|---|---|---|---|
| **gpt-oss 20B** | ~16 GB | 16GB GPU / 16–24GB Mac | **Sweet spot** |
| gpt-oss 120B | ~60–65 GB | High-end workstation / multi-GPU | Power / datacenter |

## How to install

**Ollama:**
```bash
ollama run gpt-oss:20b
ollama run gpt-oss:120b
```

**Hugging Face / transformers:**
```python
m = "openai/gpt-oss-20b"
```
Also available in LM Studio's model browser as ready GGUF builds.
