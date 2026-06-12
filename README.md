 Hand Gesture Recognition 

## Overview

This project implements a Hand Gesture Recognition System using Convolutional Neural Networks (CNN). The model is trained on the LeapGestRecog dataset and is capable of accurately classifying different hand gestures from image data. Such systems can be used in human-computer interaction, touchless interfaces, gaming, and gesture-based control applications.

## Objective

To develop a machine learning model that can recognize and classify different hand gestures from images, enabling intuitive and efficient interaction between humans and computers.

## Dataset

Dataset Used: LeapGestRecog

The dataset contains 10 different hand gesture classes:

* Palm
* L
* Fist
* Fist Moved
* Thumb
* Index
* OK
* Palm Moved
* C
* Down

The dataset includes thousands of grayscale hand images collected from multiple users.

## Technologies Used

* Python
* NumPy
* OpenCV
* TensorFlow
* Keras
* Scikit-learn
* Matplotlib
* Google Colab

## Methodology

### Data Preprocessing

* Loaded gesture images from the dataset.
* Converted images to grayscale.
* Resized images to 64 × 64 pixels.
* Normalized pixel values.
* Split the dataset into training and testing sets.

### Model Architecture

The CNN model consists of:

* Convolution Layer
* Max Pooling Layer
* Convolution Layer
* Max Pooling Layer
* Flatten Layer
* Dense Layer
* Output Layer (10 Gesture Classes)

### Training

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Evaluation Metric: Accuracy
* Epochs: 5

## Results

The model successfully learned gesture patterns and achieved high classification accuracy on the test dataset. The trained model can accurately predict hand gestures from unseen images.

## Applications

* Human-Computer Interaction
* Gesture-Based Control Systems
* Virtual Reality Interfaces
* Gaming Applications
* Smart Device Control
* Sign Language Assistance

## Learning Outcomes

* Understanding image preprocessing techniques.
* Building CNN models for image classification.
* Training and evaluating deep learning models.
* Applying computer vision concepts to real-world problems.

## Conclusion

The Hand Gesture Recognition System successfully classifies multiple hand gestures using a CNN-based approach. The project demonstrates the effectiveness of deep learning techniques for gesture recognition and human-computer interaction applications.

## Author

Smitha 

SkillCraft Technology Machine Learning Internship

Task 04 – Hand Gesture Recognition 
