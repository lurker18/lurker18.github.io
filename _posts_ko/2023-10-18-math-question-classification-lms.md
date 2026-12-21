---
title: "Math Question Difficulty: Classifying LMS Test Items with Machine Learning (PLOS ONE 2023)"
description: >
  PLOS ONE 2023 논문 소개입니다. 학습관리시스템(LMS)의 수학 문항을 세 단계 난이도로 분류하고 13개 머신러닝 모델을 비교합니다.
venue: "PLOS ONE 2023"
paper_year: 2023
topic: applied
thumb:
  path: /assets/img/blog/thumbs/math-question-classification-lms.jpg
  width: 753
  height: 760
---

이 글은 *PLOS ONE*에 게재된 저희 논문 **Classification of mathematical test questions using machine learning on datasets of learning management system questions**를 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Sungtae Kim, Beakcheol Jang (연세대학교 정보대학원, ABLE EduTech Inc.)  
**게재:** PLOS ONE 18(10): e0286989, 2023년 10월 18일 출판  
**링크:** [논문](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0286989) · [PDF](https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0286989&type=printable)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

학습관리시스템(Learning Management System, LMS)은 강의를 운영하고, 학습자마다 무엇을 했는지 기록하며, 학습자의 실력을 평가하는 온라인 플랫폼입니다. 학생에게 알맞은 다음 문항을 추천하려면 LMS가 각 문항이 얼마나 어려운지 알고 있어야 합니다.

이 논문에서는 실제 LMS의 수학 시험 문항을 상, 중, 하 세 단계의 난이도로 분류합니다. 먼저 통계적 t-검정(t-test)으로 문항의 어떤 속성이 난이도와 관련 있는지 확인하고, 그 속성으로 13개 머신러닝 모델을 학습시켜 7가지 평가 지표로 비교합니다.

가장 좋은 모델은 익스트림 그래디언트 부스팅(XGBoost)으로, 정확도 85.7%, F1 점수 0.858, AUC-ROC 0.961을 기록했습니다.

## 문제

학생마다 수학 실력이 다르기 때문에, 같은 문항이 어떤 학습자에게는 너무 쉽고 다른 학습자에게는 너무 어렵습니다. LMS가 학습자에게 맞는 문항을 연결해 주려면 먼저 문항이 난이도별로 분류되어 있어야 합니다.

문항 분류에 관한 기존 연구는 주로 문항의 문장 표현, 즉 구문, 어휘, 키워드, 단어 빈도, 길이 등을 살펴보았습니다. 또한 대부분 소규모 데이터셋과 전통적인 통계 분석에 의존했는데, 이런 방식은 더 복잡한 문항이 담긴 대규모 데이터에는 잘 적용되지 않습니다. 지도 학습(supervised learning)으로 *수학* 문항을 난이도에 따라 분류한 연구는 드물었습니다.

사람이 직접 난이도를 판단하는 방식에도 나름의 문제가 있습니다. 저희가 인용한 연구에 따르면 교사와 학생은 서로 다른 기준을 적용하며, 대부분의 교사는 문항의 난이도를 실제보다 높게 평가했습니다.

## 접근 방법

저희는 문항의 텍스트를 읽는 대신, LMS가 이미 기록하고 있는 데이터로 각 문항을 표현합니다. 학생들이 그 문항을 얼마나 자주 맞혔는지, 푸는 데 얼마나 걸렸는지, 교육과정의 어디에 위치하는지, 어떤 유형의 답을 요구하는지가 그것입니다. t-검정으로 유용한 변수를 고른 다음, 그 변수로 다양한 분류기(classifier)를 학습시켜 난이도 클래스를 예측합니다.

## 동작 방식

[![데이터 파이프라인, 모델 비교, 평가 결과의 세 단계가 위에서 아래로 쌓인 워크플로 도식](/assets/img/blog/math-question-difficulty/fig1-system-workflow.png){:width="1206" height="1217" loading="lazy"}](/assets/img/blog/math-question-difficulty/fig1-system-workflow.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

세 단계로 이루어진 워크플로입니다. ABLE Tech의 LMS 테이블을 하나의 마스터 테이블로 결합해 문항당 한 행으로 줄이고, 학습/테스트 분할과 교차 검증으로 분류기를 학습시킨 뒤, 분류기의 난이도 예측을 평가 지표로 채점합니다. 작은 표 안의 값은 형식을 보여 주기 위한 예시일 뿐 실제 결과가 아닙니다. 논문의 그림 1.
{:.figcaption}

### 1. 마스터 테이블 구축

데이터는 초등학교부터 고등학교까지의 학생을 대상으로 하는 수학 LMS 플랫폼 ABLE Tech에서 가져왔습니다. 데이터 파이프라인이 학생 정보와 문항별 풀이 기록을 하나의 마스터 테이블로 결합합니다. 정보를 확인할 수 없는 학생은 제외했습니다. 제공받은 데이터는 815만(8.15 million) 행이었고, 전처리 후에는 312만(3.12 million) 행이 남았습니다.

문제 ID로 식별되는 각 문항에 대해 다음 항목을 도출합니다.

- **정답률:** 해당 문항을 맞힌 학생의 비율(%)입니다.
- **풀이 시간:** 풀이 시간의 평균과 중앙값을 비교한 뒤 중앙값을 사용했습니다.
- **에피소드(episode), 챕터(chapter), 챕터 유형(chapter type) ID:** 문항이 속한 교육과정 단위를 나타내는 세 가지 식별자입니다.
- **답안 유형:** 주관식 또는 객관식입니다.

예측 대상은 난이도 레이블입니다. 원래 값은 0에서 10까지였으며, 이를 상, 중, 하로 다시 레이블링했습니다.

이 다중 클래스 문제에 쓰인 데이터는 2015년부터 2022년까지 수집되었으며, 약 320,000개 행과 약 17,050개 문항으로 이루어져 있습니다. 학생은 초등학교 3학년부터 고등학교 2학년까지 분포하며, 초등학교, 중학교, 고등학교 학생이 각각 51.4%, 47.8%, 0.83%를 차지합니다.

### 2. t-검정을 이용한 특성 선택

t-검정은 후보 변수와 난이도 사이의 관계가 통계적으로 유의한지 확인합니다.

| 특성 | t-점수 | 5% 수준에서 유의 |
|:--------|:--------|:------------------|
| 정답률 | 14.310 | 예 |
| 에피소드 | 38.584 | 예 |
| 챕터 | 27.813 | 예 |
| 챕터 유형 | 12.049 | 예 |
| 풀이 시간 | 19.988 | 예 |
| 답안 유형 | 1.094 | 아니오 |

후보 특성별 t-검정 결과.
{:.figcaption}

여섯 개 변수 중 다섯 개가 유의합니다. 답안 유형은 유의하지 않아(p-값 0.274) 분석에서 제외했습니다.

### 3. 13개 분류기 학습

저희는 로지스틱 회귀(LR), k-최근접 이웃(kNN), 확률적 경사 하강법(SGD), 의사결정나무(CART), 서포트 벡터 머신(SVM), 다층 퍼셉트론(MLP), 랜덤 포레스트(RF), 엑스트라 트리(ET), AdaBoost(ADA), CatBoost, 그래디언트 부스팅 머신(GBM), LightGBM, XGBoost(XGB)를 학습시켰습니다.

하이퍼파라미터는 scikit-learn의 GridSearchCV로 튜닝했습니다. GridSearchCV는 교차 검증을 결합한 그리드 서치(grid search)로, 최적의 파라미터 값을 자동으로 찾아 줍니다. XGBoost에서 선택된 값은 학습률 0.001, 트리 512개, 최대 깊이 100, 그리고 행과 열 모두에 대한 서브샘플링 0.7이었습니다.

### 4. 평가

정확도, 정밀도, 재현율, F1 점수, AUC-ROC(수신자 조작 특성 곡선 아래 면적), Cohen's Kappa, 매튜스 상관계수(Matthews correlation coefficient, MCC)를 보고합니다. 클래스가 세 개이므로 혼동 행렬(confusion matrix)은 일대다(one-vs-rest) 방식, 즉 각 클래스를 나머지 두 클래스와 대비하는 방식으로 계산하고 그 값을 평균합니다.

난이도 클래스는 불균형하기 때문에, 정확도와 F1만으로는 최고 모델을 고르기에 충분하지 않을 수 있습니다. Cohen's Kappa는 우연히 일치할 것으로 기대되는 부분을 제거한 뒤 예측과 실제 레이블 사이의 일치도를 측정합니다. MCC는 혼동 행렬의 네 칸을 모두 사용합니다. 두 지표 모두 -1에서 1 사이의 값을 가지며, 높을수록 좋습니다.

## 실험

| 모델 | 정확도 | F1 | AUC-ROC | Kappa |
|:------|:---------|:---|:--------|:------|
| LR | 0.525 | 0.507 | 0.686 | 0.301 |
| kNN | 0.728 | 0.729 | 0.877 | 0.588 |
| SGD | 0.501 | 0.461 | 0.632 | 0.272 |
| CART | 0.837 | 0.838 | 0.941 | 0.754 |
| SVM | 0.523 | 0.516 | 0.683 | 0.293 |
| MLP | 0.736 | 0.731 | 0.895 | 0.599 |
| RF | 0.844 | 0.845 | 0.956 | 0.765 |
| ET | 0.830 | 0.831 | 0.946 | 0.744 |
| ADA | 0.708 | 0.711 | 0.857 | 0.560 |
| CatBoost | 0.823 | 0.825 | 0.945 | 0.733 |
| GBM | 0.835 | 0.836 | 0.951 | 0.751 |
| LightGBM | 0.823 | 0.824 | 0.947 | 0.733 |
| XGB | 0.857 | 0.858 | 0.961 | 0.784 |

13개 모델 전체의 세 클래스 난이도 분류 결과. 정밀도, 재현율, MCC는 논문에 실려 있습니다.
{:.figcaption}

[![13개 모델 각각에 대한 7가지 평가 지표를 나타낸 가로 막대 그래프](/assets/img/blog/math-question-difficulty/fig2-model-comparison.png){:width="2042" height="1026" loading="lazy"}](/assets/img/blog/math-question-difficulty/fig2-model-comparison.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

13개 모델 각각의 7가지 지표를 0에서 1까지의 가로 막대로 나타낸 그림입니다. XGB의 막대가 가장 길고 랜덤 포레스트, GBM, CART가 바짝 뒤따르며, LR, SVM, SGD는 훨씬 짧습니다. 모든 모델에서 AUC(초록색) 막대가 가장 깁니다. 논문의 그림 2.
{:.figcaption}

XGBoost는 모든 지표에서 가장 높은 값을 기록했습니다. 정확도 0.857, 정밀도 0.859, 재현율 0.857, F1 0.858, AUC-ROC 0.961, Kappa 0.784, MCC 0.785입니다. 그다음으로 가까운 모델은 랜덤 포레스트로 정확도 0.844, AUC-ROC 0.956이며, 단일 의사결정나무(CART)만으로도 정확도 0.837에 도달합니다.

[![난이도 클래스마다 하나씩, 모델별 곡선이 그려진 ROC 그래프 세 개가 위에서 아래로 놓인 그림](/assets/img/blog/math-question-difficulty/fig3-roc-curves.jpg){:width="1369" height="2349" loading="lazy"}](/assets/img/blog/math-question-difficulty/fig3-roc-curves.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

모델별 ROC 곡선으로, 세 난이도 클래스마다 패널이 하나씩 있습니다. 모든 패널에서 부스팅 및 트리 앙상블 모델의 곡선은 왼쪽 위 모서리 쪽에 모여 있는 반면, SVM 곡선은 대각선 위나 그 근처를 지나고 로지스틱 회귀는 앙상블 모델보다 훨씬 아래에 머뭅니다. 논문의 그림 3.
{:.figcaption}

## 확인한 점

**선형 모델은 어려움을 겪습니다.** 로지스틱 회귀와 SVM의 정확도는 각각 0.525와 0.523에 그치고, Kappa는 0.3 근처입니다. 저희는 그 원인을 특성과 예측 대상 사이에 선형 관계가 있다고 가정하는 점, 그리고 이상치(outlier)에 민감한 점에서 찾습니다.

**정확도만 보면 낮은 일치도를 놓칠 수 있습니다.** kNN은 정확도와 F1로는 무난해 보이지만 Kappa와 MCC는 둘 다 0.588입니다. 클래스가 불균형하거나 모델의 오류가 특정 종류의 사례에 몰려 있을 때 이런 일이 생길 수 있습니다.

**트리 기반 모델이 이 데이터에 잘 맞습니다.** CART, 랜덤 포레스트, 엑스트라 트리는 모든 지표에서 선형 모델을 앞섭니다. 부스팅 계열 가운데 CatBoost, GBM, LightGBM의 정확도는 각각 0.823, 0.835, 0.823으로 XGBoost보다 낮습니다.

**부스팅이 도움이 되는 이유.** XGBoost는 의사결정나무를 하나씩 차례로 추가하며, 각 나무가 이전 나무들의 오류를 보정합니다. 또한 특성 사이의 비선형 상호작용을 포착할 수 있습니다. 특성 중요도(feature importance)도 제공하므로 분류기를 해석하는 데 도움이 됩니다.

저희는 이 결과가 LMS의 보조 도구로 쓰일 수 있다고 봅니다. 난이도를 자동으로 예측하면 학습자의 수준에 맞춰 문항을 추천할 수 있습니다.

## 인용

```bibtex
@article{kim2023classification,
    title = "Classification of mathematical test questions using machine learning on datasets of learning management system questions",
    author = "Kim, Gun Il  and
      Kim, Sungtae  and
      Jang, Beakcheol",
    journal = "PLOS ONE",
    year = "2023",
    month = oct,
    volume = "18",
    number = "10",
    pages = "e0286989",
    publisher = "Public Library of Science",
    doi = "10.1371/journal.pone.0286989",
    url = "https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0286989",
}
```
