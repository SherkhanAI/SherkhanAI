<div align="center">

<img src="./assets/banner.svg" alt="Sherkhan Umurzak. LLM inference, serving, post-training. Astana, Kazakhstan." width="100%">

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/snake-dark.svg">
  <img src="./assets/snake-light.svg" alt="A golden snake eating my GitHub contributions" width="100%">
</picture>

I make large language models answer faster. At the National Bank of Kazakhstan I led LLM serving on NVIDIA H200, from benchmarks and capacity planning to production: 70B+ tokens at 99%+ uptime, on models up to ~400B parameters.

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-00AFCA?style=for-the-badge&logo=vercel&logoColor=white)](https://mycv-nine-opal.vercel.app/)
[![Hugging Face](https://img.shields.io/badge/HUGGING%20FACE-FEC50C?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/Sherkhan243)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-00AFCA?style=for-the-badge)](https://www.linkedin.com/in/sherkhan-umurzak-784626249/)
[![Email](https://img.shields.io/badge/EMAIL-FEC50C?style=for-the-badge&logo=gmail&logoColor=black)](mailto:sherkhan.umurzak@alumni.nu.edu.kz)

</div>

## Production results

| What I changed | Model | Result |
| :-- | :-- | :-- |
| MTP speculative decoding | Qwen 397B (MoE) | **2.14×** decode throughput |
| HiCache hierarchical KV cache | Qwen 35B | p95 time to first token **179 s → 44 s**, median 5.64 s → 1.93 s |
| DFlash and KV/prefix-cache tuning | Qwen 27B | **+52.6%** decode throughput |

The bank's AI platform won Best IT Project at the Kazakhstan Growth Forum 2026 (team award).

## Open source

**[parsebench](https://github.com/SherkhanAI/parsebench)** finds the best local OCR model for your own PDFs and scans, then exports the winner as Python code. It handles Kazakh and Russian, and documents stay on your machine by default.

**[lenpred](https://github.com/SherkhanAI/lenpred)** predicts answer length so vLLM can serve short requests first while limiting how long big ones wait. In a replay simulator at 1.4× overload, it cut median time to first token by 38% against first-come-first-served, for a 32% higher p99.

**[Nemotron-3.5-Transcribe-kk](https://huggingface.co/Sherkhan243/Nemotron-3.5-Transcribe-kk-v2)** is a 30B speech model fine-tuned on ~1,200 hours of Kazakh. Word error rate: 14.3% on KSC2, 8.5% on FLEURS.

**[kaz-translation-cpo](https://github.com/SherkhanAI/kaz-translation-cpo)** is a preference-optimization training pipeline for Kazakh, Russian and English translation.

**[RU+KK document parsing arena](https://huggingface.co/spaces/Sherkhan243/ru-kk-doc-parsing-arena)** compares 12 models on Russian and Kazakh financial documents.

## Stack

| Area | Tools |
| :-- | :-- |
| **Inference** | vLLM, SGLang, LiteLLM, Ray Serve, speculative decoding, KV caching, FP8/INT8/INT4 quantization |
| **Training** | PEFT, QLoRA, SFT, DPO, GRPO, CPO, Unsloth, NeMo |
| **Platform** | Python, FastAPI, Kubernetes, Docker, ArgoCD, Prometheus, Grafana, DCGM |
| **Agents** | LangGraph, MCP, RAG, DeepEval, Ragas |

Open to remote work and relocation. I speak Russian, Kazakh and English.
