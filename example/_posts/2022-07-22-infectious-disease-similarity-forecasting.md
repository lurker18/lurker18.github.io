---
layout: post
title: "Outbreaks and Internet Data: How Closely Web Signals Track Infectious Diseases (JBI 2022)"
description: >
  An introduction to our Journal of Biomedical Informatics paper, which compares official Korean
  outbreak statistics with Internet-sourced data for nine infectious diseases and forecasts outbreaks.
venue: "Journal of Biomedical Informatics 2022"
paper_year: 2022
---

This post introduces our paper, **Deep similarity analysis and forecasting of actual outbreak of major infectious diseases using Internet-Sourced data**, published in the *Journal of Biomedical Informatics*.
{:.lead}

**Authors:** Beakcheol Jang, Yeongha Kim, Gun Il Kim, Jong Wook Kim (Yonsei University and Sangmyung University)  
**Venue:** Journal of Biomedical Informatics, volume 133, article 104148 (September 2022)  
**Links:** [Paper](https://doi.org/10.1016/j.jbi.2022.104148) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/35878824/)
{:.note title="Paper"}

## In short

Centers for disease control publish the official statistics on infectious disease outbreaks, but they depend on a curated, centralized collection system, so the numbers can lag by up to two weeks. Information about an outbreak appears on the Internet much sooner than the official announcement. That makes Internet-sourced data, meaning data collected from the web rather than from the health authorities, a candidate signal for watching and predicting outbreaks ahead of time.

Our paper asks how far that signal can be trusted. We compare the infectious disease datasets of the Korean Center of Disease Control (KCDC) with three kinds of Internet-sourced data for nine major infectious diseases, and we measure their similarity in terms of time-series volume, that is, how the amount of data moves over time.

The main findings are:

- Many outbreaks are strongly related to the Internet-sourced data.
- An increase in the amount of Internet-sourced data goes together with an increase in the number of infected people, which gives a positive similarity.
- A disease with more outbreaks also spreads over more regions, and such diseases show higher similarity.
- We forecast outbreaks from the different Internet-sourced data with a deep learning algorithm. Prediction accuracy correlates positively with the number of infected people and with the amount of related web data.

Because the study covers nine diseases and three kinds of data together, these findings do not hinge on one particular disease or one particular data source. In practice, the results help a reader decide which kind of Internet-sourced data to use when tracking or predicting a specific disease. We also built, and operate, a web-based system that shows the similarity between the KCDC data and the related Internet-sourced data.

This post is a brief overview; the paper has the full analysis.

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
    month = sep,
    year = "2022",
    publisher = "Elsevier",
    issn = "1532-0464",
    doi = "10.1016/j.jbi.2022.104148",
    url = "https://doi.org/10.1016/j.jbi.2022.104148",
}
```
