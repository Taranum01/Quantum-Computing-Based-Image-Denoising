# Quantum Computing Based Image Denoising

This project implements a **hybrid quantum–classical approach for image denoising**.  
The method divides an image into **8×8 patches**, processes each patch using a quantum-inspired model, and reconstructs the final denoised image.

**Paper:** Wasu, Kaur, Pannu, "Quantum Computing Based Image Denoising", accepted at OCIT 2026. Accepted version, © IEEE, posted per IEEE policy: [PDF](https://github.com/Taranum01/Quantum-Computing-Based-Image-Denoising/blob/main/Quantum-Computing-Based-Image-Denoising-OCIT2026.pdf)

## Overview

The project compares the proposed **Hybrid Quantum Model (HQM)** with classical denoising techniques:

- Gaussian Filter
- Median Filter
- Bilateral Filter
- CNN-based Denoising

Performance is evaluated using **PSNR, SSIM, MSE, and Entropy** metrics.

## Dataset

The dataset consists of **10 grayscale images** including natural scenes and medical images.

Sources:
- Berkeley Segmentation Dataset (BSDS300)  
  https://www2.eecs.berkeley.edu/Research/Projects/CS/vision/bsds/

- Brain MRI Dataset  
  https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection

- NASA Earth Observatory  
  https://science.nasa.gov/earth/earth-observatory/

All images were resized to **128 × 128 pixels** before processing.

## Results (Average over 10 images)

| Method | PSNR | SSIM |
|------|------|------|
| Gaussian | 23.39 | 0.607 |
| Median | 22.97 | 0.541 |
| Bilateral | 24.45 | 0.668 |
| CNN | 21.86 | 0.595 |
| **Proposed HQM** | **25.11** | **0.691** |

The HQM has the highest mean PSNR and SSIM in this ten-image study, where the same ten clean images are used for training and testing (with newly generated noise). Per-image SSIM is mixed: bilateral filtering has higher SSIM on several images. This is a limited proof of concept, not evidence of generalization or quantum advantage.

## Extended evaluation on BSD68

A second evaluation uses the BSD68 test set from DnCNN. The first 54 images (filename order) train a freshly initialized model and the remaining 14 images are held out for testing. This is a custom 54/14 split, not the standard protocol. Gaussian noise with sigma 15, 25 and 50 (on the 0-255 scale), one noise realization per image and level. Mean ± std over the 14 test images:

| Method | PSNR σ=15 | SSIM σ=15 | PSNR σ=25 | SSIM σ=25 | PSNR σ=50 | SSIM σ=50 |
|---|---|---|---|---|---|---|
| Gaussian | 24.350 ± 3.787 | 0.711 ± 0.072 | 23.623 ± 3.223 | 0.648 ± 0.040 | 21.540 ± 2.195 | 0.502 ± 0.060 |
| Median | 24.210 ± 3.547 | 0.665 ± 0.056 | 22.839 ± 2.640 | 0.569 ± 0.057 | 19.759 ± 1.418 | 0.397 ± 0.099 |
| Bilateral | 24.810 ± 3.372 | 0.705 ± 0.096 | 24.479 ± 3.075 | 0.690 ± 0.064 | 21.064 ± 1.377 | 0.489 ± 0.118 |
| NLM | 28.027 ± 2.450 | 0.846 ± 0.058 | 25.272 ± 2.817 | 0.724 ± 0.087 | 21.426 ± 3.160 | 0.507 ± 0.123 |
| BM3D | 28.986 ± 2.734 | 0.870 ± 0.051 | 26.268 ± 2.998 | 0.780 ± 0.069 | 23.109 ± 3.200 | 0.622 ± 0.106 |
| **Proposed HQM** | 27.675 ± 2.193 | 0.815 ± 0.048 | 25.224 ± 1.863 | 0.716 ± 0.091 | 20.694 ± 0.926 | 0.489 ± 0.145 |

BM3D is strongest at every noise level, followed by NLM. The HQM is third at σ=15 and σ=25, ahead of the classical filters, and fifth at σ=50. It is competitive with classical filters at low and moderate noise but does not match established non-local methods. Mean inference time per 128×128 image is about 5.5-6.0 s for the HQM versus 1.8-2.2 s for BM3D.

The code for this evaluation is in `Quantum_Denoising_WORKING.ipynb`. The ten-image study is in `Final (2).ipynb`.
