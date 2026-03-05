# AI-Powered Phishing Website Detection

## Overview
This project uses Machine Learning to detect phishing websites by analyzing URL patterns and textual features. The model is trained on a dataset containing phishing and legitimate URLs and uses TF-IDF vectorization for feature extraction.

The goal of this project is to identify malicious websites early and help prevent phishing attacks.

---

## Features
- Detects phishing and legitimate URLs
- Machine learning based classification
- TF-IDF feature extraction
- Pre-trained model for fast predictions
- Easy to run and test

---

## Technologies Used
- Python
- Scikit-learn
- Pandas
- NumPy
- Jupyter Notebook

---

## Project Structure

AI-Phishing-Website-Detection
│
├── Dataset/                     # Dataset used for training
├── phishlang_model.pkl          # Trained machine learning model
├── tfidf.pkl                    # TF-IDF vectorizer
├── phishing_detection.ipynb     # Model training and testing notebook
├── requirements.txt             # Project dependencies
└── README.md                    # Project documentation


Installation

Clone the repository:

git clone https://github.com/YOUR_USERNAME/AI-Phishing-Website-Detection.git


Go to the project directory:

cd phishing_detection_model


Install dependencies:

pip install -r requirements.txt




How the Model Works

URL data is collected and labeled as phishing or legitimate.

Text features are extracted using TF-IDF vectorization.

A machine learning model is trained on the processed data.

The trained model predicts whether a new URL is phishing or safe.