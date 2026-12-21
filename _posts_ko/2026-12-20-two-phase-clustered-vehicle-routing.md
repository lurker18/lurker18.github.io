---
title: "Two-Phase Clustered Vehicle Routing: Sales Territory Design under a Time Budget (arXiv 2024)"
description: >
  프리프린트 소개입니다. 군집화로 영업 구역을 다시 나누고, 하루 8시간 근무 조건에서 구역별 경로를 구성합니다. 고객 약 15,000곳을 대상으로 한 사례 연구입니다.
venue: "arXiv preprint"
paper_year: 2024
topic: applied
thumb:
  path: /assets/img/blog/thumbs/two-phase-clustered-vehicle-routing.jpg
  width: 760
  height: 318
---

이 글은 저희 프리프린트 **A two-phase clustered vehicle routing for sales territory design and time-constrained delivery**를 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Eun Ha Neul Ko, Kyung Sung Lee, Beakcheol Jang (연세대학교 정보대학원)  
**상태:** arXiv 프리프린트, 2024  
**링크:** [코드 및 합성 데이터](https://github.com/lurker18/CSRPT)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

일용소비재(fast-moving consumer goods, FMCG) 유통사는 현장 영업 조직에 대해 두 가지를 정해야 합니다. 어느 고객을 어느 지점에 배정할지, 그리고 영업 사원이 매일 어떤 순서로 고객을 방문할지입니다. 두 결정은 보통 따로 연구되지만, 영업 구역(sales territory)이 잘못 나뉘어 있으면 경로를 아무리 잘 짜도 매일의 경로가 모두 나빠집니다.

저희는 두 결정을 시간 제약이 있는 군집 차량 경로 문제(clustered vehicle routing problem, CluVRP)로 함께 다루고, 두 단계로 풉니다. 1단계에서는 군집화(clustering) 기법으로 영업 구역을 다시 나눕니다. 2단계에서는 하루 8시간 근무 조건에서 구역별 일일 경로를 구성합니다.

한국의 주요 음료·주류 유통사와 진행한 사례 연구에서, 이 재설계는 일일 영업 경로(sales route) 수를 한 권역(district)에서 최대 29%, 지점이 둘 이상인 네 개 권역 전체에서 약 21% 줄였습니다.

## 문제

한 권역 안에는 여러 영업 지점이 있습니다. 각 지점은 영업 사원을 내보내고, 영업 사원은 정해진 일정에 따라 고객을 방문해 방문처마다 주문을 받고 진열 상태를 점검합니다. 여기에는 서로 맞물린 두 가지 결정이 있습니다.

- **구역 결정**은 각 고객을 지점에 배정합니다.
- **경로 결정**은 지점이 하루에 몇 개의 경로를 운영할지와 각 경로의 방문 순서를 정합니다.

구역 사이의 경계가 잘 맞지 않으면 그 비용은 경로 구성 단계가 떠안습니다. 고객 군집 사이를 길게 건너뛰는 이동이 생기고, 근무 시간을 계속 초과하는 경로가 나오며, 다른 곳에서는 영업 사원의 시간이 남습니다.

이 사례는 두 가지 점에서 고전적인 문제와 다릅니다. 첫째, 영업 구역은 주어진 입력이 아니라 그 자체가 설계 대상입니다. 둘째, 경로를 실제로 제한하는 것은 차량이 실을 수 있는 무게가 아니라 하루 근무 시간입니다. 두 결정을 함께 푸는 문제는 NP-난해(NP-hard)이므로 저희는 문제를 둘로 나눴습니다. 이렇게 하면 두 결정을 함께 최적화한 해는 포기하게 되지만, 그 대신 안정적이고 해석하기 쉬운 경계를 얻으며, 이 경계는 고객 구성이 바뀔 때 몇 분 안에 다시 계산할 수 있습니다.

## 동작 방식

[![분석 파이프라인 도식: 고객 기록을 다섯 가지 방법으로 군집화해 점수를 매기고, 거리 행렬을 경로 구성 단계에 넣어 그 결과로 나온 경로를 지도에 그립니다](/assets/img/blog/cluvrp/fig1-analysis-pipeline.jpg){:width="2285" height="888" loading="lazy"}](/assets/img/blog/cluvrp/fig1-analysis-pipeline.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

두 과업으로 이루어진 파이프라인입니다. 왼쪽에서는 고객 기록을 다섯 가지 후보 방법으로 군집화해 영업 구역을 만들고, 네 가지 타당성 지수로 점수를 매깁니다. 오른쪽에서는 구역마다 거리 행렬을 만들고 경로를 CVRP로 최적화한 뒤 결과를 지도에 그립니다. 논문의 그림 1.
{:.figcaption}

### 1단계: 영업 구역 나누기

각 권역은 기존 지점 수를 그대로 유지하고, 스케일링한 위도와 경도를 기준으로 고객을 지점 수만큼의 구역으로 군집화합니다. 저희는 서로 다른 계열의 군집화 방법 다섯 가지를 비교했습니다.

- **k-means**: 각 고객을 가장 가까운 중심점(centroid)에 배정합니다.
- **Ward 연결법을 사용한 계층적 군집화(hierarchical clustering)**: 작은 그룹을 단계적으로 병합합니다.
- **스펙트럼 군집화(spectral clustering)**: 고객의 최근접 이웃 그래프를 분할합니다.
- **가우시안 혼합 모델(Gaussian mixture models)**: 고객 위치를 가우시안의 혼합으로 적합합니다.
- **자기조직화 지도(self-organizing map, SOM)**: 단층 경쟁 학습 신경망으로, 뉴런 격자가 입력 공간의 배치를 보존합니다.

각 분할은 표준적인 군집 타당성 지수(cluster-validity index) 네 가지, 즉 Silhouette, Davies–Bouldin, Calinski–Harabasz, Dunn으로 평가합니다. 지수 하나만으로는 군집화 결과의 순위가 일관되지 않을 수 있으므로, 네 지수 가운데 적어도 세 개에서 가장 좋은 방법만 그 권역의 선호 방법으로 정합니다.

### 2단계: 구역별 경로 구성

구역 안에서는 용량 제약 차량 경로 문제(capacitated vehicle routing problem, CVRP)를 풉니다. 모든 고객은 정확히 한 번 방문되고, 모든 경로는 지점 거점(depot)에서 출발해 거점으로 돌아오며, 한 경로의 이동 시간과 서비스 시간의 합은 하루 시간 예산(time budget) $$T$$, 즉 8시간을 넘을 수 없습니다.

$$
\sum_{i \neq j} t_{ij}\, x_{ijk} + \sum_{i} \tau_i\, y_{ik} \le T
$$

여기서 $$x_{ijk}$$는 경로 $$k$$가 고객 $$i$$에서 고객 $$j$$로 이동하는지를, $$y_{ik}$$는 경로 $$k$$가 고객 $$i$$를 방문하는지를 나타내며, $$t_{ij}$$는 이동 시간, $$\tau_i$$는 서비스 시간입니다. 부분 순환(sub-tour)은 Miller–Tucker–Zemlin 제약식으로 배제합니다.

거리는 Haversine 공식으로 구한 대원 거리(great-circle distance)를 씁니다. 이 공식은 닫힌 형태의 근사식이어서, 고객 쌍마다 지도 서비스에 요청을 한 번씩 보낼 필요가 없습니다. 경로는 Google OR-Tools로 구성하며, 유도 지역 탐색(guided local search)을 사용하고 풀이 한 번에 1분의 제한을 둡니다. 구역의 경로 수를 하나씩 줄여 가다가 솔버가 실행 가능한 계획이 없다고 보고하면 멈추고, 실행 가능한 가장 작은 경로 수를 채택합니다.

## 실험

**데이터.** 2021년 1월부터 6월까지, 다섯 개 권역의 고객 약 15,000곳(음식점, 편의점, 개인 소매점)을 대상으로 했습니다. 권역은 Place A부터 Place E까지로 표기합니다. Place A에는 지점이 세 곳, Place B, C, D에는 각각 두 곳, Place E에는 한 곳이 있습니다. 협력사의 이름과 원본 좌표는 비밀유지계약에 따라 공개하지 않으며, 데이터에 섭동을 가해 만든 합성 데이터를 코드와 함께 공개합니다.

[![다섯 개 권역 각각의 고객 수와 일일 영업 경로 수를 나타낸 막대 그래프](/assets/img/blog/cluvrp/fig2-baseline-deployment.png){:width="2047" height="1367" loading="lazy"}](/assets/img/blog/cluvrp/fig2-baseline-deployment.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

출발점인 권역별 고객 수(빨간색)와 일일 영업 경로 수(파란색)입니다. 경로 수가 고객 수에 고르게 비례하지 않으며, 이 점이 데이터를 바탕으로 영업 구역을 다시 나누려는 동기입니다. 논문의 그림 2.
{:.figcaption}

**어떤 군집화 방법을 쓸까요?** Place E에는 지점이 하나뿐이어서 나눌 것이 없습니다. 나머지 네 권역의 결과는 다음과 같습니다.

| 권역 | 선호 방법 | Silhouette | Davies–Bouldin | Calinski–Harabasz |
|:---------|:----------|:-----------|:---------------|:------------------|
| Place A | SOM | 0.3955 | 0.9612 | 2915 |
| Place B | Ward | 0.4362 | 0.9082 | 1965 |
| Place C | SOM | 0.5031 | 0.7574 | 3206 |
| Place D | SOM | 0.3340 | 1.0642 | 1447 |

권역별로 선택된 방법과 그 점수입니다. Silhouette와 Calinski–Harabasz는 높을수록, Davies–Bouldin은 낮을수록 좋습니다.
{:.figcaption}

SOM은 Place A와 C에서 네 지수 가운데 세 개에서 가장 좋았습니다. Place B에서는 Ward 계층적 군집화가 네 지수 모두에서 가장 좋았습니다. Place D는 차이가 근소합니다. Silhouette와 Davies–Bouldin에서는 SOM이, Calinski–Harabasz에서는 k-means가(1449 대 1447), Dunn에서는 Ward가 앞서므로, 이 권역에서 SOM을 고른 것은 근소한 차이에 따른 선택입니다. Dunn 지수는 어느 권역에서도 SOM을 가장 좋게 평가하지 않았습니다.

[![다섯 가지 군집화 방법의 네 가지 군집 타당성 지수를 나타낸 막대 그래프로, Place A부터 D까지 권역마다 한 줄씩 배치되어 있습니다](/assets/img/blog/cluvrp/fig3-validity-indices.png){:width="1767" height="2930" loading="lazy"}](/assets/img/blog/cluvrp/fig3-validity-indices.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

모든 방법과 권역에 대한 네 가지 지수입니다. Place A에서는 SOM(빨간색)이 두드러지며 Calinski–Harabasz에서 가장 뚜렷하고, Place D에서는 막대들이 서로 비슷합니다. 논문의 그림 3.
{:.figcaption}

**경로는 몇 개가 필요할까요?** 권역마다 선호 분할을 적용하고 8시간 예산을 강제했을 때의 결과입니다.

| 권역 | 베이스라인 경로 수 | 제안 경로 수 | 변화율 |
|:---------|:----------------|:----------------|:-------|
| Place A | 31 | 22 | −29.0% |
| Place B | 20 | 16 | −20.0% |
| Place C | 19 | 15 | −21.1% |
| Place D | 16 | 15 | −6.3% |
| Place E | 9 | 10 | +11.1% |
| 합계 | 95 | 78 | −17.9% |

두 단계 재설계 전후의 일일 영업 경로 수입니다.
{:.figcaption}

지점이 여럿인 네 권역에서 이 설계는 베이스라인 86개보다 18개 적은 경로로 충분하며, 이는 약 21% 감소입니다. Place E는 반대입니다. 다시 나눌 구역이 없는 상태에서 시간 예산을 명시적으로 강제하면, 협력사가 현재 운영하는 것보다 경로가 하나 더 필요합니다.

[![최적화된 영업 경로를 고객 위치를 지나는 색선으로 그린 거리 지도 네 장으로, Place A_2, Place B_2, Place E, Place D_1에 해당합니다](/assets/img/blog/cluvrp/fig4-optimized-routes.jpg){:width="2239" height="1924" loading="lazy"}](/assets/img/blog/cluvrp/fig4-optimized-routes.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

재설계한 구역 가운데 네 곳의 최적화된 경로입니다. 선 하나가 8시간 예산 안에 들어가는 일일 영업 경로 하나입니다. 논문의 그림 4. Map data © OpenStreetMap contributors.
{:.figcaption}

## 확인한 점

**SOM이 대체로 앞서는 이유.** k-means와 가우시안 혼합 모델은 어디서나 거의 똑같이 동작합니다. 둘 다 중심점 주위로 경계를 긋는데, 이 경계는 주변 고객이 어떻게 분포하는지를 고려하지 않습니다. SOM은 이웃한 뉴런이 이웃한 도시 구획에 반응하도록 유지하므로, 고객이 밀집한 권역에서 더 매끄러운 경계를 만듭니다. 이 성질은 다시 추정했을 때에도 안정적으로 유지되어야 하는 영업 구역에도 잘 맞습니다.

**Place B에서 Ward가 앞서는 이유.** 이곳의 두 지점은 자연적인 지리적 경계로 나뉘어 있고, 작은 국지적 군집을 병합해 가는 방식이 이 경계를 깔끔하게 찾아냅니다.

**절감 효과는 상한 추정치입니다.** 베이스라인에는 휴가 대체와 현장 교육을 위한 여유분이 포함되어 있습니다. 또한 대원 거리는 도로 거리보다 짧습니다. 도로 경로 탐색 결과와 표본으로 대조해 보니 도로 거리는 대원 거리의 대략 1.25~1.35배였습니다. 실제 도로 거리를 쓰면 경로 수는 조금씩 늘어날 것입니다.

**사람도 문제의 일부입니다.** 오래 근무한 영업 사원은 특정 매장 관리자와 관계를 쌓아 왔고, 순전히 지리적인 재군집화는 그 관계 일부를 끊습니다. Place C의 시범 운영에서 협력사는 기존 경계에서 일정 거리 이상 떨어진 고객에게만 새 분할을 적용하고, 그 거리 안에서는 기존 담당 관계를 유지했습니다. 이렇게 해서 가치가 높은 관계를 끊지 않고도 절감 효과의 대부분을 되찾았습니다.

## 한계

- 8시간 예산에는 교통 상황, 추가 휴식, 방문 실패가 반영되어 있지 않습니다. 협력사는 보통 10~15%의 여유를 두는데, 이를 반영하면 절감 효과는 줄어들지만 군집화 방법의 순위는 바뀌지 않습니다.
- 군집화 점수는 난수 시드를 고정한 단일 실행 결과입니다. 여러 초기화에 걸친 실험이 가장 중요한 후속 연구입니다.
- 권역별 지점 수는 고정되어 있고, 고객 수요는 6개월 동안 일정하다고 가정했습니다.
- 현재의 정식화는 영업 사원 간 업무량 균형이나 영업 사원의 지역 전문성을 아직 고려하지 않습니다.

향후 연구에서는 연속성, 균형, 전문성 제약을 추가하고, 대원 거리를 실제 이동 시간으로 검증한 도로 거리 행렬로 대체할 계획입니다.

## 인용

```bibtex
@misc{kim2024twophase,
    title = {A two-phase clustered vehicle routing for sales territory design and time-constrained delivery},
    author = {Kim, Gun Il and Ko, Eun Ha Neul and Lee, Kyung Sung and Jang, Beakcheol},
    year = {2024},
    note = {arXiv preprint}
}
```
