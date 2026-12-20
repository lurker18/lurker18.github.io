---
layout: post
title: "HSGA: Concept-Guided Attention for Predicting the Next Diagnosis (IEEE Access 2023)"
description: >
  An introduction to HSGA, our IEEE Access 2023 paper that uses clinical concepts found in a
  discharge note to guide attention when predicting the diagnoses of the next admission.
venue: "IEEE Access 2023"
paper_year: 2023
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/hsga-hybrid-lstm-cnn-self-guided-attention.jpg
  width: 760
  height: 530
---

This post introduces our paper, **HSGA: A Hybrid LSTM-CNN Self-Guided Attention to Predict the Future Diagnosis From Discharge Narratives**, published in *IEEE Access*.
{:.lead}

**Authors:** Gaspard Harerimana, Gun Il Kim, Jong Wook Kim, Beakcheol Jang (Carnegie Mellon University in Kigali, Yonsei University and Sangmyung University)  
**Venue:** IEEE Access, volume 11, pages 106334–106346, 2023  
**Links:** [Paper](https://ieeexplore.ieee.org/abstract/document/10266311) · [PDF](https://ieeexplore.ieee.org/stampPDF/getPDF.jsp?arnumber=10266311)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

HSGA reads the discharge summary of a hospital admission and predicts which diagnoses will be recorded if the patient is readmitted within 90 days.

Discharge summaries are long and noisy, and attention applied to them without domain knowledge gives distorted predictions. HSGA first extracts the clinically meaningful concepts from the note, encodes them with an LSTM (long short-term memory network), and uses that encoding to steer attention over the n-gram features that a 1D CNN (one-dimensional convolutional neural network) computes from the same note. The guidance comes from the note itself, hence self-guided.

On MIMIC-III, HSGA reaches an AUROC of 0.87 for predicting a readmission with one of the 20 most frequent diagnoses, macro- and micro-average AUROC of 0.82 and 0.79 over diagnosis categories, and macro- and micro-average recall of 0.80 and 0.84 for ICD-9 codes.

## The problem

Electronic health records (EHR) describe each admission with structured codes, such as ICD (International Classification of Diseases) diagnosis codes, and with free-text notes. The two common ways of predicting future diagnoses each have a weakness:

- Models that take the current admission's ICD codes as input see only labels. The code 486 says the patient was diagnosed with pneumonia, but it says nothing about how the patient progressed or about related hidden comorbidities.
- Models that apply attention directly to the notes have no domain knowledge telling them which regions to focus on. Notes contain many abbreviations and unnecessary tokens, and the average discharge summary in our data is 2600 words long.

## The idea: let the note guide itself

Instead of taking domain knowledge from ICD codes, we build it from the note. Clinical annotation tools map phrases in the note to concepts in the UMLS (Unified Medical Language System), each identified by a Concept Unique Identifier (CUI), for example the concept for shortness of breath. The extracted concepts act as a knowledge base for that note: during attention, the n-grams that correlate with them are the ones considered for the prediction, which reduces the number of tokens the model has to take into account.

## How it works

### 1. Concept extraction and embedding

We extract CUIs with two popular clinical annotators, MetaMap and cTAKES, combined as in earlier work that found the pair more effective than either tool alone. Both the concepts and the words of the note are embedded with pre-trained ClinicalBERT vectors, so the two branches of the model share the same embeddings.

### 2. Two feature extractors

An LSTM reads the sequence of concept embeddings, and its last hidden state serves as the concept features. In parallel, a 1D CNN with filter sizes 1, 2 and 3 extracts unigram, bigram and trigram features from the whole note, followed by max-over-time pooling, which keeps the largest value of each feature map.

### 3. Self-guided attention

For each code $$j$$ to predict, a single-layer network scores every n-gram $$g$$ of the note:

$$
b_{j,g} = \tanh\big( W_C \, \mathrm{CUI} \odot W_N V_g \big) \odot W_S S_{j-1}
$$

Here $$\mathrm{CUI}$$ is the guidance vector from the LSTM, $$V_g$$ holds the CNN features of the n-gram, $$S_{j-1}$$ is the previous hidden state, and the three weight matrices are learned. A softmax over the n-grams turns the scores into attention weights, and the context vector is the weighted sum of the n-gram features.

[![Diagram of the guided attention step: the concept features and the previous hidden state are combined with the CNN n-gram features, a softmax gives attention weights, and the resulting context vector feeds the post-attention LSTM](/assets/img/blog/hsga/fig4-guided-attention.png){:width="2059" height="1436" loading="lazy"}](/assets/img/blog/hsga/fig4-guided-attention.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The attention step for one predicted code. Inside the dashed box, the concept features from the LSTM are combined with the previous hidden state and the n-gram features from the CNN, and a softmax turns the result into the weights that form the context vector passed to the post-attention LSTM. Figure 4 of the paper. From the published article in IEEE Access, CC BY-NC-ND 4.0.
{:.figcaption}

### 4. Prediction

A final LSTM layer produces the output for the task at hand. Training uses a binary cross-entropy loss, computed over all 285 category labels in the multi-label case.

## Experiments

**Data.** We use MIMIC-III, a public critical care database with 59,652 discharge summaries. The discharge summary of one admission is the input, and the ICD diagnoses of the next admission are the labels. We keep patients with at least two admissions, remove newborns and admissions that ended in in-hospital death, keep ages 10 to 60, and keep only notes followed by a readmission within 90 days. The resulting cohort has 14,507 patients with one discharge note each.

**Tasks.** We evaluate three prediction scenarios.

| Scenario | Prediction | Metrics |
|:---------|:-----------|:--------|
| Top 20 | Binary: one of the 20 most frequent diagnoses occurs in the next admission | AUROC, AUPRC |
| Single-level CCS | Multi-label over 285 diagnosis categories | Macro and micro AUROC |
| ICD-9 codes | Individual diagnosis codes | Macro and micro recall |

The three prediction scenarios. CCS (Clinical Classification Software) groups ICD codes into categories.
{:.figcaption}

**Training.** Notes are capped at 5000 words, and we train for 10 epochs with 5-fold cross-validation.

**Baselines.** A CNN on the notes, an LSTM on the notes, CNN + attention (the approach of CAML), MNN (multimodal attention over notes and ICD codes) and RNN + attention (the approach of Dipole).

| Scenario and metric | CNN + att. | MNN | RNN + att. | HSGA |
|:--------------------|:-----------|:----|:-----------|:-----|
| Top 20, AUROC | 0.76 | 0.79 | 0.74 | 0.87 |
| Top 20, AUPRC | 0.73 | 0.77 | 0.68 | 0.75 |
| CCS, macro AUROC | 0.75 | 0.77 | 0.72 | 0.82 |
| CCS, micro AUROC | 0.74 | 0.73 | 0.70 | 0.79 |
| ICD-9, macro recall | 0.72 | 0.78 | 0.54 | 0.80 |
| ICD-9, micro recall | 0.74 | 0.76 | 0.53 | 0.84 |

HSGA against the three attention-based baselines in all scenarios.
{:.figcaption}

HSGA has the best score in five of the six rows. The exception is AUPRC in the Top 20 scenario, where MNN is ahead with 0.77 against 0.75. The plain CNN and LSTM baselines, not shown in the table, reach a Top 20 AUROC of 0.69 and 0.68.

[![ROC curves of HSGA and five baselines for the Top 20 scenario, with the area under each curve given in the legend](/assets/img/blog/hsga/fig5-top20-roc.png){:width="1653" height="1249" loading="lazy"}](/assets/img/blog/hsga/fig5-top20-roc.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

ROC curves of all six models in the Top 20 scenario. HSGA (dark blue) has the largest area under the curve at 0.87, ahead of MNN at 0.79 and CNN + attention at 0.76, while the plain CNN and LSTM are lowest. Figure 5 of the paper. From the published article in IEEE Access, CC BY-NC-ND 4.0.
{:.figcaption}

## What we learned

**The guidance is what makes the difference.** CNN + attention differs from HSGA only in the guidance step. Adding it raises Top 20 AUROC from 0.76 to 0.87, CCS macro AUROC from 0.75 to 0.82, and ICD-9 micro recall from 0.74 to 0.84.

[![Three ROC plots for the diagnosis category scenario, one each for HSGA, CNN with attention and plain CNN, each showing a micro-average and a macro-average curve](/assets/img/blog/hsga/fig6-ccs-roc.png){:width="2462" height="829" loading="lazy"}](/assets/img/blog/hsga/fig6-ccs-roc.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Micro- and macro-average ROC curves in the diagnosis category (CCS) scenario for (a) HSGA, (b) CNN + attention and (c) the plain CNN. The areas under the curves fall from 0.79 and 0.82 with guidance to 0.74 and 0.75 without it, and to 0.62 and 0.68 without any attention. Figure 6 of the paper. From the published article in IEEE Access, CC BY-NC-ND 4.0.
{:.figcaption}

**Knowledge helps, wherever it comes from.** MNN, which adds ICD codes to the notes, is the strongest baseline in most rows. HSGA still improves on it in the CCS scenario, with 0.82 against 0.77 macro AUROC and 0.79 against 0.73 micro AUROC.

**Heart failure case study.** We selected admissions whose ICD codes indicate heart failure and gave the model the discharge note of the preceding admission. In the example shown in the paper, the note has 2576 tokens and 35 concepts were extracted from it. The highest attention weights fall on a few tri-grams related to those concepts, such as shortness of breath, insulin and carvedilol, and the model correctly predicts 3 of the 5 codes of the next admission, including 428.0 (heart failure).

## Limitations

A few caveats apply. The baselines are our own implementations on our dataset, preprocessing, embeddings and prediction layer, so their scores may differ from those reported in the original papers. The Top 20 scenario works for the most frequent diagnoses but is not effective for rare diseases. The heart failure study is presented through a single patient example.

## Citation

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
