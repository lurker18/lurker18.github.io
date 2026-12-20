---
layout: post
title: "Movie Genre Prediction: Classical Machine Learning on Plot Summaries (ICAIIC 2024)"
description: >
  A short introduction to our ICAIIC 2024 paper, which compares classical machine learning
  models and two text representations for predicting movie genres from plot summaries.
venue: "ICAIIC 2024"
paper_year: 2024
---

This post introduces our paper, **An Approach on Improving the Recommender System: Predicting Movie Genres Based on Plot Summaries**, published in the proceedings of the *2024 International Conference on Artificial Intelligence in Information and Communication (ICAIIC)*.
{:.lead}

**Authors:** Gun Il Kim, Jae Heon Kim, Minkyoung Kim, Taekyoung Kwon, Beakcheol Jang (Graduate School of Information, Yonsei University, Seoul, South Korea)  
**Venue:** 2024 International Conference on Artificial Intelligence in Information and Communication (ICAIIC), Osaka, Japan, pages 270–274  
**Links:** [Paper](https://ieeexplore.ieee.org/abstract/document/10463349/)
{:.note title="Paper"}

## In short

As the title says, we approach genre prediction as a way to improve recommender systems. The question we study is how well the genres of a movie can be predicted from the text of its plot summary.

The task is both multi-class and multi-label. Multi-class means there are many genres to choose from, and multi-label means that one movie can belong to several of them at the same time.

A plot summary first has to become a numeric vector. We implement two text representations:

- **Bag-of-Words (BoW)**, which describes a text by how often each word occurs in it.
- **Term Frequency and Inverse Document Frequency (TF-IDF)**, which also starts from word counts but gives less weight to words that occur in many documents.

On top of these vectors we compare several classical machine learning models: logistic regression, support vector machines, stochastic gradient descent, and gradient-boosting variants.

We report two metrics. The F1-score combines precision and recall into one number. Discounted cumulative gain (DCG) is a ranking metric from information retrieval that gives more credit when the relevant items appear near the top of a ranked list.

In the comparison, logistic regression outperformed the other models. With the TF-IDF representation it reached a DCG score of 0.504 and an F1-score of 0.628.

This post is only a brief overview. The data, the experimental setup and the full comparison are in the paper.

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
