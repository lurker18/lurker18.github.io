---
title: "CNN-LSTM-Skip and CNN-GRU-Skip: Multi-Day Petrol Price Forecasting with Skip Connections (Mathematics 2023)"
description: >
  Mathematics 2023 논문 소개입니다. CNN-LSTM과 CNN-GRU 모델에 DenseNet 방식의 스킵 연결을 더해 국내 휘발유 가격을 최대 10일 앞까지 예측합니다.
venue: "Mathematics 2023"
paper_year: 2023
topic: applied
thumb:
  path: /assets/img/blog/thumbs/petroleum-price-prediction-cnn-lstm-gru.jpg
  width: 760
  height: 296
---

이 글은 2023년 *Mathematics*(MDPI)에 게재된 저희 논문 **Petroleum Price Prediction with CNN-LSTM and CNN-GRU Using Skip-Connection**을 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Beakcheol Jang (연세대학교 정보대학원)  
**게재:** Mathematics, 11권 3호, 논문 번호 547 (MDPI), 2023년 1월 19일 게재  
**링크:** [논문](https://www.mdpi.com/2227-7390/11/3/547) · [PDF](https://www.mdpi.com/2227-7390/11/3/547/pdf)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

유가 예측 연구의 대부분은 WTI와 브렌트(Brent) 원유 지수를 대상으로 하고, 한 시점 앞만 예측하며, 하나의 가격 시계열만으로 학습합니다. 저희는 한국의 휘발유 가격을 향후 10일 각각에 대해 예측하고, 두 가지 질문을 던집니다. 스킵 연결(skip connection)이 CNN-RNN 하이브리드 모델을 개선하는가, 그리고 외부 가격 시계열이 도움이 되는가입니다.

저희가 제안하는 두 모델 CNN-LSTM-Skip과 CNN-GRU-Skip은 밀집 층(dense layer) 바로 앞에서 원본 입력 윈도우를 순환 층(recurrent layer)의 출력과 이어 붙입니다(concatenate). 10일 앞 예측에서 다변량(multivariate) 버전은 피어슨 상관계수(Pearson correlation) 0.9885(LSTM 기반)와 0.9856(GRU 기반)을 기록했고, 같은 계열의 기본(vanilla) 모델과 CNN 하이브리드 베이스라인을 네 가지 지표 모두에서 앞섰습니다. 처음 며칠에 대해서는 휘발유 가격만 보는 모델이 비슷하거나 더 나은 성능을 보이며, 외부 시계열은 약 6일째부터 효과를 냅니다.

## 문제

원유는 석유 제품 가격의 50% 이상을 차지하므로 휘발유 가격은 원유 가격을 따라 움직이지만, 예측하기 어려운 불규칙하고 급격한 변동을 보입니다. 초기 연구들은 서포트 벡터 머신(support vector machine), ARIMA, 역전파 신경망(back-propagation network)을 사용했습니다. 최근 연구들은 여러 모델을 결합해 하이브리드 모델을 만들었는데, 대부분 단변량(univariate), 단일 시점(single-step) 설정에서 원유 가격을 예측하는 데 쓰였습니다. 휘발유 가격을 예측하는 연구 자체가 드물고, 하루 앞 예측으로는 급격한 변화에 대비할 시간이 거의 없습니다.

## 아이디어: 이어 붙이는 방식의 스킵 연결

스킵 연결은 여러 층으로 이루어진 블록을 건너뛰어 정보를 전달합니다. ResNet은 블록의 입력을 출력에 더합니다. DenseNet은 둘을 이어 붙이므로, 처음 입력의 정보가 마지막 층까지 그대로 남아 있고 특징을 재사용할 수 있습니다.

[![모든 합성곱 층의 출력이 곡선 화살표를 통해 이후의 모든 층으로 전달되는 DenseNet 블록 다이어그램](/assets/img/blog/petroleum-price/fig1-densenet-skip-connections.png){:width="2321" height="841" loading="lazy"}](/assets/img/blog/petroleum-price/fig1-densenet-skip-connections.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

합성곱(convolution) 층 5개로 이루어진 DenseNet 블록입니다. 색깔별 화살표는 한 층의 특징 맵(feature map)을 이후의 모든 층으로 전달하고, 전달된 특징 맵은 그곳에서 이어 붙여집니다. 따라서 가장 앞쪽의 특징도 밀집 층에서 여전히 사용할 수 있습니다. 논문의 그림 1.
{:.figcaption}

저희는 이어 붙이는 방식을 택해 한 번만 적용합니다. 원본 입력 윈도우가 CNN-RNN 인코더 전체를 건너뛰어, 완전 연결 층(fully connected layer) 바로 앞에서 인코더 출력과 합쳐집니다.

## 동작 방식

[![제안 모델의 구조도: 입력 윈도우, 합성곱과 맥스 풀링 2단계, LSTM 또는 GRU 층, 이어 붙이는 스킵 연결, 밀집 층, 출력](/assets/img/blog/petroleum-price/fig2-proposed-model-architecture.png){:width="2425" height="947" loading="lazy"}](/assets/img/blog/petroleum-price/fig2-proposed-model-architecture.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

제안하는 두 모델을 하나의 그림으로 나타냈습니다. 입력 윈도우는 합성곱과 맥스 풀링(max pooling) 단계를 두 번 거친 뒤, LSTM 층 2개 또는 GRU 층 2개를 통과합니다. 아래쪽의 녹색 화살표가 스킵 연결입니다. 평탄화한(flattened) 입력 윈도우를 인코더 전체를 건너뛰어 전달하고, 밀집 층 앞에서 평탄화한 순환 층 출력과 이어 붙입니다. 논문의 그림 2.
{:.figcaption}

1. **입력.** 과거 14일의 윈도우입니다. 다변량 버전은 하루당 7개 변수를 사용합니다. 보통휘발유, 고급휘발유, 경유, WTI, 브렌트유, 두바이유, 난방유입니다. 단변량 버전은 열 하나만 남깁니다.
2. **CNN.** 1차원(1D) 합성곱 층 2개가 각각 맥스 풀링과 짝을 이루어, 날짜와 변수에 걸친 지역적 패턴을 추출합니다.
3. **RNN.** 순환 층 2개가 더 긴 범위의 의존성을 모델링합니다. LSTM(입력, 망각, 출력의 3개 게이트)을 쓴 변형과 GRU(리셋, 업데이트의 2개 게이트, 따라서 파라미터가 더 적음)를 쓴 변형을 하나씩 만들었습니다.
4. **스킵 연결.** 평탄화한 순환 층 출력과 평탄화한 입력 윈도우를 이어 붙입니다.
5. **밀집 층.** leaky-ReLU 활성화 함수를 쓰는 밀집 층을 여러 개 쌓아 향후 10일의 가격을 출력합니다.

| 구성 요소 | CNN-LSTM-Skip | CNN-GRU-Skip |
|:----------|:--------------|:-------------|
| Conv1D 층 | 2개 (필터 512, 512개), 커널 크기 3 | 2개 (필터 512, 256개), 커널 크기 1 |
| 순환 층 | LSTM 2개, 유닛 512개 | GRU 2개, 각각 유닛 256개 |
| 밀집 층 | 5 | 6 |

제안하는 두 모델의 구성.
{:.figcaption}

## 실험

**데이터.** 2012년 1월 1일부터 2021년 12월 1일까지의 일별 가격으로, 결측값 없이 3623행입니다. 한국석유공사 공식 웹사이트와 Yahoo Finance에서 수집했습니다. 모든 값은 최소-최대 스케일링(min-max scaling)으로 0에서 1 사이 범위로 변환했습니다. 학습, 검증, 테스트 데이터는 7:1:2로 나누었습니다.

**설정.** 입력으로 과거 7일에서 31일 사이를 시도했고 14일 윈도우로 정했습니다. 100 에포크과 10% 드롭아웃을 쓴 첫 설정에서는 과적합(overfitting)이 발생해, 각 모델을 드롭아웃 없이 500 에포크 동안 학습했습니다. 옵티마이저는 Adam이며 학습률은 $$3 \times 10^{-4}$$로 고정했습니다.

**모델.** 총 12개입니다. LSTM과 GRU 각각에 대해 기본 네트워크, CNN 하이브리드, 저희의 스킵 연결 모델을 비교하며, 모델마다 단변량(U) 버전과 다변량(M) 버전이 있습니다.

**지표.** MAE, RMSE, 피어슨 상관계수, $$R^2$$이며, 정규화된 시계열에서 계산했습니다.

아래 표는 예측 기간(forecast horizon) 가운데 세 지점의 RMSE입니다(낮을수록 좋음).

| 모델 | 1일 | 5일 | 10일 |
|:------|:------|:------|:-------|
| LSTM (U) | 0.0323 | 0.0380 | 0.0527 |
| LSTM (M) | 0.0420 | 0.0435 | 0.0516 |
| CNN-LSTM (U) | 0.0301 | 0.0371 | 0.0456 |
| CNN-LSTM (M) | 0.0301 | 0.0309 | 0.0374 |
| CNN-LSTM-Skip (U) | 0.0206 | 0.0302 | 0.0387 |
| CNN-LSTM-Skip (M) | 0.0203 | 0.0313 | 0.0298 |
| GRU (U) | 0.0158 | 0.0269 | 0.0405 |
| GRU (M) | 0.0313 | 0.0332 | 0.0422 |
| CNN-GRU (U) | 0.0182 | 0.0293 | 0.0398 |
| CNN-GRU (M) | 0.0218 | 0.0269 | 0.0345 |
| CNN-GRU-Skip (U) | 0.0180 | 0.0276 | 0.0386 |
| CNN-GRU-Skip (M) | 0.0210 | 0.0238 | 0.0319 |

1일, 5일, 10일 앞 예측의 RMSE로, 논문의 표 1과 표 2에서 가져왔습니다.
{:.figcaption}

[![예측 일수 1일부터 10일까지의 피어슨 상관계수, MSE, MAE, RMSE, R-squared를 나타낸 선 그래프 10개. 왼쪽은 LSTM 기반 모델, 오른쪽은 GRU 기반 모델](/assets/img/blog/petroleum-price/fig3-metrics-by-horizon.jpg){:width="2008" height="2613" loading="lazy"}](/assets/img/blog/petroleum-price/fig3-metrics-by-horizon.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

1일부터 10일까지 모든 예측 기간의 전체 지표이며, 왼쪽이 LSTM 계열, 오른쪽이 GRU 계열입니다. 다변량 스킵 모델(주황색)은 거의 모든 예측 기간에서 상관계수가 가장 높고 10일째에 오차가 가장 낮습니다. 반면 단변량 기본 모델(녹색)은 8일과 9일 무렵에 오차가 급격히 커집니다. 논문의 그림 3.
{:.figcaption}

- **장기 예측.** 10일 시점에서 다변량 스킵 모델은 네 가지 지표 모두에서 같은 계열 중 가장 좋습니다. CNN-LSTM-Skip (M)의 $$R^2$$는 0.9599이고, CNN-LSTM (M)은 0.9366, 단변량 기본 LSTM은 0.8742입니다. CNN-GRU-Skip (M)은 0.9540이고, CNN-GRU (M)은 0.9460입니다.
- **단기 예측.** 스킵 모델이 모든 경우에 앞서는 것은 아닙니다. 1일 예측에서는 단순한 단변량 GRU가 12개 모델 가운데 오차가 가장 낮고 $$R^2$$가 가장 높습니다(MAE 0.0104, RMSE 0.0158, $$R^2$$ 0.9885). 2~4일 예측에서는 저희의 단변량 스킵 모델이 이를 앞지릅니다.
- **단변량 대 다변량.** 전체적으로 단변량 스킵 모델은 1~5일에서, 다변량 스킵 모델은 6~10일에서 가장 강합니다. 다만 그 경계가 뚜렷하지는 않습니다. GRU 계열에서는 5일 시점에 이미 다변량 모델의 RMSE가 더 낮습니다.
- **LSTM 대 GRU.** 논문에서 저희는 5일 이상의 예측에는 다변량 CNN-GRU-Skip이 가장 좋은 모델이라고 결론지었습니다. 표를 보면 이 모델은 5, 6, 8, 9일에서 대응하는 LSTM 모델보다 MAE와 RMSE가 낮고, 7일과 10일에서는 LSTM 기반 모델이 근소하게 앞섭니다.

## 확인한 점

**추가 변수를 쓸모 있게 만드는 것은 합성곱입니다.** 7개 변수를 모두 입력받은 기본 LSTM은 1일과 5일에서 단변량 모델보다 RMSE가 높습니다. 합성곱 층을 앞에 두면 다변량 CNN-LSTM이 10일 전 구간에서 단변량 기본 LSTM을 앞섭니다.

**외부 가격은 단기에는 노이즈이고, 이후에는 신호입니다.** 원유 가격의 변화가 휘발유 가격에 반영되기까지는 며칠, 길게는 몇 주가 걸릴 수 있습니다. 앞으로 며칠간은 휘발유 시계열만으로 충분합니다. 9일과 10일에서 단변량과 다변량 CNN-LSTM-Skip 모델의 피어슨 상관계수는 약 1.8~2.2% 차이가 납니다.

**GRU는 적은 데이터에 잘 맞습니다.** 변수당 4000행 미만인 데이터에서는 더 단순한 GRU가 LSTM과 비슷하거나 더 나은 성능을 낼 수 있습니다. 저희는 기본 GRU의 1일 예측 결과가 좋았던 이유를 이렇게 설명합니다.

## 한계

외부 변수는 단기 예측에서는 노이즈가 많고 불필요할 수 있어, 다변량 모델은 더 긴 예측 기간에서만 효과를 냅니다. 향후 연구로, 유가가 움직이는 이유를 설명해 줄 수 있는 뉴스 기사나 소셜 미디어 게시물 같은 텍스트 데이터를 추가할 계획입니다.

## 인용

```bibtex
@article{math11030547,
    author = {Kim, Gun Il and Jang, Beakcheol},
    title = {Petroleum Price Prediction with CNN-LSTM and CNN-GRU Using Skip-Connection},
    journal = {Mathematics},
    volume = {11},
    number = {3},
    article-number = {547},
    year = {2023},
    publisher = {Multidisciplinary Digital Publishing Institute},
    issn = {2227-7390},
    doi = {10.3390/math11030547},
    url = {https://www.mdpi.com/2227-7390/11/3/547}
}
```
