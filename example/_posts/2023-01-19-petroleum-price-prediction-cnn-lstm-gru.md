---
layout: post
title: "CNN-LSTM-Skip and CNN-GRU-Skip: Multi-Day Petrol Price Forecasting with Skip Connections (Mathematics 2023)"
description: >
  An introduction to our Mathematics 2023 paper, which adds a DenseNet-style skip connection to
  CNN-LSTM and CNN-GRU models to forecast South Korean petrol prices up to 10 days ahead.
venue: "Mathematics 2023"
paper_year: 2023
topic: applied
thumb:
  path: /assets/img/blog/thumbs/petroleum-price-prediction-cnn-lstm-gru.jpg
  width: 760
  height: 296
---

This post introduces our paper, **Petroleum Price Prediction with CNN-LSTM and CNN-GRU Using Skip-Connection**, published in *Mathematics* (MDPI) in 2023.
{:.lead}

**Authors:** Gun Il Kim, Beakcheol Jang (Graduate School of Information, Yonsei University)  
**Venue:** Mathematics, volume 11, issue 3, article 547 (MDPI), published 19 January 2023  
**Links:** [Paper](https://www.mdpi.com/2227-7390/11/3/547) · [PDF](https://www.mdpi.com/2227-7390/11/3/547/pdf)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

Most oil price forecasting work targets the WTI and Brent crude indices, predicts one step ahead, and learns from a single price series. We forecast the petrol price in South Korea for each of the next 10 days, and ask two questions: does a skip connection improve a CNN-RNN hybrid, and do external price series help?

Our two models, CNN-LSTM-Skip and CNN-GRU-Skip, concatenate the raw input window with the output of the recurrent layers just before the dense layers. For 10-day-ahead prediction, the multivariate versions reach Pearson correlations of 0.9885 (LSTM-based) and 0.9856 (GRU-based) and beat the vanilla and CNN-hybrid baselines of their family on all four metrics. For the first few days, a model that sees only the petrol price does as well or better; the external series pay off from about six days onward.

## The problem

Crude oil contributes over 50% of the petroleum price, so petrol prices follow crude prices, but with irregular and sudden movements that are hard to predict. Earlier studies used support vector machines, ARIMA and back-propagation networks, and more recent ones combined models into hybrids, mostly to predict crude oil in a univariate, single-step setup. Few studies predict petrol prices at all, and a one-day forecast gives little time to prepare for a sudden change.

## The idea: a concatenated skip connection

A skip connection passes information around a block of layers. ResNet adds the input of a block to its output. DenseNet concatenates them, so the information from the initial input stays available all the way to the last layers and features can be reused.

[![Diagram of a DenseNet block in which the output of every convolutional layer is passed by curved arrows to all later layers](/assets/img/blog/petroleum-price/fig1-densenet-skip-connections.png){:width="2321" height="841" loading="lazy"}](/assets/img/blog/petroleum-price/fig1-densenet-skip-connections.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

A DenseNet block with five convolutional layers. Each coloured arrow carries the feature maps of one layer forward to every later layer, where they are concatenated, so the earliest features are still available at the dense layer. Figure 1 of the paper.
{:.figcaption}

We take the concatenation form and apply it once: the original input window skips the whole CNN-RNN encoder and is joined to the encoder output right before the fully connected layers.

## How it works

[![Architecture diagram of the proposed models: input window, two convolution and max-pooling stages, LSTM or GRU layers, a concatenating skip connection, dense layers and output](/assets/img/blog/petroleum-price/fig2-proposed-model-architecture.png){:width="2425" height="947" loading="lazy"}](/assets/img/blog/petroleum-price/fig2-proposed-model-architecture.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The two proposed models in one diagram: the input window goes through two convolution and max-pooling stages and then through either two LSTM layers or two GRU layers. The green arrow along the bottom is the skip connection, which carries the flattened input window around the whole encoder and concatenates it with the flattened recurrent output before the dense layers. Figure 2 of the paper.
{:.figcaption}

1. **Input.** A window of the past 14 days. The multivariate version has 7 variables per day: regular petrol, premium petrol, diesel, WTI, Brent, Dubai crude and heating oil. The univariate version keeps a single column.
2. **CNN.** Two 1D convolutional layers, each followed by max pooling, extract local patterns across days and variables.
3. **RNN.** Two recurrent layers model the longer-range dependencies. We build one variant with LSTM (three gates: input, forget, output) and one with GRU (two gates: reset and update, so fewer parameters).
4. **Skip connection.** The flattened recurrent output and the flattened input window are concatenated.
5. **Dense layers.** A stack of dense layers with leaky-ReLU activations outputs the next 10 days of prices.

| Component | CNN-LSTM-Skip | CNN-GRU-Skip |
|:----------|:--------------|:-------------|
| Conv1D layers | 2 (512, 512 filters), kernel size 3 | 2 (512, 256 filters), kernel size 1 |
| Recurrent layers | 2 LSTM, 512 units | 2 GRU, 256 units each |
| Dense layers | 5 | 6 |

Configuration of the two proposed models.
{:.figcaption}

## Experiments

**Data.** Daily prices from 1 January 2012 to 1 December 2021, 3623 rows with no missing values, collected from the official website of South Korea's national oil corporation and from Yahoo Finance. All values are min-max scaled to the range 0 to 1. The split is 7:1:2 for training, validation and test.

**Setup.** We tried between 7 and 31 past days as input and settled on a window of 14. A first setup with 100 epochs and 10% dropout ran into overfitting, so each model is trained for 500 epochs without dropout, using Adam with a fixed learning rate of $$3 \times 10^{-4}$$.

**Models.** Twelve in total. For each of LSTM and GRU we compare the vanilla network, the CNN hybrid and our skip-connection model, each in a univariate (U) and a multivariate (M) version.

**Metrics.** MAE, RMSE, Pearson correlation and $$R^2$$, computed on the normalized series.

The table shows RMSE at three of the forecast horizons (lower is better).

| Model | 1-day | 5-day | 10-day |
|:------|:------|:------|:-------|
| LSTM (U) | 0.0323 | 0.0380 | 0.0527 |
| LSTM (M) | 0.0420 | 0.0435 | 0.0516 |
| CNN-LSTM (U) | 0.0301 | 0.0371 | 0.0456 |
| CNN-LSTM (M) | 0.0301 | 0.0309 | 0.0374 |
| CNN-LSTM-Skip (U) | 0.0206 | 0.0302 | 0.0387 |
| CNN-LSTM-Skip (M) | 0.0203 | 0.0313 | 0.0298 |
| GRU (U) | 0.0158 | 0.0269 | 0.0405 |
| GRU (M) | 0.0313 | 0.0332 | 0.0422 |
| CNN-GRU (U) | 0.0182 | 0.0293 | 0.0398 |
| CNN-GRU (M) | 0.0218 | 0.0269 | 0.0345 |
| CNN-GRU-Skip (U) | 0.0180 | 0.0276 | 0.0386 |
| CNN-GRU-Skip (M) | 0.0210 | 0.0238 | 0.0319 |

RMSE for 1-, 5- and 10-day-ahead prediction, from Tables 1 and 2 of the paper.
{:.figcaption}

[![Ten line charts of Pearson correlation, MSE, MAE, RMSE and R-squared against prediction days 1 to 10, LSTM-based models on the left and GRU-based models on the right](/assets/img/blog/petroleum-price/fig3-metrics-by-horizon.jpg){:width="2008" height="2613" loading="lazy"}](/assets/img/blog/petroleum-price/fig3-metrics-by-horizon.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

All metrics for every forecast horizon from 1 to 10 days, with the LSTM family on the left and the GRU family on the right. The multivariate skip model (orange) has the highest correlation at almost every horizon and the lowest errors at day 10, while the univariate vanilla models (green) show sharp jumps in error around days 8 and 9. Figure 3 of the paper.
{:.figcaption}

- **Long horizons.** At 10 days the multivariate skip models are the best of their family on all four metrics. CNN-LSTM-Skip (M) reaches an $$R^2$$ of 0.9599, against 0.9366 for CNN-LSTM (M) and 0.8742 for the univariate vanilla LSTM. CNN-GRU-Skip (M) reaches 0.9540, against 0.9460 for CNN-GRU (M).
- **Short horizons.** The skip models do not win everywhere. For 1-day prediction the plain univariate GRU has the lowest errors and the highest $$R^2$$ of all twelve models (MAE 0.0104, RMSE 0.0158, $$R^2$$ 0.9885). Our univariate skip model overtakes it for 2- to 4-day prediction.
- **Univariate versus multivariate.** Overall, the univariate skip models are strongest over 1 to 5 days and the multivariate ones over 6 to 10 days. The crossover is not sharp: in the GRU family the multivariate model already has the lower RMSE at 5 days.
- **LSTM versus GRU.** We conclude in the paper that the multivariate CNN-GRU-Skip is the best model for 5 days and longer. In the tables it has lower MAE and RMSE than its LSTM counterpart at 5, 6, 8 and 9 days, while the LSTM-based model is slightly ahead at 7 and 10 days.

## What we learned

**Convolution is what makes extra variables useful.** A vanilla LSTM given all seven variables has a higher RMSE than the univariate one at 1 and 5 days. Once convolutional layers are placed in front, the multivariate CNN-LSTM beats the univariate vanilla LSTM across the whole 10-day range.

**External prices are noise in the short term and signal later.** A change in crude prices may take several days, or even weeks, to show up in petrol prices. For the next few days the petrol series alone is enough. At 9 and 10 days, the Pearson correlation of the univariate and multivariate CNN-LSTM-Skip models differs by approximately 1.8 to 2.2%.

**GRU suits small data.** With fewer than 4000 rows per variable, the simpler GRU can match or beat the LSTM, which is our explanation for the strong 1-day result of the vanilla GRU.

## Limitations

The external variables can be noisy and unnecessary for short-term prediction, so the multivariate models only pay off at longer horizons. As future work, we plan to add text data such as news articles and social media posts, which can describe why oil prices move.

## Citation

```bibtex
@article{math11030547,
    author = {Kim, Gun Il and Jang, Beakcheol},
    title = {Petroleum Price Prediction with CNN-LSTM and CNN-GRU Using Skip-Connection},
    journal = {Mathematics},
    volume = {11},
    number = {3},
    article-number = {547},
    year = {2023},
    publisher = {Multidisciplinary Digital Publishing Institute},
    issn = {2227-7390},
    doi = {10.3390/math11030547},
    url = {https://www.mdpi.com/2227-7390/11/3/547}
}
```
