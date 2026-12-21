---
title: "PROGRAM: Program-Guided Retrieval for RAG (Findings of ACL 2026)"
description: >
  Findings of ACL 2026 논문 PROGRAM 소개입니다. 검색을 추론 프로그램의 실행으로 보고, 통계적 검정으로 프로그램을 가지치기합니다.
venue: "Findings of ACL 2026"
paper_year: 2026
paper_date: 2026-07-02
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/program-programmatic-retrieval-optimization.jpg
  width: 760
  height: 554
---

이 글은 *Findings of ACL 2026*에 게재된 저희 논문 **PROGRAM: Programmatic Retrieval Optimization with Generative Reasoning and Augmented Multi-queries**를 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Jungkyu Shin, Jong Wook Kim, Beakcheol Jang (연세대학교, 상명대학교)  
**게재:** Findings of the Association for Computational Linguistics: ACL 2026, 21685–21699쪽  
**링크:** [논문](https://aclanthology.org/2026.findings-acl.1090/) · [PDF](https://aclanthology.org/2026.findings-acl.1090.pdf) · [코드](https://github.com/lurker18/PROGRAM) · [영상](https://www.youtube.com/watch?v=EHYyh5yXc5o)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 보통 검색을 한 가지 연산으로 다룹니다. 질문과 가장 비슷한 문단을 찾는 것입니다. PROGRAM은 다른 관찰에서 출발합니다. 비교 질문, 시간 질문, 진단 질문은 저마다 *다른 종류*의 근거를 필요로 하므로, 검색 방식도 달라야 합니다.

그래서 PROGRAM은 LLM이 질문에 필요한 추론 "프로그램"을 고르게 하고, 프로그램마다 맞춤형 서브 쿼리(sub-query)를 작성합니다. 그런 다음 검색된 근거가 통계적 검정을 통과한 프로그램만 남기고, 남은 프로그램의 근거를 재순위화(reranking)해 답을 생성합니다.

5개 벤치마크와 4개 LLM 백본에서 FLARE, ProbTree, Self-RAG 같은 강력한 베이스라인 대비 HotPotQA에서 최대 24%, MedQA에서 13.2%의 상대적 성능 향상을 보였습니다.

## 영상

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5rem 0">
  <iframe src="https://www.youtube-nocookie.com/embed/EHYyh5yXc5o" title="ACL 2026 발표: PROGRAM" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

ACL 2026 논문 발표 영상입니다(9분 30초, 영어).
{:.figcaption}

## 문제: 논리적 구조가 없는 검색

능동적(Active) RAG 기법은 이미 *언제* 검색할지를 스스로 결정합니다. FLARE는 모델이 확신도가 낮은 토큰을 생성할 때 검색을 수행하고, Self-RAG는 모델이 자신의 출력을 평가하는 성찰(reflection) 토큰을 내도록 학습시킵니다. 두 방법 모두 토큰 수준의 확신도와 일반적인 의미 매칭에 의존하며, *무엇을* *어떻게* 검색할지 알려 주는 상위 수준의 구조는 없습니다.

이는 멀티홉(multi-hop) 질문에서 실제로 문제가 됩니다. 인과 비교 질문에는 여러 인과 관계에 대한 근거가 필요하고, 그 근거를 서로 대조할 수 있어야 합니다. 증상 분석 질문에는 진단과 그에 따른 치료 계획이 필요합니다. 두 질문을 똑같은 유사도 검색으로 처리하면 질문이 가진 논리적 형태를 놓치게 됩니다.

## 아이디어: 프로그램 실행으로서의 검색

프로그램 기반 추론(Program-of-Thoughts, PAL)에서 착안해, 저희는 "프로그램적 사고"를 검색 단계 자체에 적용했습니다. 질문은 하나 이상의 **프로그램 유형**에 대응되고, 각 프로그램 유형은 자신만의 서브 쿼리를 만들어 자신만의 근거를 모읍니다.

[![2WikiMultihopQA 질문에 대한 PROGRAM 예시](/assets/img/blog/program/program-example.png){:width="1723" height="1616" loading="lazy"}](/assets/img/blog/program/program-example.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

Mistral을 사용한 2WikiMultihopQA 예시입니다. 세 개의 활성 프로그램(Entity Linking, Relation Extraction, Simple Fact)이 각자 서브 쿼리를 내고, 모인 근거는 재순위화를 거쳐 최종 Chain-of-Thought 답변에 쓰입니다.
{:.figcaption}

프로그램 유형은 두 그룹으로 이루어진 사전 정의 라이브러리에서 선택됩니다.

| 그룹 | 프로그램 유형 |
|:-----|:--------------|
| Basic | Simple Fact, ArgMax, ArgMin, Logical (AND), Logical (OR), Causal, Comparison, Temporal, Count, Filter |
| Advanced | Multi-hop, Entity-Linking, Relation Extraction, Bridge Entity, Diagnosis, Symptom Analysis, Treatment Reasoning, Medical Condition, Domain-Specific, Multi-Task, Causal Chain, Scientific Reasoning, Knowledge Integration, Analogical Reasoning, Hypothesis Testing |

Basic 그룹은 기본적인 추론 연산을 다룹니다. Advanced 그룹은 더 전문적이고 도메인에 특화된 추론을 다루며, MedQA에 쓰이는 의료 프로그램 유형이 그 예입니다.

## PROGRAM의 동작 방식

[![PROGRAM 프레임워크의 전체 과정](/assets/img/blog/program/program-framework.png){:width="3099" height="2262" loading="lazy"}](/assets/img/blog/program/program-framework.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

PROGRAM의 세 단계: 프로그램 유형 선택(Program-Type Selection), 반복적 활성 프로그램 가지치기(Iterative Active Program Pruning), 최종 답변 생성(Final Answer Generation).
{:.figcaption}

### 1. 프로그램 유형 선택 (PTS)

질문 $$Q$$가 주어지면, LLM은 라이브러리에서 관련 있는 프로그램 유형을 필요한 만큼 선택합니다. 선택된 프로그램 $$p_i$$마다 여러 개의 후보 서브 쿼리를 생성하고, 각 후보 $$c_j$$를 두 가지 지표로 평가합니다.

- **정보 이득(Information Gain)** $$S_{IG}$$: 후보와 프로그램이 함께 주어졌을 때의 근거 분포와, 프로그램만 주어졌을 때의 근거 분포 사이의 KL 발산입니다. 후보가 *새로운* 정보를 얼마나 가져오는지를 측정합니다.
- **의미 점수(Semantic Score)** $$S_{sem}$$: 후보와 원래 질문 사이의 의미적 일치도입니다. 서브 쿼리가 사용자의 질문에서 벗어나지 않도록 붙잡아 줍니다.

두 점수의 합이 가장 높은 후보가 해당 프로그램의 최종 서브 쿼리가 됩니다.

$$
c^{*} = \arg\max_{c_j \in C_i} \big( S_{IG}(c_j) + S_{sem}(Q, c_j) \big)
$$

### 2. 반복적 활성 프로그램 가지치기 (IAPP)

각 프로그램은 자신의 서브 쿼리로 문서를 검색하고 **지지 점수(Support Score)**를 받습니다. 지지 점수는 서브 쿼리와 지금까지 누적된 문서 사이의 의미 유사도입니다.

그다음 최대 $$T$$회까지 다음 과정을 반복합니다.

1. 현재 남아 있는 모든 프로그램의 지지 점수 분포를 보고 통계적 *t*-검정을 적용합니다. 검색 품질이 전체 집단에 비해 통계적으로 유의하지 않은 프로그램은 제거됩니다. 살아남은 프로그램이 **활성 프로그램(Active Program)**이며, 검색된 근거로 실제 검증된 추론 경로입니다.
2. 활성 프로그램마다 LLM이 누적된 문서가 질문에 답하기에 충분한지 판단합니다. 충분하다면 그 프로그램은 **잠금(locked)** 상태가 됩니다. 활성 집합에는 남지만 더 이상 검색하지 않습니다. 충분하지 않다면 문서를 더 검색해 근거에 추가합니다.

최대 반복 횟수에 도달하거나 활성 프로그램이 하나만 남으면 반복을 마칩니다.

### 3. 최종 답변 생성 (FAG)

진행 중인 프로그램과 잠긴 프로그램을 포함해, 남아 있는 모든 활성 프로그램의 누적 문서를 한데 모읍니다. 리랭커(reranker)가 이 문서들을 원래 질문과의 관련도 순으로 다시 정렬하고, 상위 *k*개 문서가 답변 생성기에 전달됩니다. 답변 생성기는 few-shot Chain-of-Thought 프롬프팅으로 최종 답을 만듭니다.

## 실험

**데이터셋.** HotPotQA와 2WikiMultihopQA(멀티홉), ARC-Challenge(상식), MMLU-Pro(과학), MedQA(생의학)를 사용했습니다. 선행 연구를 따라 각 데이터셋의 처음 500개 질문으로 평가했습니다.

**검색.** 검색기로 GTE를 사용했습니다. 멀티홉, 상식, 과학 과제에는 2017년 위키피디아 초록을, MedQA에는 PubMed 초록 말뭉치를 지식 베이스로 썼습니다.

**백본.** GPT-4o-mini, Gemma-2-9B, Qwen-2.5-7B, Mistral-Small-24B(모두 instruction-tuned 모델).

**베이스라인.** Direct 프롬프팅, CoT, IRCoT, FLARE, ProbTree, Self-RAG, SeaKR.

아래 표는 데이터셋과 백본별로 PROGRAM과 가장 강한 베이스라인을 비교합니다. 각 칸은 *PROGRAM / 최고 베이스라인*이며 단위는 %입니다(멀티홉 데이터셋은 F1, 나머지는 정확도).

| 데이터셋 | Gemma-2-9B | GPT-4o-mini | Qwen-2.5-7B | Mistral-Small-24B |
|:---------|:-----------|:------------|:------------|:------------------|
| HotPotQA (F1) | 59.1 / 47.7 | 64.2 / 58.8 | 53.0 / 51.7 | 63.5 / 56.7 |
| 2WikiMultihopQA (F1) | 56.4 / 46.7 | 61.1 / 59.8 | 58.0 / 53.9 | 66.1 / 61.5 |
| ARC-Challenge | 90.2 / 88.2 | 95.2 / 92.0 | 92.6 / 88.8 | 93.4 / 93.4 |
| MMLU-Pro | 60.2 / 58.8 | 77.6 / 72.8 | 60.8 / 60.8 | 74.0 / 76.0 |
| MedQA | 59.2 / 58.2 | 82.2 / 76.8 | 54.8 / 54.6 | 82.4 / 72.8 |

PROGRAM / 가장 강한 베이스라인. 가장 강한 베이스라인은 칸마다 다르며, 대체로 ProbTree, Self-RAG, SeaKR 중 하나입니다.
{:.figcaption}

PROGRAM은 20개 설정 중 17개에서 앞섰고, 2개에서는 동률이었습니다(Qwen-2.5-7B의 MMLU-Pro, Mistral-Small-24B의 ARC-Challenge). 눈에 띄는 점은 다음과 같습니다.

- **멀티홉 추론.** Gemma-2-9B로 HotPotQA를 평가했을 때 PROGRAM은 F1 59.1을 기록해 Self-RAG의 47.7보다 상대적으로 24.0% 높았습니다. GPT-4o-mini와 결합한 PROGRAM은 F1 64.2로, 저희가 실험한 모든 백본 가운데 HotPotQA 최고 점수를 기록했습니다.
- **도메인 적응력.** Mistral-Small-24B로 MedQA를 평가했을 때 PROGRAM의 정확도는 82.4%로, ProbTree(72.8%)보다 10%p 가까이 높았습니다. Diagnosis, Treatment Reasoning 같은 Advanced 프로그램 유형이 이 도메인에서 효과를 냅니다.
- **작은 모델일수록 도움이 됩니다.** 프로그램 구조는 소형 모델에 논리적 뼈대 역할을 합니다. Qwen-2.5-7B는 ARC-Challenge에서 92.6%를 기록했고, ProbTree는 88.8%, SeaKR은 79.0%였습니다.
- **MMLU-Pro가 가장 어렵습니다.** 여기서는 향상 폭이 작고, Mistral-Small-24B에서는 ProbTree가 여전히 앞섭니다. MMLU-Pro는 과학 지식뿐 아니라 LaTeX 형식의 수식에 대한 계산을 요구하는데, 이는 검색의 문제라기보다 수학적 추론에서 LLM이 보이는 잘 알려진 약점입니다.

## 절제 실험에서 확인한 점

**세 단계가 모두 필요합니다.** GPT-4o-mini로 HotPotQA를 평가했을 때 전체 프레임워크의 F1은 0.642입니다. 프로그램 유형 선택만 쓰면 0.317, 가지치기만 쓰면 0.333, 둘을 함께 써도 0.342에 그칩니다. 리랭커는 노이즈를 걸러 내는 관문 역할을 합니다. 리랭커가 없으면 가지치기 과정에서 모인 다양한 근거가 모델을 압도합니다.

**프로그램 유형이 늘면 지연 시간도 늘어납니다.** Gemma-2-9B로 MMLU-Pro를 평가했을 때 정확도는 59.2%(Basic만), 61.2%(Basic + Advanced), 62.4%(전체 유형)로 올라가지만, 지연 시간은 Basic만 쓸 때의 약 2.2배와 5.1배가 됩니다. 효용이 높은 프로그램만 선택하는 편이 더 나은 절충입니다.

**재순위화는 중요하지만, 리랭커의 종류는 중요하지 않습니다.** Qwen-2.5-7B에서 재순위화를 켜면 HotPotQA의 Exact Match가 0.420에서 0.472로 오릅니다. Bi-Encoder, ColBERT, Cross-Encoder 리랭커 가운데 일관되게 앞서는 구조는 없었습니다.

**하나의 최고 프로그램보다 여러 프로그램이 낫습니다.** 살아남은 모든 프로그램의 근거로 답하면 MMLU-Pro에서 62.4%이고, 점수가 가장 높은 프로그램 하나만 남기면 61.2%입니다. 검증된 여러 추론 경로의 근거가 하나의 경로보다 더 풍부한 문맥을 제공합니다.

**적절한 기본값.** 성능은 반복 7회, 프로그램당 후보 서브 쿼리 10개에서 가장 높았고, 그보다 늘리면 떨어졌습니다.

## 한계

프로그램 유형 라이브러리는 사람이 직접 설계했기 때문에, 금융, 시각, 표 질의응답처럼 아직 다루지 않은 도메인에서는 효과적인 추론 경로를 놓칠 수 있습니다. 이러한 도메인에서 PROGRAM을 검증하는 것이 향후 과제입니다.

## 인용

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
