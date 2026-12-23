# Reproducibility Guide

## 1. Environment
The project was developed using Python and PyTorch.
Software dependency versions are documented in requirements.txt
and config/software_environment.csv.

## 2. Dataset
Dataset: BUS-BRA Breast Ultrasound Dataset.

The dataset is loaded through the Hugging Face dataset workflow.
Follow the original dataset source and its license/access instructions.

Do not upload the full dataset to GitHub without checking
the dataset license and redistribution permissions.

## 3. Data Splitting
The dataset was divided into:
- Training: 1311 samples
- Validation: 273 samples
- Testing: 291 samples

Patient-wise splitting was used to reduce data leakage.

## 4. Image Preprocessing
- Resize images to 224 x 224
- Convert grayscale images to 3 channels
- Convert images to tensors
- Apply ImageNet normalization

## 5. Random Seed
Random seed: 42

## 6. Models
Binary classification:
- Baseline CNN
- ResNet18
- ResNet50
- EfficientNet-B0

Multiclass classification:
- BI-RADS classes 2, 3, 4, and 5
- Baseline CNN

## 7. Evaluation
Reported evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1-score
- Macro F1
- Confusion Matrix

## 8. Important Limitations
Exact reproduction may depend on:
- Hardware and GPU availability
- Python and library versions
- Dataset version and access
- Training duration and random operations

Model checkpoints and prediction results must be backed up
separately before a Colab runtime reset.