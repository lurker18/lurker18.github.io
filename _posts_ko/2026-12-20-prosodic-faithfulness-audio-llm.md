---
title: "Prosodic Faithfulness: Do Audio-LLMs Use the Voice They Cite? (AAAI 2027)"
description: >
  AAAI 2027 논문 소개입니다. 음성 감정을 설명하며 목소리를 근거로 드는 Audio-LLM이, 음높이와 에너지를 평탄화했을 때 실제로 반응하는지 검증합니다.
venue: "AAAI 2027"
paper_year: 2027
topic: multimodal
thumb:
  path: /assets/img/blog/thumbs/prosodic-faithfulness-audio-llm.jpg
  width: 760
  height: 379
---

이 글은 *AAAI 2027*에 게재 승인된 저희 논문 **Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations**를 소개합니다.
{:.lead}

**저자:** Hyunjung Byun, Gun Il Kim, Beakcheol Jang (연세대학교 정보대학원)  
**상태:** AAAI 2027 게재 승인 (출간 예정)  
**링크:** [코드 및 보충 자료](https://github.com/coduckki/prosodic-faithfulness-audit)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

오디오 대규모 언어 모델(Audio-LLM)은 이제 음성 발화에 담긴 감정을 맞히는 것뿐 아니라 그 감정을 설명하는 일까지 요구받습니다. 그리고 그 설명은 흔히 *어떻게* 말했는지, 즉 어조, 음높이(pitch), 억양을 근거로 듭니다. 저희는 이러한 설명이 실제로 성립하는지 묻습니다. 모델이 목소리를 근거로 든다면, 그 목소리에서 표현적인 음높이와 에너지(energy)를 제거했을 때 모델의 답이 달라집니까?

감사(audit) 대상 모델들에서는 세 가지가 서로 따로 움직입니다. 감정적 전달 방식(emotional delivery)을 듣는 것, 그 음높이와 에너지를 평탄화(flattening)했을 때 반응하는 것, 그리고 그것을 설명에서 보고하는 것입니다. Kimi-Audio는 평탄화에 반응하지만 설명의 3%에서만 목소리를 근거로 듭니다. 두 Qwen 모델은 평탄화해도 답이 거의 바뀌지 않는 발화의 32%와 47%에서 음성 전달 방식(vocal delivery)을 근거로 듭니다.

## 문제

음성 감정은 단어와 운율(prosody)을 통해 전달됩니다. 운율은 단어가 전달되는 방식으로, 음높이, 음량, 리듬, 휴지, 음질(voice quality)을 포함합니다. 운율을 언급하는 유창한 설명이 반드시 충실한(faithful) 설명인 것은 아닙니다. 충실한 설명이란 예측을 실제로 이끈 요인을 반영하는 설명을 뜻합니다.

이를 검증하려면 주의가 필요합니다. 보코더(vocoder)로 오디오를 재합성(resynthesis)하면 그 자체만으로 신호가 달라지고, 닫힌 집합(closed-set) 감정 프롬프트는 오디오가 아니라 레이블 순서에 반응할 수 있습니다.

## 아이디어: 세 단계의 근거

저희는 세 가지 질문을 구분합니다.

- **음향 민감도(Acoustic sensitivity).** 단어만으로는 아무것도 드러나지 않을 때 모델이 감정적 전달 방식을 감지할 수 있습니까?
- **반사실적 운율 의존도(Counterfactual prosody reliance).** 대응된 개입(matched intervention)하에서 운율을 바꾸면 모델의 감정 분포가 달라집니까?
- **설명 귀속(Explanation attribution).** 설명에 제시된 이유가, 제거했을 때 답이 달라지는 바로 그 단서(cue)를 지목합니까?

## 동작 방식

[![감사 과정을 네 행으로 나타낸 도식: 데이터셋, 네 가지 프로브 조건, 지표, 사용–설명 격차 격자](/assets/img/blog/prosodic-faithfulness/fig1-audit-overview.png){:width="3121" height="1558" loading="lazy"}](/assets/img/blog/prosodic-faithfulness/fig1-audit-overview.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

감사의 네 단계: 두 가지 역할을 맡는 세 말뭉치, 하나의 프롬프트 아래 각 발화를 대응시킨 네 가지 버전, 대응 쌍에서 얻는 지표, 그리고 평탄화 효과의 크기와 설명이 지목하는 단서를 교차시킨 격자입니다. 이 격자에서 경고 표시가 된 두 칸이 불일치인 UA와 OA입니다. 논문의 그림 1.
{:.figcaption}

### 네 가지 대응 조건

모든 발화는 단어와 프롬프트가 동일한 네 가지 버전으로 제시됩니다.

| 조건 | 입력 | 역할 |
|:-----|:-----|:-----|
| T | 전사문(transcript)만 제공, 오디오 없음 | 단어만으로 예측되는 결과 |
| A | 원본 녹음 | 자연스러운 음성 |
| R | 재합성, 운율 유지 | 보코더 아티팩트의 베이스라인 |
| F | 재합성, 음높이와 에너지 평탄화 | 개입 |

감사의 네 가지 조건.
{:.figcaption}

R과 F는 WORLD 계열 보코더로 만듭니다. 이 보코더는 녹음을 음높이 윤곽(pitch contour)과, 단어, 화자의 음색, 숨소리 성분(breathiness)을 담는 나머지 두 부분으로 분해합니다. R은 이 부분들을 바꾸지 않고 그대로 다시 합성합니다. F는 음높이 윤곽을 유성음 프레임에 대한 기하평균으로 대체하고, 프레임 에너지를 일정한 수준에 가깝게 재정규화합니다. 타이밍은 건드리지 않으므로, F가 제거하는 것은 운율 전체가 아니라 표현적인 음높이와 에너지입니다.

### 대응 쌍에서 얻는 지표

조건마다 네 가지 감정 레이블(분노, 기쁨, 슬픔, 중립)에 대한 모델의 점수를 확률 분포로 바꾸고, 젠슨–섀넌 발산(Jensen–Shannon divergence) $$D$$로 분포를 비교합니다. 핵심 지표는 대응 운율 의존도(matched prosody reliance)이며, 아티팩트 민감도(artifact sensitivity)를 그 기준으로 삼습니다.

$$
\mathrm{mPR} = D(p_R, p_F), \qquad \mathrm{AS} = D(p_A, p_R)
$$

R과 F는 같은 보코더를 거치므로 mPR은 평탄화의 효과이고, AS는 재합성만으로 답이 얼마나 움직이는지를 나타냅니다. 저희는 마진(margin) $$\Delta = \mathrm{mPR} - \mathrm{AS}$$를 보고하며, 변화가 모델 자신의 아티팩트 규모를 분명히 넘을 때에만 이를 의존으로 해석합니다.

### 사용–설명 격차 (use–explain gap)

파서가 각 설명을 읽고 설명에 명시된 단서를 기록합니다. 단서는 음성 전달 방식, 발화된 단어, 둘 다, 없음 중 하나입니다. mPR에 공통 임계값 0.05를 적용해 두 가지 불일치를 셉니다. **과소 귀속(Under-attribution, UA)**은 평탄화로 답이 움직였는데 설명은 단어를 근거로 들 때 해당합니다. **뒷받침되지 않은 음성 인용(Uncorroborated vocal citation, OA)**은 평탄화로 답이 움직이지 않았는데 설명은 목소리를 근거로 들 때 해당합니다. OA는 목소리가 쓰이지 않았다는 증거는 아닙니다.

## 실험

**설정.** 공개 Audio-LLM 6개를 감사했습니다. Qwen2-Audio, Qwen2.5-Omni, Kimi-Audio, Phi-4-Multimodal, WavLLM, SALMONN입니다. IEMOCAP(문장이 정해져 있지 않은 대화 음성)으로는 600개 발화에서 의존도를 측정하고, 200개 발화로 이루어진 부분집합에서 설명을 얻습니다. RAVDESS와 CREMA-D는 고정된 문장을 서로 다른 감정으로 말한 음성으로 이루어져 있어, 음향 민감도를 동일 문장 정확도(same-text accuracy)로 측정합니다(우연 수준은 0.33). 의존도 감사는 CREMA-D에서도 반복했습니다.

| 모델 | RAVDESS 정확도 | 마진 (IEMOCAP / CREMA-D) | UA / OA |
|:-----|:---------------|:-------------------------|:--------|
| Qwen2-Audio | 0.92 | −0.005 / −0.099 | 0.04 / 0.47 |
| Qwen2.5-Omni | 0.78 | −0.010 / −0.089 | 0.10 / 0.32 |
| Kimi-Audio | 0.67 | +0.110 / +0.088 | 0.28 / 0.02 |
| Phi-4 (불안정) | 0.35 | +0.011 / −0.013 | 0.10 / 0.34 |
| WavLLM (불안정) | 0.33 | +0.014 / +0.030 | 0.09 / 0.42 |

동일 문장 정확도, 의존도 마진, 격차 비율입니다. 레이블 순서에 불안정한 모델의 값은 기술적(descriptive) 참고값일 뿐입니다.
{:.figcaption}

**프로브 안정성.** 의존도 값을 읽기 전에 먼저 프롬프트의 레이블 순서를 뒤집고, 일치도가 0.60 이상일 것을 요구합니다. Qwen2-Audio, Qwen2.5-Omni, Kimi-Audio는 0.88에서 0.92 사이의 일치도로 통과합니다. Phi-4는 0.28, WavLLM은 0.57입니다. SALMONN은 첫 번째 레이블을 그대로 되풀이하기 때문에 0.00이며, 따라서 이 모델에 대해서는 이후 결과를 보고하지 않습니다. 효과에 관한 주장은 안정적인 세 모델에 대해서만 합니다.

**듣는다고 해서 사용하는 것은 아닙니다.** Qwen2-Audio는 동일 문장 정확도가 가장 높지만 마진은 두 말뭉치 모두에서 음수입니다. Kimi-Audio는 안정적인 세 모델 중 정확도가 가장 낮지만, 두 말뭉치 모두에서 마진이 확실히 양수인 유일한 모델입니다(IEMOCAP에서 mPR 0.174, AS 0.064).

[![IEMOCAP과 CREMA-D에서 다섯 모델의 의존도 마진과 신뢰구간을 나타낸 점 도표](/assets/img/blog/prosodic-faithfulness/fig2-reliance-margin.png){:width="1936" height="1482" loading="lazy"}](/assets/img/blog/prosodic-faithfulness/fig2-reliance-margin.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

IEMOCAP(원)과 CREMA-D(사각형)에서 각 모델의 의존도 마진과 95% 신뢰구간입니다. 파선은 마진이 0인 지점으로, 평탄화가 재합성만 했을 때보다 답을 더 움직이지 않는 경우를 뜻합니다. 두 말뭉치 모두에서 이 선의 오른쪽에 분명히 위치하는 모델은 Kimi-Audio뿐이며, †로 표시한 모델은 레이블 순서에 불안정합니다. 논문의 그림 2.
{:.figcaption}

**사용한다고 해서 말하는 것은 아닙니다.** Kimi-Audio의 UA는 0.28이며, 저희가 단어 기반으로 판정한 설명의 89%는 전사문을 그대로 되풀이할 뿐입니다.

**말한다고 해서 사용하는 것은 아닙니다.** Qwen 모델들의 OA는 0.47과 0.32입니다. IEMOCAP의 한 예시에서 Qwen2-Audio는 mPR이 0.002인데도 화자의 어조를 근거로 들고, 음높이가 일정한 버전에 대해서도 여전히 억양을 근거로 듭니다.

## 확인한 점

**통제 조건이 결론을 바꿉니다.** A를 F와 직접 비교하고 레이블 순서를 무시하면, CREMA-D에서 측정한 다섯 모델 모두가 음높이와 에너지에 의존하는 것처럼 보입니다. 아티팩트 규모를 고려하면 두 모델이 남고, 안정성 선별까지 거치면 한 모델만 남습니다.

**Kimi-Audio에서는 에너지보다 음높이가 더 중요합니다.** 음높이만 평탄화하면 발산이 0.128로, 에너지만 평탄화했을 때의 0.063의 약 두 배입니다.

**평탄화 후에 음성 인용이 늘어납니다.** Qwen2-Audio는 원본 녹음의 63%, 운율을 유지한 재합성의 73%, 평탄화한 재합성의 81%에서 음성 전달 방식을 근거로 듭니다.

**목소리를 근거로 드는 것은 효과와 함께 움직이지 않습니다.** 모델 전반에서, 음성 전달 방식을 근거로 드는지 여부와 mPR 사이의 상관계수는 절댓값 기준으로 0.12를 넘지 않습니다. 요건을 충족하는 더 최신 모델 세 개(DeSTA2.5, Qwen3-Omni, EmotionThinker)에서도 유의한 연관성은 나타나지 않습니다.

## 한계

저희의 주장은 음높이와 에너지에 대한 한 가지 개입에 얼마나 민감한지에 관한 것입니다. 이 감사는 타이밍, 리듬, 음질에 대한 의존을 놓칠 수 있습니다. 또한 의존도 값이 낮다는 것은 반사실적 민감도가 낮다는 뜻이지, 단서가 쓰이지 않았다는 뜻이 아닙니다. 중복된 단서가 있으면 답이 바뀌지 않을 수 있기 때문입니다.

Kimi-Audio의 기술 보고서는 미세 조정(fine-tuning) 데이터에 IEMOCAP을 포함하고 있어, 이 말뭉치에서는 암기(memorization) 가능성을 배제할 수 없습니다. 다만 같은 양상이 그 목록에 없는 CREMA-D에서도 재현됩니다. 다룬 모델의 수가 적고 안정적인 세 모델은 모두 Qwen 계열 언어 백본을 공유하므로, 저희는 이 분리(dissociation)를 모델 간 순위가 아니라 존재 증명으로 해석합니다. 설명에 명시된 단서는 그것을 제거해 검증해야 하며, 재합성 베이스라인과 레이블 순서 점검을 함께 보고해야 합니다.

## 인용

```bibtex
@misc{byun2027auditing,
    title = {Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations},
    author = {Byun, Hyunjung and Kim, Gun Il and Jang, Beakcheol},
    year = {2027},
    note = {Accepted at AAAI 2027 (to appear)}
}
```
