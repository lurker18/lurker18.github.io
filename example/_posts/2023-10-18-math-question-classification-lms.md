---
layout: post
title: "Math Question Difficulty: Classifying LMS Test Items with Machine Learning (PLOS ONE 2023)"
description: >
  Our PLOS ONE 2023 paper classifies math questions from a learning management system into
  three difficulty levels and compares 13 machine learning models on the task.
venue: "PLOS ONE 2023"
paper_year: 2023
topic: applied
thumb:
  path: /assets/img/blog/thumbs/math-question-classification-lms.jpg
  width: 753
  height: 760
---

This post introduces our paper, **Classification of mathematical test questions using machine learning on datasets of learning management system questions**, published in *PLOS ONE*.
{:.lead}

**Authors:** Gun Il Kim, Sungtae Kim, Beakcheol Jang (Graduate School of Information, Yonsei University, and ABLE EduTech Inc.)  
**Venue:** PLOS ONE 18(10): e0286989, published October 18, 2023  
**Links:** [Paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0286989) · [PDF](https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0286989&type=printable)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

A learning management system (LMS) is an online platform that runs courses, stores what each learner has done, and evaluates their skills. To recommend a suitable next question to a student, the LMS has to know how hard each question is.

In this paper we classify mathematical test questions from a real LMS into three difficulty levels: high, medium and low. We first run a statistical t-test to check which properties of a question are related to its difficulty, then train 13 machine learning models on those properties and compare them with seven evaluation metrics.

Extreme gradient boosting (XGBoost) comes out best, with 85.7% accuracy, an F1 score of 0.858 and an AUC-ROC of 0.961.

## The problem

Students differ in mathematical proficiency, so the same question is too easy for one learner and too hard for another. An LMS can only match questions to learners if the questions are sorted by difficulty first.

Earlier work on question classification mostly looked at the wording of a question, such as its syntax, vocabulary, keywords, word frequency and length. Most of it also relied on small datasets and conventional statistical analysis, which does not carry over well to large-scale data with more complex questions. Studies that classify *mathematical* questions by difficulty with supervised learning were few.

Judging difficulty by hand has its own problem. Work we cite found that teachers and students apply different standards, and that most teachers overestimated how difficult items were.

## The approach

Instead of reading the question text, we describe each question with data the LMS already logs: how often students answered it correctly, how long they took, where it sits in the curriculum, and what kind of answer it expects. A t-test selects the useful variables, and a broad set of classifiers is then trained on them to predict the difficulty class.

## How it works

[![Workflow diagram with three stacked stages: data pipeline, model comparison and evaluation results](/assets/img/blog/math-question-difficulty/fig1-system-workflow.png){:width="1206" height="1217" loading="lazy"}](/assets/img/blog/math-question-difficulty/fig1-system-workflow.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The workflow in three stages: the LMS tables from ABLE Tech are joined into a master table and reduced to one row per question, the classifiers are trained on a train/test split with cross-validation, and their difficulty predictions are scored with the evaluation metrics. The values inside the small tables only illustrate the layout and are not results. Figure 1 of the paper.
{:.figcaption}

### 1. Building the master table

The data come from ABLE Tech, a mathematics LMS platform for students from elementary to high school. A data pipeline joins student information with the record of each answered question into one master table. Students with unavailable information were excluded: the provided data had 8.15 million rows, and 3.12 million rows remained after preprocessing.

For each question, identified by its problem ID, we derive:

- **Answer rate:** the percentage of students who answered the question correctly.
- **Solution time:** we compared the mean and the median solving time and used the median.
- **Episode, chapter and chapter type IDs:** three identifiers for the curriculum unit the question belongs to.
- **Answer type:** subjective or multiple-choice.

The target is the difficulty label. The original values ranged from 0 to 10, and we relabelled them as high, medium or low.

The data for this multi-class problem were collected from 2015 to 2022 and comprise approximately 320,000 rows and about 17,050 questions. The students range from the 3rd grade of elementary school to the 2nd grade of high school, with elementary, middle and high school students making up 51.4%, 47.8% and 0.83% of them.

### 2. Feature selection with a t-test

A t-test checks whether the relation between a candidate variable and the difficulty is statistically significant.

| Feature | t-score | Significant at 5% |
|:--------|:--------|:------------------|
| Answer rate | 14.310 | Yes |
| Episode | 38.584 | Yes |
| Chapter | 27.813 | Yes |
| Chapter type | 12.049 | Yes |
| Solution time | 19.988 | Yes |
| Answer type | 1.094 | No |

Results of the t-test for each candidate feature.
{:.figcaption}

Five of the six variables are significant. Answer type is not (p-value 0.274), so we excluded it from the analysis.

### 3. Training 13 classifiers

We trained logistic regression (LR), k-nearest neighbors (kNN), stochastic gradient descent (SGD), a decision tree (CART), a support vector machine (SVM), a multi-layer perceptron (MLP), random forest (RF), extra trees (ET), AdaBoost (ADA), CatBoost, a gradient boosting machine (GBM), LightGBM and XGBoost (XGB).

Hyper-parameters were tuned with GridSearchCV from scikit-learn, a grid search with cross-validation that finds the best parameter values automatically. For XGBoost the selected values were a learning rate of 0.001, 512 trees, a maximum depth of 100, and subsampling of 0.7 for both rows and columns.

### 4. Evaluation

We report accuracy, precision, recall, F1 score, AUC-ROC (the area under the receiver operating characteristic curve), Cohen's Kappa and the Matthews correlation coefficient (MCC). Since there are three classes, the confusion matrix is computed one-vs-rest, meaning each class against the other two, and the values are averaged.

The difficulty classes are imbalanced, so accuracy and F1 alone may not be enough to pick the best model. Cohen's Kappa measures the agreement between predictions and true labels after removing the agreement expected by chance. MCC uses all four cells of the confusion matrix. Both range from -1 to 1, and higher is better.

## Experiments

| Model | Accuracy | F1 | AUC-ROC | Kappa |
|:------|:---------|:---|:--------|:------|
| LR | 0.525 | 0.507 | 0.686 | 0.301 |
| kNN | 0.728 | 0.729 | 0.877 | 0.588 |
| SGD | 0.501 | 0.461 | 0.632 | 0.272 |
| CART | 0.837 | 0.838 | 0.941 | 0.754 |
| SVM | 0.523 | 0.516 | 0.683 | 0.293 |
| MLP | 0.736 | 0.731 | 0.895 | 0.599 |
| RF | 0.844 | 0.845 | 0.956 | 0.765 |
| ET | 0.830 | 0.831 | 0.946 | 0.744 |
| ADA | 0.708 | 0.711 | 0.857 | 0.560 |
| CatBoost | 0.823 | 0.825 | 0.945 | 0.733 |
| GBM | 0.835 | 0.836 | 0.951 | 0.751 |
| LightGBM | 0.823 | 0.824 | 0.947 | 0.733 |
| XGB | 0.857 | 0.858 | 0.961 | 0.784 |

Three-class difficulty classification for all 13 models. Precision, recall and MCC are in the paper.
{:.figcaption}

[![Horizontal bar chart of seven evaluation metrics for each of the 13 models](/assets/img/blog/math-question-difficulty/fig2-model-comparison.png){:width="2042" height="1026" loading="lazy"}](/assets/img/blog/math-question-difficulty/fig2-model-comparison.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

All seven metrics for each of the 13 models, drawn as horizontal bars from 0 to 1. The XGB bars reach furthest, random forest, GBM and CART follow closely, and LR, SVM and SGD stop far short, with AUC (green) the longest bar for every model. Figure 2 of the paper.
{:.figcaption}

XGBoost has the highest value on every metric: 0.857 accuracy, 0.859 precision, 0.857 recall, 0.858 F1, 0.961 AUC-ROC, 0.784 Kappa and 0.785 MCC. Random forest is the closest model, at 0.844 accuracy and 0.956 AUC-ROC, and a single decision tree (CART) already reaches 0.837 accuracy.

[![Three stacked ROC plots, one per difficulty class, with one curve per model](/assets/img/blog/math-question-difficulty/fig3-roc-curves.jpg){:width="1369" height="2349" loading="lazy"}](/assets/img/blog/math-question-difficulty/fig3-roc-curves.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

ROC curves of the models, with one panel for each of the three difficulty classes. In every panel the boosting and tree-ensemble curves bunch together towards the top-left corner, while the SVM curve runs along or near the diagonal and logistic regression stays well below the ensembles. Figure 3 of the paper.
{:.figcaption}

## What we learned

**Linear models struggle.** Logistic regression and the SVM reach only 0.525 and 0.523 accuracy, with Kappa near 0.3. We attribute this to their assumption of a linear relation between features and target, and to their sensitivity to outliers.

**Accuracy can hide weak agreement.** kNN looks reasonable on accuracy and F1, but its Kappa and MCC are both 0.588. This can happen when classes are imbalanced or when a model's errors concentrate on particular kinds of instances.

**Tree-based models fit this data well.** CART, random forest and extra trees beat the linear models on every metric. Among the boosting variants, CatBoost, GBM and LightGBM reach 0.823, 0.835 and 0.823 accuracy, below XGBoost.

**Why boosting helps.** XGBoost adds decision trees one after another, each correcting the errors of the previous ones, and it can capture non-linear interactions between features. It also gives a measure of feature importance, which helps interpret the classifier.

We see these results as an auxiliary tool for an LMS: with difficulty predicted automatically, questions can be recommended to learners according to their level.

## Citation

```bibtex
@article{kim2023classification,
    title = "Classification of mathematical test questions using machine learning on datasets of learning management system questions",
    author = "Kim, Gun Il  and
      Kim, Sungtae  and
      Jang, Beakcheol",
    journal = "PLOS ONE",
    year = "2023",
    month = oct,
    volume = "18",
    number = "10",
    pages = "e0286989",
    publisher = "Public Library of Science",
    doi = "10.1371/journal.pone.0286989",
    url = "https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0286989",
}
```
