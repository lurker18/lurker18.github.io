---
layout: post
title: "Efficient LLMs: A Systematic Review of Compression and Tuning Methods (ACM CSUR 2025)"
description: >
  An introduction to our ACM Computing Surveys paper, a systematic literature review of 123
  studies on compressing and efficiently tuning large language models.
venue: "ACM Computing Surveys 2025"
paper_year: 2025
topic: efficient
thumb:
  path: /assets/img/blog/thumbs/efficient-compressing-tuning-llms-survey.jpg
  width: 760
  height: 547
---

This post introduces our survey, **Efficient Compressing and Tuning Methods for Large Language Models: A Systematic Literature Review**, published in *ACM Computing Surveys*.
{:.lead}

**Authors:** Gun Il Kim, Sunga Hwang, Beakcheol Jang (Graduate School of Information, Yonsei University)  
**Venue:** ACM Computing Surveys, Volume 57, Issue 10, Article No. 253, pages 1–39  
**Links:** [Paper](https://dl.acm.org/doi/10.1145/3728636)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

Large language models (LLMs) keep growing, and so does the cost of training and deploying them. Two families of techniques push back: **compression**, which makes a trained model smaller, and **efficient tuning**, which makes adapting or running it cheaper.

Our survey reviews both under one taxonomy. Following a systematic literature review protocol, we collected 505 articles from 2020 to 2024 and kept 123. We sort them into four compression families and three tuning families, look at where they have been applied, and close with what we learned and what remains open.

## The problem

Models such as ChatGPT and Gemini rely on massive datasets and billions of parameters. That scale raises concerns about energy efficiency, cost and accessibility, particularly for small and medium-sized enterprises and individual researchers.

[![Chart of LLMs from 2020 to 2024 placed by year and training compute, coloured by developer](/assets/img/blog/efficient-llms-survey/fig1-training-compute-growth.png){:width="3265" height="1468" loading="lazy"}](/assets/img/blog/efficient-llms-survey/fig1-training-compute-growth.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Each box is a model, placed by year and by training compute on a logarithmic axis, and coloured by developer. Between GPT-3 and the largest 2024 models the requirement grows by roughly two orders of magnitude. Figure 1 of the paper. From the published article in ACM Computing Surveys, CC BY-NC-SA 4.0.
{:.figcaption}

We compare our survey with four existing ones. What we found missing was a single study of how compression and tuning methods interact, and of how they hold up in real-world, cross-domain and cross-lingual use.

## What the survey covers

We follow the systematic literature review (SLR) procedure of Kitchenham et al., with its planning, execution and reporting stages, and ask four research questions:

- **RQ1:** What techniques exist for compressing LLMs?
- **RQ2:** What are the current trends in tuning methods?
- **RQ3:** Where are these techniques applied in the real world?
- **RQ4:** What are the key findings and implications of applying them?

We searched the ACM Digital Library, IEEE Xplore, Web of Science Master Journal, Science Direct, Google Scholar and arXiv. Included articles had to appear in a major AI or computer science venue, demonstrate a real-world application, be publicly accessible and be written in English.

The search returned 505 articles. Screening titles and abstracts left 257, and reading the full texts removed another 134, which left the 123 studies in the survey.

[![Flow diagram of the review in three columns: planning stage, execution stage and reporting stage](/assets/img/blog/efficient-llms-survey/fig2-slr-stages.jpg){:width="3265" height="1509" loading="lazy"}](/assets/img/blog/efficient-llms-survey/fig2-slr-stages.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The three stages of the review. Planning sets the research questions, search strategy and selection criteria; execution runs the search over six sites and applies the inclusion and exclusion criteria, going from 505 articles to 123; reporting follows the structure of the survey itself. Figure 2 of the paper. From the published article in ACM Computing Surveys, CC BY-NC-SA 4.0.
{:.figcaption}

## The taxonomy

The taxonomy has two branches, compression and tuning. The tables list each family with a few of the methods we discuss.

[![Tree diagram of the taxonomy: compression and tuning branches, their families, sub-types and representative methods](/assets/img/blog/efficient-llms-survey/fig3-method-taxonomy.jpg){:width="2449" height="1762" loading="lazy"}](/assets/img/blog/efficient-llms-survey/fig3-method-taxonomy.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The full taxonomy as a tree. Compression splits into four families and tuning into three, and each sub-type on the right lists the representative methods reviewed in the survey; the tables below are a shorter version of the same structure. Figure 3 of the paper. From the published article in ACM Computing Surveys, CC BY-NC-SA 4.0.
{:.figcaption}

### Compression (RQ1)

| Family | Sub-types | Example methods |
|:-------|:----------|:----------------|
| Knowledge distillation | Pretrained; white-box and black-box | DynaBERT, MiniLLM, Distilling step-by-step |
| Low-rank strategy | Approximation; decomposition | FWSVD, LoSparse, LoRD, ESPACE |
| Parameter pruning | Structured; unstructured | LLM-Pruner, SLICEGPT, SparseGPT, Wanda |
| Quantization | PTQ (weights only; weights and activations); QAT | LLM.int8(), GPTQ, SmoothQuant, BitNet |

Compression families. PTQ: post-training quantization. QAT: quantization-aware training.
{:.figcaption}

*Knowledge distillation* trains a small student model to reproduce a large teacher. For LLMs we separate white-box methods, which use the teacher's parameters, from black-box methods, which can reach the teacher only through an API.

A *low-rank strategy* factorizes a large weight matrix into smaller ones, $$W \approx UV$$, which reduces both parameters and computation.

*Parameter pruning* removes low-saliency weights. Structured pruning eliminates whole sets of computations, which improves speed. Unstructured pruning zeroes individual weights and allows a higher pruning rate, but brings little speedup because the zeros still take part in matrix operations.

*Quantization* lowers numerical precision, for example from FP32 to INT8 or INT4, either after training (PTQ) or with retraining (QAT).

Some figures from the reviewed papers: SLICEGPT compresses LLaMA-2 and OPT models by up to 25% while preserving 99% of their original performance. SparseGPT reaches up to 60% unstructured sparsity in GPT-based models without retraining. GPTQ quantizes OPT-175B and BLOOM-176B to three or four bits per parameter.

### Tuning (RQ2)

| Family | Sub-types | Example methods |
|:-------|:----------|:----------------|
| Parameter-efficient fine-tuning | Adapter; reparameterization | AdaMix, LoRA, QLoRA, DoRA |
| Query tuning | Prompt; prefix | AutoPrompt, Prompt-tuning, Prefix-tuning, P-tuning |
| Inference tuning | Specialized hardware acceleration | FlashAttention, DeepSpeed, MobileLLM |

Tuning families.
{:.figcaption}

*Parameter-efficient fine-tuning* (PEFT) updates only a small subset of parameters. Adapter tuning inserts bottleneck modules into each Transformer layer and trains only those. Reparameterization tuning centers on LoRA (low-rank adaptation), which trains a pair of rank-decomposition matrices in parallel with the existing weight matrix. We group its follow-ups into LoRA variants (such as AdaLoRA and DoRA), optimized LoRA that joins it with quantization or pruning (such as QLoRA and LoRAPrune) and utilized LoRA (such as S-LoRA and Punica).

*Query tuning* tunes prompts or prefixes instead. Prompt tuning appends a few trainable soft-prompt tokens to the input, and prefix tuning learns continuous task-specific vectors that act like virtual tokens.

*Inference tuning* targets run time: hardware-aware attention computation (FlashAttention and its successors), parallel inference systems (DeepSpeed) and on-device designs (MobileLLM).

## Key findings

**Applications (RQ3).** In medical question answering, PMC-LLaMA showed LoRA outperforming p-tuning, with nearly four times the time efficiency and three times the memory efficiency of full fine-tuning at a slight cost in accuracy. D-Pruner prunes LLaMA-2 7B to 50% sparsity and stays competitive on healthcare and legal benchmarks. LoRDCoder compresses the StarCoder-16B code model to 12.3B with a drop of about 2 points on HumanEval. Across languages, Multilingual Brain Surgeon samples its pruning calibration data in proportion to the languages in the model's training data, which retains performance for both high- and low-resource languages.

**Reflections (RQ4).** Three points stand out:

- **Efficient tuning does not remove retraining.** Tuning methods typically assume a single initial training, so new data still calls for retraining. Continual learning is a promising complement.
- **Combining compression and tuning is not free.** Pruning with LoRA (as in LoRAPrune) can cut representational capacity and lead to underfitting. Quantization with LoRA (as in LoftQ) can leave the tuned parameters too inflexible for task-specific nuances. Careful combinations help: distillation can keep the generalization ability of a larger model under compression, and pairing LoRA with a pruning method such as Wanda keeps tuning flexible.
- **Architecture matters.** Transformers handle 8-bit or 4-bit precision and the removal of redundant parts such as attention heads without substantial degradation. RNNs accumulate error under aggressive quantization and are less suited to aggressive pruning.

## Open challenges

We end with four directions for future work:

- **Scalability.** The focus here is long contexts. LongLoRA reaches a context length of 100k tokens on a single GPU, and KVQuant uses 3–4-bit quantization to scale to one million tokens on a single A100 GPU. We suggest hybrids of context partitioning, embedding optimization and quantization, together with hardware-aware design.
- **User-centric optimization.** Beyond certain compression thresholds performance degrades substantially. Adaptive strategies should let users balance compression against their own latency and accuracy requirements.
- **Long-term performance stability.** Compressed and tuned models need to keep their capabilities over time. Warm-up with incremental learning rates and rehearsal on self-synthesized data are starting points.
- **Hierarchical efficiency.** Hierarchical speculative decoding (TRIFORCE) and block-wise fine-tuning (HiFT, which reduces memory consumption by an average of 89%) point toward lightweight, modular designs.

## Citation

```bibtex
@article{kim2025efficient,
    title = {Efficient Compressing and Tuning Methods for Large Language Models: A Systematic Literature Review},
    author = {Kim, Gun Il and Hwang, Sunga and Jang, Beakcheol},
    journal = {ACM Computing Surveys},
    year = {2025},
    month = may,
    volume = {57},
    number = {10},
    articleno = {253},
    pages = {1--39},
    publisher = {Association for Computing Machinery},
    address = {New York, NY, United States},
    issn = {0360-0300},
    doi = {10.1145/3728636},
    url = {https://dl.acm.org/doi/10.1145/3728636},
}
```
