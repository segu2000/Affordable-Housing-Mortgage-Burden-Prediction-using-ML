# Affordable-Housing-Mortgage-Burden-Prediction-using-ML

# Affordable Housing Analysis

This project analyzes housing affordability in Manhattan, Kansas using American Community Survey and Kansas housing-needs data, with a logistic regression model to predict whether mortgage burden exceeds 30% of household income. It is a data science project focused on cleaning, feature engineering, exploratory analysis, and binary classification. 

## Project Overview

Affordable housing is the core theme of the project, with emphasis on identifying the main drivers behind housing affordability across geographic and demographic factors. The study uses merged housing and economic datasets and examines relationships among housing units, income, mortgage status, health insurance coverage, and employment variables.

## What This Project Does

- Cleans and merges housing and economic datasets into a single analysis-ready table. [
- Handles missing values, duplicate rows, and datatype conversion for modeling. 
- Engineers a target variable called `percentageofmortgage` based on SMOCAPI values.
- Builds a logistic regression model to classify whether mortgage burden is above or below 30%. 
- Produces visual insights such as histograms, bar charts, pie charts, and outlier analysis.

## Dataset

The final merged dataset contains 841 rows and 98 columns after cleaning and preprocessing. It combines geography, housing occupancy, units in structure, mortgage status, income, health insurance coverage, and employment-related variables. The notebook also shows that duplicates were removed and missing values were addressed before modeling.

## Methodology

The workflow starts with data preparation, where columns were filtered, merged on `GEOID` and `NAME`, and transformed into numeric form where needed. Feature engineering was applied to split geographic area names into county and state fields and to create the mortgage-burden target variable. After that, the project applied logistic regression using selected independent variables such as housing units, household income, health insurance coverage, mortgage-related measures, and employment status.

## Model Results

The logistic regression model achieved about 95% accuracy, with precision of 97, recall of 86, and F1-score of 91 for one class in the reported classification output. The notebook also notes that the model was trained with 2000 iterations, and the final analysis interprets the selected variables as important indicators of housing affordability. 
## Key Insights

- Higher household income is associated with a lower mortgage burden, according to the project hypothesis and analysis.
- Mortgage costs and housing occupancy patterns provide useful signals for affordability assessment. 
- Health insurance coverage and employment status appear to be meaningful socioeconomic predictors in the model. 
- Geographic differences matter, which supports the project’s focus on location-based affordability patterns. 

## How To Run

1. Open the notebook `APDS-Final-Code-Group-11.ipynb`.
2. Install the required Python libraries if needed, such as pandas, numpy, matplotlib, seaborn, and scikit-learn.
3. Run the notebook cells in order to reproduce the preprocessing, modeling, and visualizations.
4. Review the outputs for the final classification metrics and charts.

## Future Work

The project discussion highlights room for deeper analysis with more up-to-date datasets, broader geographic coverage, and longitudinal study design. Future versions could also explore additional models, stronger feature selection, and policy-focused comparisons to improve interpretability and practical value. 

