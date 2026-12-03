---
layout: blog_post
title: "Comparative Analysis of U-Net Variants for Brain Tumor Segmentation"
date: 2025-01-02
github: "https://github.com/RAAFSAAN0/Brain-Tumor-Segmentation"
description: "Compared a baseline 3D U-Net, a residual 3D U-Net, and U-Net 3+ for multi-class brain tumor segmentation on multimodal MRI (BraTS20)."
tags:
  - TensorFlow
  - Keras
  - Medical Imaging
  - BraTS20
---

## Overview

This project presents a comparative study of different U-Net-based architectures for brain tumor segmentation from MRI scans. The study focuses on evaluating how distinct architectural modifications and skip connections impact segmentation accuracy across complex tumor sub-regions.

## Models Evaluated

The following three architectures were implemented, trained, and benchmarked:

- **3D U-Net:** Baseline volumetric convolutional architecture.
- **Residual 3D U-Net:** Incorporates residual blocks to improve gradient propagation across deeper layers.
- **U-Net 3+:** Leverages full-scale skip connections and deep supervision to capture multi-scale semantic features.

All models were evaluated using the **BraTS20** brain tumor segmentation dataset.

## My Contribution

I implemented the baseline 3D U-Net and contributed to the residual variant. All models were trained on multimodal **128 &times; 128 &times; 48** MRI volumes.

## Evaluation Metrics

Models were evaluated with:

- **Dice coefficient** and **Jaccard index**
- **Mean IoU**
- **Precision, sensitivity, and specificity**

## Results

**U-Net 3+** achieved the highest test mean IoU (**0.944**, compared with **0.832** for the baseline 3D U-Net), showing that full-scale feature aggregation gives clear gains over standard skip connections.

## Technologies

- **Frameworks:** TensorFlow, Keras
- **Domain:** Medical Image Analysis, Semantic Segmentation
- **Dataset:** BraTS 2020
