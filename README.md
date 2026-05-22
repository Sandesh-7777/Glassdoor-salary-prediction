# 🎯 Glassdoor Salary Prediction

## Project Overview
An end-to-end Machine Learning project to predict tech industry 
salaries using Glassdoor job postings data from 2017-2018.

## Project Type
EDA + Regression

## Dataset
- Source  : Glassdoor.com (2017-2018)
- Rows    : 956 job postings
- Columns : 15 features

## Tech Stack
- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn, XGBoost
- NLTK (Text Preprocessing)

## Models Built
| Model                 | Type       |
|-----------------------|------------|
| Linear Regression     | Baseline   |
| Random Forest         | Ensemble   |
| XGBoost (Best Model)  | Boosting   |

## Key Findings
- Data Scientists earn significantly more than Data Analysts
- California offers the highest salaries
- Finance and IT sectors pay the most
- Larger companies consistently pay higher salaries

## Project Structure
- notebook  : Complete ML pipeline in Jupyter Notebook
- dataset   : glassdoor_jobs.csv
- model     : glassdoor_salary_model.joblib
- scaler    : salary_scaler.joblib
