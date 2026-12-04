# Stroke Prediction Using Machine Learning

Final Project – AI for Business + Lab  
Universidad San Francisco de Quito (USFQ)

## Project Overview

This project evaluates four machine learning classifiers for stroke prediction, addressing class imbalance, hyperparameter optimization, model evaluation, feature selection, and potential business impact.

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- AdaBoost (New Model)

## Methodology

- Data cleaning and exploratory data analysis.
- Stratified 70/15/15 data splitting.
- Random Oversampling (ROS).
- Statistical testing and 5-fold cross-validation.
- Hyperparameter optimization using GridSearchCV.
- Model evaluation, including Youden's J as a new metric.
- Feature importance and model retraining.
- Implementation costs and business impact analysis.

## Final Model: AdaBoost Reduced

| Metric | Test Result |
|---|---:|
| Recall | 84.21% |
| ROC-AUC | 0.8346 |
| Youden's J | 0.5252 |
| Precision | 12.17% |
| Feature Reduction | 60% |

The final model correctly identified 32 of 38 stroke cases using only four predictors: age, marital status, average glucose level, and BMI.

## Project Files

- [Jupyter Notebook](YCastro-StrokePrediction.ipynb)
- [Final Report](YCastro-StrokePrediction_Report.pdf)
- [Presentation](YCastro-StrokePrediction_Slides.pptx)

## Dataset

Running the notebook requires PublicHospitalDataset.csv in the same directory.

## Disclaimer

This project was developed for academic purposes. The model is intended to explore clinical decision support, not replace clinical diagnosis. Economic estimates are hypothetical and do not represent guaranteed savings.
