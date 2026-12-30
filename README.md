# Cardiac Risk Communication Assistant Using Machine Learning and LLM

## Project Overview

The Cardiac Risk Communication Assistant is an academic project that combines Machine Learning and Large Language Models (LLMs) to estimate cardiac risk levels and generate understandable health-related explanations.

The project uses a Random Forest Classifier to estimate the likelihood of heart disease based on patient health attributes. It then integrates the Qwen 2.5-3B Instruct language model to generate two types of explanations: a simplified patient-friendly explanation and a concise clinical summary for physicians.

An interactive interface is developed using Gradio to demonstrate the complete system.

## Objectives

- Analyze heart disease-related health data.
- Perform data cleaning and exploratory data analysis.
- Develop a Machine Learning classification model.
- Estimate cardiac risk levels.
- Generate patient-friendly explanations using an LLM.
- Generate structured clinical summaries for physician review.
- Develop an interactive application using Gradio.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- PyTorch
- Hugging Face Transformers
- Qwen 2.5-3B Instruct
- Gradio

## Dataset

**UCI Heart Disease Dataset**

The dataset is obtained from the UCI Machine Learning Repository using the `ucimlrepo` Python package.

Dataset source: https://archive.ics.uci.edu/dataset/45/heart+disease

The dataset contains patient-related health attributes, including:

- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol
- Fasting blood sugar
- Resting ECG
- Maximum heart rate
- Exercise-induced angina
- ST depression
- ST slope
- Number of major vessels
- Thallium stress test results

## Project Workflow

### 1. Data Collection
The UCI Heart Disease dataset is retrieved using the `ucimlrepo` package.

### 2. Data Preprocessing
- Checking missing values.
- Removing incomplete records.
- Creating a binary target variable.
- Preparing features for Machine Learning.

### 3. Exploratory Data Analysis
- Heart disease distribution.
- Age distribution.
- Cholesterol analysis.
- Resting blood pressure analysis.
- Maximum heart rate analysis.
- Correlation heatmap.

### 4. Machine Learning Model

A Random Forest Classifier is implemented to estimate the likelihood of heart disease.

The dataset is divided into training and testing sets using an 80:20 split.

Model evaluation includes:
- Accuracy score.
- Classification report.
- Feature importance analysis.

### 5. Risk Estimation

The model estimates the probability of heart disease and categorizes the result into three levels:

- Low Risk
- Moderate Risk
- High Risk

Additional warning flags are generated based on selected health measurements.

### 6. Large Language Model Integration

The Qwen 2.5-3B Instruct model is integrated using Hugging Face Transformers.

Two explanation functions are developed:

**Patient Explanation:** Generates a simple explanation of the patient's health measurements using understandable language.

**Doctor Summary:** Generates a concise clinical-style summary for physician review.

### 7. Interactive Application

A Gradio interface is developed to accept patient health attributes and display:

- Estimated risk level.
- Patient-friendly explanation.
- Clinical summary.


## Project Limitations

- The model is developed using a specific academic dataset.
- Risk estimates depend on the dataset and model configuration.
- The LLM-generated explanations may contain inaccuracies.
- The system has not been clinically validated.
- The model is intended for educational and experimental purposes only.

## Disclaimer

This project is an academic prototype developed for educational purposes. It is not a medical diagnostic system and must not be used for actual medical decisions. Always consult qualified healthcare professionals for medical advice.

## Author

**Muhammed Nishwan M.**

M.Sc. Computer Science (Big Data Analytics)

Central University of Rajasthan

## Project Type

Academic Project | Machine Learning | Data Analytics | Generative AI
