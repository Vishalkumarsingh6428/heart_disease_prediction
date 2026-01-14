# Heart Disease Prediction using Machine Learning

This project predicts whether a person has heart disease based on medical attributes using a machine learning model.

## Problem Statement

Heart disease is one of the leading causes of death worldwide. Early detection can help in timely treatment and reduce health risks. This project aims to build a predictive system that classifies whether a person has heart disease based on clinical parameters.

## Dataset

The dataset contains the following features:

* age
* sex
* cp (chest pain type)
* trestbps (resting blood pressure)
* chol (cholesterol level)
* fbs (fasting blood sugar)
* restecg (resting ECG results)
* thalach (maximum heart rate achieved)
* exang (exercise induced angina)
* oldpeak (ST depression)
* slope (slope of ST segment)
* ca (number of major vessels)
* thal (thalassemia)

Target variable:

* 0 → Healthy Heart
* 1 → Heart Disease

## Model Used

* Logistic Regression (Supervised Machine Learning)

## Workflow

1. Data loading and preprocessing
2. Exploratory data analysis
3. Train-test split
4. Model training using Logistic Regression
5. Model evaluation using accuracy score
6. Heart disease prediction using user input

## Results

* Training Accuracy: ~85%
* Test Accuracy: ~80%

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Google Colab

## How to Run

1. Clone or download the repository
2. Open the notebook (`heart_disease_pridiction.ipynb`)
3. Upload the dataset (`data.csv`)
4. Run all cells
5. Enter medical details when prompted to get prediction

## Conclusion

The model successfully predicts heart disease with good accuracy. This project demonstrates a complete machine learning pipeline from data preprocessing to prediction.
