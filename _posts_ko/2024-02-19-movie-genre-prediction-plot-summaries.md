---
title: "Movie Genre Prediction: Classical Machine Learning on Plot Summaries (ICAIIC 2024)"
description: >
  ICAIIC 2024 논문 소개입니다. 줄거리 요약으로 영화 장르를 예측하기 위해 5개의 전통적 머신러닝 모델과 2가지 텍스트 표현 방식을 비교합니다.
venue: "ICAIIC 2024"
paper_year: 2024
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/movie-genre-prediction-plot-summaries.jpg
  width: 760
  height: 579
---

이 글은 *2024 International Conference on Artificial Intelligence in Information and Communication (ICAIIC)* 학회 논문집에 게재된 저희 논문 **An Approach on Improving the Recommender System: Predicting Movie Genres Based on Plot Summaries**를 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Jae Heon Kim, Minkyoung Kim, Taekyoung Kwon, Beakcheol Jang (연세대학교 정보대학원)  
**게재:** 2024 International Conference on Artificial Intelligence in Information and Communication (ICAIIC), 일본 오사카, 270–274쪽  
**링크:** [논문](https://ieeexplore.ieee.org/abstract/document/10463349/)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

영화의 장르는 추천 시스템(recommender system)에 유용한 메타데이터이고, 줄거리 요약(plot summary)은 장르를 얻을 수 있는 값싼 출처입니다. 저희는 요약 텍스트만으로 전통적 머신러닝(classical machine learning)이 영화의 장르를 얼마나 잘 예측할 수 있는지 살펴봅니다.

5개 모델(로지스틱 회귀, 확률적 경사 하강법, 서포트 벡터 머신, LightGBM, XGBoost)을 2가지 텍스트 표현(text representation)인 TF-IDF와 Bag-of-Words에서 비교합니다. TF-IDF 벡터에 로지스틱 회귀를 적용한 조합이 가장 좋았으며, nDCG@3은 0.504, F1-score는 0.628입니다.

## 문제

선행 연구는 영화 장르나 사용자의 장르 선호를 다른 출처에서 예측했습니다. 고객 정보, 합성곱 신경망에 입력한 영화 포스터, LSTM 모델에 입력한 예고편이 그 예입니다. 줄거리 요약은 이와 다른 종류의 입력입니다. 텍스트이고, 대개 몇 문장이나 한 문단 정도로 짧기 때문에 먼저 수치 벡터로 바꿔야 합니다.

이 과제는 다중 레이블(multi-label) 문제이기도 합니다. 영화 한 편이 여러 장르를 동시에 가질 수 있습니다.

## 접근 방법

저희는 파이프라인을 의도적으로 단순하게 구성했습니다. 요약을 2가지 전통적 텍스트 표현 중 하나로 벡터화하고, 표준적인 분류기가 그 벡터로부터 장르를 예측합니다. 단순한 표현은 딥러닝 모델보다 메모리와 연산이 훨씬 적게 들기 때문에 여전히 베이스라인(baseline)으로 널리 쓰입니다.

## 동작 방식

### 텍스트 표현

- **TF-IDF**(단어 빈도와 역문서 빈도)는 각 단어가 요약에 얼마나 자주 나오는지에 따라 가중치를 주고, 많은 요약에 나오는 단어의 가중치는 낮춥니다. 저희는 유니그램(unigram)을 사용합니다.
- **Bag-of-Words (BoW)**는 문서들로부터 어휘 사전을 만들고, 각 요약을 고정 길이의 이진 벡터로 표현합니다. 어휘 사전의 단어가 있으면 1, 없으면 0입니다.

### 모델

로지스틱 회귀(LR), 확률적 경사 하강법(SGD), 서포트 벡터 머신(SVM), 그리고 두 가지 그래디언트 부스팅 모델인 LightGBM과 XGBoost를 사용합니다. 모두 텍스트 분류에 널리 알려진 모델입니다.

### 평가 지표

정밀도(precision), 재현율(recall), F1-score와 함께 정보 검색 분야의 순위 지표를 보고합니다. 할인 누적 이득(Discounted Cumulative Gain, DCG)은 순위 목록에 있는 항목들의 관련도를 더하되, 각 항목을 순위의 로그로 할인합니다. 따라서 관련 있는 항목은 상위에 있을수록 더 크게 반영됩니다. 이를 이상적인 순서의 DCG로 나누면 정규화된 점수가 됩니다.

$$
\mathrm{nDCG@}K = \frac{\mathrm{DCG@}K}{\mathrm{IDCG@}K}
$$

값이 1에 가까울수록 상위에 놓인 예측이 관련 있는 예측이라는 뜻입니다. 저희는 $$K = 3$$을 사용합니다.

## 실험

**데이터.** 2000년 5월 1일부터 2020년 5월 1일 사이에 개봉하고 사용자 투표가 100건 이상인 영화의 메타데이터를 IMDb에서 수집했습니다. 원본 데이터는 18,538편이었고, 전처리 후 17,973편이 남았습니다.

**레이블.** 가장 빈도가 높은 20개 장르는 불균형이 심합니다. 드라마가 23.9%, 코미디가 13.7%를 차지하는 반면 서부극은 0.19%입니다. 그래서 이를 각각 약 6,500개 규모의 균형 잡힌 5개 클래스로 묶었습니다. 액션(액션, 범죄), 코미디(코미디, 로맨스), 드라마, 호러(호러, 미스터리, 스릴러, 판타지, SF), 기타(나머지 모든 장르)입니다.

| 모델 | TF-IDF nDCG@3 | TF-IDF F1 | BoW nDCG@3 | BoW F1 |
|:------|:--------------|:----------|:-----------|:-------|
| LR | 0.504 | 0.628 | 0.485 | 0.601 |
| SGD | 0.473 | 0.610 | 0.411 | 0.560 |
| SVM | 0.47 | 0.607 | 0.414 | 0.556 |
| LightGBM | 0.48 | 0.601 | 0.472 | 0.613 |
| XGBoost | 0.46 | 0.581 | 0.471 | 0.594 |

모델과 텍스트 표현별 nDCG@3과 F1-score입니다. 정밀도와 재현율은 논문에 있습니다.
{:.figcaption}

[![TF-IDF와 Bag-of-Words에서 5개 모델의 nDCG@3, 정밀도, 재현율, F1-score를 비교한 막대그래프 4개](/assets/img/blog/movie-genre-prediction/fig1-model-comparison.png){:width="2601" height="1981" loading="lazy"}](/assets/img/blog/movie-genre-prediction/fig1-model-comparison.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

TF-IDF(파란색 막대)와 Bag-of-Words(주황색 막대)에서의 5개 모델을 지표별 패널 하나씩으로 나타냈습니다. 모든 패널에서 TF-IDF의 로지스틱 회귀가 가장 높은 막대이고, Bag-of-Words로 바꿨을 때 SGD와 SVM이 가장 크게 떨어집니다. 세로축이 0에서 시작하지 않으므로 차이가 실제보다 커 보인다는 점에 유의하시기 바랍니다. 논문의 그림 1. © 2024 IEEE. Reprinted from the ICAIIC 2024 proceedings.
{:.figcaption}

- **TF-IDF와 로지스틱 회귀의 조합이 가장 좋습니다.** 4개 지표 모두에서 가장 높은 값을 보입니다. nDCG@3 0.504, 정밀도 0.602, 재현율 0.654, F1-score 0.628입니다.
- **F1 격차는 작고, 순위 지표의 격차는 더 큽니다.** F1-score에서는 SGD와 SVM이 바짝 뒤따릅니다(0.610과 0.607). nDCG@3에서는 SGD와의 차이가 약 0.03이고, 0.5를 넘는 모델은 로지스틱 회귀뿐입니다.
- **Bag-of-Words에서는 결과가 갈립니다.** nDCG@3(0.485)과 정밀도(0.589)는 여전히 로지스틱 회귀가 가장 좋지만, 재현율(0.646)과 F1-score(0.613)는 LightGBM이 가장 좋습니다.
- **선형 모델이 텍스트 표현에 가장 크게 좌우됩니다.** 표를 보면 TF-IDF에서 Bag-of-Words로 바꿨을 때 SGD와 SVM은 nDCG@3이 약 0.06 떨어지는 반면, 두 부스팅 모델은 거의 변하지 않습니다.

## 한계

이 과제는 이 모델들에게 어렵습니다. 데이터셋이 작고, 줄거리 요약은 짧으며 충분히 서술적이지 않은 경우가 많습니다. 요약이 영화의 모든 장르를 드러낼 만큼 이야기를 충분히 전달하지 못할 수 있습니다. 어떤 모델도 요약의 문맥을 이해하지는 못합니다.

향후 과제로, 저희는 Word2Vec 같은 단어 임베딩 모델이 더 나은 특징을 학습하는 방법이 될 것으로 봅니다. 요약이 서술적이고 이야기 형식일 때는 사전 학습된 임베딩 모델이 전통적 머신러닝보다 더 나은 선택일 수 있습니다.

## 인용

```bibtex
@inproceedings{kim-etal-2024-approach,
    title = "An Approach on Improving the Recommender System: Predicting Movie Genres Based on Plot Summaries",
    author = "Kim, Gun Il  and
      Kim, Jae Heon  and
      Kim, Minkyoung  and
      Kwon, Taekyoung  and
      Jang, Beakcheol",
    booktitle = "2024 International Conference on Artificial Intelligence in Information and Communication (ICAIIC)",
    month = feb,
    year = "2024",
    address = "Osaka, Japan",
    publisher = "IEEE",
    url = "https://ieeexplore.ieee.org/abstract/document/10463349/",
    doi = "10.1109/ICAIIC60209.2024.10463349",
    pages = "270--274",
}
```
