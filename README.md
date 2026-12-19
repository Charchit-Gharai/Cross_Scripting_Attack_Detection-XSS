# XSS Attack Detection

A Machine Learning-based project focused on identifying and classifying potential Cross-Site Scripting (XSS) attack patterns in URLs. The project applies URL preprocessing, feature extraction and multiple classification algorithms to analyse suspicious URL patterns and evaluate model performance.

## Overview

Cross-Site Scripting (XSS) is a web security vulnerability in which attackers inject malicious scripts into web pages that may execute in users' browsers.

This project analyses URL strings to identify common XSS-related indicators and explores different machine learning algorithms to classify potential attack patterns.

The extracted features include:

- Presence of `<script>` tags
- `alert()` function calls
- `document.cookie` usage
- Presence of `<img>` tags
- `onerror` event handlers
- URL length

The URL data is decoded before feature extraction. Based on identified patterns, the dataset is labelled into three categories: DOM-based, Reflected and Stored XSS.

## Features

- URL decoding and preprocessing
- Extraction of XSS-related URL features
- Classification of potential XSS attack patterns
- Implementation and comparison of multiple ML algorithms
- Random Forest hyperparameter tuning using GridSearchCV
- Feature selection using different techniques
- Model evaluation through accuracy, classification reports and confusion matrices
- ROC-AUC curves and performance visualizations

## Machine Learning Algorithms

The project explores the following classification algorithms:

- Random Forest Classifier
- Decision Tree Classifier
- Support Vector Classifier (SVC)
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Voting Classifier

## Feature Selection and Optimization

Different feature selection approaches are explored to understand their impact on model performance:

- **Filter Methods:** SelectKBest using Chi-Square and Mutual Information.
- **Wrapper Methods:** Recursive Feature Elimination (RFE).
- **Embedded Methods:** Feature importance-based selection.
- **Hyperparameter Tuning:** GridSearchCV with cross-validation for Random Forest optimization.

The notebook also includes experiments using synthetic classification data to compare feature selection techniques and model performance.

## Model Evaluation

Model performance is analysed using:

- Accuracy Score
- Classification Report
- Confusion Matrix
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Scaled Error (MASE)
- ROC Curve and AUC Score

Visualizations are used to compare classification results and understand the impact of feature selection.

## Tech Stack

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook
- Streamlit
- Joblib

## Project Structure

```text
XSS_Attack_Detection/
│
├── app.py                     # Streamlit application and prediction logic
├── Cross_Scripting_Attack.ipynb # Model development and experiments
├── random_forest_model.joblib # Saved Random Forest model
├── requirements.txt           # Project dependencies
└── README.md                  # Project documentation
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Charchit-Gharai/Cross_Scripting_Attack_Detection-XSS.git
cd Cross_Scripting_Attack-XSS
```

2. Create a virtual environment:

```bash
python -m venv .venv
```

3. Activate the environment.

**Windows:**
```bash
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
source .venv/bin/activate
```

4. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Run the Application

Launch the Streamlit application:

```bash
streamlit run app.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## How It Works

The main XSS classification workflow follows these steps:

1. Load the URL dataset.
2. Decode URL-encoded strings.
3. Identify common XSS-related patterns.
4. Extract relevant features from the processed URLs.
5. Assign attack-type labels based on identified patterns.
6. Split the dataset into training and testing sets.
7. Train and evaluate different machine learning classifiers.
8. Apply hyperparameter tuning and feature selection experiments.
9. Analyse and compare model performance.

The Streamlit application provides an interface for submitting URLs and obtaining predictions using the saved Random Forest model.

## Notes

- Detection is based on predefined URL patterns and extracted features, so some XSS variations may not be identified.
- The project is intended for learning, experimentation and demonstration purposes.
- It should be used as a supporting tool rather than a standalone web security solution.
