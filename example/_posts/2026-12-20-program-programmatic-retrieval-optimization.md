---
layout: post
title: "PROGRAM: Program-Guided Retrieval for RAG (Findings of ACL 2026)"
description: >
  An introduction to PROGRAM, our Findings of ACL 2026 paper that treats retrieval as the
  execution of reasoning programs, then prunes them with a statistical test.
venue: "Findings of ACL 2026"
paper_year: 2026
paper_date: 2026-07-02
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/program-programmatic-retrieval-optimization.jpg
  width: 760
  height: 554
---

This post introduces our paper, **PROGRAM: Programmatic Retrieval Optimization with Generative Reasoning and Augmented Multi-queries**, published in *Findings of ACL 2026*.
{:.lead}

**Authors:** Gun Il Kim, Jungkyu Shin, Jong Wook Kim, Beakcheol Jang (Yonsei University and Sangmyung University)  
**Venue:** Findings of the Association for Computational Linguistics: ACL 2026, pages 21685–21699  
**Links:** [Paper](https://aclanthology.org/2026.findings-acl.1090/) · [PDF](https://aclanthology.org/2026.findings-acl.1090.pdf) · [Code](https://github.com/lurker18/PROGRAM) · [Video](https://www.youtube.com/watch?v=EHYyh5yXc5o)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

Retrieval-augmented generation (RAG) usually treats retrieval as one kind of operation: find the passages most similar to the question. PROGRAM starts from a different observation. A comparison question, a temporal question and a diagnosis question each need a *different kind* of evidence, so each should be retrieved in a different way.

PROGRAM therefore asks the LLM to pick the reasoning "programs" a question calls for, writes a tailored sub-query for each program, keeps only the programs whose retrieved evidence holds up under a statistical test, and answers from the reranked evidence of the survivors.

Across five benchmarks and four LLM backbones, this gives up to a 24% relative improvement on HotPotQA and 13.2% on MedQA over strong baselines such as FLARE, ProbTree and Self-RAG.

## Video

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5rem 0">
  <iframe src="https://www.youtube-nocookie.com/embed/EHYyh5yXc5o" title="ACL 2026 talk: PROGRAM" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

Our ACL 2026 talk on the paper (9 minutes 30 seconds).
{:.figcaption}

## The problem: retrieval without logical structure

Active RAG methods already decide *when* to retrieve. FLARE triggers retrieval when the model produces low-confidence tokens, and Self-RAG trains the model to emit reflection tokens that critique its own output. Both are driven by token-level confidence and generic semantic matching, and neither has a high-level structure that says *what* to retrieve and *how*.

That is a real gap for multi-hop questions. A causal comparison needs evidence about several cause–effect relationships that can then be contrasted. A symptom-analysis question needs a diagnosis and its treatment plan. Treating both as the same similarity search ignores the logical shape of the question.

## The idea: retrieval as program execution

Inspired by programmatic reasoning (Program-of-Thoughts, PAL), we apply "programmatic thinking" to the retrieval step itself. A question is mapped to one or more **program types**, and each program type produces its own sub-query and gathers its own evidence.

[![Example of PROGRAM on a 2WikiMultihopQA question](/assets/img/blog/program/program-example.png){:width="1723" height="1616" loading="lazy"}](/assets/img/blog/program/program-example.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

An example from 2WikiMultihopQA with Mistral. Three active programs (Entity Linking, Relation Extraction, Simple Fact) each issue their own sub-query, and their evidence is reranked before the final chain-of-thought answer.
{:.figcaption}

The program types come from a predefined library with two groups:

| Group | Program types |
|:------|:--------------|
| Basic | Simple Fact, ArgMax, ArgMin, Logical (AND), Logical (OR), Causal, Comparison, Temporal, Count, Filter |
| Advanced | Multi-hop, Entity-Linking, Relation Extraction, Bridge Entity, Diagnosis, Symptom Analysis, Treatment Reasoning, Medical Condition, Domain-Specific, Multi-Task, Causal Chain, Scientific Reasoning, Knowledge Integration, Analogical Reasoning, Hypothesis Testing |

The Basic group covers fundamental reasoning operations. The Advanced group covers more specialized and domain-specific reasoning, for example the medical program types used for MedQA.

## How PROGRAM works

[![Overall process of the PROGRAM framework](/assets/img/blog/program/program-framework.png){:width="3099" height="2262" loading="lazy"}](/assets/img/blog/program/program-framework.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The three stages of PROGRAM: Program-Type Selection, Iterative Active Program Pruning, and Final Answer Generation.
{:.figcaption}

### 1. Program-Type Selection (PTS)

Given a question $$Q$$, the LLM selects as many relevant program types as it needs from the library. For each selected program $$p_i$$ it generates several candidate sub-queries. We then score every candidate $$c_j$$ with two metrics:

- **Information Gain** $$S_{IG}$$: the KL divergence between the evidence distribution given the candidate and program, and the evidence distribution given the program alone. It measures how much *new* information the candidate brings.
- **Semantic Score** $$S_{sem}$$: the semantic alignment between the candidate and the original question, which keeps the sub-query from drifting away from what the user asked.

The candidate with the highest summed score becomes the program's final sub-query:

$$
c^{*} = \arg\max_{c_j \in C_i} \big( S_{IG}(c_j) + S_{sem}(Q, c_j) \big)
$$

### 2. Iterative Active Program Pruning (IAPP)

Each program retrieves documents with its sub-query and receives a **Support Score**: the semantic similarity between the sub-query and the documents it has accumulated so far.

Then, for up to $$T$$ iterations:

1. We look at the distribution of Support Scores across all current programs and apply a statistical *t*-test. Programs whose retrieval quality is not statistically significant relative to the group are eliminated. The survivors are the **Active Programs**, reasoning paths that the retrieved evidence has actually validated.
2. For each Active Program, the LLM judges whether the accumulated documents are sufficient to answer the question. If they are, the program is **locked**: it stays in the active set but stops retrieving. If not, it retrieves more documents and adds them to its evidence.

The loop ends when the maximum number of iterations is reached or only one Active Program remains.

### 3. Final Answer Generation (FAG)

We pool the accumulated documents from all remaining Active Programs, both running and locked. A reranker reorders this pool by relevance to the original question, and the top-*k* documents go to the answer generator, which uses few-shot chain-of-thought prompting to produce the final answer.

## Experiments

**Datasets.** HotPotQA and 2WikiMultihopQA (multi-hop), ARC-Challenge (commonsense), MMLU-Pro (scientific) and MedQA (biomedical). Following prior work, we evaluate on the first 500 questions of each dataset.

**Retrieval.** GTE as the retriever, over 2017 Wikipedia abstracts for the multi-hop, commonsense and scientific tasks and over a PubMed abstract corpus for MedQA.

**Backbones.** GPT-4o-mini, Gemma-2-9B, Qwen-2.5-7B and Mistral-Small-24B (all instruction-tuned).

**Baselines.** Direct prompting, CoT, IRCoT, FLARE, ProbTree, Self-RAG and SeaKR.

The table compares PROGRAM with the strongest baseline for each dataset and backbone. Each cell reads *PROGRAM / best baseline*, in % (F1 for the multi-hop datasets, accuracy for the others).

| Dataset | Gemma-2-9B | GPT-4o-mini | Qwen-2.5-7B | Mistral-Small-24B |
|:--------|:-----------|:------------|:------------|:------------------|
| HotPotQA (F1) | 59.1 / 47.7 | 64.2 / 58.8 | 53.0 / 51.7 | 63.5 / 56.7 |
| 2WikiMultihopQA (F1) | 56.4 / 46.7 | 61.1 / 59.8 | 58.0 / 53.9 | 66.1 / 61.5 |
| ARC-Challenge | 90.2 / 88.2 | 95.2 / 92.0 | 92.6 / 88.8 | 93.4 / 93.4 |
| MMLU-Pro | 60.2 / 58.8 | 77.6 / 72.8 | 60.8 / 60.8 | 74.0 / 76.0 |
| MedQA | 59.2 / 58.2 | 82.2 / 76.8 | 54.8 / 54.6 | 82.4 / 72.8 |

PROGRAM / strongest baseline. The strongest baseline differs by cell and is usually ProbTree, Self-RAG or SeaKR.
{:.figcaption}

PROGRAM is ahead in 17 of the 20 settings and tied in two (MMLU-Pro with Qwen-2.5-7B, ARC-Challenge with Mistral-Small-24B). A few things stand out:

- **Multi-hop reasoning.** With Gemma-2-9B on HotPotQA, PROGRAM reaches 59.1 F1 against 47.7 for Self-RAG, a 24.0% relative gain. GPT-4o-mini with PROGRAM reaches 64.2 F1, the highest HotPotQA score among all backbones we tested.
- **Domain adaptability.** On MedQA with Mistral-Small-24B, PROGRAM reaches 82.4% accuracy, nearly 10 points above ProbTree (72.8%). The Advanced program types such as Diagnosis and Treatment Reasoning are what carry over to this domain.
- **Smaller models benefit.** The program structure acts as a logic scaffold for compact models: Qwen-2.5-7B reaches 92.6% on ARC-Challenge, compared with 88.8% for ProbTree and 79.0% for SeaKR.
- **MMLU-Pro is the hardest case.** Gains there are marginal, and with Mistral-Small-24B ProbTree stays ahead. MMLU-Pro requires computation over LaTeX-formatted equations as well as scientific knowledge, which is a known weakness of LLMs in mathematical reasoning rather than a retrieval problem.

## What the ablations show

**All three stages are needed.** With GPT-4o-mini on HotPotQA, the full framework scores 0.642 F1. Using only Program-Type Selection gives 0.317, only pruning gives 0.333, and even the two together give 0.342. The reranker works as a noise gate: without it, the varied evidence collected during pruning overwhelms the model.

**More program types cost latency.** On MMLU-Pro with Gemma-2-9B, accuracy goes from 59.2% (Basic only) to 61.2% (Basic + Advanced) to 62.4% (all types), at about 2.2× and 5.1× the latency of Basic only. Selecting only the high-utility programs is the better trade-off.

**Reranking matters, the reranker type does not.** Switching reranking on raises HotPotQA exact match from 0.420 to 0.472 with Qwen-2.5-7B. Among Bi-Encoder, ColBERT and Cross-Encoder rerankers, no architecture wins consistently.

**Several programs beat a single best program.** Answering from all surviving programs gives 62.4% on MMLU-Pro, against 61.2% when only the top-scoring program is kept. Evidence from several validated reasoning paths gives richer context than one path alone.

**Sensible defaults.** Performance peaks at 7 iterations and at 10 candidate sub-queries per program, and declines beyond both.

## Limitations

The program-type library is designed by hand, so it may miss effective reasoning paths in domains we have not explored yet, such as financial, visual and table question answering. Testing PROGRAM on those domains is future work.

## Citation

```bibtex
@inproceedings{kim-etal-2026-program,
    title = "{PROGRAM}: Programmatic Retrieval Optimization with Generative Reasoning and Augmented Multi-queries",
    author = "Kim, Gun Il  and
      Shin, Jungkyu  and
      Kim, Jong Wook  and
      Jang, Beakcheol",
    booktitle = "Findings of the Association for Computational Linguistics: ACL 2026",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.findings-acl.1090/",
    doi = "10.18653/v1/2026.findings-acl.1090",
    pages = "21685--21699",
}
```
