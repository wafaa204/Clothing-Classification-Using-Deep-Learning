# CNN Fashion Image Classification Project

## 📖 Project Overview
This project implements a **Convolutional Neural Network (CNN)** using **TensorFlow/Keras** to classify fashion images into multiple clothing categories.  
The system allows users to upload an image through a web interface and receive a predicted clothing class along with the confidence score.

The project covers the full pipeline of a deep learning application, including:
- Dataset loading and preprocessing
- CNN model design and training
- Model evaluation and visualization
- Deployment using FastAPI

## Model Description
A CNN model was built from scratch with the following structure:
- Convolutional and MaxPooling layers for feature extraction
- Fully connected layers for classification
- Dropout for regularization
- Softmax output layer for multi-class prediction

The model was trained using **categorical cross-entropy loss** and the **Adam optimizer**.

## 📂 Dataset
- Dataset source: Kaggle (Clothes Dataset)
- Images are organized into training and testing folders
- Image size: **128 × 128**
- Color mode: **RGB**
- Data augmentation techniques applied:
  - Rotation
  - Zoom
  - Horizontal flipping

## 🏷️ Classes
The model predicts the following clothing categories:
- Pants  
- Shirt  
- Shoes  
- Shorts  
- Sneakers  
- T-shirt  

## ⚙️ Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn
- FastAPI
- Ngrok

## 🚀 Features
- Train a CNN model for multi-class image classification
- Evaluate model performance on a test dataset
- Visualize training and validation accuracy/loss
- Display confusion matrix for performance analysis
- Upload an image and get real-time predictions via a web interface


## 🌐 Web Application
A **FastAPI** web application was developed that allows users to:
1. Upload a color image (RGB)
2. Automatically preprocess the image
3. Predict the clothing category
4. Display prediction confidence

Ngrok is used to expose the local server publicly.

## ▶️ How to Run
1. Clone the repository
2. Install the required libraries
3. Run the training notebook to train and save the model
4. Start the FastAPI server
5. Open the provided Ngrok link and upload an image for prediction

## 📊 Evaluation
- Accuracy and loss are plotted across epochs
- Model performance is evaluated on unseen test data
- Confusion matrix is used to analyze classification results


## 👩‍💻 Author
This project was developed as part of a **Deep Learning course/project** for educational purposes.
