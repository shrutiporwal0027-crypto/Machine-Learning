# Machine-Learning
Machine Learning Projects
1. Fake News Detection using NLP & ML
📌 Overview
This project builds a machine learning pipeline to classify news articles as real or fake using Natural Language Processing (NLP) techniques.

⚙️ Features
Text preprocessing: stopword removal, stemming, lemmatization

Feature extraction: TF‑IDF, Word2Vec, GloVe embeddings

Models: Logistic Regression, Random Forest, SVM, LSTM

Ensemble methods achieving ~92% accuracy

Flask web app with REST API for real‑time predictions

🚀 How to Run
Clone the repository

Install dependencies (pip install -r requirements.txt)

Run training script (python train.py)

Start Flask app (python app.py)

Submit articles via REST API for classification

2. Student Final Grade Prediction
📌 Overview
This project predicts students’ final grade (G3) based on past performance and behavioral factors using Linear Regression.

⚙️ Features
Dataset: student.csv

Features: G1, G2, study time, failures, absences

Model: Linear Regression (scikit‑learn)

Evaluation metrics: R² = 0.85, MAE = 1.2, RMSE = 1.45

Insights: Failures and absences negatively impact grades

🚀 How to Run
Clone the repository

Install dependencies (pip install -r requirements.txt)

Run script (python grade_prediction.py)

View output: predicted vs actual grades

📊 Skills Demonstrated
Natural Language Processing (NLP)

Machine Learning (classification & regression)

Model evaluation (accuracy, R², MAE, RMSE)

Flask web deployment

Data preprocessing and feature engineering
