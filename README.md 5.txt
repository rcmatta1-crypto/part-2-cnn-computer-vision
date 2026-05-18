# CNN Computer Vision Project

## Objective

The objective of this project is to build a Convolutional Neural Network (CNN) model to classify manufacturing defect images into different categories.

The CNN model learns visual patterns from images using convolution, pooling, activation functions, and dense layers.

---

## Dataset Description

The dataset used in this project is a synthetic manufacturing defect image dataset.

The dataset contains four image classes:
- normal
- scratch
- dent
- stain

The objective is to classify product surface images into the correct defect category.

---

## Tasks Performed

The following tasks were performed in this project:

- Problem identification
- Dataset exploration
- Image preprocessing
- CNN model creation
- Model training and evaluation
- Confusion matrix analysis
- Sample prediction visualization
- CNN concept explanation

---

## Image Preprocessing

The images were resized to a fixed size of:
- 128 × 128 pixels

Pixel values were normalized using:
- rescale = 1./255

Data augmentation techniques were applied:
- rotation
- zoom
- horizontal flipping

The dataset was divided into:
- training dataset
- validation/testing dataset

---

## CNN Architecture

The CNN model consists of:
- Convolution layers
- ReLU activation functions
- Max pooling layers
- Flatten layer
- Dense layers
- Softmax output layer

The output layer contains 4 neurons because the dataset contains four image classes.

---

## Model Evaluation

The CNN model was evaluated using:
- training accuracy
- validation accuracy
- testing performance
- confusion matrix
- sample predictions

The model successfully learned visual defect patterns from manufacturing images.

---

# CNN Concept Explanation

## What is Convolution?

Convolution is a process where the CNN scans small regions of an image using filters to detect important visual features such as:
- edges
- scratches
- dents
- textures
- patterns

The convolution layer helps the CNN learn meaningful image characteristics automatically.

---

## Why is Pooling Used?

Pooling is used to reduce image dimensions while keeping the most important visual information.

Benefits of pooling:
- reduces computational complexity
- speeds up training
- helps prevent overfitting
- keeps important image features

Max pooling is commonly used in CNN models.

---

## Why is ReLU Commonly Used in CNNs?

ReLU (Rectified Linear Unit) is commonly used because:
- it introduces non-linearity,
- helps the model learn complex image patterns,
- and improves training efficiency.

ReLU converts negative values to zero and keeps positive values unchanged.

It also helps reduce the vanishing gradient problem during deep learning.

---

## Why are CNNs Better than Regular Feed-Forward Networks for Image Data?

CNNs are better for image data because they:
- automatically detect important visual features,
- preserve spatial relationships in images,
- require fewer parameters,
- and handle image patterns more efficiently.

Regular feed-forward neural networks flatten images directly and lose important spatial information.

CNNs are specifically designed for image recognition and computer vision tasks.

---

## Conclusion

This project demonstrated how Convolutional Neural Networks can be used for manufacturing defect classification.

The CNN model successfully learned visual patterns from product surface images and classified defects into different categories.

This type of AI-based visual inspection system can help improve manufacturing quality control and automation.