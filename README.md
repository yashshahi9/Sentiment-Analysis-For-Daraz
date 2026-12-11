# Sentiment Analysis of Daraz Reviews

## Project Overview

This project focuses on developing a sentiment analysis system to analyze customer reviews from Daraz Nepal. The primary objective is to classify customer feedback into three sentiment categories: **Positive, Negative, and Neutral**, using Natural Language Processing (NLP), Machine Learning, and Deep Learning techniques.

Two different approaches were implemented and evaluated:

- **Logistic Regression:** A traditional machine learning model using TF-IDF (Term Frequency-Inverse Document Frequency) feature extraction with unigram and bigram features.
- **Bidirectional LSTM (BiLSTM):** A deep learning model designed to capture contextual and sequential information from customer reviews.

## Models and Performance

| Model | Test Accuracy | Macro F1-score |
|---|---:|---:|
| Logistic Regression | 85.75% | 0.75 |
| Bidirectional LSTM | ~89% | 0.77 |

## Project Objectives

- Analyze customer opinions and feedback from Daraz Nepal reviews.
- Perform text preprocessing and exploratory data analysis (EDA).
- Transform textual reviews into numerical representations.
- Develop a baseline sentiment classification model using Logistic Regression.
- Implement a Bidirectional LSTM deep learning model.
- Evaluate and compare both models using accuracy, precision, recall, and F1-score.
- Understand the effectiveness and limitations of traditional machine learning and deep learning approaches for sentiment classification.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow / Keras
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Logistic Regression
- Bidirectional LSTM

## Key Findings

The experimental results indicate that the Bidirectional LSTM achieved better overall performance than the Logistic Regression baseline.

However, both models showed challenges in correctly identifying minority sentiment classes, particularly negative reviews, due to the imbalanced distribution of sentiment labels in the dataset.

This project demonstrates the application of NLP, traditional machine learning, and deep learning techniques to understand customer sentiment in an e-commerce environment.
