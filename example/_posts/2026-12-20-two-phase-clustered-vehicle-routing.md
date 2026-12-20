---
layout: post
title: "Two-Phase Clustered Vehicle Routing: Sales Territory Design under a Time Budget (arXiv 2024)"
description: >
  An introduction to our preprint on redrawing sales territories with clustering and then routing
  each territory under an eight-hour working day, in a case study with about 15,000 customers.
venue: "arXiv preprint"
paper_year: 2024
topic: applied
thumb:
  path: /assets/img/blog/thumbs/two-phase-clustered-vehicle-routing.jpg
  width: 760
  height: 318
---

This post introduces our preprint, **A two-phase clustered vehicle routing for sales territory design and time-constrained delivery**.
{:.lead}

**Authors:** Gun Il Kim, Eun Ha Neul Ko, Kyung Sung Lee, Beakcheol Jang (Graduate School of Information, Yonsei University)  
**Status:** arXiv preprint, 2024  
**Links:** [Code and synthetic data](https://github.com/lurker18/CSRPT)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

A distributor of fast-moving consumer goods has to decide two things about its field sales force: which customers belong to which branch, and in what order each representative visits them every day. The two decisions are usually studied apart, yet a badly drawn territory makes every daily route worse, however good the routing is.

We treat them together as a clustered vehicle routing problem (CluVRP) with time constraints and solve it in two phases. Phase 1 redraws the territories with a clustering method. Phase 2 builds the daily routes inside each territory under an eight-hour working day.

In a case study with a major beverage and liquor distributor in South Korea, the redesign reduces the number of daily sales routes by up to 29% in a district, and by about 21% across the four districts that have more than one branch.

## The problem

A district contains several sales branches. Each branch sends out representatives who visit their customers on a fixed schedule, take an order and audit the shelf at every stop. Two decisions are coupled:

- **The territorial decision** assigns each customer to a branch.
- **The routing decision** sets how many daily routes a branch deploys and the order of visits on each route.

When the boundary between territories is poorly aligned, the routing stage absorbs the cost: long jumps between clusters of customers, routes that keep running over time, and under-used representatives elsewhere.

Two features set this case apart from the classic problem. The territories are themselves a design decision, not a given input. And the binding limit on a route is the working day, not the weight a vehicle can carry. Solving both decisions jointly is NP-hard, so we split the problem in two. This gives up joint optimality, and in return it yields stable, interpretable boundaries that can be recomputed in minutes as the customer base changes.

## How it works

[![Diagram of the analysis pipeline: customer records are clustered with five methods and scored, then a distance matrix feeds a routing step whose routes are drawn on a map](/assets/img/blog/cluvrp/fig1-analysis-pipeline.jpg){:width="2285" height="888" loading="lazy"}](/assets/img/blog/cluvrp/fig1-analysis-pipeline.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The pipeline in two tasks. On the left, customer records are clustered into territories with five candidate methods and scored with four validity indices. On the right, a distance matrix is built inside each territory, the routes are optimized as a CVRP, and the result is drawn on a map. Figure 1 of the paper.
{:.figcaption}

### Phase 1: draw the territories

Each district keeps its existing number of branches, and customers are clustered on their scaled latitude and longitude into that many territories. We compare five clustering methods from different families:

- **k-means**, which assigns each customer to the nearest centroid;
- **hierarchical clustering with Ward linkage**, which merges small groups step by step;
- **spectral clustering**, which partitions a nearest-neighbour graph of the customers;
- **Gaussian mixture models**, which fit the locations as a mixture of Gaussians;
- **self-organizing maps (SOM)**, a single-layer competitive network whose grid of neurons preserves the layout of the input space.

Each partition is scored with four standard cluster-validity indices: Silhouette, Davies–Bouldin, Calinski–Harabasz and Dunn. Because one index alone can rank clusterings inconsistently, a method is called preferred for a district only when it wins at least three of the four.

### Phase 2: route each territory

Inside a territory we solve a capacitated vehicle routing problem. Every customer is visited exactly once, every route starts and ends at the branch depot, and travel time plus service time on a route may not exceed the daily budget $$T$$ of eight hours:

$$
\sum_{i \neq j} t_{ij}\, x_{ijk} + \sum_{i} \tau_i\, y_{ik} \le T
$$

Here $$x_{ijk}$$ says whether route $$k$$ travels from customer $$i$$ to customer $$j$$, $$y_{ik}$$ whether route $$k$$ visits customer $$i$$, $$t_{ij}$$ is the travel time and $$\tau_i$$ the service time. Sub-tours are ruled out with Miller–Tucker–Zemlin constraints.

Distances come from the Haversine (great-circle) formula, a closed-form approximation that avoids one map-service request per pair of customers. Routes are built with Google OR-Tools, using guided local search with a one-minute limit per solve. The number of routes in a territory is lowered one at a time until the solver reports that no feasible plan exists, and the smallest feasible number is kept.

## Experiments

**Data.** About fifteen thousand customers (restaurants, convenience stores and independent retailers) in five districts, from January to June 2021. The districts are labelled Place A to Place E. Place A has three branches, Places B, C and D have two each, and Place E has one. The partner's identity and the raw coordinates are withheld under a non-disclosure agreement; a perturbed synthetic copy of the data is released with the code.

[![Bar chart of the number of customers and the number of daily sales routes in each of the five districts](/assets/img/blog/cluvrp/fig2-baseline-deployment.png){:width="2047" height="1367" loading="lazy"}](/assets/img/blog/cluvrp/fig2-baseline-deployment.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The starting point: customers (red) and daily sales routes (blue) per district. The number of routes does not follow the number of customers evenly, which is what motivates redrawing the territories from the data. Figure 2 of the paper.
{:.figcaption}

**Which clustering method?** Place E has a single branch, so there is nothing to partition there. In the other four districts:

| District | Preferred | Silhouette | Davies–Bouldin | Calinski–Harabasz |
|:---------|:----------|:-----------|:---------------|:------------------|
| Place A | SOM | 0.3955 | 0.9612 | 2915 |
| Place B | Ward | 0.4362 | 0.9082 | 1965 |
| Place C | SOM | 0.5031 | 0.7574 | 3206 |
| Place D | SOM | 0.3340 | 1.0642 | 1447 |

The method chosen for each district and its scores. Higher is better for Silhouette and Calinski–Harabasz, lower for Davies–Bouldin.
{:.figcaption}

SOM wins three of the four indices in Places A and C. In Place B, Ward's hierarchical clustering wins all four. Place D is close: SOM leads on Silhouette and Davies–Bouldin, k-means on Calinski–Harabasz (1449 against 1447), and Ward on Dunn, so the choice of SOM there is marginal. The Dunn index does not favour SOM in any district.

[![Bar charts of the four cluster-validity indices for the five clustering methods, with one row of charts for each of Places A to D](/assets/img/blog/cluvrp/fig3-validity-indices.png){:width="1767" height="2930" loading="lazy"}](/assets/img/blog/cluvrp/fig3-validity-indices.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

All four indices for every method and district. SOM (red) stands out in Place A, most clearly on Calinski–Harabasz, while in Place D the bars are close together. Figure 3 of the paper.
{:.figcaption}

**How many routes?** With the preferred partition in each district and the eight-hour budget enforced:

| District | Baseline routes | Proposed routes | Change |
|:---------|:----------------|:----------------|:-------|
| Place A | 31 | 22 | −29.0% |
| Place B | 20 | 16 | −20.0% |
| Place C | 19 | 15 | −21.1% |
| Place D | 16 | 15 | −6.3% |
| Place E | 9 | 10 | +11.1% |
| Total | 95 | 78 | −17.9% |

Daily sales routes before and after the two-phase redesign.
{:.figcaption}

Across the four multi-branch districts the design needs 18 fewer routes than the baseline of 86, about 21%. Place E goes the other way: with no territory to redraw, enforcing the time budget explicitly requires one more route than the partner currently deploys.

[![Four street maps with optimized sales routes drawn as coloured lines through customer locations, for Place A_2, Place B_2, Place E and Place D_1](/assets/img/blog/cluvrp/fig4-optimized-routes.jpg){:width="2239" height="1924" loading="lazy"}](/assets/img/blog/cluvrp/fig4-optimized-routes.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Optimized routes for four of the redesigned territories. Each line is one daily sales route that fits within the eight-hour budget. Figure 4 of the paper. Map data © OpenStreetMap contributors.
{:.figcaption}

## What we learned

**Why SOM tends to win.** k-means and Gaussian mixtures behave almost alike everywhere. Both draw boundaries around centroids that ignore how the surrounding customers are laid out. A SOM keeps neighbouring neurons responsive to neighbouring urban zones, which gives smoother boundaries in the dense districts. That same property suits territories that should stay stable when they are re-estimated.

**Why Ward wins in Place B.** The two branches there are separated by a natural geographical boundary, which merging small local clusters finds cleanly.

**The savings are an upper estimate.** The baseline includes slack for holiday cover and field training. Great-circle distances are also shorter than road distances: spot checks against road routing gave a factor of roughly 1.25 to 1.35. With real road distances the number of routes would creep upward.

**People are part of the problem.** Long-serving representatives have relationships with particular store managers, and a purely geographic re-clustering breaks some of them. In a pilot in Place C the partner enforced the new partition only for customers beyond a fixed distance from the old boundary and kept existing pairings inside it. That recovered most of the saving without cutting high-value relationships.

## Limitations

- The eight-hour budget leaves out traffic, extra breaks and failed visits. The partner normally holds a buffer of ten to fifteen per cent, which would reduce the saving without changing the ranking of the clustering methods.
- The clustering scores are single runs with a fixed random seed. A study over several initializations is the most important follow-up.
- The number of branches per district is fixed, and customer demand is treated as constant over the six months.
- The formulation does not yet balance workload between representatives or account for their regional expertise.

Future work will add continuity, balance and expertise constraints, and replace the great-circle distances with a road-distance matrix validated against real travel times.

## Citation

```bibtex
@misc{kim2024twophase,
    title = {A two-phase clustered vehicle routing for sales territory design and time-constrained delivery},
    author = {Kim, Gun Il and Ko, Eun Ha Neul and Lee, Kyung Sung and Jang, Beakcheol},
    year = {2024},
    note = {arXiv preprint}
}
```
