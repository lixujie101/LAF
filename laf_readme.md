<div align="center">

# LAF: VFM-Agnostic Zero-Shot Feature Upsampling via Cross-Scale Local Affine Filtering

> **Note:** The complete source code and pretrained weights will be released once the paper is accepted.

---

## 🔥 News
- **[2027]** Paper submitted. The repository is currently under construction, and the full codebase will be made public upon acceptance.

---

## 📖 Overview

Feature upsampling bridges coarse patch-level representations of vision foundation models (VFMs) and fine spatial resolution for dense prediction. However, existing VFM-agnostic upsamplers face two key bottlenecks:
1. **Non-negative attention weights** restrict outputs to convex combinations of coarse neighbors, preventing extrapolation beyond neighbor values and blurring thin boundaries.
2. **Per-pixel query evaluation** scales computation and memory with output area, incurring high latency at high resolutions or in video streams.

We propose **Local Affine Filtering (LAF)**, a fast, VFM-agnostic framework for zero-shot feature upsampling:
- **Closed-Form Signed Weights:** Models each VFM channel locally as an affine function of learned RGB guidance via spatially weighted regression, solving a single compact $n \times n$ ($7 \times 7 \Rightarrow 49 \times 49$) linear system per window. This yields closed-form, channel-independent, unit-sum, **signed weights** that enable zero-shot transfer across backbones and sharp boundary extrapolation.
- **Resolution-Decoupled Reconstruction & Overlap Fusion:** Reconstructs features on a bounded intermediate guidance grid (at most $4 \times 4$ positions per coarse patch), fuses overlapping predictions via distance-weighted averaging to implicitly interpolate affine coefficients and suppress grid artifacts without retraining, and finishes with bilinear interpolation.
- **High Efficiency & Scalability:** Trained once on a frozen DINOv3-B (~16 minutes on a single RTX 3090 Ti, 0.48M parameters), LAF reaches **38.93 FPS** (**2.93×** faster than NAF, **2.73×** faster than AnchorUp) at $16\times$ upsampling and scales up to **124×** within an 18 GiB memory limit.

![image-20261231162656295](C:\Users\GIGA\AppData\Roaming\Typora\typora-user-images\image-20261231162656295.png)


---

## 📊 Main Results

### 1. Computational Efficiency (RTX 3090 Ti, $28\times28 \to 448\times448$, 384 channels)

| Method | VFM-Agnostic | Params (M) | GFLOPS | Latency (ms) ↓ | FPS ↑ | Max. Ratio (18 GiB) ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| FeatUp | ✗ | 0.17 | 83 | 127.91 | 7.82 | 16× |
| LiFT | ✗ | 1.19 | 512 | 31.52 | 31.73 | 16× |
| LoftUp | ✗ | 4.30 | 1971 | 280.28 | 3.57 | 20× |
| AnyUp | ✓ | 0.88 | 329 | 225.41 | 4.44 | 24× |
| JAFAR | ✗ | 0.63 | 366 | 150.02 | 6.67 | 28× |
| AnchorUp | ✓ | 0.17 | 67 | 70.13 | 14.26 | 52× |
| NAF | ✓ | 0.66 | 265 | 75.39 | 13.27 | 52× |
| **LAF (ours)** | **✓** | **0.48** | **52** | **25.69** | **38.93** | **124×** |

---

### 2. Zero-Shot Transfer Across VFMs (Pascal VOC 2012 & NYUv2)

Trained once on **DINOv3-B** and evaluated zero-shot across unseen backbones without retraining:

| Method | V.A. | VOC Mean mIoU (%) ↑ | VOC DINOv3-7B ↑ | NYUv2 Mean $\delta_1$ (%) ↑ | NYUv2 DINOv3-7B ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Bilinear | ✓ | 83.96 | 87.96 | 83.20 | 90.69 |
| AnyUp | ✓ | 84.90 | 87.55 | 84.33 | 91.24 |
| JAFAR | ✗ | 85.41 | OOM | 84.15 | OOM |
| AnchorUp | ✓ | 85.95 | 87.82 | 85.19 | 92.88 |
| NAF | ✓ | 86.00 | **88.84** | 84.91 | 91.74 |
| **LAF (ours)** | **✓** | **86.42** | 88.73 | **85.27** | **92.94** |

*(Mean is averaged over four base backbones: DINOv2-R-B, RADIOv2.5-B, Franca-B, and DINOv3-B.)*

---

### 3. Open-Vocabulary Segmentation & Video Object Segmentation

| Method | V.A. | ProxyCLIP VOC Mean mIoU (%) ↑ | ProxyCLIP DINOv3-7B ↑ | DAVIS 2017 Mean $\mathcal{J}\&\mathcal{F}$ (%) ↑ | DAVIS 2017 DINOv3-7B ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Bilinear | ✓ | 58.06 | 61.88 | 67.16 | 69.50 |
| AnyUp | ✓ | 58.66 | 62.88 | 68.13 | 69.03 |
| JAFAR | ✗ | 58.69 | OOM | 70.70 | OOM |
| AnchorUp | ✓ | **60.44** | 63.61 | 71.83 | 72.27 |
| NAF | ✓ | 59.10 | 63.06 | 70.53 | 71.39 |
| **LAF (ours)** | **✓** | 60.23 | **63.83** | **72.37** | **73.25** |

---


---

## 🚀 Code Release Plan

- [ ] Release RGB encoder and closed-form LAF inference code
- [ ] Release pretrained checkpoint (trained on DINOv3-B)
- [ ] Release training scripts on ImageNet
- [ ] Release evaluation scripts for Semantic Segmentation, Depth Estimation, Open-Vocabulary Segmentation, and Video Object Segmentation

---

