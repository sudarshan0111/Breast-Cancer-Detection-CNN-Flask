# Breast Cancer Detection Using Deep Learning and Flask

## Project Overview

This project is a Deep Learning-based Breast Cancer Detection System that classifies breast histopathological images as **Benign** or **Malignant** using a Convolutional Neural Network (CNN). The model is deployed through a Flask web application that allows users to upload images and receive instant predictions with confidence scores.

---

## Features

* Image-based breast cancer detection
* CNN model built using TensorFlow and Keras
* Histopathological image classification
* Flask web application for real-time predictions
* Confidence score for each prediction
* User-friendly interface with image upload support
* Data augmentation for improved generalization

---

## Dataset

Dataset Used: **BreakHis (Breast Cancer Histopathological Images)**

Classes:

* Benign
* Malignant

Dataset Structure:

dataset/
├── benign/
└── malignant/

---

## Technologies Used

* Python
* TensorFlow
* Keras
* Flask
* NumPy
* Pillow
* HTML
* Bootstrap

---

## Model Architecture

The CNN model consists of:

* Conv2D Layer (32 filters)
* MaxPooling2D
* Conv2D Layer (64 filters)
* MaxPooling2D
* Conv2D Layer (128 filters)
* MaxPooling2D
* Flatten Layer
* Dense Layer (128 neurons)
* Dropout Layer
* Output Layer (Sigmoid Activation)

---

## Data Augmentation

The following augmentation techniques were applied:

* Rotation
* Zoom
* Horizontal Flip
* Width Shift
* Height Shift

This helps reduce overfitting and improves model robustness.

---

## Training Performance

* Training Images: 6328
* Validation Images: 1581
* Best Validation Accuracy: 86.65%

---

## Project Structure

BreastCancerCNN/

├── app.py

├── train_model.py

├── best_model.h5

├── dataset/

│   ├── benign/

│   └── malignant/

├── templates/

│   └── index.html

├── static/

│   ├── img.jpg

│   ├── okay_img.jpg

│   └── alert_imge.png

└── uploads/

---

## Installation

Clone the repository:

git clone https://github.com/yourusername/Breast-Cancer-Detection-CNN-Flask.git

Install dependencies:

pip install tensorflow flask pillow numpy

---

## Run Training

python train_model.py

---

## Run Application

python app.py

Open:

http://127.0.0.1:5000

---

## Workflow

Histopathology Image
↓
Image Preprocessing
↓
CNN Model
↓
Prediction
↓
Benign / Malignant
↓
Display Result in Flask

---

## Future Improvements

* Transfer Learning (MobileNetV2, EfficientNet)
* Grad-CAM Visualization
* Model Explainability
* Cloud Deployment
* Multi-class Cancer Classification

---

## Author

Sudarshan Yadav

Computer Science Engineering Student

Passionate about Machine Learning, Deep Learning, and Full Stack Development.
