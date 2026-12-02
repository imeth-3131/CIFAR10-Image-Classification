# CIFAR10-Image-Classification

Project Overview

This project investigates the effects of neural network architecture, regularisation, data augmentation, network width and network depth on image classification performance using the CIFAR-10 dataset and PyTorch.

Coursework Exercises

Exercise 01 – Multi-Layer Perceptron Classifier
Exercise 02 – Convolutional Neural Network Classifier
Exercise 03 – Regularisation and Generalisation
Exercise 04 – Effect of Model Width and Depth

Dataset

The CIFAR-10 dataset contains 60,000 RGB images across 10 classes.

Training: 45,000 images
Validation: 5,000 images
Testing: 10,000 images
The same training and validation indices are shared across all four exercises. The original test partition is kept separate from training and model selection.

Experimental Configuration

Random seed: 42
Batch size: 64
Training epochs: 30
Learning rate: 0.001
Optimiser: Adam
Loss function: CrossEntropyLoss
Framework: PyTorch
Development environment: Google Colab

Repository Structure

notebooks/ — Four Jupyter notebooks
results/ — Trained models, experimental results and performance graphs
shared/ — Shared training and validation dataset indices
report/ — Coursework report
requirements.txt — Required Python dependencies

Execution Instructions

Install the required dependencies using requirements.txt.
Open the relevant notebook in Google Colab or Jupyter Notebook.
Make the shared dataset indices and required experimental CSV files available at the paths specified in the notebook.
Execute the dataset preparation and model configuration sections.
Train the models or restore the corresponding saved checkpoints where supported.
Execute the evaluation and visualisation sections.

GPU acceleration is recommended for model training.

Group Contributions

Member 1 — MLP implementation and evaluation

Member 2 — CNN implementation and MLP comparison

Member 3 — Regularisation and generalisation experiments

Member 4 — Network width and depth experiments
