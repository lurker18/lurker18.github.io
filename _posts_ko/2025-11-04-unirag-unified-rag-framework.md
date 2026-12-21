---
title: "UniRAG: A Unified RAG Framework for Knowledge-Intensive Queries (Findings of EMNLP 2025)"
description: >
  Findings of EMNLP 2025 논문 UniRAG 소개입니다. 개체 기반 쿼리 분해, 분해형(break-down) 추론, 반복적 쿼리 재작성을 추가 학습 없이 하나의 RAG 파이프라인으로 통합합니다.
venue: "Findings of EMNLP 2025"
paper_year: 2025
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/unirag-unified-rag-framework.jpg
  width: 760
  height: 328
---

이 글은 *Findings of EMNLP 2025*에 게재된 저희 논문 **UniRAG: A Unified RAG Framework for Knowledge-Intensive Queries with Decomposition, Break-Down Reasoning, and Iterative Rewriting**을 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Jong Wook Kim, Beakcheol Jang (연세대학교 정보대학원, 상명대학교 컴퓨터과학과)  
**게재:** Findings of the Association for Computational Linguistics: EMNLP 2025, 18795–18810쪽  
**링크:** [논문](https://aclanthology.org/2025.findings-emnlp.1022/) · [PDF](https://aclanthology.org/2025.findings-emnlp.1022.pdf) · [영상](https://www.youtube.com/watch?v=DFySum0LtHU)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 언어 모델의 답변이 검색된 문서에 근거하도록 합니다. 지식 집약적(knowledge-intensive) 질문에 대해서는 세 가지 능동적 검색 방식이 등장했습니다. 질문을 서브 쿼리(sub-query)로 나누는 방식, 질문을 다시 쓰는 방식, 검색된 근거를 바탕으로 추론하는 방식입니다. 각 방식은 단독으로 쓰면 약점이 있습니다.

UniRAG는 이 세 가지를 모두 결합합니다. 질문에 담긴 개체명(named entity)을 중심으로 질문을 분해하고, "Let's Break It Down" 프롬프트를 사용해 모든 하위 사실(sub-fact)을 필터링된 근거와 대조해 검증하며, 근거가 부족하면 질문을 재작성합니다. 이 모든 과정은 프롬프팅만으로 이루어지며, 추가적인 모델 학습은 없습니다.

LLaMA-3.1-8B를 사용했을 때 UniRAG의 Exact Match는 HotPotQA에서 0.766, 2WikiMultihopQA에서 0.778이며, 각 데이터셋에서 가장 강한 베이스라인은 0.488과 0.412입니다.

## 영상

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5rem 0">
  <iframe src="https://www.youtube-nocookie.com/embed/DFySum0LtHU" title="EMNLP 2025 발표: UniRAG" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

EMNLP 2025 논문 발표 영상입니다(9분 59초, 영어).
{:.figcaption}

## 문제

지식 집약적 쿼리는 신뢰할 수 있게 뒷받침된 근거에 의존합니다. 여러 문서에 걸친 멀티홉(multi-hop) 질문, 서로 독립적인 제약 조건이 여러 개 있는 복잡한 사실형(factoid) 질문, 도메인 특화 질문이 여기에 해당합니다. 기존 전략은 이 지점에서 저마다 한계를 보입니다.

- **쿼리 분해(query decomposition)**는 상당한 양의 지도(supervision)가 필요한 경우가 많고, 서브 쿼리의 적절한 세분화 수준(granularity)을 정하기 어렵습니다.
- **쿼리 재작성(query rewriting)**은 환각(hallucination)을 일으켜 부정확한 쿼리를 만들 수 있고, 대규모 학습 데이터가 필요한 경우가 많습니다.
- **지식 추론(knowledge reasoning)** 기법은 반복 검색을 결합한 chain-of-thought(CoT) 프롬프팅이 그 예로, 초기의 실수를 뒤 단계로 전파하고, 프롬프트 표현에 민감하며, 검색과 생성을 반복하는 데 높은 비용을 치릅니다.

## 아이디어

세 전략은 상호 보완적이므로, 저희는 이들을 연결했습니다. 개체(entity)가 분해의 기준점이 되어 서브 쿼리가 원래 질문에서 벗어나지 않게 합니다. 추론 단계는 각 제약 조건을 연쇄적으로 확인하지 않고 따로따로 확인하므로, 초기의 오류가 뒤로 이어지지 않습니다. 그리고 추론에서 드러난 빈틈이 재작성 단계에 다음에 무엇을 물어야 할지 알려 줍니다.

## 동작 방식

[![UniRAG 파이프라인의 쿼리 분해, 검색 추론, 쿼리 재작성 단계를 나타낸 도식](/assets/img/blog/unirag/fig1-framework-architecture.png){:width="2276" height="984" loading="lazy"}](/assets/img/blog/unirag/fig1-framework-architecture.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

예시 질문 하나로 본 전체 파이프라인입니다. 질문에서 추출한 개체가 서브 쿼리 작성을 이끌고(위), 검색된 뒤 재순위화(reranking)된 근거를 바탕으로 추론해 답변에 점수를 매기며(오른쪽 아래), 답변이 기각되면 재작성된 질문이 처음 단계로 돌아갑니다(왼쪽 아래). 논문의 그림 1.
{:.figcaption}

### 1. 개체 기반 쿼리 분해

먼저 FLERT로 질문에 개체명 인식(NER)을 수행합니다. FLERT는 신뢰도 점수도 함께 출력하는 사전 학습된 태거(tagger)입니다. 추출된 개체(인물, 장소, 날짜, 예술 작품, 주제 명사)는 LLM에 전달되고, LLM은 이 개체 중 하나 이상을 길잡이로 삼아 단순한 단일 홉(single-hop) 서브 쿼리를 작성합니다.

### 2. 분해형(break-down) 추론

**관련도 필터링.** 원래 질문 $$q$$와 각 서브 쿼리에 대해 상위 *k*개 문서를 검색하고, 그 합집합 $$D_c$$를 구합니다. 그런 다음 mGTE 리랭커(reranker)가 각 문서에 0과 1 사이의 관련도 점수 $$s(d, q)$$를 부여하고, 점수가 임계값 $$\theta$$ 이상인 문서만 남깁니다.

$$
D_\theta = \{ d \in D_c \mid s(d, q) \ge \theta \}
$$

경험적으로 임계값은 0.8에서 0.9 사이일 때 잘 동작합니다.

**검색 추론.** LLM에는 "Let's Break It Down"이라는 문구로 프롬프트를 줍니다. LLM은 질문을 구성 요소로 나누는데, 각 구성 요소는 서로 구별되는 하위 사실 또는 제약 조건입니다. 이어서 각 구성 요소를 $$D_\theta$$에 비추어 독립적으로 검증하고, 그 결과를 종합해 답을 냅니다. 반면 CoT에서는 각 단계가 이전 단계를 바탕으로 이어집니다. 이는 산술과 논리적 연역에는 잘 맞지만, 지식 집약적 질문은 대부분 독립적인 제약 조건들의 논리곱(conjunction)이므로 병렬로 확인하는 편이 더 낫습니다.

[![break-it-down 제목 아래 세 가지 개별 사실을 나열한 뒤 이를 종합해 최종 답을 내는 모델 응답 예시](/assets/img/blog/unirag/fig2-break-down-example.png){:width="1809" height="1192" loading="lazy"}](/assets/img/blog/unirag/fig2-break-down-example.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

StrategyQA 질문에 대한 중간 응답입니다. 모델은 검색된 문서에서 얻은 세 가지 사실을 하나씩 제시한 다음, 이를 함께 따져 답에 도달합니다. 논문의 그림 2.
{:.figcaption}

**신뢰도 기반 판단.** 후보 답변은 RAGAs로 점수를 매깁니다. RAGAs는 정답 레퍼런스가 필요 없는(reference-free) RAG 파이프라인 평가 프레임워크로, 충실성(faithfulness), 답변 관련성(answer relevancy), 문맥 정밀도(contextual precision), 문맥 재현율(contextual recall), 문맥 관련성(contextual relevancy)을 평가합니다. 종합 점수가 사전에 정한 임계값을 넘으면 답변을 채택합니다.

### 3. 반복적 쿼리 재작성

그렇지 않으면 LLM이 자신의 중간 추론을 바탕으로 질문의 새 버전을 작성합니다. 중간 추론은 아직 무엇이 빠져 있는지를 담은 단기 기억 역할을 하며, LLM은 이미 사용한 서브 쿼리를 피해서 작성합니다. 재작성된 질문은 다시 분해 단계로 돌아갑니다.

## 실험

**데이터셋.** HotPotQA와 2WikiMultihopQA(멀티홉), StrategyQA(상식), MedMCQA와 MedQA(생의학), SciFact와 FEVER(사실 검증, fact verification), LogiQA와 FOLIO(논리적 연역), GSM8K와 MAWPS(산술)를 사용했습니다. 각 데이터셋의 처음 500개 질문으로 평가했습니다.

**검색.** 검색기(retriever)로 GTE를 사용했습니다. 멀티홉, 상식, 사실 검증 과제에는 2017년 위키피디아 초록을, 생의학 과제에는 PubMed 초록을 지식 베이스로 썼습니다. 논리와 산술 데이터셋에는 외부 지식 베이스를 사용하지 않습니다.

**백본.** GPT-3.5-Turbo, GPT-4o, Gemini-1.5-Flash, LLaMA-3.1-8B, Qwen-2.5-7B, Gemma-2-9B.

**베이스라인.** Direct 프롬프팅, CoT, ReAct, Self-Ask, ITER-RETGEN, BlendFilter이며, 모두 검색을 사용하는 설정입니다.

| 백본 | HotPotQA (EM) | 2WikiMultihopQA (EM) | StrategyQA (ACC) |
|:---------|:--------------|:---------------------|:-----------------|
| GPT-3.5-Turbo | 0.584 / 0.498 | 0.584 / 0.424 | 0.730 / 0.700 |
| GPT-4o | 0.552 / 0.592 | 0.698 / 0.632 | 0.826 / 0.810 |
| Gemini-1.5-Flash | 0.564 / 0.548 | 0.564 / 0.472 | 0.778 / 0.760 |
| LLaMA-3.1-8B | 0.766 / 0.488 | 0.778 / 0.412 | 0.738 / 0.714 |
| Qwen-2.5-7B | 0.500 / 0.390 | 0.538 / 0.412 | 0.738 / 0.728 |
| Gemma-2-9B | 0.684 / 0.392 | 0.598 / 0.318 | 0.742 / 0.704 |

UniRAG / 가장 강한 베이스라인. EM은 Exact Match, ACC는 정확도입니다. 가장 강한 베이스라인은 칸마다 다르며, ITER-RETGEN 또는 Self-Ask인 경우가 가장 많습니다.
{:.figcaption}

UniRAG는 6개 백본 중 5개에서 세 데이터셋 모두 최고 점수를 기록했습니다. 예외는 GPT-4o의 HotPotQA로, 여기서는 ITER-RETGEN이 앞섭니다(0.592 대 0.552). 향상 폭은 멀티홉 데이터셋에서 가장 크고 특히 LLaMA-3.1-8B와 Gemma-2-9B에서 두드러지며, StrategyQA에서는 훨씬 작습니다.

## 확인한 점

**모듈의 효과는 대체로 누적됩니다.** LLaMA-3.1-8B에서 HotPotQA의 Exact Match는 추론 프롬프트만 썼을 때 0.346이고, 분해를 더하면 0.454, 재작성까지 더하면 0.548, 재순위화까지 더하면 0.766으로 오릅니다. GPT-4o에서는 양상이 덜 뚜렷합니다. HotPotQA에서는 재순위화를 뺀 구성의 점수가 더 높고(0.570 대 0.552), StrategyQA에서는 추론 프롬프트만 쓴 경우의 점수가 가장 높습니다(0.840, 전체 파이프라인은 0.826).

**사실 기반 과제에서는 연쇄보다 분해가 낫습니다.** 추론 프롬프트만 바꿔 비교하면, 생의학과 사실 검증 데이터셋에서 "Let's Break It Down"이 CoT보다 앞섭니다. MedQA에서 정확도는 GPT-3.5-Turbo로 0.574에서 0.636으로, LLaMA-3.1-8B로 0.628에서 0.720으로 오릅니다. FEVER에서는 같은 두 모델로 각각 0.678에서 0.718로, 0.470에서 0.562로 오릅니다. 논리와 산술에서는 결과가 엇갈립니다. GPT-3.5-Turbo에서는 GSM8K와 MAWPS에서, LLaMA-3.1-8B에서는 FOLIO에서 CoT가 근소하게 앞섭니다.

**서브 쿼리는 몇 개가 적당할까요?** LLaMA-3.1-8B에서 멀티홉과 생의학 데이터셋은 서브 쿼리가 8개일 때 가장 좋고, 10개일 때는 더 나빠집니다. 사실 검증(SciFact, FEVER)은 2개만 쓸 때 가장 좋습니다. GSM8K는 6개에서 정점(0.882)에 이르지만 8개에서도 0.866을 기록합니다.

[![HotPotQA와 2WikiMultihopQA에서 서브 쿼리 수에 따른 Exact Match와 F1 점수를 나타낸 꺾은선 그래프 두 개](/assets/img/blog/unirag/fig3-sub-query-count.png){:width="1842" height="794" loading="lazy"}](/assets/img/blog/unirag/fig3-sub-query-count.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

LLaMA-3.1-8B에서 서브 쿼리 수를 2개에서 10개까지 늘릴 때의 Exact Match와 F1입니다. 두 멀티홉 데이터셋 모두 점수가 8개에서 정점(별표로 표시)에 오른 뒤 10개에서 다시 떨어집니다. 논문의 그림 3.
{:.figcaption}

**반복은 몇 번이 적당할까요?** 반복에 따른 이득은 빠르게 줄어듭니다. LLaMA-3.1-8B에서 최적의 최대 반복 횟수는 모든 데이터셋에서 3회에서 5회 사이입니다. MedQA에서 정확도는 반복 1회일 때 0.732에서 3회일 때 0.804로 오른 뒤 소폭 떨어집니다.

**어떤 개체 추출기를 쓸까요?** 의미적 텍스트 유사도(semantic textual similarity)를 기준으로 RoBERTa, LUKE와 비교했을 때 FLERT가 18개 설정 중 10개에서 가장 높은 점수를 받아, 저희는 FLERT를 선택했습니다.

## 한계

답변을 채택할지 질문을 재작성할지의 판단은 외부의 RAGAs 점수와 임계값에 의존하므로, 임계값 민감도 때문에 편향이나 신뢰하기 어려운 판단이 생길 수 있습니다. 저희 실험에서는 성능이 임계값에 유의미하게 민감하지 않았으므로, 가장 좋은 성능을 낸 값으로 임계값을 고정했습니다.

## 인용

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
