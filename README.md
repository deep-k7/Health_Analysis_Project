# Health Analysis Project

## Project Overview

This project builds a healthcare risk stratification solution by combining patient demographics, lab values, diagnoses, and outcome data. It predicts whether a patient is at high or low risk using a trained machine learning model.

## Data Files

- `patients.csv`: patient demographics and stay details
- `labs.csv`: lab test results for patients
- `diagnoses.csv`: recorded diagnoses and medical conditions
- `outcomes.csv`: model target labels and final patient outcomes

## Workflow Summary

- Load the source files and inspect the data
- Clean missing or invalid values
- Join tables on shared identifiers so each patient record includes all relevant data
- Select final features such as age, length of stay, cost, lab metrics, and diagnoses
- Train a classification model
- Save the trained model for later prediction
- Build a Streamlit app to accept inputs and show risk predictions

## Libraries Used

- `pandas`: data loading, cleaning, and table joining
- `numpy`: numeric operations and array handling
- `scikit-learn`: model training, prediction, and evaluation
- `joblib`: saving and loading the trained model
- `streamlit`: building the interactive web app for prediction

## Model & Deployment

The model is trained on combined data from all input files. The final app loads the saved model and predicts risk from user-provided values.


  - Predict patient risk level using healthcare data from multiple sources.

  - Use common keys to merge patient demographics, lab results, diagnoses, and outcomes into one dataset.

  - Features such as age, length of stay, treatment cost, and other selected clinical data.
  - 
  - `pandas` for data, `scikit-learn` for modeling, `streamlit` for deployment.

  - Activate the environment, then execute `streamlit run Risk_Model.py`.
  - 
  - Save the trained model as `.pkl` or `.joblib` instead of a notebook file.

