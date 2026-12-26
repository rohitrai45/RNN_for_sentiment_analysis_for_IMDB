# RNN for Sentiment Analysis on IMDB Movie Reviews

## 1. Project Overview

This project implements a Recurrent Neural Network (RNN) using PyTorch to perform sentiment analysis on IMDB movie reviews.

The model classifies movie reviews into two categories:
- Positive
- Negative

## 2. Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Google Colab

## 3. Dataset

IMDB Movie Reviews Dataset.

The dataset contains movie reviews and their corresponding sentiment labels.

Expected columns:
- review
- sentiment

## 4. Data Preprocessing

The following preprocessing techniques are applied:

1. Convert text into lowercase.
2. Remove URLs.
3. Remove punctuation.
4. Remove HTML tags.
5. Remove stopwords.
6. Apply stemming.

## 5. Feature Extraction

TF-IDF Vectorization is used to convert text reviews into numerical features.

Maximum features: 5000.

## 6. Model Architecture

The project uses a PyTorch Recurrent Neural Network.

Model components:
- Input layer
- RNN layer (128 hidden units)
- Fully Connected layer
- Sigmoid activation for binary classification

## 7. Model Training

- Epochs: 10
- Batch size: 64
- Optimizer: Adam
- Loss function: Binary Cross Entropy
- Train-test split: 80:20

## 8. Evaluation

The model is evaluated using test accuracy.

Test Accuracy: 85.71140465866694.

## 9. How to Run

1. Download or obtain the IMDB Dataset CSV file.
2. Open the notebook in Google Colab.
3. Upload the dataset when prompted.
4. Run all notebook cells.
5. View the model's sentiment classification accuracy.

## 10. Author

Rohit Rai

## 11. Project Purpose

This project was developed for learning Natural Language Processing and Deep Learning concepts using PyTorch.
