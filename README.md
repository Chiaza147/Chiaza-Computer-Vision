# Stroke Detection from Brain CT Scans

## Overview
This project explores the use of deep learning and computer vision techniques to detect haemorrhagic stroke from brain CT scan images. It compares different convolutional neural network architectures to investigate their performance in classifying CT images.

## Dataset
- **Total images:** 2,501 CT scan slices
- **Patients:** 82
- **Classes:** Stroke absent and stroke present
- **Class distribution:** 87.3% absent and 12.7% present

The dataset was split into training, validation and testing sets.

## Methods
The project includes:
- Image preprocessing and augmentation
- Contrast Limited Adaptive Histogram Equalization (CLAHE)
- Class weighting to address class imbalance
- Training and evaluation of three deep learning models
- Grad-CAM visualisation to help interpret model predictions

## Models
Three models were investigated:

1. **Baseline CNN**
2. **ResNet50**
3. **DenseNet121 with CLAHE**

## Results

| Model | Accuracy | ROC-AUC | Positive-class recall | Positive-class F1 |
|---|---:|---:|---:|---:|
| Baseline CNN | 77.82% | 0.7711 | 0.00 | 0.00 |
| ResNet50 | 77.82% | 0.8134 | 0.41 | 0.45 |
| DenseNet121 + CLAHE | 78.55% | 0.8301 | 0.48 | 0.50 |

DenseNet121 with CLAHE achieved the strongest overall results, including the highest accuracy, ROC-AUC, positive-class recall and F1-score among the three models.

## Technologies Used
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib and Seaborn
- Scikit-learn
- Pillow
- KaggleHub
- Google Colab

## Future Improvements
- Explore additional deep learning architectures.
- Investigate methods for improving minority-class detection.
- Evaluate model performance on larger and more diverse datasets.
- Further investigate model interpretability.

## Dataset Reference
The CT image dataset was obtained from Kaggle: [Computed Tomography (CT) Images](https://www.kaggle.com/datasets).

## Author
**Chiaza**

