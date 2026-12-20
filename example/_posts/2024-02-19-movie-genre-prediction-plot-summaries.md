---
layout: post
title: "Movie Genre Prediction: Classical Machine Learning on Plot Summaries (ICAIIC 2024)"
description: >
  An introduction to our ICAIIC 2024 paper, which compares five classical machine learning
  models and two text representations for predicting movie genres from plot summaries.
venue: "ICAIIC 2024"
paper_year: 2024
topic: nlp
thumb:
  path: /assets/img/blog/thumbs/movie-genre-prediction-plot-summaries.jpg
  width: 760
  height: 579
---

This post introduces our paper, **An Approach on Improving the Recommender System: Predicting Movie Genres Based on Plot Summaries**, published in the proceedings of the *2024 International Conference on Artificial Intelligence in Information and Communication (ICAIIC)*.
{:.lead}

**Authors:** Gun Il Kim, Jae Heon Kim, Minkyoung Kim, Taekyoung Kwon, Beakcheol Jang (Graduate School of Information, Yonsei University)  
**Venue:** 2024 International Conference on Artificial Intelligence in Information and Communication (ICAIIC), Osaka, Japan, pages 270–274  
**Links:** [Paper](https://ieeexplore.ieee.org/abstract/document/10463349/)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

A movie's genres are useful metadata for a recommender system, and the plot summary is a cheap place to get them from. We ask how well classical machine learning can predict a movie's genres from the text of its summary alone.

We compare five models (logistic regression, stochastic gradient descent, a support vector machine, LightGBM and XGBoost) on two text representations (TF-IDF and Bag-of-Words). Logistic regression on TF-IDF vectors is the best combination, with an nDCG@3 of 0.504 and an F1-score of 0.628.

## The problem

Earlier work predicted movie genres, or a user's genre preferences, from other sources: customer information, movie posters fed to convolutional networks, and trailers fed to LSTM models. Plot summaries are a different kind of input. They are text, usually only a few sentences or one paragraph long, so they first have to be turned into numeric vectors.

The task is also multi-label: one movie can carry several genres at once.

## The approach

We keep the pipeline deliberately simple. A summary is vectorized with one of two classical text representations, and a standard classifier predicts the genres from that vector. Simple representations remain common baselines because they need far less memory and computation than deep models.

## How it works

### Text representations

- **TF-IDF** (term frequency and inverse document frequency) weights each word by how often it occurs in a summary, and lowers the weight of words that occur in many summaries. We use unigrams.
- **Bag-of-Words (BoW)** builds a vocabulary from the documents and represents each summary as a fixed-length binary vector: 1 if a vocabulary word is present, 0 otherwise.

### Models

Logistic regression (LR), stochastic gradient descent (SGD), a support vector machine (SVM), and two gradient-boosting models, LightGBM and XGBoost. All are well-known choices for text classification.

### Metrics

We report precision, recall and F1-score, plus a ranking metric from information retrieval. Discounted cumulative gain (DCG) adds up the relevance of the items in a ranked list, discounting each by the logarithm of its rank, so relevant items count more near the top. Dividing by the DCG of the ideal ordering gives the normalized score:

$$
\mathrm{nDCG@}K = \frac{\mathrm{DCG@}K}{\mathrm{IDCG@}K}
$$

A value close to 1 means the top-ranked predictions are the relevant ones. We use $$K = 3$$.

## Experiments

**Data.** We collected movie metadata from IMDb for movies released between 1 May 2000 and 1 May 2020 with at least 100 user votes. The original set had 18,538 movies, and 17,973 remained after preprocessing.

**Labels.** The 20 most frequent genres are heavily imbalanced: drama accounts for 23.9% and comedy for 13.7%, while western accounts for 0.19%. We therefore grouped them into five balanced classes of around 6,500 each: action (action, crime), comedy (comedy, romance), drama, horror (horror, mystery, thriller, fantasy, sci-fi) and miscellaneous (all remaining genres).

| Model | TF-IDF nDCG@3 | TF-IDF F1 | BoW nDCG@3 | BoW F1 |
|:------|:--------------|:----------|:-----------|:-------|
| LR | 0.504 | 0.628 | 0.485 | 0.601 |
| SGD | 0.473 | 0.610 | 0.411 | 0.560 |
| SVM | 0.47 | 0.607 | 0.414 | 0.556 |
| LightGBM | 0.48 | 0.601 | 0.472 | 0.613 |
| XGBoost | 0.46 | 0.581 | 0.471 | 0.594 |

nDCG@3 and F1-score for each model and text representation. Precision and recall are in the paper.
{:.figcaption}

[![Four bar charts comparing five models under TF-IDF and Bag-of-Words on nDCG@3, precision, recall and F1-score](/assets/img/blog/movie-genre-prediction/fig1-model-comparison.png){:width="2601" height="1981" loading="lazy"}](/assets/img/blog/movie-genre-prediction/fig1-model-comparison.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The five models under TF-IDF (blue bars) and Bag-of-Words (orange bars), one panel per metric. Logistic regression on TF-IDF is the tallest bar in every panel, and SGD and SVM fall the most when moved to Bag-of-Words; note that the vertical axes do not start at zero, so the gaps look larger than they are. Figure 1 of the paper. © 2024 IEEE. Reprinted from the ICAIIC 2024 proceedings.
{:.figcaption}

- **TF-IDF with logistic regression is the best combination.** It has the highest value on all four metrics: 0.504 nDCG@3, 0.602 precision, 0.654 recall and 0.628 F1-score.
- **The F1 margin is small, the ranking margin is larger.** SGD and SVM follow closely on F1-score (0.610 and 0.607). On nDCG@3 the gap to SGD is about 0.03, and logistic regression is the only model above 0.5.
- **With Bag-of-Words the picture is split.** Logistic regression still has the best nDCG@3 (0.485) and precision (0.589), but LightGBM has the best recall (0.646) and F1-score (0.613).
- **The linear models depend most on the representation.** In the table, SGD and SVM lose about 0.06 nDCG@3 when moved from TF-IDF to Bag-of-Words, while the two boosting models change little.

## Limitations

The task is hard for these models. The dataset is small, and plot summaries are short and often not descriptive enough: a summary may not convey enough of the story to reveal every genre of a movie. None of the models understands the context of a summary.

As future work, we see word embedding models such as Word2Vec as a way to learn better features. Pretrained embedding models may be a better option than traditional machine learning when the summaries are descriptive and narrative.

## Citation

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
