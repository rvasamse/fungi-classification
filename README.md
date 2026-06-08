# Computer Vision and Transfer Learning for Multi-Class Fungi Classification

## Overview

This project investigates transfer learning for multi-class fungi image classification using state-of-the-art convolutional neural networks. The goal was to compare multiple pretrained architectures and identify the best-performing model on an imbalanced fungi dataset.

---

## Dataset

- Approximately 9,000 fungi images
- 5 fungal species/classes
- Train / Validation / Test Split:
  - 75% Training
  - 15% Validation
  - 10% Testing
- Images were resized to a common resolution before training
- Data augmentation was applied to improve generalization

---

## Models Evaluated

- ResNet50
- ResNet101
- EfficientNetB0
- VGG16
- DenseNet201

All models were initialized with ImageNet pretrained weights and fine-tuned using transfer learning.

---

## Techniques Used

- Transfer Learning
- Computer Vision
- Data Augmentation
- Batch Normalization
- Dropout Regularization
- Early Stopping
- Adam Optimizer

---

## Technology Stack

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib

---

## Evaluation Metrics

Models were evaluated using:

- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix

---

## Results

Best Performing Model:

**ResNet101**

Performance:

- Test F1 Score: 81.45%

The project also included architecture comparison, class-level analysis, and confusion matrix evaluation to identify failure modes.

---

## Repository Structure

```text
notebook/
├── Vasamsetti_RamyaSriSushma_Final_Project.ipynb

README.md
