# Task 02: Breast Ultrasound Image Classification

## Overview
This project focuses on breast ultrasound image classification
using the BUS-BRA dataset.

The work explores deep learning approaches for medical image
classification and compares multiple CNN architectures.

## Objectives
- Binary classification: Benign vs Malignant
- Multiclass classification: BI-RADS 2, 3, 4, and 5
- Compare CNN and transfer learning architectures
- Evaluate models using classification metrics
- Investigate misclassification patterns

## Dataset
Dataset: BUS-BRA Breast Ultrasound Dataset

The dataset is loaded through the Hugging Face dataset workflow.
Please refer to the original dataset source and its license
for access and redistribution conditions.

Raw dataset files are not included in this repository.

## Models

### Binary Classification
- Baseline CNN
- ResNet18
- ResNet50
- EfficientNet-B0

### BI-RADS Classification
- Baseline CNN
- Classes: BI-RADS 2, 3, 4, and 5

## Preprocessing
- Resize images to 224 x 224
- Convert grayscale images to 3 channels
- Convert images to tensors
- ImageNet normalization

## Data Splitting
Patient-wise split:

| Split | Samples |
|---|---:|
| Train | 1311 |
| Validation | 273 |
| Test | 291 |

Patient-wise splitting is used to reduce potential data leakage.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Macro F1
- Confusion Matrix

## Project Structure

```text
Task02_Breast_Ultrasound_Classification/
├── notebooks/
├── config/
├── results/
├── models/
├── reports/
├── docs/
├── logs/
├── error_analysis/
├── demo/
├── presentation/
├── requirements.txt
└── .gitignore
```

## Reproducibility
Configuration, software environment information,
experiment metadata, and reproducibility instructions
are available in the config, logs, and docs folders.

Random seed: 42

See:
- config/project_config.json
- config/software_environment.csv
- docs/reproducibility_guide.md
- reports/reproducibility_checklist.csv

## Limitations
- Results depend on dataset version and training environment.
- GPU availability may affect training speed.
- BI-RADS classes may have imbalanced sample counts.
- This project is for academic research and is not intended
  for clinical diagnosis.

## Academic Project
DSIM Course Project - Task 02

Breast Ultrasound Image Classification
