---
layout: post
title: "Prosodic Faithfulness: Do Audio-LLMs Use the Voice They Cite? (AAAI 2027)"
description: >
  An introduction to our AAAI 2027 paper, which audits whether Audio-LLMs that explain speech
  emotion by citing the voice actually respond when pitch and energy are flattened.
venue: "AAAI 2027"
paper_year: 2027
topic: multimodal
thumb:
  path: /assets/img/blog/thumbs/prosodic-faithfulness-audio-llm.jpg
  width: 760
  height: 379
---

This post introduces our paper, **Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations**, accepted at *AAAI 2027*.
{:.lead}

**Authors:** Hyunjung Byun, Gun Il Kim, Beakcheol Jang (Graduate School of Information, Yonsei University)  
**Status:** Accepted at AAAI 2027 (to appear)  
**Links:** [Code and supplementary material](https://github.com/coduckki/prosodic-faithfulness-audit)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

Audio large language models (Audio-LLMs) are now asked not only to name the emotion in a spoken utterance but also to explain it, and their explanations often point to *how* something was said: the tone, the pitch, the intonation. We ask whether those explanations hold up. If a model credits the voice, does its answer change once the expressive pitch and energy are removed from that voice?

In the models we audit, three things come apart: hearing emotional delivery, responding when its pitch and energy are flattened, and reporting it. Kimi-Audio responds to flattening yet cites the voice in 3% of its explanations. The two Qwen models cite vocal delivery on 32% and 47% of utterances where flattening barely changes their answer.

## The problem

Speech emotion is carried by the words and by prosody, the way the words are delivered: pitch, loudness, rhythm, pauses and voice quality. A fluent explanation that mentions prosody is not necessarily a faithful one, meaning one that reflects what actually drove the prediction.

Testing this needs care. Resynthesizing audio with a vocoder changes the signal by itself, and a closed-set emotion prompt can react to the order of its labels instead of the audio.

## The idea: three levels of evidence

We separate three questions:

- **Acoustic sensitivity.** Can the model detect emotional delivery when the words give nothing away?
- **Counterfactual prosody reliance.** Does changing prosody change the model's emotion distribution, under a matched intervention?
- **Explanation attribution.** Does the stated rationale name the cue whose removal changes the answer?

## How it works

[![Four-row diagram of the audit: datasets, the four probe conditions, the measures, and the use–explain gap grid](/assets/img/blog/prosodic-faithfulness/fig1-audit-overview.png){:width="3121" height="1558" loading="lazy"}](/assets/img/blog/prosodic-faithfulness/fig1-audit-overview.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The audit in four steps: three corpora in two roles, four matched versions of each utterance under one prompt, the measures taken from matched pairs, and a grid that crosses the size of the flattening effect with the cue the explanation names. The two warning cells of that grid are the mismatches, UA and OA. Figure 1 of the paper.
{:.figcaption}

### Four matched conditions

Every utterance is presented in four versions that share the same words and the same prompt.

| Condition | Input | Role |
|:----------|:------|:-----|
| T | Transcript only, no audio | What the words alone predict |
| A | Original recording | Natural speech |
| R | Resynthesis, prosody kept | Baseline for vocoder artifacts |
| F | Resynthesis, pitch and energy flattened | The intervention |

The four conditions of the audit.
{:.figcaption}

R and F are built with a WORLD-family vocoder, which splits a recording into a pitch contour and two further parts that carry the words, the speaker's timbre and breathiness. R re-renders these parts unchanged. F replaces the pitch contour with its geometric mean over the voiced frames and renormalizes frame energy toward a constant level. Timing is not touched, so F removes expressive pitch and energy, not all of prosody.

### Measures from matched pairs

For each condition we turn the model's scores for four emotion labels (angry, happy, sad, neutral) into a probability distribution, and compare distributions with the Jensen–Shannon divergence $$D$$. Our central measure is matched prosody reliance, with artifact sensitivity as its reference:

$$
\mathrm{mPR} = D(p_R, p_F), \qquad \mathrm{AS} = D(p_A, p_R)
$$

Because R and F pass through the same vocoder, mPR is the effect of flattening, while AS is how much resynthesis alone moves the answer. We report the margin $$\Delta = \mathrm{mPR} - \mathrm{AS}$$ and read a shift as reliance only when it clearly exceeds the model's own artifact scale.

### The use–explain gap

A parser reads each explanation and records the stated cue: vocal delivery, spoken words, both, or none. With a shared threshold of 0.05 on mPR, we count two mismatches. **Under-attribution (UA)** fires when flattening moved the answer but the explanation credits the words. **Uncorroborated vocal citation (OA)** fires when flattening did not move the answer but the explanation credits the voice. OA is not proof that the voice went unused.

## Experiments

**Setup.** We audit six open Audio-LLMs: Qwen2-Audio, Qwen2.5-Omni, Kimi-Audio, Phi-4-Multimodal, WavLLM and SALMONN. IEMOCAP (conversational speech with free wording) measures reliance on 600 utterances and supplies explanations on a 200-utterance subset. RAVDESS and CREMA-D contain fixed sentences spoken with different emotions, so they measure acoustic sensitivity as same-text accuracy (chance is 0.33). The reliance audit is repeated on CREMA-D.

| Model | RAVDESS acc. | Margin (IEMOCAP / CREMA-D) | UA / OA |
|:------|:-------------|:---------------------------|:--------|
| Qwen2-Audio | 0.92 | −0.005 / −0.099 | 0.04 / 0.47 |
| Qwen2.5-Omni | 0.78 | −0.010 / −0.089 | 0.10 / 0.32 |
| Kimi-Audio | 0.67 | +0.110 / +0.088 | 0.28 / 0.02 |
| Phi-4 (unstable) | 0.35 | +0.011 / −0.013 | 0.10 / 0.34 |
| WavLLM (unstable) | 0.33 | +0.014 / +0.030 | 0.09 / 0.42 |

Same-text accuracy, reliance margin and gap rates. Values for label-order unstable models are descriptive only.
{:.figcaption}

**Probe stability.** Before reading any reliance value, we reverse the label order in the prompt and require an agreement of at least 0.60. Qwen2-Audio, Qwen2.5-Omni and Kimi-Audio pass, with agreement from 0.88 to 0.92. Phi-4 reaches 0.28 and WavLLM 0.57. SALMONN reaches 0.00 because it echoes the first label, so we report no further results for it. We make effect claims only for the three stable models.

**Hearing is not using.** Qwen2-Audio has the highest same-text accuracy, yet its margin is negative on both corpora. Kimi-Audio has the lowest accuracy of the stable three and is the only model whose margin is reliably positive on both (on IEMOCAP, mPR 0.174 against AS 0.064).

[![Dot plot of the reliance margin with confidence intervals for five models on IEMOCAP and CREMA-D](/assets/img/blog/prosodic-faithfulness/fig2-reliance-margin.png){:width="1936" height="1482" loading="lazy"}](/assets/img/blog/prosodic-faithfulness/fig2-reliance-margin.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The reliance margin of each model on IEMOCAP (circles) and CREMA-D (squares) with 95% confidence intervals. The dashed line marks a margin of zero, where flattening moves the answer no more than resynthesis alone; only Kimi-Audio sits clearly to its right on both corpora, and the models marked † are label-order unstable. Figure 2 of the paper.
{:.figcaption}

**Using is not saying.** Kimi-Audio's UA is 0.28, and 89% of the explanations we score as words-based simply echo the transcript.

**Saying is not using.** The Qwen models have OA of 0.47 and 0.32. In one IEMOCAP example, Qwen2-Audio has an mPR of 0.002, credits the speaker's tone, and still cites intonation for the version whose pitch is constant.

## What we learned

**The controls change the conclusion.** If A is compared directly with F and label order is ignored, all five models measured on CREMA-D look as if they rely on pitch and energy. Accounting for the artifact scale leaves two, and the stability screen leaves one.

**Pitch matters more than energy for Kimi-Audio.** Flattening pitch alone gives a divergence of 0.128, about twice the 0.063 from flattening energy alone.

**Vocal citations rise after flattening.** Qwen2-Audio cites vocal delivery on 63% of original recordings, 73% of prosody-preserving resyntheses and 81% of flattened ones.

**Citing the voice does not track the effect.** Across models, the correlation between citing vocal delivery and mPR never exceeds 0.12 in absolute value. Three eligible newer models (DeSTA2.5, Qwen3-Omni and EmotionThinker) also show no significant link.

## Limitations

Our claims concern sensitivity to one pitch-and-energy intervention. The audit can miss reliance on timing, rhythm or voice quality, and a low reliance value shows low counterfactual sensitivity, not unused cues, because redundant cues can leave an answer unchanged.

Kimi-Audio's technical report lists IEMOCAP in its fine-tuning data, so memorization cannot be excluded on that corpus, although the pattern replicates on CREMA-D, which is not listed. Model coverage is small, and the three stable models share Qwen-family language backbones, so we read the dissociation as an existence proof, not as a ranking of models. A stated cue should be tested by removing it, with a resynthesis baseline and a label-order check reported alongside.

## Citation

```bibtex
@misc{byun2027auditing,
    title = {Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations},
    author = {Byun, Hyunjung and Kim, Gun Il and Jang, Beakcheol},
    year = {2027},
    note = {Accepted at AAAI 2027 (to appear)}
}
```
