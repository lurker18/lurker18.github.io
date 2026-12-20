---
layout: post
title: "Lightweight LLMs: A Survey from Compression to Fast Inference (Under Review, 2026)"
description: >
  An introduction to our survey of lightweight techniques for large language models: a
  five-family taxonomy and a controlled comparison on two LLaMA models.
venue: "IEEE Computational Intelligence Magazine (under revision)"
paper_year: 2026
topic: efficient
thumb:
  path: /assets/img/blog/thumbs/lightweight-llms-survey.jpg
  width: 760
  height: 713
---

This post introduces our survey, **A Survey on Lightweight Large Language Models: From Model and Memory Compression to Efficient Adaptation and Fast Inference**, currently under revision at *IEEE Computational Intelligence Magazine*.
{:.lead}

**Authors:** Gun Il Kim, Sunga Hwang, Beakcheol Jang  
**Status:** Under revision at IEEE Computational Intelligence Magazine
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

Large language models (LLMs) are expensive to store, run and adapt, and the research on making them lighter is spread over sub-fields that recent surveys mostly cover one at a time.

Our survey places this work under one taxonomy of five families, each defined by the object it optimizes. We also apply representative quantization, pruning and fine-tuning methods to two LLaMA models under a single protocol and measure the trade-offs ourselves. In that setting, 4-bit quantization gives the best balance of memory and quality, and 3-bit is where quality breaks down.

## The problem

Deploying LLMs in resource-constrained environments runs into three bottlenecks: a large memory footprint, high computational demand and significant energy cost.

We compare our survey with nine earlier ones. The older surveys predate the current generation of billion-scale, long-context models, so they miss recent work on sparse attention and on the key-value (KV) cache, the key and value states of all previous tokens that a model stores while it generates. The newer surveys each go deep on a single sub-area. None of them both unifies attention-, parameter-, memory-, adaptation- and systems-level techniques in one taxonomy and adds original experiments run under an identical protocol.

## What the survey covers

We ask five research questions: three on the techniques themselves, one on the empirical trade-offs of choosing a technique for a deployment scenario, and one on the long-term stability of compressed models.

We collected papers from six sources, including IEEE Xplore, the ACL Anthology and arXiv, with a search window from January 2022 through July 2026. We prioritized peer-reviewed venues and excluded work that targets only encoder-only pretrained language models. The final bibliography has 110 references: 91 primary studies, 9 prior surveys, 7 background works and 3 benchmark papers.

## The taxonomy

| Family | What it optimizes | Techniques covered |
|:-------|:------------------|:-------------------|
| Attention and architecture efficiency | The cost of self-attention itself | Attention factorization; fixed-pattern and learnable-pattern sparse attention |
| Parameter and model compression | The parameter count or structure of the trained network | Knowledge distillation; pruning; low-rank decomposition; MoE expert compression |
| Runtime memory compression | The memory footprint at run time, with the architecture fixed | Quantization; KV-cache compression and management |
| Efficient adaptation | Trainable parameters and optimizer memory | LoRA, QLoRA, LoftQ, PEQA |
| Systems and decoding acceleration | Inference speed, with the trained model unchanged | IO-aware attention kernels; paged KV-cache management; speculative decoding |

The five families of the taxonomy. MoE: mixture of experts.
{:.figcaption}

Quantization, which stores weights or activations at lower numerical precision, changes bit-width and not model structure, so we treat it as runtime memory compression. Parameter-efficient fine-tuning (PEFT), which freezes most parameters and trains a small fraction, does not shrink the base model, so it is a family of its own.

The direction of each family, briefly:

- **Attention.** Work has moved from training-time sparsity with fixed or learned patterns toward natively trainable sparse designs and inference-time methods that build the sparse structure on the fly.
- **Model compression.** The trend runs from unstructured, one-shot parameter removal toward structured, hardware-friendly compression. In mixture-of-experts models only a few experts are active per token, and compressing the experts has become a research axis of its own.
- **Runtime memory.** A 70-billion-parameter model held in FP16 needs roughly 140GB for its weights alone. Quantization has moved from 8-bit post-training schemes toward 2 to 4-bit schemes that protect outlier values.
- **Adaptation.** LoRA (low-rank adaptation) trains a pair of small matrices beside each frozen weight matrix. QLoRA does the same on a frozen 4-bit base.
- **Systems.** In speculative decoding, a small draft model proposes several tokens and the target model verifies them in one parallel pass, giving 2 to 3x wall-clock speedups without quality loss.

Two of these families are easier to see than to describe. The first is sparse attention, which computes only part of the full token-by-token attention grid.

[![Five square attention grids side by side, each with a different pattern of filled cells, labelled LongNet, StreamingLLM, LM-Infinite, MInference and XAttention](/assets/img/blog/lightweight-llms/fig1-sparse-attention-masks.png){:width="2570" height="811" loading="lazy"}](/assets/img/blog/lightweight-llms/fig1-sparse-attention-masks.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Five sparse attention patterns from recent LLMs, each drawn as a grid of which tokens attend to which. The filled cells differ from method to method, from dilated blocks to a sliding window with a few cached first tokens to vertical and diagonal lines, but every pattern leaves much of the grid empty. Figure 1 of the paper.
{:.figcaption}

The second is the KV cache, the object that the runtime-memory and systems families both work on.

[![Two stacked diagrams: self-attention computed from the query, key and value of every input token, and self-attention where the keys and values of earlier tokens sit in a KV cache and only the new tokens are processed](/assets/img/blog/lightweight-llms/fig3-kv-caching.png){:width="2364" height="2219" loading="lazy"}](/assets/img/blog/lightweight-llms/fig3-kv-caching.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Self-attention without a KV cache (top) and with one (bottom). With the cache, the keys and values of earlier tokens are kept from previous steps and only the new tokens are processed, so each step loads and writes less memory. Figure 3 of the paper.
{:.figcaption}

## Key findings

Results quoted from different papers come from different models, datasets and hardware, so they are not directly comparable. We therefore ran our own comparison.

**Setup.** The base models are LLaMA-3.1-8B and the smaller LLaMA-3.2-3B, on a single GPU with 96 GB of memory. We compare an FP16 baseline with post-training quantization (LLM.int8(), GPTQ, NF4), one-shot pruning (SparseGPT and Wanda at 50% unstructured sparsity, Wanda at 2:4 semi-structured sparsity) and PEFT (LoRA and QLoRA). The table reports average zero-shot accuracy over HellaSwag, ARC-Easy and WinoGrande, weight memory on the GPU and decode throughput.

| Technique | Accuracy (%) | Weights (GB) | Tokens/s |
|:----------|:-------------|:-------------|:---------|
| FP16 baseline | 78.7 / 72.7 | 14.96 / 5.98 | 70.1 / 105.2 |
| LLM.int8() (8-bit) | 78.3 / 72.4 | 8.46 / 3.36 | 21.0 / 21.9 |
| GPTQ (4-bit) | 77.1 / 71.5 | 5.34 / 2.10 | 41.7 / 48.8 |
| NF4 (4-bit) | 77.8 / 72.5 | 5.21 / 2.05 | 44.6 / 51.4 |
| GPTQ (3-bit) | 71.4 / 64.5 | 4.52 / 1.77 | 37.3 / 50.0 |
| SparseGPT (50%) | 72.0 / 65.0 | 14.96 / 5.98 | 70.1 / 105.2 |
| Wanda (50%) | 70.1 / 63.6 | 14.96 / 5.98 | 70.1 / 105.2 |
| Wanda (2:4) | 56.5 / 49.8 | 14.96 / 5.98 | 70.1 / 105.2 |
| LoRA | 78.4 / 73.1 | 15.01 / 6.02 | 70.1 / 105.2 |
| QLoRA | 77.6 / 72.5 | 7.22 / 2.82 | 44.6 / 51.4 |

Each cell reads LLaMA-3.1-8B / LLaMA-3.2-3B. LoRA and QLoRA are fine-tuning methods, listed for reference and not as compression.
{:.figcaption}

- **Quantization has the strongest memory-quality trade-off, down to 4 bits.** At 8B, 8-bit costs 0.4 accuracy points, and 4-bit GPTQ and NF4 shrink the weights by roughly 2.8x for a drop of 0.9 to 1.6 points. At 3 bits accuracy falls by 7.3 points at 8B and 8.2 points at 3B, so we treat 4-bit as the practical floor.
- **Quantization did not make decoding faster here.** In our setup, the 4-bit 8B models decode at 41.7 and 44.6 tokens per second, against 70.1 for FP16.
- **Pruning gives up more quality per unit of compression.** At 50% sparsity SparseGPT beats Wanda at both scales, and the rigid 2:4 pattern collapses accuracy to 56.5 and 49.8. The pruned weights are stored densely, so without dedicated sparse kernels there is no memory saving.
- **PEFT stays near the baseline.** LoRA and QLoRA update under 0.3% of the parameters, and QLoRA does so on a 4-bit base.
- **The smaller model is more sensitive.** 3-bit quantization and 2:4 sparsity both degrade the 3B model more than the 8B model.

For deployment, this points to 4-bit quantization where memory dominates, QLoRA for cheap adaptation, pruning only when a sparse-aware runtime is available, and sparse attention and KV-cache methods for long contexts.

The scope is limited: two models from one family, one GPU, one evaluation suite and a single run per configuration, with no standard deviations. Validating the orderings on other model families, other hardware and repeated runs is future work.

## Open challenges

We close with six directions:

- **Hybrid compression.** How to allocate a global compression budget across stacked techniques and layers is open.
- **MoE expert compression at scale.** Criteria for expert redundancy and the interaction of expert pruning with quantization are largely unexplored.
- **Unified KV-cache management.** Eviction, head-level allocation, low-rank projection and quantization each attack the cache in isolation, and no controller composes them.
- **Hardware-algorithm co-design.** Compression formats should be designed together with emerging FP8 and FP4 hardware.
- **Capability preservation.** Compression can erode reasoning, multilingual and safety capabilities in ways that perplexity does not reveal.
- **Standardized evaluation and maintenance.** Benchmarks should report accuracy, memory, latency and measured energy. How to keep updating an already pruned or quantized model without reversing its efficiency gains remains open.

## Citation

```bibtex
@misc{kim2026lightweight,
    title = {A Survey on Lightweight Large Language Models: From Model and Memory Compression to Efficient Adaptation and Fast Inference},
    author = {Kim, Gun Il and Hwang, Sunga and Jang, Beakcheol},
    year = {2026},
    note = {Under revision at IEEE Computational Intelligence Magazine},
}
```
