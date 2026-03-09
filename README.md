# Quantum Computing Based Image Denoising

This project implements a **hybrid quantum–classical approach for image denoising**.  
The method divides an image into **8×8 patches**, processes each patch using a quantum-inspired model, and reconstructs the final denoised image.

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
- Berkeley Segmentation Dataset (BSDS500)  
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
| Bilateral | 24.55 | 0.668 |
| CNN | 21.86 | 0.595 |
| **Proposed HQM** | **25.11** | **0.691** |

The proposed HQM achieves the **best denoising performance** among the evaluated methods.
