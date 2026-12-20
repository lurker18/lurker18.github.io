---
layout: post
title: "Curvature-FPS: Curvature-Aware Point Cloud Downsampling for 3D Tooth Segmentation (IEEE Access 2025)"
description: >
  An introduction to Curvature-FPS, our IEEE Access 2025 paper on a downsampling method that keeps
  the high-curvature points of dental scans before 3D tooth segmentation.
venue: "IEEE Access 2025"
paper_year: 2025
topic: multimodal
thumb:
  path: /assets/img/blog/thumbs/curvature-fps-3d-tooth-segmentation.jpg
  width: 760
  height: 616
---

This post introduces our paper, **Enhancing 3D Tooth Segmentation Using Curvature-FPS Point Cloud Downsampling**, published in *IEEE Access*.
{:.lead}

**Authors:** Sunga Hwang, Gun Il Kim, Jungkyu Shin, Yo Han Lee (Graduate School of Information, Yonsei University), Yong Woon Shin (Mediforus Company Ltd.), Wooae Ki (First Dental Clinic), Beakcheol Jang (Graduate School of Information, Yonsei University). Sunga Hwang and Gun Il Kim contributed equally.  
**Venue:** IEEE Access, volume 13, pages 186965–186977, 2025  
**Links:** [Paper](https://ieeexplore.ieee.org/document/11222669) · [PDF](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11222669)
{:.note title="Paper"}

- Table of Contents
{:toc .large-only}

## In short

3D tooth segmentation assigns every point of an intraoral scan to a specific tooth or to the gum. A scan is a point cloud with hundreds of thousands of points, so it is normally downsampled before a neural network sees it. The two usual choices, Uniform Sampling and Farthest Point Sampling (FPS), spread points evenly but pay no attention to the shape of the surface.

Curvature-FPS splits the point budget in two. Half of the points are the ones with the highest local curvature, which sit on cusps, ridges and tooth boundaries. The other half comes from ordinary FPS, which keeps the whole surface covered.

We trained PointNet, PointNet++, DGCNN and Point Transformer with all three sampling methods. We report gains in intersection over union (IoU) of up to 4.04% over Uniform Sampling and up to 2.90% over vanilla FPS. Point Transformer with Curvature-FPS is the best configuration, and DGCNN is the one model that does not benefit.

## The problem

Processing a dense dental scan directly is expensive in both computation and memory. The question is which points to keep.

- **Uniform Sampling** picks points at random or at equal intervals. Coverage is balanced, but geometrically important regions get no priority.
- **FPS** repeatedly picks the point farthest from those already chosen. It covers the surface better than Uniform Sampling, but it also ignores local geometry such as curvature.

Teeth are highly irregular objects, with sharp ridges, convex chewing surfaces and smooth enamel. The details that separate one tooth from its neighbour or from the gum are concentrated in the curved regions, and a sampler that treats every region the same can thin out exactly the points a segmentation model needs.

## The idea

A good sampler for teeth has to do two things at once: preserve structure and keep the distribution even. Curvature-FPS does this in two stages, a curvature-based selection followed by FPS. Because it only changes which points are kept, we could put it in front of several different architectures with the same point budget.

[![The same dental point cloud after Uniform Sampling, Farthest Point Sampling and Curvature-FPS, each shown as a 3D view, a top view and a side view](/assets/img/blog/curvature-fps/fig3-sampling-comparison.jpg){:width="2015" height="2316" loading="lazy"}](/assets/img/blog/curvature-fps/fig3-sampling-comparison.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

One scan after each of the three sampling methods (rows), as a 3D view, a top view and a side view, with colour following the x-coordinate. Uniform Sampling and FPS cover the arch evenly, while Curvature-FPS leaves the flat areas sparser and puts more of its points on the ridges and outlines of the teeth. Figure 3 of the paper.
{:.figcaption}

## How it works

The sampler is the middle stage of a three-stage pipeline: preprocessing, downsampling, then segmentation with one of four models.

[![Three-stage pipeline diagram: input preprocessing, point cloud sampling with three methods, and four segmentation models](/assets/img/blog/curvature-fps/fig1-framework-overview.jpg){:width="2531" height="2054" loading="lazy"}](/assets/img/blog/curvature-fps/fig1-framework-overview.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

The scan is first normalized, then downsampled with Uniform Sampling, FPS or Curvature-FPS, and finally segmented by PointNet, PointNet++, DGCNN or Point Transformer. The middle row sketches how the three samplers choose points differently on the same jaw. Figure 1 of the paper.
{:.figcaption}

### 1. Estimate curvature at every point

For each point $$p_i$$ we find its $$k$$ nearest neighbours with a k-d tree and compute the 3×3 covariance matrix of that neighbourhood. With eigenvalues $$\lambda_1 \leq \lambda_2 \leq \lambda_3$$, the curvature is

$$
\text{Curvature}(p_i) = \frac{\lambda_1}{\lambda_1 + \lambda_2 + \lambda_3}
$$

The smallest eigenvalue belongs to the direction of least variance, which is usually the surface normal. On a flat patch almost all variance lies in the tangent plane, so $$\lambda_1$$ is close to zero. On a curved patch the normal direction varies more and the ratio grows. The value therefore measures how far the neighbourhood departs from a plane.

### 2. Keep the most curved half

With a target of $$n$$ points, we sort all points by curvature and keep the top $$n/2$$. This works as a form of importance sampling toward geometrically complex regions.

### 3. Fill the other half with FPS

FPS starts from a random point and selects the remaining $$n/2$$ points, each time taking the point that maximizes the minimum Euclidean distance to the points already selected.

### 4. Merge

The two sets are merged and duplicates are removed. If fewer than $$n$$ unique points remain, one additional FPS pass over the unselected points fills the gap. This recovery step runs only once, so the procedure always terminates.

## Experiments

**Data.** The 3DTeethSeg challenge dataset: 1,800 intraoral scans of upper and lower jaws from 900 patients, with each tooth labeled by the ISO (FDI) two-digit numbering system. We used 648 training, 72 validation and 180 test samples.

[![Upper and lower jaw scans from the dataset next to a chart of the ISO two-digit tooth numbers](/assets/img/blog/curvature-fps/fig2-tooth-numbering.png){:width="1609" height="773" loading="lazy"}](/assets/img/blog/curvature-fps/fig2-tooth-numbering.png){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Sample upper and lower jaw scans from the training and test data (left) and the ISO tooth numbering chart (right). Teeth 17, 27, 37 and 47, which come up again below, are the rearmost molars of the four quadrants. Figure 2 of the paper.
{:.figcaption}

**Preprocessing.** Each point cloud is centred at the origin and min-max scaled to the range [-1, 1]. Every sampling method then keeps 24,000 points.

**Models.** PointNet and PointNet++ (MLP-based), DGCNN (graph-based) and Point Transformer (attention-based). The first three are trained with Adam and Point Transformer with SGD, all with a cosine schedule and a cross-entropy loss with optional class weighting and label smoothing.

**Metrics.** IoU (overlap between predicted and true regions divided by their union), semantic accuracy (per-class accuracy averaged over classes), accuracy, F1-score, precision and recall.

| Model | Uniform | FPS | Curvature-FPS |
|:------|:--------|:----|:--------------|
| PointNet | 0.7694 / 0.8670 | 0.7618 / 0.8612 | 0.7825 / 0.8753 |
| PointNet++ | 0.8626 / 0.9252 | 0.8722 / 0.9309 | 0.8965 / 0.9450 |
| DGCNN | 0.8192 / 0.8994 | 0.8342 / 0.9082 | 0.8077 / 0.8929 |
| Point Transformer | 0.8795 / 0.9355 | 0.8657 / 0.9270 | 0.9090 / 0.9520 |

IoU / F1-score on the overall arch, for each model and sampling method.
{:.figcaption}

- **Three of four models improve.** PointNet, PointNet++ and Point Transformer all reach their highest IoU and F1-score with Curvature-FPS.
- **Point Transformer is the best model.** With Curvature-FPS it reaches an IoU of 0.9090 on the overall arch and 0.9105 on the upper arch.
- **PointNet is the weakest model** under every sampling method, which reflects its limited ability to capture local geometry. It still improves with Curvature-FPS.
- **DGCNN is the exception.** Vanilla FPS is its best sampler (0.8342 IoU), and Curvature-FPS (0.8077) is below both baselines. The likely reason is that DGCNN builds k-nearest-neighbour graphs, which work best on spatially uniform points. The dense clusters and sparse regions that Curvature-FPS creates may give inconsistent local graphs.

## What we learned

**The result holds for both arches.** We also evaluated the upper and lower arch separately. Point Transformer with Curvature-FPS is the top configuration in each, with an IoU of 0.9105 (upper) and 0.9075 (lower).

**Boundaries look cleaner.** In the visual comparison, Uniform Sampling gives the noisiest output, with scattered misclassified points and jagged tooth boundaries. FPS is cleaner but still rough in deep grooves. With Curvature-FPS the boundaries are sharper and there are fewer errors in crevices and along the contact surfaces between teeth.

[![Grid of segmented jaw renderings, four models by three sampling methods, with close-ups of circled regions below](/assets/img/blog/curvature-fps/fig4-segmentation-results.jpg){:width="1486" height="2019" loading="lazy"}](/assets/img/blog/curvature-fps/fig4-segmentation-results.jpg){:.no-push-state .no-mark-external title="Open the full-resolution figure"}

Predicted segmentations of one test scan, with a row per model and a column per sampling method; the lower block shows close-ups, with dashed ellipses marking the regions to compare. For PointNet, PointNet++ and Point Transformer the Curvature-FPS column has the cleanest teeth inside the ellipses, with fewer patches of the wrong colour and fewer holes, while the DGCNN row does not show the same improvement. Figure 4 of the paper.
{:.figcaption}

**Not all teeth are equally easy.** In the per-tooth analysis with Curvature-FPS, the boundary teeth (17, 27, 37 and 47 in the ISO numbering) get relatively lower IoU in all four models. Possible reasons are weak separation from neighbouring regions, data imbalance, and occlusion. Teeth with simpler, smoother geometry are segmented consistently well, while molars, with deep grooves and more variation between individuals, fluctuate more.

## Limitations

Segmentation of the boundary teeth remains sub-optimal even with Curvature-FPS. We see stronger data augmentation and boundary-aware sampling as possible ways to reduce the information loss in those regions. The DGCNN result also shows that models respond differently to this kind of structure-preserving sampling, so the gain is not universal.

## Citation

```bibtex
@article{hwang2025curvaturefps,
    title = "Enhancing {3D} Tooth Segmentation Using Curvature-{FPS} Point Cloud Downsampling",
    author = "Hwang, Sunga  and
      Kim, Gun Il  and
      Shin, Jungkyu  and
      Lee, Yo Han  and
      Shin, Yong Woon  and
      Ki, Wooae  and
      Jang, Beakcheol",
    journal = "IEEE Access",
    year = "2025",
    volume = "13",
    pages = "186965--186977",
    publisher = "IEEE",
    doi = "10.1109/ACCESS.2025.3627393",
    url = "https://ieeexplore.ieee.org/document/11222669",
}
```
