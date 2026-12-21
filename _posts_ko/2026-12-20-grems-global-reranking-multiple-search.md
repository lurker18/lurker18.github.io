---
title: "GREMS: Global Reranking with Multiple Search for Zero-Shot Dense Retrieval (Under Review, 2026)"
description: >
  GREMS 소개입니다. LLM이 작성한 가상 문서마다 검색을 수행한 뒤, 모든 후보를 원래 쿼리 기준으로 재순위화해 쿼리 드리프트(query drift)를 줄입니다.
venue: "ACM TKDD (under revision)"
paper_year: 2026
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/grems-global-reranking-multiple-search.jpg
  width: 760
  height: 287
---

이 글은 현재 *ACM Transactions on Knowledge Discovery from Data (TKDD)*에서 수정 심사 중인 저희 논문 **Global Reranking With Multiple Search on Retrieval Augmented Large Language Models**를 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Sunga Hwang, Jong Hyeon Choi, Beakcheol Jang  
**상태:** ACM Transactions on Knowledge Discovery from Data (TKDD) 수정 심사 중
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

제로샷 밀집 검색(zero-shot dense retrieval)을 개선하는 데 널리 쓰이는 방법은, LLM이 답변에 해당하는 가상 문서(hypothetical document)를 작성하게 하고 원래 쿼리 대신 그 문서로 검색하는 것입니다. 문제는 이렇게 다시 쓴 쿼리가 사용자가 물은 내용에서 멀어질 수 있다는 점입니다.

GREMS(Global Reranking with Multiple Search)는 두 단계로 이루어집니다. 먼저 가상 문서마다 별도의 검색을 수행해 후보 집합을 다양하게 만듭니다. 그런 다음 교차 인코더(cross-encoder)로 모든 후보를 *원래* 쿼리와 비교해 점수를 매기고, 두 신호의 가중합으로 재순위화(reranking)합니다.

TREC Deep Learning 2019 및 2020 벤치마크(DL19, DL20)에서 GREMS의 최고 결과는 가장 강한 베이스라인보다 DL19에서 MAP(mean average precision) 10.92%, nDCG@10(normalised discounted cumulative gain at rank 10) 3.88%, DL20에서 각각 20.32%와 6.25% 높았습니다.

## 문제: 쿼리 드리프트

HyDE는 LLM에게 쿼리에 답하는 가상 문서를 작성하게 한 뒤, 그 임베딩을 평균해 하나의 벡터로 만들고 이 벡터로 검색합니다. Query2doc, LameR, InteR, CSQE, Word2Passage(W2P) 같은 후속 기법은 이를 바탕으로 합니다.

쿼리 확장(query expansion)에는 잘 알려진 부작용이 있습니다. 생성된 텍스트가 노이즈를 더하고 원래 의도를 흐려, 검색 성능이 오히려 나빠지는 경우가 있습니다. 이를 **쿼리 드리프트(query drift)**라고 하며, LLM 기반 확장에서도 이 문제는 사라지지 않습니다. 저희 논문은 구체적인 사례를 보여 줍니다. TV 드라마 Shameless의 촬영지를 묻는 질문에 대해, 생성된 문서 하나는 시카고라고 답하고 다른 문서는 촬영 대부분이 로스앤젤레스에서 이루어진다고 주장합니다.

## 아이디어: 넓게 검색한 뒤 원래 쿼리로 돌아오기

선행 연구는 원래 쿼리를 다시 활용해 드리프트를 줄였습니다. 저희는 같은 원리를 두 가지 방법으로 LLM 기반 확장에 적용합니다.

- 가상 문서들을 평균하지 않고 각각을 독립된 검색 쿼리로 유지합니다. 그러면 문서마다 고유한 표현과 지식이 검색에 반영됩니다.
- 검색 후에는 다시 원래 쿼리를 기준으로 삼습니다. 그러면 노이즈가 섞인 가상 문서 때문에 끌려 들어온 후보는 순위가 내려갑니다.

## GREMS의 동작 방식

[![GREMS의 두 단계를 나타낸 도식: 왼쪽은 다중 검색, 오른쪽은 전역 재순위화](/assets/img/blog/grems/fig1-grems-framework.png){:width="2190" height="827" loading="lazy"}](/assets/img/blog/grems/fig1-grems-framework.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

전체 파이프라인입니다. 왼쪽에서는 원래 쿼리와 LLM이 작성한 가상 문서를 인코딩하고 각각 별도의 검색을 수행해, 검색된 모든 문서에 지역 점수를 부여합니다. 오른쪽에서는 교차 인코더가 각 후보를 원래 쿼리와 비교해 점수를 매기고, 두 점수를 결합한 뒤 상위 1000개를 남깁니다. 논문의 그림 1.
{:.figcaption}

### 1. 다중 검색 (Multiple Search)

LLM에 쿼리에 답하는 문단을 작성하라고 지시해 $$N$$개의 가상 문서를 생성합니다. 원래 쿼리와 $$N$$개의 문서를 각각 비지도 대조 학습 인코더(unsupervised contrastive encoder)로 임베딩하면 $$N + 1$$개의 검색 벡터가 만들어집니다.

각 벡터는 독립적으로 검색을 수행해 상위 $$k$$개 문서를 반환하며, 점수는 임베딩의 내적으로 계산합니다. 이것이 **지역 유사도 점수**(local similarity score, LSS)입니다. 여러 검색에서 반환된 문서는 한 번만 남기고, 지역 점수는 평균합니다.

### 2. 전역 재순위화 (Global Reranking)

교차 인코더(두 텍스트를 함께 읽고 0과 1 사이의 관련도 점수를 출력하는 모델)가 각 후보를 원래 쿼리와 비교해 점수를 매깁니다. 이것이 **원본 유사도 점수**(original similarity score, OSS)입니다. 내적은 값의 범위에 제한이 없으므로, 두 점수를 모두 최소-최대 정규화(min-max normalisation)로 0에서 1 사이 범위로 맞춘 다음 결합해 **전역 유사도 점수**(global similarity score, GSS)를 구합니다.

$$
\mathrm{GSS}_j = (1 - w)\,\mathrm{LSS}^{\mathrm{norm}}_j + w\,\mathrm{OSS}^{\mathrm{norm}}_j
$$

여기서 $$w$$는 원래 쿼리의 가중치입니다. 전역 점수 기준 상위 1000개 문서가 최종 결과입니다.

| 점수 | 비교 대상 | 계산 방법 |
|:------|:---------|:------------|
| 지역 (LSS) | 검색 벡터와 후보 | 임베딩의 내적 |
| 원본 (OSS) | 원래 쿼리와 후보 | 교차 인코더 |
| 전역 (GSS) | 위의 두 점수 | 정규화 후 가중합 |

GREMS가 사용하는 세 가지 점수.
{:.figcaption}

[![지역, 원본, 전역 유사도 점수를 계산하고 이를 이용해 문서를 재순위화하는 과정을 보여 주는 네 개의 패널](/assets/img/blog/grems/fig2-similarity-scores.png){:width="2190" height="538" loading="lazy"}](/assets/img/blog/grems/fig2-similarity-scores.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

세 점수가 어떻게 맞물리는지를 예시 수치로 보여 줍니다. 마지막 패널에서 문서 C는 문서 B보다 지역 점수는 낮지만 원본 점수가 높아, 결과적으로 전역 점수가 더 높아지고 1위에 오릅니다. 논문의 그림 2.
{:.figcaption}

## 실험

**데이터셋.** 일반 검색에는 MS MARCO 문단 데이터를 기반으로 구축된 DL19와 DL20을, 도메인 특화 검색에는 BEIR 벤치마크의 6개 데이터셋인 SciFact, ArguAna, TREC-COVID, FiQA, DBPedia, TREC-News를 사용했습니다.

**모델.** 생성 모델로 GPT-3.5-Turbo와 LLaMA-3.1 (405B)을, 교차 인코더로 MiniLM (L6, L12)과 BCE ReRanker (Base)를 사용했습니다.

**기본값.** 가상 문서 $$N = 8$$개, 검색당 문서 $$k = 1000$$개, $$w = 0.8$$.

**베이스라인.** HyDE, Query2doc, LameR, InteR, CSQE, W2P.

표의 각 칸은 *DL19 / DL20* 순입니다. 대시(-)는 값이 보고되지 않았음을 뜻합니다.

| 방법 | MAP | nDCG@10 | Recall@1000 |
|:-------|:----|:--------|:------------|
| HyDE | 0.418 / 0.382 | 0.613 / 0.579 | 0.880 / 0.844 |
| Query2doc | - | 0.749 / 0.725 | - |
| LameR | 0.472 / 0.456 | 0.691 / 0.648 | 0.899 / 0.887 |
| InteR | 0.500 / 0.468 | 0.683 / 0.635 | 0.893 / 0.888 |
| CSQE | 0.472 / 0.465 | 0.673 / 0.662 | 0.885 / 0.891 |
| W2P | - | 0.697 / 0.641 | - |
| GREMS, GPT-3.5-Turbo | 0.5506 / 0.554 | 0.7781 / 0.7703 | 0.8991 / 0.9029 |
| GREMS, LLaMA-3.1 | 0.5546 / 0.5564 | 0.7771 / 0.7687 | 0.9119 / 0.9009 |

DL19 / DL20 결과. GREMS 두 행은 모두 MiniLM (L6) 교차 인코더를 사용했습니다.
{:.figcaption}

MiniLM 교차 인코더를 쓰면 GREMS는 두 벤치마크 모두에서 MAP과 nDCG@10 기준으로 모든 베이스라인을 앞섭니다. 다만 어떤 교차 인코더를 쓰는지가 중요합니다. BCE ReRanker (Base)와 GPT-3.5-Turbo를 쓰면 DL19 nDCG@10은 0.7294로, Query2doc의 0.749보다 낮습니다.

**도메인 특화 검색 (nDCG@10).** 결과는 엇갈립니다. GREMS는 FiQA(39.0, 최고 베이스라인인 HyDE는 27.3)와 DBPedia(48.9, Query2doc은 42.4)에서 뚜렷하게 가장 좋습니다. 나머지 네 데이터셋에서는 최고가 아닙니다. SciFact(73.5 대 저희 73.1)와 TREC-COVID(75.8 대 74.4)에서는 LameR가, TREC-News(52.8 대 48.2)에서는 InteR가, ArguAna(46.6 대 40.0)에서는 HyDE가 앞섭니다. 6개 데이터셋 평균으로는 가장 좋은 GREMS 설정이 51.8, LameR가 50.8입니다.

**다운스트림 생성.** 검색된 상위 5개 또는 상위 10개 문서를 두 LLM에 입력해 질의응답(FiQA), 요약(summarisation; CNN/DailyMail, TREC-News에서 검색), 사실 검증(fact verification; SciFact)도 수행하고, Direct 프롬프팅 및 HyDE와 비교했습니다. GREMS는 한 가지 설정을 제외한 모든 설정에서 가장 좋거나 동률이었습니다. 예외는 문서 10개와 GPT-3.5-Turbo를 쓴 SciFact로, 여기서는 HyDE의 정확도가 0.7540, GREMS가 0.7460입니다. 차이는 작은 경우가 많습니다.

## 확인한 점

**원래 쿼리에 대부분의 가중치를 주어야 합니다.** 원본 대 지역 비율이 8:2일 때 평균 성능이 가장 좋았습니다. 원래 쿼리의 가중치를 이보다 더 높이면 확장의 이점이 사라지고, 낮추면 노이즈가 다시 들어옵니다.

[![원본 대 지역 가중치 비율을 10:0에서 0:10까지 바꿀 때 DL19와 DL20의 Recall@1000, nDCG@10, MAP을 나타낸 선 그래프](/assets/img/blog/grems/fig4-weight-ratio.png){:width="2181" height="1041" loading="lazy"}](/assets/img/blog/grems/fig4-weight-ratio.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

가중치가 원래 쿼리(왼쪽 끝)에서 가상 문서(오른쪽 끝)로 옮겨 갈 때 DL19와 DL20에서의 검색 품질입니다(GPT-3.5-Turbo, MiniLM (L6) 사용). MAP과 nDCG@10은 8:2 부근에서 가장 높고, 지역 점수의 가중치가 커지면 꾸준히 떨어집니다. Recall@1000은 더 오래 유지되다가 역시 떨어집니다. 논문의 그림 4.
{:.figcaption}

**고정 가중치가 적응형 가중치보다 낫습니다.** LLM이 평가한 쿼리 난이도에 따라 쿼리마다 $$w$$를 정하는 방식도 시도했습니다. 저희가 실험한 모든 데이터셋에서 고정값 $$w = 0.8$$이 더 좋았습니다. DL19 MAP은 0.5538 대 0.4923, FiQA nDCG@10은 38.7 대 20.3이었습니다.

**가상 문서를 늘려도 얻는 것은 적습니다.** DL19에서 $$N = 8$$을 $$N = 12$$로 늘리면 MAP은 0.0049, nDCG@10은 0.0031 오르지만, 첫 토큰까지의 시간(time to first token, TTFT)은 34.49% 늘어납니다.

[![가상 문서 수 N과 검색 문서 수 k를 바꿀 때 DL19와 DL20의 Recall, nDCG, MAP을 나타낸 선 그래프. 비교를 위해 HyDE도 함께 표시](/assets/img/blog/grems/fig3-n-k-variation.png){:width="2157" height="1176" loading="lazy"}](/assets/img/blog/grems/fig3-n-k-variation.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

DL19와 DL20에서 $$N$$을 4에서 12까지(위쪽 축), 또는 $$k$$를 750에서 1750까지(아래쪽 축) 바꿀 때의 Recall, nDCG, MAP입니다(GPT-3.5-Turbo, MiniLM (L6) 사용). GREMS 곡선은 거의 평평하며, 모든 지표에서 회색 HyDE 선보다 위에 있습니다. 논문의 그림 3.
{:.figcaption}

**추가 비용은 적당한 수준입니다.** LLaMA-3.1 (405B)을 쓸 때 GREMS는 DL19와 DL20에서 HyDE보다 TTFT가 약 1초에서 3초 늘어나는 반면, nDCG@10은 DL19에서 0.6063에서 0.7581로, DL20에서 0.5795에서 0.7378로 오릅니다. 같은 비교에서 SciFact(0.6953 대 0.6944)와 TREC-News(0.4652 대 0.4525)에서는 HyDE가 근소하게 앞섭니다.

## 한계

BEIR 결과에서 보듯이, 성능이 아직 도메인 전반에 걸쳐 일관되지 않습니다. 교차 인코더를 각 데이터셋의 특성에 맞게 조정하는 것이 향후 연구의 한 방향입니다.

가중치 $$w$$는 실험적으로 정했기 때문에 모든 데이터셋에 최적이 아닐 수 있습니다. 이를 자동으로 정하는 적응형 전략이 두 번째 방향입니다.

## 인용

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
