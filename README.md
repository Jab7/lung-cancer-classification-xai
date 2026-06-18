# Explainable Multi-Class Lung Cancer Histopathological Image Classification Using Lightweight CNN Architectures and Ensemble Learning

## Overview

This project presents an Explainable Artificial Intelligence (XAI) framework for multi-class lung cancer classification using histopathological images. The framework combines image enhancement, transfer learning, ensemble learning, and multiple explainability techniques to achieve highly accurate and interpretable predictions.

The study evaluates four lightweight CNN architectures—EfficientNetB0, ResNet50V2, MobileNetV2, and NASNetMobile—and integrates Grad-CAM, Grad-CAM++, LIME, Integrated Gradients, Occlusion Sensitivity, and t-SNE analysis to improve transparency and trustworthiness in medical AI systems.

---

## Dataset

### Lung Cancer Histopathological Images Dataset (LC25000)

The dataset contains **15,000 RGB histopathological image patches** equally distributed among:

* Adenocarcinoma (5,000)
* Squamous Cell Carcinoma (5,000)
* Benign Lung Tissue (5,000)

All images were resized to **224 × 224 pixels** before training.

### Citation

Borkowski AA, Bui MM, Thomas LB, Wilson CP, DeLand LA, Mastorides SM.

*Lung and Colon Cancer Histopathological Image Dataset (LC25000).*

arXiv:1912.12142v1, 2019.

---

## Objectives

* Develop a multi-class lung cancer classification framework.
* Compare lightweight CNN architectures using transfer learning.
* Improve image quality through preprocessing techniques.
* Enhance prediction robustness using ensemble learning.
* Increase model transparency through Explainable AI.
* Analyze learned feature representations using t-SNE.

---

## Methodology

### Image Preprocessing

* Gamma Correction
* Wiener Filtering
* Image Normalization
* Data Augmentation

  * Rotation
  * Horizontal Flip
  * Vertical Flip
  * Zoom
  * Translation

### Deep Learning Models

* EfficientNetB0
* ResNet50V2
* MobileNetV2
* NASNetMobile

### Training Configuration

* Transfer Learning with ImageNet Weights
* Adam Optimizer
* Learning Rate: 1e-4
* Batch Size: 32
* Epochs: 20
* Dropout: 0.4
* Early Stopping
* ReduceLROnPlateau Scheduler

### Ensemble Learning

A weighted ensemble strategy combines predictions from:

* EfficientNetB0 (40%)
* ResNet50V2 (30%)
* MobileNetV2 (20%)
* NASNetMobile (10%)

to improve classification robustness and prediction stability.

---

## Explainable AI (XAI)

The framework integrates multiple explainability techniques:

### Grad-CAM

Visualizes discriminative tissue regions influencing predictions.

### Grad-CAM++

Provides finer localization of pathological structures.

### LIME

Generates local explanations for individual predictions.

### Integrated Gradients

Measures pixel-level contribution toward predictions.

### Occlusion Sensitivity

Evaluates prediction changes by masking image regions.

### t-SNE Feature Visualization

Visualizes learned feature embeddings and class separability.

---

## Results

| Model             | Accuracy (%) | AUC        |
| ----------------- | ------------ | ---------- |
| EfficientNetB0    | **98.89**    | **0.9991** |
| Weighted Ensemble | 98.80        | 0.9987     |
| ResNet50V2        | 93.47        | 0.9899     |
| MobileNetV2       | 86.44        | 0.9754     |
| NASNetMobile      | 79.07        | 0.9315     |

### Key Findings

* EfficientNetB0 achieved the highest performance with **98.89% Accuracy** and **0.9991 AUC**.
* Weighted Ensemble improved prediction robustness while maintaining competitive accuracy.
* EfficientNetB0 produced the most compact and well-separated t-SNE clusters.
* XAI methods confirmed that model decisions were based on clinically relevant tissue structures.

---

## Repository Structure

```text
lung-cancer-classification-xai/
│
├── notebooks/
├── models/
├── preprocessing/
├── training/
├── evaluation/
├── results/
│   ├── confusion_matrix/
│   ├── roc_curves/
│   ├── gradcam/
│   ├── gradcam_plus_plus/
│   ├── lime/
│   ├── integrated_gradients/
│   ├── occlusion_sensitivity/
│   └── tsne/
├── requirements.txt
└── README.md
```

## Tech Stack

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn
* SHAP
* LIME
* Captum
* TensorFlow Explain

---

## Key Contributions

* Multi-class lung cancer classification using histopathological images.
* Comparative evaluation of four lightweight CNN architectures.
* Image enhancement using Gamma Correction and Wiener Filtering.
* Weighted Ensemble Learning for robust prediction.
* Integration of five Explainable AI techniques.
* t-SNE-based feature representation analysis.
* Achieved **98.89% Accuracy** and **0.9991 AUC** using EfficientNetB0.

---

## Future Work

* Vision Transformer (ViT)-based classification.
* Whole Slide Image (WSI) analysis.
* Multi-modal pathology systems.
* Clinical deployment for AI-assisted pathology diagnosis.
