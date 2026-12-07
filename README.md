# 🧠 PyTorch MNIST MLP Classifier

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Dataset-MNIST-green" />
  <img src="https://img.shields.io/badge/Task-Digit%20Classification-purple" />
</p>

<p align="center">
  <b>A Deep Learning project that recognizes handwritten digits (0–9) using a Multilayer Perceptron built with PyTorch.</b>
</p>

---

## 📌 Project Overview

The **PyTorch MNIST MLP Classifier** is a handwritten digit recognition project that uses an Artificial Neural Network called a **Multilayer Perceptron (MLP)**.

The model learns patterns from grayscale images in the MNIST dataset and predicts which digit (0–9) each image represents.

This project demonstrates the fundamentals of deep learning, neural network architecture, model training, and evaluation using PyTorch.

## 🎯 Objectives

- Understand the fundamentals of PyTorch.
- Load and preprocess the MNIST dataset.
- Design a Multilayer Perceptron neural network.
- Train the model using backpropagation.
- Evaluate classification performance.
- Predict handwritten digits from input images.

## 📂 Dataset – MNIST

The MNIST dataset contains handwritten digit images.

| Feature | Description |
|---|---|
| Image size | 28 × 28 pixels |
| Image type | Grayscale |
| Input features | 784 after flattening |
| Output classes | 10 (digits 0–9) |
| Training images | 60,000 |
| Testing images | 10,000 |

## 🏗️ Model Architecture

The MLP processes each image through a sequence of neural network layers.

```text
       Input Image
        28 × 28
           |
           v
     Flatten Layer
      784 Features
           |
           v
      Hidden Layer
           |
           v
       ReLU Layer
           |
           v
      Hidden Layer
           |
           v
       ReLU Layer
           |
           v
      Output Layer
       10 Classes
           |
           v
    Predicted Digit
        (0–9)
```

*Note: Refer to the notebook for the exact hidden-layer dimensions and implementation.*

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| PyTorch | Neural network development |
| Torchvision | MNIST dataset loading |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |

## 🔬 Methodology

1. Import the required Python libraries.
2. Download and load the MNIST dataset.
3. Normalize the image pixel values.
4. Flatten images into 784 input features.
5. Build the MLP neural network.
6. Configure the loss function and optimizer.
7. Train the neural network.
8. Evaluate the model on test data.
9. Predict handwritten digits.

## 📊 Model Training

The model uses:

- **Loss Function:** Cross-Entropy Loss
- **Optimizer:** Adam
- **Activation Function:** ReLU
- **Learning Process:** Forward propagation and backpropagation

The training process helps the neural network learn patterns and improve its digit classification performance.

## 🖥️ Project Structure

```text
pytorch-mnist-mlp-classifier/
│
├── 01_pytorch_mnist_mlp_classifier.ipynb
├── mnist_mlp_weights.pth
├── requirements.txt
└── README.md
```

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Aswini-ox/pytorch-mnist-mlp-classifier.git
```

### 2. Navigate to the project directory

```bash
cd pytorch-mnist-mlp-classifier
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
pip install notebook
jupyter notebook
```

Open `01_pytorch_mnist_mlp_classifier.ipynb` and run the notebook cells in order.

## 📈 Expected Output

The trained model should:

- Display sample MNIST handwritten digit images.
- Show training progress and loss values.
- Evaluate classification accuracy on test data.
- Predict digits from input images.

**Example prediction:**

```text
Input Image       : Handwritten digit
Actual Digit      : 7
Predicted Digit   : 7
Prediction Status : Correct
```

*Illustrative example only; actual predictions depend on model execution.*

## 📚 Learning Outcomes

Through this project, I learned:

- Basics of Artificial Neural Networks.
- Multilayer Perceptron architecture.
- PyTorch model development.
- MNIST dataset preprocessing.
- Model training and evaluation.
- Handwritten digit classification.

## 🎓 Internship Information

**Program:** AI/ML Internship  
**Organization:** The Entrepreneurship Network (TEN)  
**Task:** Day 8 – Task 1  
**Level:** Level 8 – Intermediate  
**Project:** PyTorch Multilayer Perceptron for MNIST Digit Classification

## 🔗 References

- [GitHub Reference Project](https://github.com/mtarek137/pytorch-mnist-mlp-classifier)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [MNIST Dataset](http://yann.lecun.com/exdb/mnist/)

---

<p align="center">
  <b>✨ Learning Deep Learning, One Digit at a Time! ✨</b>
</p>

