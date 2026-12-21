---
layout: post
title: "Paid OTT Services: How Quality, Brand Trust and Satisfaction Shape Continued Use (M.S. Thesis 2021)"
description: >
  An introduction to my master's thesis, a survey of 410 Korean subscribers that tests how the service,
  content and system quality of paid OTT services affect brand trust, satisfaction and the intention to keep using them.
venue: "M.S. Thesis, Yonsei University"
paper_year: 2021
topic: is
thumb:
  path: /assets/img/blog/thumbs/paid-ott-quality-continuous-use-intention.jpg
  width: 760
  height: 485
---

This post introduces my master's thesis, **The Effects of Paid-OTT Service's Quality Characteristics on Continuous Use Intention: Mediation Effect of Brand Trust and User's Satisfaction**, written at the Graduate School of Information, Yonsei University.
{:.lead}

**Author:** Gun Il Kim (Graduate School of Information, Yonsei University)  
**Advisor:** Prof. Sang-Woo Lee  
**Thesis:** Master's thesis, Business Big Data Analytics, Yonsei University, degree conferred February 2021, viii + 142 pages  
**Links:** [Thesis (Yonsei dCollection)](https://dcollection.yonsei.ac.kr/srch/srchDetail/000000530029)
{:.note title="Thesis"}

- Table of Contents
{:toc .large-only}

## In short

OTT (over-the-top) services such as Netflix, YouTube Premium, Wavve and TVing let people watch video over the Internet on any device, without a set-top box. Getting a subscriber is one thing; keeping one is another. My thesis asks which quality characteristics of a paid OTT service make its users want to keep using it, and whether they do so through trust in the brand or through satisfaction.

I extended DeLone and McLean's Information Systems Success Model with brand trust, surveyed 410 Korean users of paid OTT services, and tested 21 hypotheses with a structural equation model. Twelve were supported. Brand trust was by far the strongest predictor of the intention to continue (β = .918), while satisfaction had a small effect (β = .066). The three kinds of quality played different roles: service quality raised satisfaction but not trust, content quality raised trust but not satisfaction, and system quality raised both.

## The problem

When I wrote the thesis, most research on OTT services looked at policy and regulation, at how OTT substitutes for existing media, or at specific genres such as web dramas. Studies of continued use mostly applied the Technology Acceptance Model or the Expectation-Confirmation Model, which rest on perceived usefulness, ease of use, enjoyment and confirmed expectations.

In a market where global and domestic services compete for the same monthly subscription, an operator needs to know what makes existing users stay. Two things were missing from those models: a detailed view of the quality the service provides, and the trust users place in the brand. The thesis sets three research questions.

1. How does service quality affect user satisfaction and brand trust?
2. How does content quality affect user satisfaction and brand trust?
3. How does system quality affect user satisfaction and brand trust?

## The approach

The starting point is DeLone and McLean's updated Information Systems Success Model (2003), in which information quality, system quality and service quality lead to use and user satisfaction, and these lead to net benefits. I changed it in three ways.

- Information quality becomes **content quality**, since content is what an OTT service delivers.
- The "intention to use / use" variable is replaced by **brand trust**, taken from brand trust theory.
- The outcome is **continuous use intention**: the willingness to keep using the current service.

Each quality has three sub-dimensions, which gives nine independent variables, two mediators and one dependent variable.

[![Path diagram with three boxes on the left for service quality, content quality and system quality, arrows from each to brand trust and satisfaction in the middle, and arrows from those two to continuance use intention on the right](/assets/img/blog/ott-thesis/fig5-research-model.png){:width="2438" height="1558" loading="lazy"}](/assets/img/blog/ott-thesis/fig5-research-model.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The research model. Each of the nine quality dimensions is hypothesised to raise satisfaction (H1-1 to H1-9) and brand trust (H2-1 to H2-9). Brand trust is hypothesised to raise satisfaction (H3), and both are hypothesised to raise continuous use intention (H4, H5). Figure 5 of the thesis.
{:.figcaption}

## How it works

### Measures

Every construct was measured with three questionnaire items on a 5-point Likert scale, 36 items in all. The items were adapted from earlier studies, including SERVQUAL for service quality.

| Quality | Dimension | What the items ask about |
|:--------|:----------|:-------------------------|
| Service | Tangibility | The visual design of the app or site: layout, icons, screen |
| Service | Empathy | Whether the service reflects what users want and handles complaints quickly |
| Service | Assurance | Feeling comfortable and safe using the service, and its overall quality |
| Content | Ease of understanding | Content that is easy to follow and conveniently classified |
| Content | Recency | The latest content, updated continuously |
| Content | Personalization | Content that matches the user's interests, at the time and place they want |
| System | Response time | Fast playback, search and download |
| System | Usability | Easy to learn and use, on several devices |
| System | Reliability | No interruptions, clear picture quality, good security |

The nine quality dimensions. Brand trust, satisfaction and continuous use intention were also measured with three items each.
{:.figcaption}

### Data

The survey ran for three consecutive days in November 2020 through the online panel Embrain, with some additional offline responses. Respondents were Korean, aged 19 to 59, and had used a paid OTT service for at least one month. Of 420 responses, 410 were kept.

- **Who answered.** 51.2% were men and 48.8% women. 34.4% were in their 20s, 39% in their 30s, 18% in their 40s and 8.5% in their 50s.
- **Which service.** Netflix was the main service for 41%, followed by YouTube Premium (24.1%), Wavve (13.2%), KT Seezn (8.8%), TVing (7.8%) and Watcha (2.2%).
- **How they watch.** 66% mainly used a smartphone or tablet, 20.2% a PC or notebook and 13.9% a TV. 72% used the service three or more times a week, and 45.6% watched for two hours or more at a time.

### Analysis

The analysis used IBM SPSS 25.0 and SPSS Amos 24.0, in four steps.

1. **Exploratory factor analysis and reliability.** Cronbach's α was above 0.7 for every construct.
2. **Confirmatory factor analysis.** Average variance extracted ranged from .555 to .803 and composite reliability from .787 to .924, and discriminant validity was confirmed.
3. **Structural equation model.** Path coefficients were estimated by maximum likelihood, with the three qualities modelled as second-order constructs.
4. **Mediation.** Baron and Kenny's three-step regression, checked by bootstrapping with 1,000 resamples and 95% confidence intervals.

## Experiments

### Model fit

The structural model had χ² = 2742.75 (df = 579), GFI = .928, CFI = .899, RMR = .025 and RMSEA = .096. GFI and RMR meet the usual thresholds and CFI is just under 0.90. RMSEA is above the 0.08 guideline, although within the 0.10 that is often treated as acceptable, so the fit is adequate and not strong.

### Hypothesis tests

| Hypothesis | Path | β | t | Supported |
|:-----------|:-----|:--|:--|:----------|
| H1-1 | Tangibility → Satisfaction | .177 | 1.064 | No |
| H1-2 | Empathy → Satisfaction | .451 | 2.104 | Yes |
| H1-3 | Assurance → Satisfaction | .481 | 4.212 | Yes |
| H1-4 | Ease of understanding → Satisfaction | .030 | 0.187 | No |
| H1-5 | Recency → Satisfaction | .184 | 1.086 | No |
| H1-6 | Personalization → Satisfaction | .318 | 1.082 | No |
| H1-7 | Response time → Satisfaction | .458 | 1.962 | Yes |
| H1-8 | Usability → Satisfaction | .422 | 3.718 | Yes |
| H1-9 | Reliability → Satisfaction | .292 | 2.130 | Yes |
| H2-1 | Tangibility → Brand trust | .123 | 0.867 | No |
| H2-2 | Empathy → Brand trust | .140 | 0.774 | No |
| H2-3 | Assurance → Brand trust | .080 | 0.802 | No |
| H2-4 | Ease of understanding → Brand trust | .389 | 2.509 | Yes |
| H2-5 | Recency → Brand trust | .349 | 2.166 | Yes |
| H2-6 | Personalization → Brand trust | .824 | 3.270 | Yes |
| H2-7 | Response time → Brand trust | .748 | 3.536 | Yes |
| H2-8 | Usability → Brand trust | .165 | 1.366 | No |
| H2-9 | Reliability → Brand trust | .404 | 1.964 | Yes |
| H3 | Brand trust → Satisfaction | .212 | 1.208 | No |
| H4 | Brand trust → Continuous use intention | .918 | 19.08 | Yes |
| H5 | Satisfaction → Continuous use intention | .066 | 1.891 | Yes |

Standardized path coefficients (β), t-values and the outcome of each hypothesis, from Table 16 of the thesis.
{:.figcaption}

### Mediation

Two quality dimensions, personalization and response time, affected continuous use intention both directly and through the mediators. In each case the mediation was partial.

| Indirect path | β | 95% confidence interval |
|:--------------|:--|:------------------------|
| Personalization → Brand trust → Continuous use intention | .826 | .276 to 2.074 |
| Response time → Brand trust → Continuous use intention | .714 | .307 to 1.921 |
| Personalization → Satisfaction → Continuous use intention | .499 | .049 to 1.480 |
| Response time → Satisfaction → Continuous use intention | .474 | .247 to 2.106 |

Bootstrapped indirect effects. No interval includes zero, so all four are supported. Table 19 of the thesis.
{:.figcaption}

## What I learned

**Trust keeps subscribers.** Brand trust had the largest coefficient in the model (β = .918 on continuous use intention), far above satisfaction (β = .066). Users stay with a service they believe keeps its terms and delivers what it promised.

**Each quality does a different job.**

- **Service quality** raised satisfaction through empathy and assurance, but no service dimension raised brand trust. Users can be satisfied with a service and still be reluctant to trust the brand.
- **Content quality** raised brand trust through all three dimensions, but none of them raised satisfaction. With many services each holding its own exclusive content, one catalogue rarely covers everything a user wants.
- **System quality** raised both. Response time and reliability raised trust as well as satisfaction; usability raised satisfaction only.

**Trust did not turn into satisfaction.** The path from brand trust to satisfaction (H3) was not significant. In this sample the two acted as separate routes to continued use.

**Personalization and speed work through both routes.** Content tailored to the user and a fast response were the only dimensions whose effect on continued use was partly carried by trust and by satisfaction.

For operators, the results point to a few priorities: personalized recommendation and a fast, stable system to build trust; attention to users' requests and complaints to raise satisfaction; and better support for multiple devices, which was a weak point of the domestic services at the time.

## Limitations

- **Exploratory design.** There was little earlier research on the quality of OTT services to build on.
- **Sample.** Most respondents were in their 20s and 30s (73.4%) and had attended or were attending university (87.3%). These users adapt quickly to new services, so the results may not generalise to other age groups and occupations.
- **Services pooled.** All OTT services were analysed together. Comparing individual operators and user groups would show differences that this design cannot.
- **Variables left out.** Commitment, subjective norms, perceived risk, service value and perceived benefits were not in the model.

## Citation

```bibtex
@mastersthesis{kim-2021-paid-ott,
    title = "The Effects of Paid-OTT Service's Quality Characteristics on Continuous Use Intention: Mediation Effect of Brand Trust and User's Satisfaction",
    author = "Kim, Gun Il",
    school = "Graduate School of Information, Yonsei University",
    address = "Seoul, South Korea",
    month = feb,
    year = "2021",
    url = "https://dcollection.yonsei.ac.kr/srch/srchDetail/000000530029",
}
```
