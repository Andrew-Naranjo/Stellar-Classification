# Kaggle S6E6: Stellar Classification Pipeline

## Overview
This repository contains a machine learning pipeline designed to predict stellar classifications (Galaxy, Star, QSO) based on spectral and photometric data. The dataset is relatively large (~577,000 rows) and highly imbalanced.

## Methodology & Architecture
Built entirely within R's `tidymodels` ecosystem. I utilized the `themis` package to implement downsampling recipes, successfully mitigating the severe class imbalance and improving the model's sensitivity to minority classes. 

The `workflowsets` package was used to engineer an efficient pipeline to evaluate different algorithms (Random Forest, XGBoost, K-Nearest Neighbors, Neural Networks) against multiple preprocessing recipes simultaneously. The `doParallel` package was also leveraged to help bypass algorithmic bottlenecks during cross-validation.

An optimized XGBoost model (`down_xgb`) achieved the highest balanced accuracy among the algorithms and preprocessing recipes. It was chosen for the initial submission and scored a **0.95590** Balanced Accuracy. 

After examining extreme multicollinearity across the photometric predictors, a feature engineering transformation was applied. Because decision trees can only split data horizontally or vertically, they are highly inefficient at mapping diagonal decision boundaries. To combat this, the feature space was mathematically rotated to make the class boundaries horizontal by calculating the differences between adjacent light bands (u-g, g-r, r-i, i-z). This targeted feature engineering improved the final submission score to **0.96457**.

## Repository Structure
* `Stellar-Classification.qmd`: The primary Quarto document detailing the exploratory data analysis, modeling pipeline, and hyperparameter tuning.
* `engineered_xgboost_submission.csv`: The final predictions generated for the Kaggle test set.
* *Note: Raw data files are excluded from this repository due to size constraints. They can be downloaded directly from Kaggle.*

## Technologies Used
* **Language:** R
* **Core Frameworks:** `tidymodels`, `tidyverse`
* **Modeling Engines:** `xgboost`, `ranger`, `nnet`, `kknn`
* **Performance:** `doParallel`, `workflowsets`