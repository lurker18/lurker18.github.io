---
layout: post
title: "Outbreaks and Internet Data: How Closely Web Signals Track Infectious Diseases (JBI 2022)"
description: >
  An introduction to our Journal of Biomedical Informatics paper, which compares official Korean
  outbreak statistics with news, social media and search data for nine infectious diseases.
venue: "Journal of Biomedical Informatics 2022"
paper_year: 2022
topic: applied
thumb:
  path: /assets/img/blog/thumbs/infectious-disease-similarity-forecasting.jpg
  width: 760
  height: 647
---

This post introduces our paper, **Deep similarity analysis and forecasting of actual outbreak of major infectious diseases using Internet-Sourced data**, published in the *Journal of Biomedical Informatics*.
{:.lead}

**Authors:** Beakcheol Jang, Yeongha Kim, Gun Il Kim, Jong Wook Kim (Graduate School of Information, Yonsei University; Department of Computer Science, Sangmyung University)  
**Venue:** Journal of Biomedical Informatics, volume 133, article 104148 (2022), available online 22 July 2022  
**Links:** [Paper](https://doi.org/10.1016/j.jbi.2022.104148) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/35878824/)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

Official outbreak statistics are reliable but slow. News, social media and search engines react to an outbreak much sooner. We ask how closely those web signals follow the official numbers, and whether they help forecast them.

We compare the weekly case counts of the Korean Center of Disease Control (KCDC) with three kinds of Internet-sourced data for nine infectious diseases over 100 weeks. Search queries track the official numbers most consistently, each disease has its own best-matching source, and adding web data to a deep learning forecaster raises its average accuracy from 0.36 to as much as 0.72.

## The problem

Centers for disease control collect and publish outbreak statistics through a curated, centralized system, which needs up to two weeks of lead time before well-verified numbers are released. For a fast-spreading disease that is late.

Information about an outbreak shows up on the Internet much earlier. Many studies have used such data to detect outbreaks, but most of them look at a single kind of source, or at a single outbreak. Outbreak information is not confined to one source, and the source that best matches the official data may differ from disease to disease.

## The approach

We put three sources side by side for nine diseases and ask three questions:

1. How similar is each source to the official case counts, disease by disease?
2. Which factors make the similarity higher?
3. Does the web data improve the prediction of future case counts?

## How it works

### Data

We collected data for 100 weeks, from April 8, 2018 to March 8, 2020.

- **Official data:** 234,591 weekly outbreak records from the KCDC.
- **News:** 192,349 articles, through the NAVER news API.
- **Social media (SNS):** 37,294 tweets, through the Twitter streaming API.
- **Search queries:** the share of searches for each disease on the NAVER search trend platform.

The nine diseases are pertussis, hepatitis A, chicken pox, shigellosis, hemorrhagic fever with renal syndrome (HFRS), epidemic parotitis (mumps), malaria, enterohemorrhagic Escherichia coli (EHEC) and legionellosis. We searched with 13 keywords: the nine official disease names and four common synonyms.

### Similarity

For each disease and source we compare the weekly volume of web data with the weekly number of infected people, using the Pearson correlation coefficient (PCC). We read a value above 0.1 as a quantitative relationship and a value above 0.3 as a clear one.

[![Nine line charts, one per disease, each plotting weekly official case counts together with news, social media and search query volumes over 100 weeks](/assets/img/blog/infectious-disease-similarity/fig2-weekly-time-series.jpg){:width="1700" height="1448" loading="lazy"}](/assets/img/blog/infectious-disease-similarity/fig2-weekly-time-series.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The raw material of the comparison: for each of the nine diseases, the official weekly case count (black, left axis) is drawn over the volume of news, SNS and search query data on a 0 to 1 scale (red, green and blue, right axis). In some panels a web curve rises and falls with the cases, in others it hardly follows them, and the PCC puts a number on that difference. Figure 2 of the paper. Reprinted from Journal of Biomedical Informatics 133, 104148, © 2022 Elsevier Inc.
{:.figcaption}

### Prediction

We forecast weekly case counts with a sequence-to-sequence (Seq2Seq) model, a neural network with an encoder and a decoder that maps one sequence to another. Each side has one LSTM layer with 32 memory cells. The model reads 20 weeks and predicts the next 2. We train on 70% of the series and test on the remaining 30%. Prediction accuracy is the PCC between predicted and actual case counts, and the error is the root mean square error (RMSE).

## Experiments

### Which source follows which disease?

| Disease | News | SNS | Search query |
|:--------|:-----|:----|:-------------|
| Pertussis | 0.07 | 0.19 | 0.52 |
| Hepatitis A | 0.06 | 0.46 | 0.17 |
| Chicken pox | 0.23 | 0.30 | 0.43 |
| Shigellosis | −0.03 | 0.08 | 0.39 |
| HFRS | 0.38 | 0.25 | 0.34 |
| Epidemic parotitis | 0.38 | 0.32 | 0.30 |
| Malaria | 0.31 | 0.05 | 0.19 |
| EHEC | −0.14 | −0.04 | 0.20 |
| Legionellosis | −0.22 | −0.08 | 0.11 |

Similarity (PCC) between the official weekly case counts and each kind of web data.
{:.figcaption}

- **Search queries are the most consistent signal.** All nine diseases have a PCC above 0.1 with search data, and 56% are above 0.3. For news the shares are 44% and 33%, and for tweets 56% and 22%.
- **Each disease has its own best source.** Search queries match best for pertussis, chicken pox, shigellosis, EHEC and legionellosis. Tweets match best for hepatitis A. News matches best for HFRS, epidemic parotitis and malaria.
- **A weak source does not rule out a strong one.** Pertussis is barely related to news (0.07) but reaches 0.52 with search queries.

### Does web data help forecasting?

| Input to the model | Mean accuracy (PCC) | Mean RMSE |
|:-------------------|:--------------------|:----------|
| Official data only | 0.36 | 0.26 |
| With news | 0.64 | 0.24 |
| With SNS | 0.72 | 0.21 |
| With search queries | 0.54 | 0.22 |

Seq2Seq prediction, averaged over the nine diseases.
{:.figcaption}

Adding any of the three sources raises the average accuracy, in the order SNS, news, search queries. The results differ a lot between diseases: malaria is predicted with an accuracy of 0.96 using tweets, while legionellosis stays at 0.07 with news and 0.04 with search queries.

[![Nine line charts, one per disease, comparing the actual weekly case counts with the forecasts of the model that also uses social media data](/assets/img/blog/infectious-disease-similarity/fig12-sns-prediction.jpg){:width="1900" height="1538" loading="lazy"}](/assets/img/blog/infectious-disease-similarity/fig12-sns-prediction.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Forecasts of the model that uses official counts together with SNS data (green dashed) against the actual weekly cases (black). Left of the vertical dashed line at week 70 is the training period and right of it is the test period, where the malaria forecast stays close to the real curve while the chicken pox and hepatitis A forecasts overshoot. Figure 12 of the paper. Reprinted from Journal of Biomedical Informatics 133, 104148, © 2022 Elsevier Inc.
{:.figcaption}

## What we learned

**More presence on the web, more similarity.** Diseases with more news articles and tweets also have more infected people and a higher similarity, with malaria on SNS as the exception. In other words, the more often a disease occurs, the more often it appears online, and the better the two curves agree.

**Bigger and wider outbreaks are easier to follow.** Similarity rises with the number of infected people and with the number of regions where a disease occurs. Isolated outbreaks leave little trace in web data.

**A negative correlation is still information.** Prediction accuracy is generally higher than similarity. For EHEC, the similarity with news is −0.14, yet the forecast using news reaches 0.63. A strong inverse relationship lowers the similarity score but still gives the model something to learn from.

**More data, better forecasts.** Prediction accuracy also increases with the amount of related web data and with the number of infected people.

We checked each of these relationships with a significance test over all 126 ways of choosing five of the nine diseases, and each was supported at a p-value below 0.05.

**A public system.** We built and operated a web-based system that shows, for a chosen disease and date, the weekly trends of the official and web data and their similarity under four measures: Pearson, Spearman, cosine and Euclidean.

[![Block diagram of the web system with three layers: web front-end, web back-end and data collection](/assets/img/blog/infectious-disease-similarity/fig8-system-architecture.jpg){:width="1200" height="1159" loading="lazy"}](/assets/img/blog/infectious-disease-similarity/fig8-system-architecture.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The system has three layers. The data collection layer stores the KCDC outbreak statistics and the news, SNS and search query data in a database, the web back-end turns a user's request into a query and returns the results as JSON, and the web front-end calculates the similarities and draws the charts. Figure 8 of the paper. Reprinted from Journal of Biomedical Informatics 133, 104148, © 2022 Elsevier Inc.
{:.figcaption}

## Limitations

We searched only with the names of the diseases. Other keywords could also be related to the number of infected people, and we did not use them. As future work, we see the same analysis extending beyond common infectious diseases to other domains, such as the natural environment, geographical information, and economic and political phenomena.

## Citation

```bibtex
@article{jang2022deep,
    title = "Deep similarity analysis and forecasting of actual outbreak of major infectious diseases using {I}nternet-{S}ourced data",
    author = "Jang, Beakcheol  and
      Kim, Yeongha  and
      Kim, Gun Il  and
      Kim, Jong Wook",
    journal = "Journal of Biomedical Informatics",
    volume = "133",
    pages = "104148",
    year = "2022",
    publisher = "Elsevier",
    issn = "1532-0464",
    doi = "10.1016/j.jbi.2022.104148",
    url = "https://doi.org/10.1016/j.jbi.2022.104148",
}
```
