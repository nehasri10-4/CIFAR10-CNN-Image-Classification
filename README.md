# 🧠 CNN-Based Image Classification Using CIFAR-10

## 📌 Project Overview

This project implements a **Convolutional Neural Network (CNN)** using TensorFlow and Keras to classify images from the CIFAR-10 dataset into 10 different categories.

The model learns visual features such as edges, shapes, textures, and patterns to identify objects in images.

## 🎯 Objectives

- Understand the working of Convolutional Neural Networks.
- Load and preprocess the CIFAR-10 dataset.
- Build a CNN model using TensorFlow and Keras.
- Train the model to recognize different objects.
- Evaluate model performance using test data.
- Visualize training accuracy and loss.

## 📂 Dataset Information

The CIFAR-10 dataset contains **60,000 color images** divided into 10 classes.

- Training images: 50,000
- Testing images: 10,000
- Image dimensions: 32 × 32 pixels
- Color channels: RGB
- Number of classes: 10

### Classes

1. ✈️ Airplane
2. 🚗 Automobile
3. 🐦 Bird
4. 🐱 Cat
5. 🦌 Deer
6. 🐶 Dog
7. 🐸 Frog
8. 🐴 Horse
9. 🚢 Ship
10. 🚚 Truck

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## 🏗️ CNN Model Architecture

The CNN model consists of the following layers:

1. **Convolutional Layer:** Extracts important image features.
2. **ReLU Activation:** Introduces non-linearity.
3. **Max Pooling Layer:** Reduces spatial dimensions.
4. **Flatten Layer:** Converts feature maps into a one-dimensional vector.
5. **Dense Layer:** Learns patterns for classification.
6. **Output Layer:** Predicts one of the 10 CIFAR-10 classes.

### Model Workflow

Input Image → Convolution → ReLU → Max Pooling → Flatten → Dense Layer → Classification

## ⚙️ Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd CNN-CIFAR10
```

Install the required libraries:

```bash
pip install tensorflow numpy matplotlib jupyter
```

## 🚀 How to Run

1. Open the project folder.
2. Launch Jupyter Notebook.
3. Open the CNN CIFAR-10 notebook.
4. Run all cells sequentially.
5. Observe the training results and predictions.

```bash
jupyter notebook
```

## 📊 Model Evaluation

The model is evaluated using:

- Training Accuracy
- Testing Accuracy
- Training Loss
- Testing Loss
- Accuracy and Loss Visualization

## 📈 Results

The trained CNN model learns to classify images into the 10 CIFAR-10 categories.

**Model Accuracy:** Add your actual test accuracy here.

**Model Loss:** Add your actual test loss here.

## 💡 Key Learnings

- Understanding CNN architecture.
- Image preprocessing and normalization.
- Feature extraction using convolutional layers.
- Model training and evaluation.
- Image classification using deep learning.

## 🔮 Future Improvements

- Improve accuracy using data augmentation.
- Experiment with deeper CNN architectures.
- Apply dropout and batch normalization.
- Build a web application for real-time image classification.

## 👩‍💻 Author

Nehasri

GitHub: https://github.com/nehasri10-4
---

⭐ If you find this project useful, consider giving it a star!
