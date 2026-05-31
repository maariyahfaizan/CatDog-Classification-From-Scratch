# Cat vs Dog Image Classification: Logistic Regression vs Deep Neural Networks

## Overview

This repository presents a comparative study of two machine learning approaches for binary image classification: **Logistic Regression** and a **Fully Connected Deep Neural Network (DNN)**. Both models were implemented from scratch using **NumPy** and trained on a binary subset of the CIFAR-10 dataset containing only cat and dog images.

The primary objective of this project is to understand how machine learning algorithms learn from data by implementing every major component manually, rather than relying on high-level machine learning frameworks and comparing their results. By building these models from the ground up, the project explores the mathematical foundations of supervised learning, optimization, and neural networks.

The repository contains two notebooks:

1. **Logistic Regression for Cat vs Dog Classification**
2. **Deep Neural Network for Cat vs Dog Classification**

The performance of both models is evaluated and compared to understand the strengths and limitations of linear and non-linear classifiers for image recognition tasks.

---

## Dataset

The models were trained using a subset of the **CIFAR-10 dataset**, a widely used benchmark dataset for image classification.

### Original CIFAR-10 Dataset

* 60,000 color images
* Image size: 32 × 32 pixels
* 10 object categories
* 50,000 training images
* 10,000 test images

### Binary Classification Subset

For this project, only the following classes were retained:

* **Cat → Label 1**
* **Dog → Label 0**

The dataset was transformed into a binary classification problem to simplify experimentation and focus on understanding model behavior.

### Preprocessing

The following preprocessing steps were performed:

* Selection of cat and dog images only
* Flattening of image matrices into feature vectors
* Normalization of pixel values
* Conversion of labels into binary format

---

# Project 1: Logistic Regression

## Objective

The first project implements a binary classifier using logistic regression. The purpose is to establish a baseline model and understand the mechanics of gradient-based learning.

Unlike framework-based implementations, every component was developed manually using NumPy.

## Implemented Components

### Parameter Initialization

Initialization of weight and bias parameters.

### Forward Propagation

Computation of predictions using the sigmoid activation function.

### Cost Function

Binary cross-entropy loss calculation.

### Backward Propagation

Manual computation of gradients with respect to model parameters.

### Gradient Descent

Iterative parameter updates to minimize loss.

### Prediction

Generation of binary class predictions for evaluation.

---

## Results

| Metric            | Value  |
| ----------------- | ------ |
| Training Accuracy | ~59.9% |
| Test Accuracy     | ~59.8% |

### Observations

* The cost function decreased steadily during training.
* Training and testing accuracy remained nearly identical.
* Minimal evidence of overfitting was observed.
* The model successfully learned useful information from the data.

### Limitations

Logistic regression is a linear classifier and can only learn linear decision boundaries. Image data contains complex patterns involving textures, shapes, edges, and spatial relationships that cannot be effectively captured by a purely linear model.

As a result, the classification performance remained limited despite successful optimization.

---

# Project 2: Deep Neural Network

## Objective

The second project extends the previous work by implementing a fully connected Deep Neural Network (DNN) from scratch using NumPy.

The goal is to investigate how introducing multiple hidden layers and non-linear activation functions affects classification performance.

---

## Network Architecture

The model consists of:

* Input Layer
* Multiple Hidden Layers
* ReLU Activation Functions
* Sigmoid Output Layer

The network learns hierarchical feature representations by combining multiple non-linear transformations.

---

## Implemented Components

### Parameter Initialization

Initialization of weights and biases for all layers.

### Forward Propagation

Computation of activations through each layer.

### Activation Functions

* ReLU for hidden layers
* Sigmoid for output layer

### Cost Function

Binary cross-entropy loss.

### Backpropagation

Manual gradient computation across all layers.

### Gradient Descent

Optimization of network parameters through iterative updates.

### Prediction

Generation of binary classification outputs.

---

## Results

| Metric            | Value |
| ----------------- | ----- |
| Training Accuracy | ~77%  |
| Test Accuracy     | ~66%  |

### Observations

* The DNN significantly outperformed logistic regression.
* The network learned more complex feature representations.
* Training accuracy improved substantially.
* Test accuracy improved by approximately 6 percentage points compared to logistic regression.

### Limitations

A noticeable gap exists between training and testing accuracy:

77% (train) vs 66% (test)

This suggests that the model is overfitting the training data and does not generalize perfectly to unseen examples.

Although the DNN performs better than logistic regression, fully connected neural networks are not specifically designed for image processing and therefore cannot fully exploit spatial information present in images.

---

# Comparative Analysis

| Model               | Training Accuracy | Test Accuracy |
| ------------------- | ----------------- | ------------- |
| Logistic Regression | ~59.9%            | ~59.8%        |
| Deep Neural Network | ~77%              | ~66%          |

### Key Findings

#### Logistic Regression

* Simpler architecture
* Faster training
* Lower computational cost
* Poor ability to model complex image features
* Strong baseline model

#### Deep Neural Network

* Learns non-linear decision boundaries
* Higher predictive performance
* Better feature extraction capability
* More prone to overfitting
* Increased computational complexity

The results clearly demonstrate the advantage of non-linear models when dealing with image classification tasks.

---

# Future Work

Several improvements could be explored in future iterations:

### Convolutional Neural Networks (CNNs)

Implement CNNs to exploit spatial features such as edges, textures, and shapes.

### Regularization Techniques

Reduce overfitting through:

* L2 regularization
* Dropout
* Early stopping

### Hyperparameter Optimization

Experiment with:

* Learning rates
* Network depth
* Hidden layer sizes
* Batch sizes

### Data Augmentation

Increase dataset diversity through image transformations.

### Advanced Optimizers

Compare gradient descent with:

* Momentum
* RMSProp
* Adam

---

# Technologies Used

* Python
* NumPy
* Matplotlib
* CIFAR-10 Dataset
* Jupyter Notebook

---

# Conclusion

This repository demonstrates the implementation of both logistic regression and deep neural networks entirely from scratch for a binary cat-versus-dog image classification task.

The logistic regression model provided a useful baseline and achieved approximately 60% accuracy, while the deep neural network improved performance to approximately 66% test accuracy by learning more complex non-linear patterns.

Although neither model achieves state-of-the-art results, the project successfully illustrates the progression from linear models to deep learning and provides valuable insight into the internal mechanics of machine learning algorithms. The comparison also motivates the use of more specialized architectures such as Convolutional Neural Networks for image classification problems.

