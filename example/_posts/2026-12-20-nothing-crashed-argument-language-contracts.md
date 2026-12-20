---
layout: post
title: "Nothing Crashed: Argument Language Contracts for Multilingual Web Agents (WSDM 2027 Findings)"
description: >
  Why multilingual tool calls fail silently, and how a per-argument language contract enforced
  by the client runtime repairs them. Our WSDM 2027 Findings paper.
venue: "ACM WSDM 2027 Findings"
paper_year: 2027
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/nothing-crashed-argument-language-contracts.jpg
  width: 760
  height: 598
---

This post introduces our paper, **Nothing Crashed: Enforcing Argument Language Contracts in Multilingual Web Agents**, accepted at *ACM WSDM 2027 Findings* (to appear).
{:.lead}

**Authors:** Junghwa Lee, Gun Il Kim, Beakcheol Jang  
**Status:** Accepted at ACM WSDM 2027 Findings (to appear)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

LLM agents act through third-party tools, and a tool call can be perfectly valid yet return nothing useful, because one string argument is in a language the backend does not match. In our live probe, PubMed returned ten results for "diabetes" and none for the same word in Chinese. There was no error to catch, hence the title.

We call the missing rule an **argument language contract**: the language each string argument must be in for the call to do what the user intends. Tools almost never state it, and models do not infer it reliably. What works is a small client-side runtime that reads a declared contract and enforces it per argument before the call is sent.

## The problem: two conventions, both right

Multilingual tool-calling benchmarks fix the language by design. Some require argument values to stay exactly as the user wrote them; others assume an English interface and count non-English values as errors. Each convention is right for some backend and wrong for another, and neither says what to do with an unseen backend.

It gets harder inside one call. An airport code must not be translated, a personal note must stay in the user's language, and a full-text query may need the language of the index.

## The idea: a contract per argument

For a user with language $$u$$, an argument $$a$$ and a backend $$b$$, the contract is the language the value should carry, as a function of $$(u, a, b)$$ together. We organise it into six classes:

| Class | What the argument needs |
|:------|:------------------------|
| `invariant-id` | A code or identifier; translating breaks it |
| `canonical-entity` | The one entity form the backend recognises |
| `user-lang` | The user's own text, kept in the user's language |
| `backend-lang` | The language the backend is bound to |
| `target-locale` | A third locale, such as a translation destination |
| `multilingual-expansion` | Several languages valid at once |

The six contract classes. Arguments that the schema text cannot decide are labelled undetermined.
{:.figcaption}

The class can itself depend on the backend: a free-text search argument is `user-lang` behind an index in the user's language and `backend-lang` behind any other.

## How it works

[![Diagram of one tool call with two opposing language contracts, and the declare-then-enforce repair](/assets/img/blog/nothing-crashed/fig1-contract-overview.png){:width="2306" height="1815" loading="lazy"}](/assets/img/blog/nothing-crashed/fig1-contract-overview.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Top: a single call from a Chinese-speaking user carries a query that must match the language of the index and a note that must stay in the user's language, so no one language is right for the whole call. Bottom: the repair declares the contract per argument in the schema and has the client runtime enforce it before the call is sent. Figure 1 of the paper.
{:.figcaption}

**Declaration.** We test a prototype schema annotation, `x-language-contract`, an optional per-argument field (an OpenAPI extension or an extra key in an MCP input schema). For a tool that searches an English archive and saves a note, it looks like this:

```json
"x-language-contract": {
  "query": {
    "contract": "BACKEND_LANGUAGE",
    "backend_language": "en"
  },
  "note_body": {
    "contract": "USER_LANGUAGE"
  }
}
```

**Enforcement.** A training-free mediator in the client reads the declared contract, detects the language of the value the model emitted, and acts only when the two disagree: it translates for `backend-lang`, leaves `user-lang` alone, and normalises `invariant-id`. It is a few rules plus the same pretrained model used as a translator.

## Experiments

**Is the contract documented?** We audited 45,652 string arguments: 20,129 from 399 APIs in a public OpenAPI directory and 25,523 from the 500 most-installed MCP servers. Even under the loosest lexical reading, 96.6% of the MCP arguments carry no language signal anywhere in the schema text the model sees. For OpenAPI argument descriptions the figure is 98.9%.

**What does a wrong language cost?** We used NeuCLIRBench, which holds the same news documents in Chinese and in machine-translated English under shared human relevance judgments (151 topics, BM25). Qwen3-30B-A3B and Mistral-Small-3.1-24B acted as the agent. *Preserve* sends the user's query verbatim, *translate* sends it in the index language, and *autonomous* lets the model decide from a tool description that states the index language.

| Model, user → index | Preserve | Translate | Autonomous → mediated |
|:--------------------|:---------|:----------|:----------------------|
| Qwen, zh → English | 0.006 | 0.416 | 0.034 → 0.405 |
| Qwen, en → Chinese | 0.103 | 0.173 | 0.117 → 0.166 |
| Mistral, zh → English | 0.006 | 0.405 | 0.343 → 0.409 |
| Mistral, en → Chinese | 0.103 | 0.156 | 0.171 → 0.160 |

nDCG@20 on the two cross-language cells (zh and en are user languages). Compare within a row only, because the English collection is machine-translated.
{:.figcaption}

A Chinese query against the English index retrieves almost nothing (0.006 against 0.416), yet against the Chinese index the English query is the one that loses (0.103 against 0.173). No fixed language, English included, is right for both. Follow-up runs extend this to Persian, Russian and Korean users, to MIRACL Wikipedia indexes, and to a BGE-M3 dense retriever, where the gap is smaller but still significant.

[![Line chart for Qwen and Mistral in which the Chinese-valued and English-valued query lines cross between the English and Chinese index](/assets/img/blog/nothing-crashed/fig2-backend-reversal.png){:width="1649" height="969" loading="lazy"}](/assets/img/blog/nothing-crashed/fig2-backend-reversal.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Retrieval quality of a Chinese-valued query (solid blue) and an English-valued query (dashed orange) on each index, as a percentage of what a native-language query reaches on that index. The lines cross for both models: the English value comes close to the ceiling on the English index and falls to about 40% on the Chinese one, while the Chinese value does the opposite. Figure 2 of the paper.
{:.figcaption}

**Does enforcement recover it?** Applied to the autonomous calls, the mediator lifts Qwen from 0.034 to 0.405 and Mistral from 0.343 to 0.409 on the English index, level with the best fixed policy there. One result goes the other way: for Mistral with English users on the Chinese index, mediation is 0.011 below the autonomous call (not significant).

**Two contracts in one call.** A Chinese-speaking user asks one tool to search an English archive and save a personal note. Preserving everything keeps every note but leaves retrieval at 0.006; translating everything retrieves well (0.408 and 0.399) and destroys every note. No call-level policy we evaluated satisfied both contracts on more than a 0.133 share of calls. The mediator satisfied both on every call, with retrieval of 0.425 and 0.417.

**Live endpoints.** Of 14 public endpoints we probed, 12 met our preregistered rule for a language-bound backend. In paired live calls that differed only in the declaration, the undeclared arm stayed at zero results on all 41 English-recoverable cases, and the declared arm returned results on all 41.

## What we learned

**Models do not infer the contract.** Although the tool description stated the index language, Qwen kept the Chinese query on 139 of 151 topics, while Mistral mostly translated.

**Metadata alone is not enough.** On the 11 held-out tools of a suite built from 23 audited MCP schemas, declaring the contract in the schema left `backend-lang` compliance essentially unchanged (0.500 to 0.469 for Qwen, 0.688 to 0.719 for Mistral). A global English instruction raised Mistral to 0.844 there but cut its `user-lang` compliance from 1.000 to 0.708. The mediator reached 1.000 on all three evaluated classes.

**The declaration is a trust anchor.** A missing contract only forfeits the gain, since the mediator passes the value through. A wrong backend language does real harm, taking a same-language cell from 0.427 to 0.013.

## Limitations

- BM25 and English–Chinese are the primary setting, and the English side is machine-translated, so we do not compare absolute scores across indexes.
- Full-sample annotation was done by two cross-checking AI systems, bounded by blind two-human validation on a subsample.
- The tool suites are small (11 unseen tools), and two Mistral contrasts are not significant.
- The live probe has no relevance judgments, so it shows that the failure exists, not how large it is.
- The mediator uses gold contracts, partly instantiated by us: it shows that a declared contract is sufficient, not that it can be discovered automatically.

## Citation

```bibtex
@misc{lee2027nothingcrashed,
    title  = "Nothing Crashed: Enforcing Argument Language Contracts in Multilingual Web Agents",
    author = "Lee, Junghwa and Kim, Gun Il and Jang, Beakcheol",
    year   = "2027",
    note   = "Accepted at ACM WSDM 2027 Findings (to appear)"
}
```
