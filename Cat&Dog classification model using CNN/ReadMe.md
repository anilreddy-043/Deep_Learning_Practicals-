# 🐱🐶 Cat & Dog Classification Using CNN

## 📌 Project Overview

This project implements a **Convolutional Neural Network (CNN)** using Deep Learning to classify images into two categories: **Cats and Dogs**.

The model learns visual patterns and features from images, such as shapes, textures, ears, eyes, and other characteristics, to distinguish between cats and dogs.

The primary objective is to develop an image classification model using TensorFlow and Keras.

## 🎯 Objectives

- Build an image classification model using CNN.
- Understand the fundamentals of Deep Learning.
- Perform image preprocessing and normalization.
- Train a CNN model using labeled image datasets.
- Evaluate model performance on test images.
- Predict whether an uploaded image contains a cat or a dog.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| TensorFlow | Deep Learning Framework |
| Keras | CNN Model Development |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| OpenCV / PIL | Image Processing |
| Jupyter Notebook | Model Development |

## 📂 Project Structure

```text
Cat-Dog-Classification-CNN/
│
├── dataset/
│   ├── train/
│   │   ├── cats/
│   │   └── dogs/
│   │
│   └── test/
│       ├── cats/
│       └── dogs/
│
├── notebooks/
│   └── cat_dog_classification.ipynb
│
├── models/
│   └── cat_dog_cnn_model.keras
│
├── images/
│   └── prediction_result.png
│
├── requirements.txt
│
└── README.md
```

## 🧠 CNN Architecture

The Convolutional Neural Network consists of the following layers:

1. **Input Layer** – Accepts input images.
2. **Convolutional Layer** – Extracts image features.
3. **ReLU Activation** – Introduces non-linearity.
4. **Max Pooling Layer** – Reduces feature-map dimensions.
5. **Flatten Layer** – Converts feature maps into a one-dimensional vector.
6. **Dense Layer** – Learns classification patterns.
7. **Output Layer** – Predicts Cat or Dog.

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the Cat and Dog image dataset.
3. Preprocess and resize images.
4. Normalize image pixel values.
5. Split the dataset into training and testing sets.
6. Build the CNN architecture.
7. Compile the model.
8. Train the CNN model.
9. Evaluate model performance.
10. Predict new images.

## 📊 Model Evaluation

The model can be evaluated using:

- Training Accuracy
- Testing Accuracy
- Training Loss
- Validation Loss
- Confusion Matrix
- Classification Report

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/anilreddy-043/Cat-Dog-Classification-CNN.git
```

### Step 2: Navigate to Project Folder

```bash
cd Cat-Dog-Classification-CNN
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells.

## 📦 Requirements

```text
tensorflow
numpy
matplotlib
pillow
opencv-python
jupyter
scikit-learn
```

## 💡 Applications

- Image Classification
- Computer Vision
- Automated Image Recognition
- Deep Learning Applications
- AI-Based Image Analysis

## 🔮 Future Enhancements

- Improve classification accuracy through hyperparameter tuning.
- Implement data augmentation.
- Experiment with different CNN architectures.
- Apply Transfer Learning using VGG16, ResNet50, or MobileNetV2.
- Develop a web application using Streamlit.
- Deploy the trained model for real-time image prediction.

## 👨‍💻 Author

**SEELAM ANIL REDDY**

Aspiring Data Scientist | Machine Learning | Deep Learning | Python

🔗 GitHub: https://github.com/anilreddy-043

🔗 LinkedIn: https://www.linkedin.com/in/anil-reddy-seelam/

---

⭐ If you find this project useful, please consider giving this repository a star!

#Python #DeepLearning #CNN #TensorFlow #Keras #ComputerVision #ImageClassification #MachineLearning #ArtificialIntelligence