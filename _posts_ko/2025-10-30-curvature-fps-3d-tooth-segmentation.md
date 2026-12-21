---
title: "Curvature-FPS: Curvature-Aware Point Cloud Downsampling for 3D Tooth Segmentation (IEEE Access 2025)"
description: >
  IEEE Access 2025 논문 Curvature-FPS 소개입니다. 3D 치아 분할에 앞서 치과 스캔에서 곡률이 높은 점을 보존하는 다운샘플링 기법입니다.
venue: "IEEE Access 2025"
paper_year: 2025
topic: multimodal
thumb:
  path: /assets/img/blog/thumbs/curvature-fps-3d-tooth-segmentation.jpg
  width: 760
  height: 616
---

이 글은 *IEEE Access*에 게재된 저희 논문 **Enhancing 3D Tooth Segmentation Using Curvature-FPS Point Cloud Downsampling**을 소개합니다.
{:.lead}

**저자:** Sunga Hwang, Gun Il Kim, Jungkyu Shin, Yo Han Lee (연세대학교 정보대학원), Yong Woon Shin (Mediforus Company Ltd.), Wooae Ki (First Dental Clinic), Beakcheol Jang (연세대학교 정보대학원). Sunga Hwang과 Gun Il Kim은 동등하게 기여했습니다.  
**게재:** IEEE Access, 13권, 186965–186977쪽, 2025  
**링크:** [논문](https://ieeexplore.ieee.org/document/11222669) · [PDF](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11222669)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

3D 치아 분할(segmentation)은 구강 스캔(intraoral scan)의 모든 점을 특정 치아 또는 잇몸에 할당하는 작업입니다. 스캔은 수십만 개의 점으로 이루어진 포인트 클라우드(point cloud)이므로, 보통 신경망에 입력하기 전에 다운샘플링(downsampling)을 거칩니다. 흔히 쓰이는 두 가지 방법인 Uniform Sampling과 Farthest Point Sampling(FPS)은 점을 고르게 분포시키지만 표면의 형상은 고려하지 않습니다.

Curvature-FPS는 남길 점의 수를 둘로 나눕니다. 절반은 국소 곡률(curvature)이 가장 높은 점들로, 교두(cusp), 능선(ridge), 치아 경계에 놓여 있습니다. 나머지 절반은 일반 FPS로 뽑아 표면 전체가 빠짐없이 덮이도록 합니다.

저희는 PointNet, PointNet++, DGCNN, Point Transformer를 세 가지 샘플링 방법 각각으로 학습시켰습니다. IoU(Intersection over Union)는 Uniform Sampling 대비 최대 4.04%, 기본(vanilla) FPS 대비 최대 2.90% 향상되었습니다. Point Transformer와 Curvature-FPS의 조합이 가장 좋은 구성이며, DGCNN은 이득을 얻지 못한 유일한 모델입니다.

## 문제

조밀한 치과 스캔을 그대로 처리하면 연산량과 메모리가 모두 많이 듭니다. 문제는 어떤 점을 남길 것인가입니다.

- **Uniform Sampling**은 점을 무작위로 또는 일정한 간격으로 고릅니다. 표면은 균형 있게 덮이지만, 기하학적으로 중요한 영역에 우선순위를 두지 않습니다.
- **FPS**는 이미 선택된 점들에서 가장 먼 점을 반복해서 고릅니다. Uniform Sampling보다 표면을 더 잘 덮지만, 곡률 같은 국소 기하 구조는 마찬가지로 고려하지 않습니다.

치아는 날카로운 능선, 볼록한 교합면, 매끄러운 법랑질을 가진 매우 불규칙한 물체입니다. 한 치아를 이웃 치아나 잇몸과 구분해 주는 세부 형상은 굴곡진 영역에 집중되어 있습니다. 모든 영역을 똑같이 다루는 샘플러는 분할 모델에 꼭 필요한 바로 그 점들을 솎아 낼 수 있습니다.

## 아이디어

치아에 적합한 샘플러는 두 가지를 동시에 해야 합니다. 구조를 보존하면서 분포도 고르게 유지해야 합니다. Curvature-FPS는 이를 곡률 기반 선택과 그 뒤를 잇는 FPS의 두 단계로 수행합니다. 어떤 점을 남길지만 바꾸는 방법이므로, 점의 수를 동일하게 둔 채 서로 다른 여러 아키텍처 앞에 붙일 수 있었습니다.

[![같은 치과 포인트 클라우드에 Uniform Sampling, Farthest Point Sampling, Curvature-FPS를 적용한 결과를 각각 3D 뷰, 상면도, 측면도로 나타낸 그림](/assets/img/blog/curvature-fps/fig3-sampling-comparison.jpg){:width="2015" height="2316" loading="lazy"}](/assets/img/blog/curvature-fps/fig3-sampling-comparison.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

하나의 스캔에 세 가지 샘플링 방법(행)을 각각 적용한 결과를 3D 뷰, 상면도, 측면도로 나타냈으며, 색은 x좌표를 따릅니다. Uniform Sampling과 FPS는 치열궁(arch)을 고르게 덮는 반면, Curvature-FPS는 평평한 영역을 더 성기게 남기고 더 많은 점을 치아의 능선과 윤곽에 배치합니다. 논문의 그림 3.
{:.figcaption}

## 동작 방식

샘플러는 전처리, 다운샘플링, 네 가지 모델 중 하나를 이용한 분할로 이어지는 3단계 파이프라인의 가운데 단계입니다.

[![3단계 파이프라인 다이어그램: 입력 전처리, 세 가지 방법을 이용한 포인트 클라우드 샘플링, 네 가지 분할 모델](/assets/img/blog/curvature-fps/fig1-framework-overview.jpg){:width="2531" height="2054" loading="lazy"}](/assets/img/blog/curvature-fps/fig1-framework-overview.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

스캔은 먼저 정규화된 뒤 Uniform Sampling, FPS, Curvature-FPS 중 하나로 다운샘플링되고, 마지막으로 PointNet, PointNet++, DGCNN, Point Transformer 중 하나로 분할됩니다. 가운데 행은 세 샘플러가 같은 턱에서 점을 어떻게 다르게 고르는지 간략히 보여 줍니다. 논문의 그림 1.
{:.figcaption}

### 1. 모든 점에서 곡률 추정

각 점 $$p_i$$에 대해 k-d 트리로 $$k$$개의 최근접 이웃을 찾고, 그 이웃 영역의 3×3 공분산 행렬(covariance matrix)을 계산합니다. 고윳값(eigenvalue)을 $$\lambda_1 \leq \lambda_2 \leq \lambda_3$$이라 하면 곡률은 다음과 같습니다.

$$
\text{Curvature}(p_i) = \frac{\lambda_1}{\lambda_1 + \lambda_2 + \lambda_3}
$$

가장 작은 고윳값은 분산이 가장 작은 방향에 해당하며, 이 방향은 대개 표면의 법선(surface normal)입니다. 평평한 영역에서는 분산이 거의 모두 접평면(tangent plane)에 놓이므로 $$\lambda_1$$이 0에 가깝습니다. 굴곡진 영역에서는 법선 방향의 변동이 더 커져 이 비율이 커집니다. 따라서 이 값은 이웃 영역이 평면에서 얼마나 벗어나 있는지를 나타냅니다.

### 2. 곡률이 가장 높은 절반 선택

목표 점 수가 $$n$$일 때, 모든 점을 곡률 순으로 정렬해 상위 $$n/2$$개를 남깁니다. 이는 기하학적으로 복잡한 영역에 치우친 일종의 중요도 샘플링(importance sampling)으로 작동합니다.

### 3. 나머지 절반을 FPS로 채우기

FPS는 무작위 점 하나에서 시작해 나머지 $$n/2$$개의 점을 선택합니다. 매번 이미 선택된 점들까지의 최소 유클리드 거리가 최대가 되는 점을 고릅니다.

### 4. 병합

두 집합을 합치고 중복을 제거합니다. 고유한 점이 $$n$$개보다 적게 남으면, 선택되지 않은 점들을 대상으로 FPS를 한 번 더 수행해 부족분을 채웁니다. 이 보충 단계는 한 번만 실행되므로 절차는 항상 종료됩니다.

## 실험

**데이터.** 3DTeethSeg 챌린지 데이터셋을 사용했습니다. 환자 900명의 상악과 하악 구강 스캔 1,800건으로 이루어져 있으며, 각 치아에는 ISO (FDI) 두 자리 번호 체계에 따른 레이블이 붙어 있습니다. 학습 648개, 검증 72개, 테스트 180개 샘플을 사용했습니다.

[![데이터셋의 상악 및 하악 스캔과 ISO 두 자리 치아 번호 도표](/assets/img/blog/curvature-fps/fig2-tooth-numbering.png){:width="1609" height="773" loading="lazy"}](/assets/img/blog/curvature-fps/fig2-tooth-numbering.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

학습 및 테스트 데이터의 상악, 하악 스캔 예시(왼쪽)와 ISO 치아 번호 도표(오른쪽)입니다. 아래에서 다시 다루는 17, 27, 37, 47번 치아는 네 사분악(quadrant) 각각의 맨 뒤쪽 대구치(molar)입니다. 논문의 그림 2.
{:.figcaption}

**전처리.** 각 포인트 클라우드는 중심을 원점으로 옮긴 뒤 min-max 스케일링으로 [-1, 1] 범위에 맞춥니다. 그다음 모든 샘플링 방법이 24,000개의 점을 남깁니다.

**모델.** PointNet과 PointNet++는 MLP 기반, DGCNN은 그래프 기반, Point Transformer는 어텐션(attention) 기반 모델입니다. 앞의 세 모델은 Adam으로, Point Transformer는 SGD로 학습했습니다. 모두 코사인 스케줄과 교차 엔트로피 손실을 사용했고, 클래스 가중치와 레이블 스무딩을 선택적으로 적용했습니다.

**평가 지표.** IoU(예측 영역과 실제 영역이 겹치는 부분을 두 영역의 합집합으로 나눈 값), semantic accuracy(클래스별 정확도를 클래스에 대해 평균한 값), 정확도, F1-score, 정밀도, 재현율을 사용했습니다.

| 모델 | Uniform | FPS | Curvature-FPS |
|:------|:--------|:----|:--------------|
| PointNet | 0.7694 / 0.8670 | 0.7618 / 0.8612 | 0.7825 / 0.8753 |
| PointNet++ | 0.8626 / 0.9252 | 0.8722 / 0.9309 | 0.8965 / 0.9450 |
| DGCNN | 0.8192 / 0.8994 | 0.8342 / 0.9082 | 0.8077 / 0.8929 |
| Point Transformer | 0.8795 / 0.9355 | 0.8657 / 0.9270 | 0.9090 / 0.9520 |

모델과 샘플링 방법별 전체 치열궁 기준 IoU / F1-score.
{:.figcaption}

- **네 모델 중 세 모델이 향상됩니다.** PointNet, PointNet++, Point Transformer는 모두 Curvature-FPS에서 가장 높은 IoU와 F1-score를 기록했습니다.
- **Point Transformer가 가장 좋은 모델입니다.** Curvature-FPS와 함께 쓰면 전체 치열궁에서 IoU 0.9090, 상악에서 0.9105를 기록합니다.
- **PointNet이 가장 약한 모델입니다.** 어떤 샘플링 방법에서도 그러하며, 이는 국소 기하 구조를 포착하는 능력이 제한적임을 반영합니다. 그래도 Curvature-FPS를 쓰면 성능이 오릅니다.
- **DGCNN은 예외입니다.** DGCNN에는 기본 FPS가 가장 좋은 샘플러이고(IoU 0.8342), Curvature-FPS(0.8077)는 두 베이스라인(baseline)보다 낮습니다. DGCNN이 구성하는 k-최근접 이웃 그래프가 공간적으로 균일한 점에서 가장 잘 작동한다는 점이 원인으로 보입니다. Curvature-FPS가 만드는 조밀한 군집과 성긴 영역은 일관되지 않은 국소 그래프로 이어질 수 있습니다.

## 확인한 점

**이 결과는 상악과 하악 모두에서 성립합니다.** 저희는 상악과 하악을 따로 평가하기도 했습니다. 두 경우 모두 Point Transformer와 Curvature-FPS의 조합이 가장 좋은 구성이었고, IoU는 0.9105(상악)와 0.9075(하악)였습니다.

**경계가 더 깔끔합니다.** 시각적 비교에서 Uniform Sampling의 출력이 노이즈가 가장 많습니다. 잘못 분류된 점이 흩어져 있고 치아 경계가 들쭉날쭉합니다. FPS는 더 깔끔하지만 깊은 홈에서는 여전히 거칩니다. Curvature-FPS를 쓰면 경계가 더 선명해지고, 틈새와 치아 사이 접촉면의 오류가 줄어듭니다.

[![네 가지 모델과 세 가지 샘플링 방법 조합의 턱 분할 결과 렌더링을 격자로 배열하고, 아래에 원으로 표시한 영역의 확대 그림을 둔 그림](/assets/img/blog/curvature-fps/fig4-segmentation-results.jpg){:width="1486" height="2019" loading="lazy"}](/assets/img/blog/curvature-fps/fig4-segmentation-results.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

하나의 테스트 스캔에 대한 분할 예측 결과로, 행은 모델, 열은 샘플링 방법입니다. 아래쪽 블록은 확대 그림이며, 파선 타원은 비교할 영역을 표시합니다. PointNet, PointNet++, Point Transformer에서는 Curvature-FPS 열에서 타원 안의 치아가 가장 깔끔하며, 잘못된 색의 조각과 구멍이 더 적습니다. 반면 DGCNN 행에서는 같은 개선이 보이지 않습니다. 논문의 그림 4.
{:.figcaption}

**모든 치아가 똑같이 쉬운 것은 아닙니다.** Curvature-FPS를 적용한 치아별 분석에서, 경계 치아(ISO 번호로 17, 27, 37, 47번)는 네 모델 모두에서 상대적으로 낮은 IoU를 보입니다. 가능한 원인은 인접 영역과의 구분이 약한 점, 데이터 불균형, 가려짐(occlusion)입니다. 형상이 더 단순하고 매끄러운 치아는 일관되게 잘 분할되는 반면, 홈이 깊고 개인차가 큰 대구치는 변동이 더 큽니다.

## 한계

경계 치아의 분할은 Curvature-FPS를 써도 여전히 최적에 미치지 못합니다. 저희는 더 강한 데이터 증강과 경계를 고려한 샘플링(boundary-aware sampling)이 이 영역의 정보 손실을 줄일 수 있는 방법이라고 봅니다. 또한 DGCNN의 결과는 이런 구조 보존형 샘플링에 모델마다 다르게 반응한다는 점을 보여 주므로, 성능 향상이 모든 모델에서 나타나는 것은 아닙니다.

## 인용

```bibtex
@article{hwang2025curvaturefps,
    title = "Enhancing {3D} Tooth Segmentation Using Curvature-{FPS} Point Cloud Downsampling",
    author = "Hwang, Sunga  and
      Kim, Gun Il  and
      Shin, Jungkyu  and
      Lee, Yo Han  and
      Shin, Yong Woon  and
      Ki, Wooae  and
      Jang, Beakcheol",
    journal = "IEEE Access",
    year = "2025",
    volume = "13",
    pages = "186965--186977",
    publisher = "IEEE",
    doi = "10.1109/ACCESS.2025.3627393",
    url = "https://ieeexplore.ieee.org/document/11222669",
}
```
