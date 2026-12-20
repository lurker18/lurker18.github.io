---
layout: post
title: "GREMS: Global Reranking with Multiple Search for Zero-Shot Dense Retrieval (Under Review, 2026)"
description: >
  An introduction to GREMS, which runs one search per LLM-written hypothetical document and then
  reranks every candidate against the original query to curb query drift.
venue: "ACM TKDD (under revision)"
paper_year: 2026
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/grems-global-reranking-multiple-search.jpg
  width: 760
  height: 287
---

This post introduces our paper, **Global Reranking With Multiple Search on Retrieval Augmented Large Language Models**, currently under revision at *ACM Transactions on Knowledge Discovery from Data (TKDD)*.
{:.lead}

**Authors:** Gun Il Kim, Sunga Hwang, Jong Hyeon Choi, Beakcheol Jang  
**Status:** Under revision at ACM Transactions on Knowledge Discovery from Data (TKDD)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

A popular way to improve zero-shot dense retrieval is to let an LLM write a hypothetical answer document and search with that instead of the raw query. The catch is that the rewritten query can move away from what the user asked.

GREMS (Global Reranking with Multiple Search) has two stages. It first runs a separate search for every hypothetical document, so the candidate pool is diverse. It then scores every candidate against the *original* query with a cross-encoder and reranks by a weighted sum of both signals.

On the TREC Deep Learning 2019 and 2020 benchmarks (DL19 and DL20), the best GREMS results improve on the strongest baselines by 10.92% in MAP (mean average precision) and 3.88% in nDCG@10 (normalised discounted cumulative gain at rank 10) on DL19, and by 20.32% and 6.25% on DL20.

## The problem: query drift

HyDE asks an LLM to write hypothetical documents that answer the query, averages their embeddings into one vector and searches with it. Later methods such as Query2doc, LameR, InteR, CSQE and Word2Passage (W2P) build on it.

Expansion has a known side effect. The generated text can add noise and dilute the original intent, which sometimes makes retrieval worse. This is known as **query drift**, and it persists with LLM-based expansion. Our paper shows a concrete case: for a question about where the TV show Shameless is filmed, one generated document answers Chicago, while another claims that most filming happens in Los Angeles.

## The idea: search widely, then return to the original query

Earlier work reduced drift by reusing the original query. We apply the same principle to LLM-based expansion with two moves:

- Keep every hypothetical document as its own search query instead of averaging them, so each contributes its own wording and knowledge.
- Re-anchor on the original query afterwards, so candidates pulled in by a noisy hypothetical document are pushed down.

## How GREMS works

[![Diagram of the two GREMS stages: Multiple Search on the left and Global Reranking on the right](/assets/img/blog/grems/fig1-grems-framework.png){:width="2190" height="827" loading="lazy"}](/assets/img/blog/grems/fig1-grems-framework.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The whole pipeline. On the left, the original query and the LLM-written hypothetical documents are encoded and each one runs its own search, giving every retrieved document a local score. On the right, a cross-encoder scores each candidate against the original query, the two scores are combined, and the top 1000 are kept. Figure 1 of the paper.
{:.figcaption}

### 1. Multiple Search

The LLM is instructed to write a paragraph that answers the query, and generates $$N$$ hypothetical documents. The original query and the $$N$$ documents are each embedded with an unsupervised contrastive encoder, which gives $$N + 1$$ search vectors.

Each vector runs an independent search and returns its top-$$k$$ documents, scored by the inner product of the embeddings: the **local similarity score**. A document returned by several searches is kept once, with its local scores averaged.

### 2. Global Reranking

A cross-encoder (a model that reads two texts together and outputs a relevance score between 0 and 1) scores each candidate against the original query. This is the **original similarity score**. Because inner products are unbounded, both scores are min-max normalised to the range 0 to 1 and then combined into the **global similarity score**:

$$
\mathrm{GSS}_j = (1 - w)\,\mathrm{LSS}^{\mathrm{norm}}_j + w\,\mathrm{OSS}^{\mathrm{norm}}_j
$$

Here $$w$$ is the weight of the original query. The top 1000 documents by global score are the final result.

| Score | Compares | Computed by |
|:------|:---------|:------------|
| Local (LSS) | Search vector and candidate | Inner product of embeddings |
| Original (OSS) | Original query and candidate | Cross-encoder |
| Global (GSS) | Both of the above | Weighted sum after normalisation |

The three scores used by GREMS.
{:.figcaption}

[![Four panels showing how the local, original and global similarity scores are computed and then used to rerank documents](/assets/img/blog/grems/fig2-similarity-scores.png){:width="2190" height="538" loading="lazy"}](/assets/img/blog/grems/fig2-similarity-scores.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

How the three scores fit together, with illustrative numbers. In the last panel, document C has a lower local score than document B but a higher original score, so it ends up with the higher global score and is ranked first. Figure 2 of the paper.
{:.figcaption}

## Experiments

**Datasets.** DL19 and DL20, built on MS MARCO passages, for general retrieval, and six datasets from the BEIR benchmark for domain-specific retrieval: SciFact, ArguAna, TREC-COVID, FiQA, DBPedia and TREC-News.

**Models.** GPT-3.5-Turbo and LLaMA-3.1 (405B) as generators, with MiniLM (L6 and L12) and BCE ReRanker (Base) as cross-encoders.

**Defaults.** $$N = 8$$ hypothetical documents, $$k = 1000$$ documents per search and $$w = 0.8$$.

**Baselines.** HyDE, Query2doc, LameR, InteR, CSQE and W2P.

Each cell in the table reads *DL19 / DL20*. A dash means the value is not reported.

| Method | MAP | nDCG@10 | Recall@1000 |
|:-------|:----|:--------|:------------|
| HyDE | 0.418 / 0.382 | 0.613 / 0.579 | 0.880 / 0.844 |
| Query2doc | - | 0.749 / 0.725 | - |
| LameR | 0.472 / 0.456 | 0.691 / 0.648 | 0.899 / 0.887 |
| InteR | 0.500 / 0.468 | 0.683 / 0.635 | 0.893 / 0.888 |
| CSQE | 0.472 / 0.465 | 0.673 / 0.662 | 0.885 / 0.891 |
| W2P | - | 0.697 / 0.641 | - |
| GREMS, GPT-3.5-Turbo | 0.5506 / 0.554 | 0.7781 / 0.7703 | 0.8991 / 0.9029 |
| GREMS, LLaMA-3.1 | 0.5546 / 0.5564 | 0.7771 / 0.7687 | 0.9119 / 0.9009 |

DL19 / DL20 results. Both GREMS rows use the MiniLM (L6) cross-encoder.
{:.figcaption}

With a MiniLM cross-encoder, GREMS is ahead of every baseline on MAP and nDCG@10 on both benchmarks. The cross-encoder matters, though: with BCE ReRanker (Base) and GPT-3.5-Turbo, DL19 nDCG@10 is 0.7294, below Query2doc's 0.749.

**Domain-specific retrieval (nDCG@10).** The picture is mixed. GREMS is clearly best on FiQA (39.0, against 27.3 for HyDE, the best baseline) and DBPedia (48.9, against 42.4 for Query2doc). It is not the best on the other four: LameR leads on SciFact (73.5 against our 73.1) and TREC-COVID (75.8 against 74.4), InteR on TREC-News (52.8 against 48.2), and HyDE on ArguAna (46.6 against 40.0). Averaged over the six datasets, the best GREMS configuration reaches 51.8, against 50.8 for LameR.

**Downstream generation.** We also fed the top 5 or top 10 retrieved documents to both LLMs for question answering (FiQA), summarisation (CNN/DailyMail, retrieving from TREC-News) and fact verification (SciFact), and compared with direct prompting and HyDE. GREMS is best or tied in every setting except SciFact with 10 documents and GPT-3.5-Turbo, where HyDE reaches 0.7540 accuracy against 0.7460. The margins are often small.

## What we learned

**The original query deserves most of the weight.** An original-to-local ratio of 8:2 gave the best average performance. Weighting the original query even more loses the benefit of expansion, and weighting it less lets the noise back in.

[![Line charts for DL19 and DL20 of Recall@1000, nDCG@10 and MAP as the original-to-local weight ratio goes from 10:0 to 0:10](/assets/img/blog/grems/fig4-weight-ratio.png){:width="2181" height="1041" loading="lazy"}](/assets/img/blog/grems/fig4-weight-ratio.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Retrieval quality on DL19 and DL20 as the weight shifts from the original query (left end) to the hypothetical documents (right end), with GPT-3.5-Turbo and MiniLM (L6). MAP and nDCG@10 are highest around 8:2 and fall steadily once the local score gets more weight; Recall@1000 holds up longer before it drops too. Figure 4 of the paper.
{:.figcaption}

**A fixed weight beats an adaptive one.** We tried setting $$w$$ per query from an LLM's rating of query difficulty. The fixed $$w = 0.8$$ was better on every dataset we tested: DL19 MAP was 0.5538 against 0.4923, and FiQA nDCG@10 was 38.7 against 20.3.

**More hypothetical documents bring little.** Going from $$N = 8$$ to $$N = 12$$ on DL19 adds 0.0049 MAP and 0.0031 nDCG@10, at a 34.49% higher time to first token (TTFT).

[![Line charts for DL19 and DL20 of Recall, nDCG and MAP as the number of hypothetical documents N and the number of retrieved documents k are varied, with HyDE shown for comparison](/assets/img/blog/grems/fig3-n-k-variation.png){:width="2157" height="1176" loading="lazy"}](/assets/img/blog/grems/fig3-n-k-variation.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Recall, nDCG and MAP on DL19 and DL20 when $$N$$ goes from 4 to 12 (top axis) or $$k$$ from 750 to 1750 (bottom axis), with GPT-3.5-Turbo and MiniLM (L6). The GREMS curves are almost flat, and they stay above the grey HyDE lines for every metric. Figure 3 of the paper.
{:.figcaption}

**The extra cost is moderate.** With LLaMA-3.1 (405B), GREMS adds roughly 1 to 3 seconds of TTFT over HyDE on DL19 and DL20, while nDCG@10 rises from 0.6063 to 0.7581 on DL19 and from 0.5795 to 0.7378 on DL20. In that same comparison HyDE is marginally ahead on SciFact (0.6953 against 0.6944) and TREC-News (0.4652 against 0.4525).

## Limitations

Performance is not yet consistent across domains, as the BEIR results show. Adapting the cross-encoder to the characteristics of each dataset is one direction for future work.

The weight $$w$$ was set experimentally and may not be optimal for every dataset. An adaptive strategy that sets it automatically is the second direction.

## Citation

```bibtex
@misc{kim2026grems,
    title = "Global Reranking With Multiple Search on Retrieval Augmented Large Language Models",
    author = "Kim, Gun Il  and
      Hwang, Sunga  and
      Choi, Jong Hyeon  and
      Jang, Beakcheol",
    year = "2026",
    note = "Under revision at ACM Transactions on Knowledge Discovery from Data (TKDD)",
}
```
