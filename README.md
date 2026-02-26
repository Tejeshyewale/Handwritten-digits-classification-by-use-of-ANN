# ✍️ Handwritten Digit Classification using Deep Learning

## 📌 Project Overview

This project builds a Deep Learning model that can recognize handwritten digits (0–9) from images. The model learns patterns from pixel values and predicts the correct digit automatically.

The system simulates how humans read numbers — by identifying shapes, edges, and curves — using a Neural Network trained on image data.

---

## 🎯 Objectives

* Understand image classification using Deep Learning
* Train a neural network to recognize digits
* Learn preprocessing of image datasets
* Evaluate model accuracy and performance

---

## 🧠 Concepts Used

* Neural Networks
* Perceptron & Multi‑Layer Perceptron (MLP)
* Activation Functions (ReLU, Softmax)
* Loss Function (Categorical Crossentropy)
* Backpropagation
* Model Evaluation (Accuracy, Loss)

---

## 🗂️ Dataset

We use the **MNIST Dataset**:

* 70,000 grayscale images
* Image size: 28 × 28 pixels
* Digits from 0 to 9

---

## ⚙️ Project Workflow

1. Import Libraries
2. Load Dataset
3. Normalize Pixel Values
4. Build Neural Network Model
5. Train Model
6. Evaluate Accuracy
7. Predict New Digits

---

## 🧪 Model Architecture

* Input Layer → 784 neurons (28×28 image flattened)
* Hidden Layer → Dense + ReLU
* Output Layer → 10 neurons + Softmax

---

## 📊 Output

The model predicts the digit present in an image with high accuracy after training.

Example:

```
Input Image → Model → Output = Digit 5
```

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* Jupyter Notebook

---

## 🚀 How to Run

```bash
pip install tensorflow numpy matplotlib
jupyter notebook handwritten_digit_classification.ipynb
```

---

## 📈 Learning Outcome

By completing this project, you will understand how computers learn visual patterns and perform image recognition — the foundation of Computer Vision and AI applications like face recognition, OCR, and self‑driving cars.

---

## 👨‍💻 Author

Tejesh Yewale

Student Deep Learning Practice Project
