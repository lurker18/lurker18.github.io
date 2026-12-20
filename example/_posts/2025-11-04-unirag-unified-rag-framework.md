---
layout: post
title: "UniRAG: A Unified RAG Framework for Knowledge-Intensive Queries (Findings of EMNLP 2025)"
description: >
  An introduction to UniRAG, our Findings of EMNLP 2025 paper that unifies entity-grounded query
  decomposition, break-down reasoning and iterative query rewriting in one training-free RAG pipeline.
venue: "Findings of EMNLP 2025"
paper_year: 2025
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/unirag-unified-rag-framework.jpg
  width: 760
  height: 328
---

This post introduces our paper, **UniRAG: A Unified RAG Framework for Knowledge-Intensive Queries with Decomposition, Break-Down Reasoning, and Iterative Rewriting**, published in *Findings of EMNLP 2025*.
{:.lead}

**Authors:** Gun Il Kim, Jong Wook Kim, Beakcheol Jang (Graduate School of Information, Yonsei University; Department of Computer Science, Sangmyung University)  
**Venue:** Findings of the Association for Computational Linguistics: EMNLP 2025, pages 18795–18810  
**Links:** [Paper](https://aclanthology.org/2025.findings-emnlp.1022/) · [PDF](https://aclanthology.org/2025.findings-emnlp.1022.pdf) · [Video](https://www.youtube.com/watch?v=DFySum0LtHU)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

Retrieval-augmented generation (RAG) grounds a language model's answer in retrieved documents. For knowledge-intensive questions, three kinds of active retrieval have emerged: splitting the question into sub-queries, rewriting it, and reasoning over the retrieved evidence. Each has weaknesses when used alone.

UniRAG combines all three. It decomposes the question around its named entities, verifies every sub-fact against filtered evidence with a "Let's Break It Down" prompt, and rewrites the question when the evidence is insufficient. Everything is done by prompting, with no additional model training.

With LLaMA-3.1-8B, UniRAG reaches an exact match of 0.766 on HotPotQA and 0.778 on 2WikiMultihopQA, against 0.488 and 0.412 for the strongest baseline on each.

## Video

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5rem 0">
  <iframe src="https://www.youtube-nocookie.com/embed/DFySum0LtHU" title="EMNLP 2025 talk: UniRAG" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

Our EMNLP 2025 talk on the paper (9 minutes 59 seconds).
{:.figcaption}

## The problem

Knowledge-intensive queries depend on reliably grounded evidence: multi-hop questions spanning several documents, complex factoid questions with several independent constraints, and domain-specific questions. Existing strategies each fall short here:

- **Query decomposition** often needs substantial supervision and struggles to pick the right granularity for sub-queries.
- **Query rewriting** can hallucinate, producing inaccurate queries, and often needs large training sets.
- **Knowledge reasoning** methods, such as chain-of-thought (CoT) prompting with iterative retrieval, propagate early mistakes, are sensitive to prompt wording, and pay a high cost for repeated retrieve-and-generate cycles.

## The idea

The three strategies are complementary, so we connect them. Entities anchor the decomposition, which keeps sub-queries tied to the original question. The reasoning step checks each constraint separately rather than in a chain, so an early error does not carry through. The gaps that reasoning exposes then tell the rewriting step what to ask next.

## How it works

[![Diagram of the UniRAG pipeline with its query decomposition, retrieval reasoning and query rewriting stages](/assets/img/blog/unirag/fig1-framework-architecture.png){:width="2276" height="984" loading="lazy"}](/assets/img/blog/unirag/fig1-framework-architecture.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The whole pipeline on one example question. Entities extracted from the question guide the sub-queries (top), the retrieved and reranked evidence is reasoned over and the answer is scored (bottom right), and a rejected answer sends a rewritten question back to the start (bottom left). Figure 1 of the paper.
{:.figcaption}

### 1. Entity-grounded query decomposition

We first run named entity recognition (NER) on the question with FLERT, a pretrained tagger that also outputs confidence scores. The extracted entities (people, locations, dates, works of art, subject nouns) are passed to the LLM, which writes simple, single-hop sub-queries, each guided by one or more of those entities.

### 2. Break-down reasoning

**Relevance filtering.** We retrieve the top-*k* documents for the original question $$q$$ and for each sub-query, and take the union $$D_c$$. The mGTE reranker then gives each document a relevance score $$s(d, q)$$ between 0 and 1, and we keep only those at or above a threshold $$\theta$$:

$$
D_\theta = \{ d \in D_c \mid s(d, q) \ge \theta \}
$$

Empirically, a threshold between 0.8 and 0.9 works well.

**Retrieval reasoning.** The LLM is prompted with the phrase "Let's Break It Down". It splits the question into its components, each a distinct sub-fact or constraint, verifies each one independently against $$D_\theta$$, and aggregates the outcomes into an answer. In CoT, by contrast, each step builds on the previous one. That suits arithmetic and logical deduction, but knowledge-intensive questions are mostly conjunctions of independent constraints, which are better checked in parallel.

[![Example model response that lists three separate facts under a break-it-down heading and then combines them into a final answer](/assets/img/blog/unirag/fig2-break-down-example.png){:width="1809" height="1192" loading="lazy"}](/assets/img/blog/unirag/fig2-break-down-example.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

An intermediate response to a StrategyQA question. The model states three facts drawn from the retrieved documents one by one, then weighs them together to reach its answer. Figure 2 of the paper.
{:.figcaption}

**Confidence-based decision.** The candidate answer is scored with RAGAs, a reference-free evaluation framework for RAG pipelines (faithfulness, answer relevancy, contextual precision, contextual recall and contextual relevancy). If the overall score passes a predefined threshold, the answer is accepted.

### 3. Iterative query rewriting

Otherwise, the LLM writes a new version of the question based on its own intermediate reasoning, which acts as a short-term memory of what is still missing, and avoids the sub-queries it has already used. The rewritten question goes back to the decomposition phase.

## Experiments

**Datasets.** HotPotQA and 2WikiMultihopQA (multi-hop), StrategyQA (commonsense), MedMCQA and MedQA (biomedical), SciFact and FEVER (fact verification), LogiQA and FOLIO (logical deduction), GSM8K and MAWPS (arithmetic). We evaluate on the first 500 questions of each.

**Retrieval.** GTE as the retriever, over 2017 Wikipedia abstracts (multi-hop, commonsense, fact verification) and PubMed abstracts (biomedical). The logic and arithmetic datasets use no external knowledge base.

**Backbones.** GPT-3.5-Turbo, GPT-4o, Gemini-1.5-Flash, LLaMA-3.1-8B, Qwen-2.5-7B and Gemma-2-9B.

**Baselines.** Direct prompting, CoT, ReAct, Self-Ask, ITER-RETGEN and BlendFilter, all in retrieval settings.

| Backbone | HotPotQA (EM) | 2WikiMultihopQA (EM) | StrategyQA (ACC) |
|:---------|:--------------|:---------------------|:-----------------|
| GPT-3.5-Turbo | 0.584 / 0.498 | 0.584 / 0.424 | 0.730 / 0.700 |
| GPT-4o | 0.552 / 0.592 | 0.698 / 0.632 | 0.826 / 0.810 |
| Gemini-1.5-Flash | 0.564 / 0.548 | 0.564 / 0.472 | 0.778 / 0.760 |
| LLaMA-3.1-8B | 0.766 / 0.488 | 0.778 / 0.412 | 0.738 / 0.714 |
| Qwen-2.5-7B | 0.500 / 0.390 | 0.538 / 0.412 | 0.738 / 0.728 |
| Gemma-2-9B | 0.684 / 0.392 | 0.598 / 0.318 | 0.742 / 0.704 |

UniRAG / strongest baseline. EM is exact match, ACC is accuracy. The strongest baseline differs by cell and is most often ITER-RETGEN or Self-Ask.
{:.figcaption}

UniRAG has the best score on all three datasets for five of the six backbones. The exception is GPT-4o on HotPotQA, where ITER-RETGEN is ahead (0.592 against 0.552). The gains are largest on the multi-hop datasets, especially with LLaMA-3.1-8B and Gemma-2-9B, and much smaller on StrategyQA.

## What we learned

**The modules add up, mostly.** With LLaMA-3.1-8B, HotPotQA exact match goes from 0.346 with the reasoning prompt alone to 0.454 with decomposition, 0.548 with rewriting added, and 0.766 with reranking as well. With GPT-4o the pattern is less clean: the configuration without reranking scores higher on HotPotQA (0.570 against 0.552), and the reasoning prompt alone scores highest on StrategyQA (0.840 against 0.826 for the full pipeline).

**Breaking down beats chaining on factual tasks.** Swapping only the reasoning prompt, "Let's Break It Down" is ahead of CoT on the biomedical and fact-verification datasets. On MedQA, accuracy rises from 0.574 to 0.636 with GPT-3.5-Turbo and from 0.628 to 0.720 with LLaMA-3.1-8B. On FEVER it rises from 0.678 to 0.718 and from 0.470 to 0.562 for the same two models. On logic and arithmetic the picture is mixed: CoT is slightly ahead on GSM8K and MAWPS with GPT-3.5-Turbo and on FOLIO with LLaMA-3.1-8B.

**How many sub-queries?** With LLaMA-3.1-8B, eight sub-queries work best for the multi-hop and biomedical datasets, and ten is worse. Fact verification (SciFact, FEVER) is best with only two. GSM8K peaks at six (0.882) but still reaches 0.866 with eight.

[![Two line charts of exact match and F1 score against the number of sub-queries, for HotPotQA and 2WikiMultihopQA](/assets/img/blog/unirag/fig3-sub-query-count.png){:width="1842" height="794" loading="lazy"}](/assets/img/blog/unirag/fig3-sub-query-count.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Exact match and F1 with LLaMA-3.1-8B as the number of sub-queries grows from two to ten. On both multi-hop datasets the scores climb to a peak at eight (marked with stars) and fall back at ten. Figure 3 of the paper.
{:.figcaption}

**How many iterations?** Returns diminish quickly. With LLaMA-3.1-8B, the best maximum number of iterations is between three and five on every dataset. On MedQA, accuracy goes from 0.732 with one iteration to 0.804 with three, then drops slightly.

**Which entity extractor?** Compared with RoBERTa and LUKE by semantic textual similarity, FLERT scored highest in 10 of the 18 configurations, so we chose it.

## Limitations

The accept-or-rewrite decision relies on an external RAGAs score and a threshold, which could introduce bias or unreliable decisions through threshold sensitivity. In our experiments performance was not significantly sensitive to the threshold, so we fixed it at the best-performing value.

## Citation

```bibtex
@inproceedings{kim-etal-2025-unirag,
    title = "{U}ni{RAG}: A Unified {RAG} Framework for Knowledge-Intensive Queries with Decomposition, Break-Down Reasoning, and Iterative Rewriting",
    author = "Kim, Gun Il  and
      Kim, Jong Wook  and
      Jang, Beakcheol",
    booktitle = "Findings of the Association for Computational Linguistics: EMNLP 2025",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.findings-emnlp.1022/",
    doi = "10.18653/v1/2025.findings-emnlp.1022",
    pages = "18795--18810",
}
```
