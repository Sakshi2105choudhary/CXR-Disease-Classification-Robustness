# Domain-Robust Disease-Preserving Enhancement for Chest X-ray Diagnosis

## Project Overview

This project investigates how variations in chest X-ray image quality affect deep-learning-based tuberculosis (TB) classification. It also explores whether image enhancement techniques can improve image quality while preserving disease-related information.

The main objective is to study model robustness under different image-quality conditions and examine the effect of CLAHE-based enhancement on classification performance.

## Dataset

- **Dataset:** TBX11K
- **Task:** Binary classification (TB vs. non-TB)
- **Training images:** 6,600
- **Validation images:** 1,800
- **Input image size:** 224 × 224 pixels

TB-positive images are assigned label 1, while healthy and non-TB images are grouped under label 0.

The dataset is not included in this repository.

## Models Used

Three pretrained deep-learning architectures were implemented and evaluated:

- DenseNet-121
- EfficientNet-B0
- ConvNeXt-Tiny

The models were adapted for binary classification and evaluated using the validation dataset.

## Methodology

The project consists of the following stages:

1. **Data preprocessing:** Loading chest X-ray images, assigning binary labels, resizing and normalizing images.
2. **Baseline classification:** Training and evaluating the three deep-learning models.
3. **Image degradation:** Investigating the effects of Gaussian noise, Poisson noise, Gaussian blur, motion blur, downsampling, exposure changes, JPEG compression and contrast variations.
4. **Image enhancement:** Applying Contrast Limited Adaptive Histogram Equalization (CLAHE) and comparing different image conditions.
5. **Image-quality evaluation:** Measuring image changes using PSNR, SSIM and LPIPS.
6. **Explainability and localization:** Using Grad-CAM heatmaps and comparing highlighted regions with ground-truth bounding boxes using Intersection over Union (IoU).
7. **Fine-tuning:** Further training the models and comparing their validation performance.
8. **Extended robustness evaluation:** Comparing all three models under ten image conditions, including the original condition and nine degradation conditions.
9. **Independent test-image analysis:** Evaluating model predictions and prediction agreement on 3,302 images from the TBX11K unknown test set.

## Evaluation Metrics

**Classification metrics:**
- Accuracy
- Precision
- Sensitivity (Recall)
- Specificity
- F1-score
- AUROC
- AUPRC

**Image-quality metrics:**
- Peak Signal-to-Noise Ratio (PSNR)
- Structural Similarity Index Measure (SSIM)
- Learned Perceptual Image Patch Similarity (LPIPS)

**Localization metric:**
- Intersection over Union (IoU)

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- PIL (Pillow)
- Jupyter Notebook / Google Colab

## Repository Contents

- `CXR_Project_Final_final.ipynb` – Main Jupyter Notebook containing the implementation, experiments, evaluations and visualizations.

## Key Observations

- Different deep-learning models respond differently to image-quality variations.
- CLAHE-based enhancement does not consistently improve classification performance across all models.
- High classification performance does not necessarily indicate accurate localization of disease-related regions.
- Evaluating models under different image-quality conditions provides additional insight into their robustness.

## Limitations and Future Work

The current experiments investigate simulated image-quality variations using the TBX11K dataset. Cross-hospital evaluation has not yet been performed.

Future work could extend the evaluation to images from multiple hospitals and further investigate whether enhancement techniques improve generalization while preserving clinically relevant information.

## Note on Reproducibility

The dataset and trained model checkpoints are not included in this repository. To reproduce the experiments, obtain the TBX11K dataset from its original source, configure the dataset and checkpoint paths in the notebook, and install the required Python libraries.

