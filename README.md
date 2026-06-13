# breast-cancer-image-classification-nn
# Breast Cancer Image Classification using Neural Networks

This project is an academic neural networks project focused on classifying breast cancer histopathology image patches into two classes: IDC Negative and IDC Positive.

## Project Overview

The goal of this project is to apply neural network models to a medical image classification problem. The notebook includes data preprocessing, exploratory data analysis, model building, model tuning, and performance comparison across multiple neural network configurations.

## Dataset

The project uses a breast cancer histopathology image dataset containing image patches labeled as:

* Class 0: IDC Negative
* Class 1: IDC Positive

The dataset is not included in this repository due to its large size. It should be downloaded separately from Kaggle or the original dataset source.

## Main Steps

1. Load and inspect the image dataset.
2. Remove duplicate images.
3. Remove non-standard image sizes.
4. Convert images to grayscale.
5. Analyze class distribution and image statistics.
6. Reorganize the dataset into class-based folders.
7. Train multiple neural network models.
8. Compare model behavior using training and validation curves.

## Models and Experiments

The notebook includes several experiments:

* A simple dense neural network baseline.
* A model trained with class weights to handle class imbalance.
* A deeper neural network architecture.
* A model with adjusted learning rate.
* Models with L1/L2 regularization.
* A custom early stopping callback based on training accuracy.

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Matplotlib
* Pillow
* Scikit-learn

## Notes

This project was developed as part of a Neural Networks course. It is intended as an educational and experimental project, not as a production-ready medical diagnosis system.

## Future Improvements

* Add CNN-based architectures for better image feature extraction.
* Add precision, recall, F1-score, ROC-AUC, and confusion matrix evaluation.
* Use patient-level train/validation split to reduce data leakage risk.
* Improve preprocessing pipeline to avoid modifying the original dataset.
* Add model saving and inference examples.
