---
title: "DepthWeave: RGB-Guided Depth Completion with Latent Diffusion Inpainting"
date: 2026-12-15
permalink: /posts/2026/12/depthweave/
tags:
  - computer vision
  - depth completion
  - diffusion models
---

This semester, I developed and trained DepthWeave, a latent diffusion model for RGB-guided metric depth completion, as part of a graduate 3D Computer Vision course at the University of Virginia. The model adapts Stable Diffusion 2 Inpainting to recover dense depth maps from RGB images and sparse depth measurements. I designed the model architecture, implemented the training and inference pipelines, and conducted the main training and evaluation experiments.

> **Check out our [project report (PDF, 18 MB)]({{ '/files/depthweave/DepthWeave_Report.pdf' | relative_url }})!**<br>
> Ben Kessler, Lisa Berlizova, Connor Lewis, and Andrew Parkinson

<figure>
  <img src="{{ '/images/depthweave/figure-01-depthweave-architecture.png' | relative_url }}" alt="DepthWeave model architecture" decoding="async">
  <figcaption>DepthWeave combines RGB structure with measured depth throughout denoising. The measurements anchor the output in physical units.</figcaption>
</figure>

## Completing Depth in Unobserved Regions

One of the experiments I found most interesting investigated the model's ability to complete depth in regions with no local depth observations. Real depth sensors leave gaps for reasons such as reflective surfaces and occlusion. Filling small spaces between scattered measurements is useful, but an application may also need geometry where an entire region has no local depth measurements. Using real RGB-D scans from the [NYU Depth V2 dataset](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html), I extracted the shapes of naturally occurring gaps, as shown below.

<figure>
  <img src="{{ '/images/depthweave/figure-17-nyuv2-gap-shapes.png' | relative_url }}" alt="Naturally occurring Kinect depth gaps and their extracted mask shapes" loading="lazy" decoding="async">
  <figcaption>The orange outlines identify missing sensor measurements. I used these shapes as masks for the completion experiment. NYU Depth V2 imagery: Silberman et al., ECCV 2012.</figcaption>
</figure>

I then applied the gap shapes to regions with known depth in other frames. Starting with sparse inputs containing 4% of available measurements, I removed every supplied measurement inside each patch and kept the observations elsewhere unchanged. The original scan remained available as reference, allowing me to evaluate completion within realistic sensor gaps. Across 16 frames, I compared DepthWeave against two recent diffusion-based depth completion models, [Marigold-DC](https://openaccess.thecvf.com/content/ICCV2025/papers/Viola_Marigold-DC_Zero-Shot_Monocular_Depth_Completion_with_Guided_Diffusion_ICCV_2025_paper.pdf) and [Marigold-SSD](https://dtu-pas.github.io/marigold-ssd/). All three models received the same RGB images and sparse depth measurements.

Within the missing patches, DepthWeave (DW-FT) achieved a mean absolute error of 0.084 m, outperforming Marigold-SSD (0.130 m), while Marigold-DC achieved the lowest error (0.032 m). Interestingly, Marigold-SSD was more accurate on the originally withheld pixels within these patches before the local measurements were removed. Removing those measurements reversed the average ordering between Marigold-SSD and DepthWeave.

<figure>
  <img src="{{ '/images/depthweave/figure-18-nyuv2-cabinet-comparison.png' | relative_url }}" alt="Qualitative depth completion comparison within a sensor-shaped gap on NYU Depth V2" loading="lazy" decoding="async">
  <figcaption>Additional NYUv2 gap example (not included in the 16-frame average). The outlined patch has no supplied depth measurements. The lower rows compare depth prediction errors after and before removal of the local measurements. NYU Depth V2 imagery: Silberman et al., ECCV 2012.</figcaption>
</figure>

I observed similar behavior at a much smaller physical scale when evaluating DepthWeave on the [MicroDepth dataset](https://zenodo.org/records/19680077) (called MicroRGBD in our report), which contains high-precision depth measurements of microsurgical scenes. DepthWeave had lower gap error than Marigold-SSD on ten of the twelve tested patches. The example below illustrates how DepthWeave can recover more spatially coherent geometry than Marigold-SSD when local depth measurements are unavailable.

<figure>
  <img src="{{ '/images/depthweave/figure-19-microrgbd-gap-comparison.png' | relative_url }}" alt="Qualitative depth completion comparison on a MicroDepth scene with a withheld depth patch" loading="lazy" decoding="async">
  <figcaption>The marked patch has no supplied depth measurements. Data: Fu et al., <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; depth-completion predictions and visualizations from this project.</figcaption>
</figure>

## Rethinking Depth Completion Evaluation

These results suggest that conventional depth completion benchmarks may not provide a complete picture of how models perform in real-world applications. A missing pixel close to several observations presents a different problem from a contiguous region with no local measurements or geometry beyond the sensor's reach.

Real-data benchmarks can score a location only where reference depth exists. Regions where sensors consistently fail to provide measurements are often precisely the regions we want to recover, yet these regions may also lack the reference depth needed for evaluation.

I believe depth completion benchmarks could benefit from more targeted evaluations of different types of missing depth. Transplanting real sensor gaps onto measured surfaces provides one way to evaluate completion in such regions. Synthetic datasets offer another: they can provide dense ground truth even where a simulated sensor returns no measurements. These targeted tests can reveal behaviors that aggregate benchmark scores alone may miss.
