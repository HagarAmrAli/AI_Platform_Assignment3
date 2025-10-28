# Fashion MNIST Classification using TensorFlow Keras

This project implements a **Neural Network** using **TensorFlow and Keras** to classify images from the **Fashion MNIST** dataset.  
It demonstrates the key steps in building, training, evaluating, and visualizing a deep learning model for image classification.

---

## Project Information
**Course:** AI Platform — Assignment 3  
**Student Name:** Youssef Hesham Jadallah  
**Student ID:** 2305205  

---

## Overview
The **Fashion MNIST dataset** is a collection of 70,000 grayscale images of clothing items, each sized 28×28 pixels and categorized into 10 classes (e.g., T-shirt, trousers, shoes, etc.).  
The model aims to automatically recognize the type of clothing based on the image.

---

## Features
- Data loading and preprocessing (normalization)
- Model building using TensorFlow Keras `Sequential` API
- Training with `Adam` optimizer and `SparseCategoricalCrossentropy` loss
- Model evaluation on test data
- Visualization of accuracy and loss over epochs
- Sample predictions visualization

---

## Model Architecture
- **Flatten Layer:** Converts 28×28 images into a 1D vector (784 units)  
- **Dense Layer (128 units):** ReLU activation  
- **Dropout Layer (0.3):** Reduces overfitting  
- **Dense Output Layer (10 units):** Softmax activation for multi-class classification  

---

## Technologies Used
- Python 3
- TensorFlow / Keras
- NumPy
- Matplotlib

---

## Results
After training for 10 epochs, the model achieves high accuracy on both training and test datasets, demonstrating strong performance in classifying unseen fashion items.

---

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/fashion-mnist-classification-tensorflow.git
   cd fashion-mnist-classification-tensorflow
Install dependencies:

bash
pip install tensorflow matplotlib numpy
Run the notebook:

bash
Copy code
jupyter notebook Fashion_MNIST_Classification.ipynb
