---
layout: blog_post
title: "Behavioral and Explanation-Based Monitoring of Image Classifier Degradation Under Progressive Corruption"
date: 2026-03-01
tags: [PyTorch, Deep Learning, Computer Vision, Model Robustness, Explainable AI, Grad-CAM]
github: "https://drive.google.com/file/d/1R8HtH83uMluAxAaiHLqOZMQnsFbZ4mN_/view?usp=sharing"
description: "Built a five-signal Behavioral Degradation Index (BDI) to monitor a CIFAR-10 ResNet-50 across 75 CIFAR-10-C corruption-severity conditions, and found that it tracks severity but gives no early warning of failure."
---

## Overview

High accuracy on clean benchmarks does not guarantee reliable behavior when a model meets real-world corruptions such as noise, blur, weather effects, and compression artifacts. A deployed model can keep making predictions while its confidence, decisions, and visual evidence slowly change, and without ground-truth labels this is hard to notice from accuracy alone.

This project, carried out at the [ELITE Research Lab](https://elitelab.ai/), asks whether behavioral and explanation-based signals can characterize, and ideally warn about, the degradation of an image classifier as corruption becomes progressively more severe.

---

## Approach

* **Model:** An ImageNet-pretrained **ResNet-50** fine-tuned on CIFAR-10 (**97.53%** clean accuracy).
* **Benchmark:** **75 CIFAR-10-C conditions** (15 corruption types &times; 5 severity levels).
* **Behavioral Degradation Index (BDI):** Five standardized, equally weighted signals: confidence change, Jensen–Shannon divergence, prediction flip rate, prediction-margin degradation, and Grad-CAM explanation instability.
* **Four-level framework:** behavioral shift &rarr; decision instability &rarr; explanation shift &rarr; performance failure, with adaptive Q95 warning thresholds and a failure threshold of 90% of clean accuracy.
* **Analysis:** correlation and monotonicity analysis, leave-one-corruption-out calibration, multicollinearity (VIF), multiple regression, and leave-one-signal-out ablation.

---

## Key Findings

* The BDI tracked corruption severity (**Spearman &rho; = 0.52**), and Grad-CAM instability was the strongest individual signal (&rho; = 0.54).
* Only **3 of 15** corruptions followed the full four-level sequence.
* **Negative result:** the BDI gave **no early warning** for any of the 13 corruptions that failed, under both the Q95 protocol and leave-one-corruption-out calibration.
* VIF and ablation analyses showed that Grad-CAM instability was the least redundant signal.

These results support behavioral and explanation signals for *characterizing* degradation, and motivate label-free monitoring signals and different calibration strategies for reliable early warning.

---

## Manuscript & Resources

* **Manuscript (in preparation for conference submission):** [Read the PDF on Google Drive](https://drive.google.com/file/d/1R8HtH83uMluAxAaiHLqOZMQnsFbZ4mN_/view?usp=sharing)
