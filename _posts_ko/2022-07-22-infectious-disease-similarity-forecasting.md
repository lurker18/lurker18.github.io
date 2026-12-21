---
title: "Outbreaks and Internet Data: How Closely Web Signals Track Infectious Diseases (JBI 2022)"
description: >
  Journal of Biomedical Informatics 논문 소개입니다. 9개 감염병에 대해 국내 공식 발생 통계와 뉴스, SNS, 검색 데이터를 비교합니다.
venue: "Journal of Biomedical Informatics 2022"
paper_year: 2022
topic: applied
thumb:
  path: /assets/img/blog/thumbs/infectious-disease-similarity-forecasting.jpg
  width: 760
  height: 647
---

이 글은 *Journal of Biomedical Informatics*에 게재된 저희 논문 **Deep similarity analysis and forecasting of actual outbreak of major infectious diseases using Internet-Sourced data**를 소개합니다.
{:.lead}

**저자:** Beakcheol Jang, Yeongha Kim, Gun Il Kim, Jong Wook Kim (연세대학교 정보대학원, 상명대학교 컴퓨터과학과)  
**게재:** Journal of Biomedical Informatics, 133권, 논문 번호 104148 (2022), 2022년 7월 22일 온라인 공개  
**링크:** [논문](https://doi.org/10.1016/j.jbi.2022.104148) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/35878824/)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

공식 발생(outbreak) 통계는 신뢰할 수 있지만 느립니다. 뉴스, SNS, 검색 엔진은 감염병 발생에 훨씬 빨리 반응합니다. 저희는 이러한 웹 신호가 공식 수치를 얼마나 가깝게 따라가는지, 그리고 공식 수치를 예측하는 데 도움이 되는지를 살펴봅니다.

9개 감염병(infectious disease)을 대상으로, 100주 동안 질병관리본부(KCDC)의 주간 환자 수를 세 종류의 인터넷 기반 데이터와 비교했습니다. 검색어(search query)가 공식 수치를 가장 일관되게 따라갔고, 감염병마다 가장 잘 맞는 출처가 달랐습니다. 또한 딥러닝 예측 모델에 웹 데이터를 추가하면 평균 정확도가 0.36에서 최대 0.72까지 올랐습니다.

## 문제

질병관리 기관은 정제된 중앙집중형 체계를 통해 발생 통계를 수집하고 공개합니다. 이 체계에서는 충분히 검증된 수치가 공개되기까지 최대 2주의 소요 시간이 필요합니다. 빠르게 퍼지는 감염병에는 늦은 시점입니다.

발생에 관한 정보는 인터넷에 훨씬 일찍 나타납니다. 이러한 데이터로 발생을 탐지한 연구는 많지만, 대부분 한 종류의 출처나 하나의 발생 사례만 살펴봅니다. 발생 정보는 한 출처에만 머물지 않으며, 공식 데이터와 가장 잘 맞는 출처는 감염병마다 다를 수 있습니다.

## 접근 방법

저희는 9개 감염병에 대해 세 가지 출처를 나란히 놓고 세 가지 질문을 던집니다.

1. 각 출처는 감염병별로 공식 환자 수와 얼마나 유사합니까?
2. 어떤 요인이 유사도를 높입니까?
3. 웹 데이터는 향후 환자 수 예측을 개선합니까?

## 동작 방식

### 데이터

2018년 4월 8일부터 2020년 3월 8일까지 100주 동안의 데이터를 수집했습니다.

- **공식 데이터:** KCDC의 주간 발생 기록 234,591건.
- **뉴스:** NAVER 뉴스 API로 수집한 기사 192,349건.
- **SNS:** Twitter 스트리밍 API로 수집한 트윗 37,294건.
- **검색어:** NAVER 검색 트렌드 플랫폼에서 집계한 각 감염병의 검색 비중.

9개 감염병은 백일해, A형 간염, 수두, 세균성 이질, 신증후군출혈열(HFRS), 유행성이하선염(볼거리), 말라리아, 장출혈성대장균감염증(EHEC), 레지오넬라증입니다. 검색에는 9개의 공식 병명과 흔히 쓰이는 동의어 4개를 합쳐 13개의 키워드를 사용했습니다.

### 유사도

감염병과 출처의 조합마다 웹 데이터의 주간 데이터양과 주간 감염자 수를 피어슨 상관계수(Pearson correlation coefficient, PCC)로 비교합니다. 값이 0.1을 넘으면 정량적 관계가 있는 것으로, 0.3을 넘으면 뚜렷한 관계가 있는 것으로 해석했습니다.

[![감염병별 9개의 선 그래프. 각 그래프는 100주 동안의 주간 공식 환자 수와 뉴스, SNS, 검색어 데이터양을 함께 보여 줍니다](/assets/img/blog/infectious-disease-similarity/fig2-weekly-time-series.jpg){:width="1700" height="1448" loading="lazy"}](/assets/img/blog/infectious-disease-similarity/fig2-weekly-time-series.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

비교의 원자료입니다. 9개 감염병 각각에 대해 공식 주간 환자 수(검은색, 왼쪽 축) 위에 뉴스, SNS, 검색어 데이터의 양을 0에서 1 사이의 척도로(빨간색, 초록색, 파란색, 오른쪽 축) 겹쳐 그렸습니다. 어떤 패널에서는 웹 데이터 곡선이 환자 수와 함께 오르내리고, 다른 패널에서는 거의 따라가지 못합니다. PCC는 이 차이를 수치로 나타냅니다. 논문의 그림 2. Reprinted from Journal of Biomedical Informatics 133, 104148, © 2022 Elsevier Inc.
{:.figcaption}

### 예측

주간 환자 수는 시퀀스-투-시퀀스(sequence-to-sequence, Seq2Seq) 모델로 예측합니다. Seq2Seq는 인코더(encoder)와 디코더(decoder)로 이루어져 하나의 시퀀스를 다른 시퀀스로 변환하는 신경망입니다. 인코더와 디코더는 각각 메모리 셀 32개를 가진 LSTM 층 하나로 구성됩니다. 모델은 20주를 입력으로 받아 다음 2주를 예측합니다. 시계열의 70%로 학습하고 나머지 30%로 평가합니다. 예측 정확도는 예측한 환자 수와 실제 환자 수 사이의 PCC이며, 오차는 평균 제곱근 오차(root mean square error, RMSE)입니다.

## 실험

### 어떤 출처가 어떤 감염병을 따라갈까요?

| 감염병 | 뉴스 | SNS | 검색어 |
|:--------|:-----|:----|:-------------|
| 백일해 | 0.07 | 0.19 | 0.52 |
| A형 간염 | 0.06 | 0.46 | 0.17 |
| 수두 | 0.23 | 0.30 | 0.43 |
| 세균성 이질 | −0.03 | 0.08 | 0.39 |
| HFRS | 0.38 | 0.25 | 0.34 |
| 유행성이하선염 | 0.38 | 0.32 | 0.30 |
| 말라리아 | 0.31 | 0.05 | 0.19 |
| EHEC | −0.14 | −0.04 | 0.20 |
| 레지오넬라증 | −0.22 | −0.08 | 0.11 |

공식 주간 환자 수와 각 웹 데이터 사이의 유사도(PCC)입니다.
{:.figcaption}

- **검색어가 가장 일관된 신호입니다.** 9개 감염병 모두 검색 데이터와의 PCC가 0.1을 넘고, 56%는 0.3을 넘습니다. 뉴스에서는 이 비율이 각각 44%와 33%, 트윗에서는 56%와 22%입니다.
- **감염병마다 가장 잘 맞는 출처가 다릅니다.** 백일해, 수두, 세균성 이질, EHEC, 레지오넬라증은 검색어와 가장 잘 맞습니다. A형 간염은 트윗과 가장 잘 맞습니다. HFRS, 유행성이하선염, 말라리아는 뉴스와 가장 잘 맞습니다.
- **한 출처가 약하다고 다른 출처까지 약한 것은 아닙니다.** 백일해는 뉴스와는 거의 관련이 없지만(0.07) 검색어와는 0.52에 이릅니다.

### 웹 데이터는 예측에 도움이 될까요?

| 모델 입력 | 평균 정확도 (PCC) | 평균 RMSE |
|:-------------------|:--------------------|:----------|
| 공식 데이터만 | 0.36 | 0.26 |
| 뉴스 추가 | 0.64 | 0.24 |
| SNS 추가 | 0.72 | 0.21 |
| 검색어 추가 | 0.54 | 0.22 |

9개 감염병에 대해 평균한 Seq2Seq 예측 결과입니다.
{:.figcaption}

세 출처 중 어느 것을 추가해도 평균 정확도가 오르며, 향상 폭은 SNS, 뉴스, 검색어 순입니다. 감염병에 따라 결과 차이가 큽니다. 말라리아는 트윗을 사용했을 때 정확도 0.96으로 예측되지만, 레지오넬라증은 뉴스를 사용하면 0.07, 검색어를 사용하면 0.04에 머뭅니다.

[![감염병별 9개의 선 그래프. 실제 주간 환자 수와 SNS 데이터를 함께 사용한 모델의 예측값을 비교합니다](/assets/img/blog/infectious-disease-similarity/fig12-sns-prediction.jpg){:width="1900" height="1538" loading="lazy"}](/assets/img/blog/infectious-disease-similarity/fig12-sns-prediction.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

공식 환자 수와 SNS 데이터를 함께 사용한 모델의 예측값(초록색 파선)과 실제 주간 환자 수(검은색)를 비교한 그림입니다. 70주 차에 그어진 세로 파선의 왼쪽은 학습 구간, 오른쪽은 평가 구간입니다. 평가 구간에서 말라리아 예측은 실제 곡선에 가깝게 유지되지만, 수두와 A형 간염 예측은 실제보다 높게 나옵니다. 논문의 그림 12. Reprinted from Journal of Biomedical Informatics 133, 104148, © 2022 Elsevier Inc.
{:.figcaption}

## 확인한 점

**웹에 많이 등장할수록 유사도가 높습니다.** 뉴스 기사와 트윗이 많은 감염병은 감염자 수도 많고 유사도도 높으며, SNS에서의 말라리아만 예외입니다. 다시 말해 감염병이 자주 발생할수록 온라인에 자주 등장하고, 두 곡선도 더 잘 일치합니다.

**규모가 크고 넓게 퍼진 발생일수록 따라가기 쉽습니다.** 유사도는 감염자 수가 많을수록, 그리고 감염병이 발생한 지역 수가 많을수록 높아집니다. 국지적인 발생은 웹 데이터에 흔적을 거의 남기지 않습니다.

**음의 상관관계도 정보입니다.** 예측 정확도는 대체로 유사도보다 높습니다. EHEC의 경우 뉴스와의 유사도는 −0.14이지만, 뉴스를 사용한 예측의 정확도는 0.63에 이릅니다. 강한 역의 관계는 유사도 점수를 낮추지만, 모델이 학습할 수 있는 단서는 여전히 제공합니다.

**데이터가 많을수록 예측이 좋아집니다.** 예측 정확도 역시 관련 웹 데이터의 양과 감염자 수가 많을수록 높아집니다.

저희는 9개 감염병 중 5개를 고르는 126가지 조합 전체에 대해 유의성 검정(significance test)으로 이 관계들을 각각 확인했고, 모두 0.05 미만의 p-값으로 뒷받침되었습니다.

**공개 시스템.** 저희는 웹 기반 시스템을 구축해 운영했습니다. 이 시스템은 선택한 감염병과 날짜에 대해 공식 데이터와 웹 데이터의 주간 추이, 그리고 피어슨(Pearson), 스피어만(Spearman), 코사인(cosine), 유클리드(Euclidean)의 네 가지 척도로 계산한 유사도를 보여 줍니다.

[![웹 시스템의 블록 다이어그램. 웹 프런트엔드, 웹 백엔드, 데이터 수집의 세 계층으로 구성됩니다](/assets/img/blog/infectious-disease-similarity/fig8-system-architecture.jpg){:width="1200" height="1159" loading="lazy"}](/assets/img/blog/infectious-disease-similarity/fig8-system-architecture.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

시스템은 세 계층으로 이루어집니다. 데이터 수집 계층은 KCDC 발생 통계와 뉴스, SNS, 검색어 데이터를 데이터베이스에 저장합니다. 웹 백엔드는 사용자의 요청을 쿼리로 바꾸고 결과를 JSON으로 반환하며, 웹 프런트엔드는 유사도를 계산하고 차트를 그립니다. 논문의 그림 8. Reprinted from Journal of Biomedical Informatics 133, 104148, © 2022 Elsevier Inc.
{:.figcaption}

## 한계

저희는 감염병의 이름만으로 검색했습니다. 다른 키워드도 감염자 수와 관련이 있을 수 있지만 사용하지 않았습니다. 향후 연구로는 같은 분석을 일반적인 감염병을 넘어 자연환경, 지리 정보, 경제·정치 현상 같은 다른 영역으로 확장할 수 있을 것으로 봅니다.

## 인용

```bibtex
@article{jang2022deep,
    title = "Deep similarity analysis and forecasting of actual outbreak of major infectious diseases using {I}nternet-{S}ourced data",
    author = "Jang, Beakcheol  and
      Kim, Yeongha  and
      Kim, Gun Il  and
      Kim, Jong Wook",
    journal = "Journal of Biomedical Informatics",
    volume = "133",
    pages = "104148",
    year = "2022",
    publisher = "Elsevier",
    issn = "1532-0464",
    doi = "10.1016/j.jbi.2022.104148",
    url = "https://doi.org/10.1016/j.jbi.2022.104148",
}
```
