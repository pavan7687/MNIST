# Handwritten Digit Classification using Deep Learning (MNIST)

## Overview
This project implements a handwritten digit recognition system using a neural network trained on the MNIST dataset.  
The model classifies grayscale images of handwritten digits (0–9) and evaluates performance using accuracy and loss metrics.

---

## Dataset
- **Dataset:** MNIST
- **Training Samples:** 60,000
- **Test Samples:** 10,000
- **Image Size:** 28 × 28 (grayscale)
- **Classes:** Digits from 0 to 9

---

## Tech Stack
- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## Approach
1. Load the MNIST dataset using Keras
2. Normalize pixel values to the range [0, 1]
3. Build a neural network with:
   - Flatten layer
   - Fully connected hidden layer with ReLU activation
   - Output layer with Softmax activation
4. Train the model using Adam optimizer
5. Evaluate the model on test data
6. Visualize training and validation loss

---

## Model Architecture
- Input Layer: 28 × 28 images
- Hidden Layer: Dense (128 units, ReLU)
- Output Layer: Dense (10 units, Softmax)

---

## Results
- Achieved high accuracy on unseen test data
- Training and validation loss curves indicate good convergence
- Model generalizes well with minimal overfitting

---

## Visualization
- Sample digit visualization
- Training vs validation loss plot

---

## How to Run
1. Install required libraries:
   ```bash
   pip install tensorflow matplotlib scikit-learn
