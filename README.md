# FGLG-AIR

**Fourier-Domain Supervision with Global–Local Fusion Attention and High-Pass Prior-Informed Dynamic Gating for All-in-One Image Restoration**

> **Release status:** Project overview only; source code and weights are not publicly available yet.

## Overview

FGLG-AIR is a unified image restoration network for dehazing, deraining, and denoising. It combines spatial- and Fourier-domain supervision with global–local feature fusion and shallow feature modulation, which helps recover image structures and texture details under different types of degradation.

## Overall architecture

![Overall architecture of FGLG-AIR](assets/overall_architecture.png)

## Key components

### Fourier-domain loss (FFT-Loss)

FFT-Loss complements spatial-domain L1 supervision by constraining the real and imaginary components of the Fourier coefficients of the restored and reference images. It is used during training to improve reconstruction of luminance variations and local textures.

![Computation of FFT-Loss](assets/fft_loss.png)

### Global–local fusion attention (GLFA)

GLFA adaptively integrates global channel correlations with local neighborhood responses, which facilitates the reconstruction of scene structures while retaining edges and fine textures.

![Architecture of GLFA](assets/glfa.png)

### High-pass prior-informed dynamic gating (HP-PIDG)

HP-PIDG uses a high-pass prior to modulate shallow encoder features, which helps retain informative local changes and recover image details.

![Architecture of HP-PIDG](assets/hp_pidg.png)

## Benchmark results

The following results are reported for the full model in the manuscript. The average is computed across the five test settings.

| Task | Test benchmark | PSNR (dB) | SSIM (%) |
|:--|:--|--:|--:|
| Dehazing | RESIDE-OUT (SOTS-Outdoor) | 31.74 | 96.98 |
| Deraining | Rain100L | 39.24 | 98.55 |
| Denoising (σ = 15) | BSD68 | 36.02 | 94.94 |
| Denoising (σ = 25) | BSD68 | 33.26 | 91.33 |
| Denoising (σ = 50) | BSD68 | 29.86 | 83.65 |
| Average | Five settings | 34.03 | 93.09 |

## Datasets

The benchmark datasets are obtained from their respective providers. This repository does not redistribute the datasets.

- [RESIDE-OUT (SOTS-Outdoor)](https://sites.google.com/view/reside-dehaze-datasets/reside-%CE%B2): dehazing.
- Rain100L: deraining (see the [PromptIR data preparation guide](https://github.com/va1shn9v/PromptIR/blob/main/INSTALL.md) for download information).
- BSD68: Gaussian denoising at three noise levels (derived from the [Berkeley Segmentation Dataset](https://www2.eecs.berkeley.edu/Research/Projects/CS/vision/bsds/); use the exact benchmark split).

## Code availability

This repository is currently a project overview. The training and evaluation code, documentation, and trained model weights are planned for release upon acceptance of the manuscript, subject to author approval and the completion of reproducibility checks. They are not available for download at this time.
