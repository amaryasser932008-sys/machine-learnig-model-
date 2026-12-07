# Life Expectancy Prediction Task

This repository contains the dataset, notebook, and theoretical answers for the machine learning task.

## Files

- data.csv: The life expectancy dataset (2,928 rows and 18 columns, semicolon-separated) with health, vaccination, economic, and demographic indicators across countries from 2000 to 2015.
- IEEE My Task(model).ipynb: The notebook containing data exploration, cleaning, visualization, feature engineering, model training, and evaluation to predict Life_Expectancy_Years.
- task 3 answers .pdf: Written answers to the theoretical machine learning questions.

## What Was Done in the Notebook

Data exploration and cleaning:
The dataset was explored for missing values, fake zeros, and sudden value drops caused by lost digits. Cleaning was done in two parts. First, in Excel, 3 missing Country_Category values, 1 missing country name, and 2 missing years were filled, 10 rows with no Life_Expectancy_Years label were removed, fake zeros in Expenditure_Percentage_GDP were replaced with blanks, the index column was removed, and the rows were sorted by country and year. Second, in Python, lost-digit drops in slowly changing columns (such as population, GDP, adult mortality, BMI, and vaccination coverage) were detected and fixed using per-country interpolation. Remaining missing values were left as NaN to be handled after splitting.

Data visualization and analysis:
Plots were created to verify the cleaning on Norway, inspect the distribution of Life_Expectancy_Years, compare Developed and Developing countries over time (2000 to 2015), check skewed features before and after log transformation, and measure Spearman correlations with Life_Expectancy_Years.

Feature engineering and preprocessing:
New features were created: Is_Developed (0/1), Vaccination_Avg (average of Hepatitis B, Polio, and Diphtheria coverage), Infant_Deaths_Rate, and Measles_Rate (counts per million people). Nation and Country_Category were dropped. The data was split into 70% train, 15% validation, and 15% test before any imputation to prevent data leakage. Remaining missing values were filled using the training set medians only, and log1p was applied to skewed columns.

Modeling and evaluation:
Two regression models were trained and evaluated using RMSE and R2: Linear Regression and Random Forest (200 trees, with max_depth and min_samples_leaf tuned on the validation set). Linear Regression had consistent error across train, validation, and test (RMSE 2.7 to 2.9, R2 0.90 to 0.92). Random Forest performed better on the random split (validation RMSE 1.54, test RMSE 1.92, test R2 0.957), with Mortality_Adults being the most important feature. An additional country-level split holding out 27 unseen countries was also tested, where both models reached around R2 0.91 (RMSE 2.86 for Random Forest and 2.92 for Linear Regression), showing that part of the higher score on the random split came from seeing the same countries in different years.

## What Is in the PDF

The PDF answers seven machine learning questions covering Optimization and Gradient Descent, Overfitting vs. Underfitting, Precision and Recall and their trade-off, Feature Selection, Ensemble Learning, Random Forest, and Backpropagation.
