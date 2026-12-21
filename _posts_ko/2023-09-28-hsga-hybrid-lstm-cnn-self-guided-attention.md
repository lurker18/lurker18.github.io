---
title: "HSGA: Concept-Guided Attention for Predicting the Next Diagnosis (IEEE Access 2023)"
description: >
  IEEE Access 2023 논문 HSGA 소개입니다. 퇴원 기록에서 찾은 임상 개념으로 어텐션을 유도해 다음 입원의 진단을 예측합니다.
venue: "IEEE Access 2023"
paper_year: 2023
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/hsga-hybrid-lstm-cnn-self-guided-attention.jpg
  width: 760
  height: 530
---

이 글은 *IEEE Access*에 게재된 저희 논문 **HSGA: A Hybrid LSTM-CNN Self-Guided Attention to Predict the Future Diagnosis From Discharge Narratives**를 소개합니다.
{:.lead}

**저자:** Gaspard Harerimana, Gun Il Kim, Jong Wook Kim, Beakcheol Jang (Carnegie Mellon University in Kigali, 연세대학교, 상명대학교)  
**게재:** IEEE Access, 11권, 106334–106346쪽, 2023  
**링크:** [논문](https://ieeexplore.ieee.org/abstract/document/10266311) · [PDF](https://ieeexplore.ieee.org/stampPDF/getPDF.jsp?arnumber=10266311)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

HSGA는 한 입원의 퇴원 요약(discharge summary)을 읽고, 환자가 90일 이내에 재입원할 경우 어떤 진단이 기록될지 예측합니다.

퇴원 요약은 길고 노이즈가 많아서, 도메인 지식 없이 어텐션(attention)을 적용하면 예측이 왜곡됩니다. HSGA는 먼저 기록에서 임상적으로 의미 있는 개념을 추출하고, 이를 LSTM(long short-term memory network, 장단기 메모리 신경망)으로 인코딩합니다. 그리고 이 인코딩을 이용해, 1D CNN(one-dimensional convolutional neural network, 1차원 합성곱 신경망)이 같은 기록에서 계산한 n-gram 특징에 대한 어텐션을 유도합니다. 유도 신호가 기록 자체에서 나오기 때문에 자기 유도(self-guided)라고 부릅니다.

MIMIC-III에서 HSGA는 가장 빈번한 20개 진단 중 하나로 재입원하는지 예측하는 과제에서 AUROC 0.87을 기록했습니다. 진단 범주에 대해서는 매크로 평균과 마이크로 평균 AUROC가 각각 0.82와 0.79였고, ICD-9 코드에 대해서는 매크로 평균과 마이크로 평균 재현율(recall)이 각각 0.80과 0.84였습니다.

## 문제

전자의무기록(EHR)은 각 입원을 ICD(International Classification of Diseases, 국제질병분류) 진단 코드 같은 구조화된 코드와 자유 형식의 텍스트 기록으로 기술합니다. 향후 진단을 예측하는 두 가지 일반적인 방식에는 저마다 약점이 있습니다.

- 현재 입원의 ICD 코드를 입력으로 받는 모델은 레이블만 봅니다. 코드 486은 환자가 폐렴으로 진단받았다는 사실을 알려 주지만, 환자의 경과가 어떠했는지나 관련된 숨은 동반 질환(comorbidity)에 대해서는 아무것도 알려 주지 않습니다.
- 기록에 어텐션을 직접 적용하는 모델에는 어느 부분에 집중해야 하는지 알려 주는 도메인 지식이 없습니다. 기록에는 약어와 불필요한 토큰이 많고, 저희 데이터에서 퇴원 요약의 평균 길이는 2600단어입니다.

## 아이디어: 기록이 스스로를 유도하게 하기

저희는 도메인 지식을 ICD 코드에서 가져오는 대신 기록에서 직접 만듭니다. 임상 주석 도구는 기록 속 구절을 UMLS(Unified Medical Language System)의 개념에 대응시키며, 각 개념은 개념 고유 식별자(Concept Unique Identifier, CUI)로 식별됩니다. 호흡 곤란(shortness of breath)에 해당하는 개념이 그 예입니다. 추출된 개념은 해당 기록의 지식 베이스 역할을 합니다. 어텐션 과정에서는 이 개념들과 상관관계가 있는 n-gram이 예측에 고려되는 대상이 되고, 그만큼 모델이 고려해야 하는 토큰 수가 줄어듭니다.

## 동작 방식

### 1. 개념 추출과 임베딩

저희는 널리 쓰이는 두 임상 주석 도구인 MetaMap과 cTAKES로 CUI를 추출합니다. 두 도구를 함께 쓰는 편이 어느 한쪽만 쓰는 것보다 효과적이라는 선행 연구를 따라 둘을 결합했습니다. 개념과 기록의 단어는 모두 사전 학습된 ClinicalBERT 벡터로 임베딩하므로, 모델의 두 갈래가 같은 임베딩을 공유합니다.

### 2. 두 개의 특징 추출기

LSTM이 개념 임베딩의 시퀀스를 읽고, 마지막 은닉 상태(hidden state)가 개념 특징으로 쓰입니다. 이와 병렬로, 필터 크기가 1, 2, 3인 1D CNN이 기록 전체에서 유니그램(unigram), 바이그램(bigram), 트라이그램(trigram) 특징을 추출합니다. 그 뒤에는 각 특징 맵에서 가장 큰 값을 남기는 max-over-time 풀링이 이어집니다.

### 3. 자기 유도 어텐션

예측할 코드 $$j$$마다, 단일 층 신경망이 기록의 모든 n-gram $$g$$에 점수를 매깁니다.

$$
b_{j,g} = \tanh\big( W_C \, \mathrm{CUI} \odot W_N V_g \big) \odot W_S S_{j-1}
$$

여기서 $$\mathrm{CUI}$$는 LSTM에서 나온 유도 벡터, $$V_g$$는 해당 n-gram의 CNN 특징, $$S_{j-1}$$은 이전 은닉 상태이며, 세 개의 가중치 행렬은 학습됩니다. n-gram 전체에 대한 소프트맥스가 점수를 어텐션 가중치로 바꾸고, 문맥 벡터(context vector)는 n-gram 특징의 가중합입니다.

[![유도 어텐션 단계의 다이어그램: 개념 특징과 이전 은닉 상태가 CNN의 n-gram 특징과 결합되고, 소프트맥스가 어텐션 가중치를 내며, 그 결과로 얻은 문맥 벡터가 어텐션 이후 LSTM에 입력됩니다](/assets/img/blog/hsga/fig4-guided-attention.png){:width="2059" height="1436" loading="lazy"}](/assets/img/blog/hsga/fig4-guided-attention.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

예측할 코드 하나에 대한 어텐션 단계입니다. 파선 상자 안에서 LSTM의 개념 특징이 이전 은닉 상태 및 CNN의 n-gram 특징과 결합되고, 소프트맥스가 그 결과를 가중치로 바꿉니다. 이 가중치로 만든 문맥 벡터가 어텐션 이후(post-attention) LSTM에 전달됩니다. 논문의 그림 4. From the published article in IEEE Access, CC BY-NC-ND 4.0.
{:.figcaption}

### 4. 예측

마지막 LSTM 층이 해당 과제의 출력을 만듭니다. 학습에는 이진 교차 엔트로피(binary cross-entropy) 손실을 사용하며, 다중 레이블(multi-label) 과제에서는 285개 범주 레이블 전체에 대해 계산합니다.

## 실험

**데이터.** 59,652건의 퇴원 요약이 담긴 공개 중환자 진료 데이터베이스 MIMIC-III를 사용했습니다. 한 입원의 퇴원 요약이 입력이고, 다음 입원의 ICD 진단이 레이블입니다. 입원이 두 번 이상인 환자만 남기고, 신생아와 원내 사망으로 끝난 입원을 제외했으며, 연령은 10세에서 60세까지로 제한하고, 90일 이내에 재입원이 이어진 기록만 남겼습니다. 이렇게 얻은 코호트는 환자 14,507명이며, 환자마다 퇴원 기록(discharge note)이 하나씩 있습니다.

**과제.** 세 가지 예측 시나리오로 평가했습니다.

| 시나리오 | 예측 대상 | 지표 |
|:---------|:-----------|:--------|
| Top 20 | 이진 분류: 가장 빈번한 20개 진단 중 하나가 다음 입원에서 나타나는지 | AUROC, AUPRC |
| Single-level CCS | 285개 진단 범주에 대한 다중 레이블 분류 | 매크로 및 마이크로 AUROC |
| ICD-9 codes | 개별 진단 코드 | 매크로 및 마이크로 재현율 |

세 가지 예측 시나리오입니다. CCS(Clinical Classification Software)는 ICD 코드를 범주로 묶습니다.
{:.figcaption}

**학습.** 기록은 최대 5000단어로 제한했고, 5겹 교차 검증(5-fold cross-validation)으로 10 에포크 동안 학습했습니다.

**베이스라인.** 기록에 적용한 CNN, 기록에 적용한 LSTM, CNN + attention(CAML의 접근 방식), MNN(기록과 ICD 코드에 대한 멀티모달 어텐션), RNN + attention(Dipole의 접근 방식).

| 시나리오 및 지표 | CNN + att. | MNN | RNN + att. | HSGA |
|:--------------------|:-----------|:----|:-----------|:-----|
| Top 20, AUROC | 0.76 | 0.79 | 0.74 | 0.87 |
| Top 20, AUPRC | 0.73 | 0.77 | 0.68 | 0.75 |
| CCS, 매크로 AUROC | 0.75 | 0.77 | 0.72 | 0.82 |
| CCS, 마이크로 AUROC | 0.74 | 0.73 | 0.70 | 0.79 |
| ICD-9, 매크로 재현율 | 0.72 | 0.78 | 0.54 | 0.80 |
| ICD-9, 마이크로 재현율 | 0.74 | 0.76 | 0.53 | 0.84 |

모든 시나리오에서 HSGA와 세 가지 어텐션 기반 베이스라인을 비교한 결과입니다.
{:.figcaption}

HSGA는 여섯 행 중 다섯 행에서 가장 높은 점수를 기록했습니다. 예외는 Top 20 시나리오의 AUPRC로, MNN이 0.77로 HSGA의 0.75보다 앞섭니다. 표에 싣지 않은 기본 CNN과 LSTM 베이스라인의 Top 20 AUROC는 각각 0.69와 0.68입니다.

[![Top 20 시나리오에서 HSGA와 다섯 베이스라인의 ROC 곡선. 범례에 각 곡선의 아래 면적이 표시되어 있습니다](/assets/img/blog/hsga/fig5-top20-roc.png){:width="1653" height="1249" loading="lazy"}](/assets/img/blog/hsga/fig5-top20-roc.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

Top 20 시나리오에서 여섯 모델 전체의 ROC 곡선입니다. HSGA(진한 파란색)의 곡선 아래 면적이 0.87로 가장 크고, MNN이 0.79, CNN + attention이 0.76으로 그 뒤를 이으며, 기본 CNN과 LSTM이 가장 낮습니다. 논문의 그림 5. From the published article in IEEE Access, CC BY-NC-ND 4.0.
{:.figcaption}

## 확인한 점

**차이를 만드는 것은 유도입니다.** CNN + attention과 HSGA의 차이는 유도 단계뿐입니다. 유도 단계를 추가하면 Top 20 AUROC는 0.76에서 0.87로, CCS 매크로 AUROC는 0.75에서 0.82로, ICD-9 마이크로 재현율은 0.74에서 0.84로 오릅니다.

[![진단 범주 시나리오의 ROC 그래프 세 개. HSGA, 어텐션을 적용한 CNN, 기본 CNN 각각에 대해 마이크로 평균 곡선과 매크로 평균 곡선을 보여 줍니다](/assets/img/blog/hsga/fig6-ccs-roc.png){:width="2462" height="829" loading="lazy"}](/assets/img/blog/hsga/fig6-ccs-roc.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

진단 범주(CCS) 시나리오에서 (a) HSGA, (b) CNN + attention, (c) 기본 CNN의 마이크로 평균 및 매크로 평균 ROC 곡선입니다. 곡선 아래 면적은 유도가 있을 때의 0.79와 0.82에서, 유도가 없으면 0.74와 0.75로, 어텐션이 아예 없으면 0.62와 0.68로 떨어집니다. 논문의 그림 6. From the published article in IEEE Access, CC BY-NC-ND 4.0.
{:.figcaption}

**지식은 어디서 오든 도움이 됩니다.** 기록에 ICD 코드를 더한 MNN은 대부분의 행에서 가장 강한 베이스라인입니다. 그래도 HSGA는 CCS 시나리오에서 MNN보다 높은 점수를 냅니다. 매크로 AUROC는 0.82 대 0.77, 마이크로 AUROC는 0.79 대 0.73입니다.

**심부전 사례 연구.** ICD 코드가 심부전을 나타내는 입원을 고르고, 그 직전 입원의 퇴원 기록을 모델에 입력했습니다. 논문에 실린 예시에서 기록은 2576개 토큰으로 이루어져 있고, 여기서 35개의 개념이 추출되었습니다. 가장 높은 어텐션 가중치는 호흡 곤란, 인슐린(insulin), 카르베딜롤(carvedilol)처럼 이 개념들과 관련된 몇몇 트라이그램에 놓였고, 모델은 다음 입원의 코드 5개 중 428.0(심부전)을 포함한 3개를 정확히 예측했습니다.

## 한계

몇 가지 유의할 점이 있습니다. 베이스라인은 저희 데이터셋, 전처리, 임베딩, 예측 층 위에서 저희가 직접 구현한 것이므로, 점수가 원 논문에 보고된 값과 다를 수 있습니다. Top 20 시나리오는 가장 빈번한 진단에는 통하지만 희귀 질환에는 효과적이지 않습니다. 심부전 연구는 환자 한 명의 예시로만 제시했습니다.

## 인용

```bibtex
@article{harerimana2023hsga,
    title = "{HSGA}: A Hybrid {LSTM-CNN} Self-Guided Attention to Predict the Future Diagnosis From Discharge Narratives",
    author = "Harerimana, Gaspard  and
      Kim, Gun Il  and
      Kim, Jong Wook  and
      Jang, Beakcheol",
    journal = "IEEE Access",
    year = "2023",
    volume = "11",
    pages = "106334--106346",
    publisher = "Institute of Electrical and Electronics Engineers (IEEE)",
    doi = "10.1109/ACCESS.2023.3320179",
    url = "https://doi.org/10.1109/ACCESS.2023.3320179",
}
```
