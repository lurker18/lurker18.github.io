---
title: "Efficient LLMs: A Systematic Review of Compression and Tuning Methods (ACM CSUR 2025)"
description: >
  ACM Computing Surveys 논문 소개입니다. 대규모 언어 모델의 압축과 효율적 튜닝을 다룬 123편의 연구를 체계적으로 고찰합니다.
venue: "ACM Computing Surveys 2025"
paper_year: 2025
topic: efficient
thumb:
  path: /assets/img/blog/thumbs/efficient-compressing-tuning-llms-survey.jpg
  width: 760
  height: 547
---

이 글은 *ACM Computing Surveys*에 게재된 저희 서베이 논문 **Efficient Compressing and Tuning Methods for Large Language Models: A Systematic Literature Review**를 소개합니다.
{:.lead}

**저자:** Gun Il Kim, Sunga Hwang, Beakcheol Jang (연세대학교 정보대학원)  
**게재:** ACM Computing Surveys, Volume 57, Issue 10, Article No. 253, 1–39쪽  
**링크:** [논문](https://dl.acm.org/doi/10.1145/3728636)
{:.note title="논문 정보"}

- 목차
{:toc .large-only}

## 요약

대규모 언어 모델(Large Language Model, LLM)은 계속 커지고 있고, 이를 학습하고 배포하는 비용도 함께 커지고 있습니다. 이에 대응하는 기법은 크게 두 갈래입니다. 학습된 모델을 더 작게 만드는 **압축**(compression)과, 모델을 적응시키거나 실행하는 비용을 낮추는 **효율적 튜닝**(efficient tuning)입니다.

저희 서베이는 이 두 갈래를 하나의 분류 체계 아래에서 검토합니다. 체계적 문헌 고찰(systematic literature review) 프로토콜에 따라 2020년부터 2024년까지의 논문 505편을 수집하고 그중 123편을 남겼습니다. 이 논문들을 네 가지 압축 계열과 세 가지 튜닝 계열로 분류하고, 어디에 적용되었는지 살펴본 뒤, 확인한 점과 남은 과제를 정리하며 마무리합니다.

## 문제

ChatGPT, Gemini 같은 모델은 방대한 데이터셋과 수십억 개의 파라미터에 의존합니다. 이러한 규모는 에너지 효율, 비용, 접근성에 대한 우려를 낳으며, 중소기업과 개인 연구자에게는 특히 그렇습니다.

[![2020년부터 2024년까지의 LLM을 연도와 학습 연산량에 따라 배치하고 개발사별로 색을 구분한 도표](/assets/img/blog/efficient-llms-survey/fig1-training-compute-growth.png){:width="3265" height="1468" loading="lazy"}](/assets/img/blog/efficient-llms-survey/fig1-training-compute-growth.png){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

각 상자는 하나의 모델이며, 연도와 로그 축의 학습 연산량에 따라 배치하고 개발사별로 색을 구분했습니다. GPT-3에서 2024년의 가장 큰 모델들에 이르는 사이에 요구되는 연산량은 대략 100배(두 자릿수 규모)로 늘어납니다. 논문의 그림 1. From the published article in ACM Computing Surveys, CC BY-NC-SA 4.0.
{:.figcaption}

저희는 기존 서베이 4편과 저희 서베이를 비교했습니다. 그 결과 압축 기법과 튜닝 기법이 서로 어떻게 상호작용하는지, 그리고 실제 환경, 교차 도메인(cross-domain), 교차 언어(cross-lingual) 활용에서 얼마나 잘 유지되는지를 하나의 연구로 다룬 사례가 없다는 점을 확인했습니다.

## 서베이의 범위

저희는 Kitchenham 등이 제안한 체계적 문헌 고찰(SLR) 절차를 따라 계획, 수행, 보고 단계를 거쳤으며, 네 가지 연구 질문(research question, RQ)을 던집니다.

- **RQ1:** LLM을 압축하는 기법에는 어떤 것들이 있는가?
- **RQ2:** 튜닝 기법의 최근 동향은 무엇인가?
- **RQ3:** 이러한 기법은 실제 환경의 어디에 적용되고 있는가?
- **RQ4:** 이러한 기법을 적용해 얻은 주요 결과와 시사점은 무엇인가?

ACM Digital Library, IEEE Xplore, Web of Science Master Journal, Science Direct, Google Scholar, arXiv를 검색했습니다. 포함 대상 논문은 주요 AI 또는 컴퓨터 과학 학술지나 학회에 게재되었고, 실제 환경에서의 적용을 보였으며, 공개적으로 접근할 수 있고, 영어로 작성된 것이어야 했습니다.

검색 결과 505편의 논문이 나왔습니다. 제목과 초록을 검토해 257편을 남겼고, 전문을 읽으며 134편을 추가로 제외해 최종적으로 123편의 연구가 서베이에 남았습니다.

[![계획 단계, 수행 단계, 보고 단계의 세 열로 구성된 문헌 고찰 흐름도](/assets/img/blog/efficient-llms-survey/fig2-slr-stages.jpg){:width="3265" height="1509" loading="lazy"}](/assets/img/blog/efficient-llms-survey/fig2-slr-stages.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

문헌 고찰의 세 단계입니다. 계획 단계에서는 연구 질문, 검색 전략, 선정 기준을 정합니다. 수행 단계에서는 6개 사이트에서 검색을 수행하고 포함 기준(inclusion criteria)과 제외 기준(exclusion criteria)을 적용해 505편을 123편으로 줄입니다. 보고 단계는 서베이 자체의 구조를 따릅니다. 논문의 그림 2. From the published article in ACM Computing Surveys, CC BY-NC-SA 4.0.
{:.figcaption}

## 분류 체계

분류 체계는 압축과 튜닝이라는 두 갈래로 이루어집니다. 표에는 각 계열과 함께 저희가 논의한 기법 몇 가지를 정리했습니다.

[![분류 체계 트리 다이어그램: 압축과 튜닝 갈래, 각 계열, 세부 유형, 대표 기법](/assets/img/blog/efficient-llms-survey/fig3-method-taxonomy.jpg){:width="2449" height="1762" loading="lazy"}](/assets/img/blog/efficient-llms-survey/fig3-method-taxonomy.jpg){:.no-push-state .no-mark-external title="원본 해상도로 보기"}

전체 분류 체계를 트리로 나타낸 것입니다. 압축은 네 계열로, 튜닝은 세 계열로 나뉘며, 오른쪽의 각 세부 유형에는 서베이에서 검토한 대표 기법이 나열되어 있습니다. 아래 표는 같은 구조를 줄여 놓은 것입니다. 논문의 그림 3. From the published article in ACM Computing Surveys, CC BY-NC-SA 4.0.
{:.figcaption}

### 압축 (RQ1)

| 계열 | 세부 유형 | 예시 기법 |
|:-----|:----------|:----------|
| 지식 증류(knowledge distillation) | 사전 학습 모델(pretrained); 화이트박스와 블랙박스 | DynaBERT, MiniLLM, Distilling step-by-step |
| 저랭크 전략(low-rank strategy) | 근사(approximation); 분해(decomposition) | FWSVD, LoSparse, LoRD, ESPACE |
| 파라미터 가지치기(parameter pruning) | 구조적; 비구조적 | LLM-Pruner, SLICEGPT, SparseGPT, Wanda |
| 양자화(quantization) | PTQ (가중치만; 가중치와 활성값); QAT | LLM.int8(), GPTQ, SmoothQuant, BitNet |

압축 계열. PTQ: post-training quantization(학습 후 양자화). QAT: quantization-aware training(양자화 인식 학습).
{:.figcaption}

*지식 증류*는 작은 학생(student) 모델이 큰 교사(teacher) 모델을 재현하도록 학습시킵니다. LLM에 대해서는 교사 모델의 파라미터를 사용하는 화이트박스 기법과, API를 통해서만 교사 모델에 접근할 수 있는 블랙박스 기법을 구분합니다.

*저랭크 전략*은 큰 가중치 행렬을 더 작은 행렬들로 분해하며($$W \approx UV$$), 이를 통해 파라미터 수와 연산량을 모두 줄입니다.

*파라미터 가지치기*는 중요도(saliency)가 낮은 가중치를 제거합니다. 구조적 가지치기(structured pruning)는 연산 묶음을 통째로 없애므로 속도가 빨라집니다. 비구조적 가지치기(unstructured pruning)는 개별 가중치를 0으로 만들어 더 높은 가지치기 비율을 허용하지만, 0이 된 값도 여전히 행렬 연산에 참여하기 때문에 속도 향상은 거의 없습니다.

*양자화*는 수치 정밀도를 낮춥니다. 예를 들어 FP32에서 INT8이나 INT4로 낮추며, 학습 후에 적용하거나(PTQ) 재학습과 함께 적용합니다(QAT).

검토한 논문에 보고된 수치 몇 가지를 소개합니다. SLICEGPT는 LLaMA-2와 OPT 모델을 원래 성능의 99%를 유지하면서 최대 25%까지 압축합니다. SparseGPT는 재학습 없이 GPT 계열 모델에서 최대 60%의 비구조적 희소성(sparsity)에 도달합니다. GPTQ는 OPT-175B와 BLOOM-176B를 파라미터당 3비트 또는 4비트로 양자화합니다.

### 튜닝 (RQ2)

| 계열 | 세부 유형 | 예시 기법 |
|:-----|:----------|:----------|
| 파라미터 효율적 미세 조정(parameter-efficient fine-tuning) | 어댑터(adapter); 재매개변수화(reparameterization) | AdaMix, LoRA, QLoRA, DoRA |
| 쿼리 튜닝(query tuning) | 프롬프트; 프리픽스 | AutoPrompt, Prompt-tuning, Prefix-tuning, P-tuning |
| 추론 튜닝(inference tuning) | 전용 하드웨어 가속 | FlashAttention, DeepSpeed, MobileLLM |

튜닝 계열.
{:.figcaption}

*파라미터 효율적 미세 조정*(PEFT)은 파라미터의 작은 일부만 갱신합니다. 어댑터 튜닝은 각 Transformer 층에 병목(bottleneck) 모듈을 삽입하고 그 모듈만 학습합니다. 재매개변수화 튜닝의 중심에는 LoRA(low-rank adaptation, 저랭크 적응)가 있습니다. LoRA는 기존 가중치 행렬과 병렬로 놓인 한 쌍의 랭크 분해 행렬을 학습합니다. 저희는 LoRA의 후속 연구를 LoRA 변형(AdaLoRA, DoRA 등), 양자화나 가지치기와 결합한 최적화된 LoRA(QLoRA, LoRAPrune 등), 활용형 LoRA(utilized LoRA; S-LoRA, Punica 등)로 묶었습니다.

*쿼리 튜닝*은 그 대신 프롬프트나 프리픽스를 튜닝합니다. 프롬프트 튜닝(prompt tuning)은 학습 가능한 소프트 프롬프트 토큰 몇 개를 입력에 덧붙이고, 프리픽스 튜닝(prefix tuning)은 가상 토큰처럼 작동하는 과제별 연속 벡터를 학습합니다.

*추론 튜닝*은 실행 시간을 겨냥합니다. 하드웨어를 고려한 어텐션 연산(FlashAttention과 그 후속 기법), 병렬 추론 시스템(DeepSpeed), 온디바이스 설계(MobileLLM)가 여기에 속합니다.

## 주요 결과

**적용 사례 (RQ3).** 의료 질의응답에서 PMC-LLaMA는 LoRA가 p-tuning보다 우수함을 보였습니다. 정확도를 약간 내주는 대신, 전체 미세 조정(full fine-tuning)에 비해 시간 효율은 거의 4배, 메모리 효율은 3배였습니다. D-Pruner는 LLaMA-2 7B를 50% 희소성까지 가지치기하고도 의료 및 법률 벤치마크에서 경쟁력을 유지합니다. LoRDCoder는 코드 모델 StarCoder-16B를 12.3B로 압축하며, HumanEval에서의 하락은 약 2점입니다. 여러 언어에 걸친 사례로, Multilingual Brain Surgeon은 가지치기용 보정(calibration) 데이터를 모델 학습 데이터의 언어 비율에 맞춰 샘플링합니다. 그 결과 고자원 언어와 저자원 언어 모두에서 성능이 유지됩니다.

**시사점 (RQ4).** 세 가지가 두드러집니다.

- **효율적 튜닝을 써도 재학습은 사라지지 않습니다.** 튜닝 기법은 보통 초기 학습이 한 번만 이루어진다고 가정하므로, 새로운 데이터가 생기면 여전히 재학습이 필요합니다. 지속 학습(continual learning)이 유망한 보완책입니다.
- **압축과 튜닝의 결합에는 대가가 따릅니다.** 가지치기와 LoRA를 결합하면(LoRAPrune의 경우처럼) 표현 용량이 줄어 과소적합(underfitting)으로 이어질 수 있습니다. 양자화와 LoRA를 결합하면(LoftQ의 경우처럼) 튜닝된 파라미터가 지나치게 경직되어 과제별 미묘한 차이를 반영하지 못할 수 있습니다. 신중하게 조합하면 도움이 됩니다. 증류는 압축 상황에서도 더 큰 모델의 일반화 능력을 유지하게 해 주고, LoRA를 Wanda 같은 가지치기 기법과 함께 쓰면 튜닝의 유연성이 유지됩니다.
- **아키텍처가 중요합니다.** Transformer는 8비트 또는 4비트 정밀도와, 어텐션 헤드 같은 중복된 부분의 제거를 큰 성능 저하 없이 견딥니다. RNN은 공격적인 양자화에서 오차가 누적되며, 공격적인 가지치기에도 덜 적합합니다.

## 남은 과제

마지막으로 향후 연구를 위한 네 가지 방향을 제시합니다.

- **확장성.** 여기서 초점은 긴 문맥입니다. LongLoRA는 단일 GPU에서 100k 토큰의 문맥 길이에 도달하고, KVQuant는 3–4비트 양자화를 사용해 단일 A100 GPU에서 100만 토큰까지 확장합니다. 저희는 문맥 분할, 임베딩 최적화, 양자화를 결합한 하이브리드 방식을 하드웨어를 고려한 설계와 함께 제안합니다.
- **사용자 중심 최적화.** 일정한 압축 임계값을 넘어서면 성능이 크게 떨어집니다. 적응형 전략을 통해 사용자가 압축 수준과 자신의 지연 시간 및 정확도 요구 사항 사이에서 균형을 맞출 수 있어야 합니다.
- **장기적인 성능 안정성.** 압축되고 튜닝된 모델은 시간이 지나도 능력을 유지해야 합니다. 학습률을 점진적으로 높이는 워밍업(warm-up)과 자체 합성 데이터를 이용한 리허설(rehearsal)이 출발점입니다.
- **계층적 효율성.** 계층적 추측 디코딩(speculative decoding; TRIFORCE)과 블록 단위 미세 조정(HiFT, 메모리 사용량을 평균 89% 줄임)은 가볍고 모듈화된 설계로 나아가는 방향을 보여 줍니다.

## 인용

```bibtex
@article{kim2025efficient,
    title = {Efficient Compressing and Tuning Methods for Large Language Models: A Systematic Literature Review},
    author = {Kim, Gun Il and Hwang, Sunga and Jang, Beakcheol},
    journal = {ACM Computing Surveys},
    year = {2025},
    month = may,
    volume = {57},
    number = {10},
    articleno = {253},
    pages = {1--39},
    publisher = {Association for Computing Machinery},
    address = {New York, NY, United States},
    issn = {0360-0300},
    doi = {10.1145/3728636},
    url = {https://dl.acm.org/doi/10.1145/3728636},
}
```
