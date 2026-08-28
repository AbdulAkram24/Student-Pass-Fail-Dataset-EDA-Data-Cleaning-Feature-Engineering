Project Overview

This project was completed as part of my Machine Learning Internship with Learn Depth in collaboration with Skill Nebula Private Limited.

The goal of this project was to perform:

Exploratory Data Analysis (EDA)
Data Cleaning
Feature Engineering
Machine Learning Data Preparation

using a Student Pass/Fail dataset.

Dataset Information
Total Records: 1,020
Features: 5

Original Features:

study_hours
attendance
assignments_completed
previous_score
pass
Project Workflow

Raw Data

↓

Dataset Inspection

↓

Missing Value Analysis

↓

Duplicate Detection

↓

Invalid Value Detection

↓

Exploratory Data Analysis

↓

Data Cleaning

↓

Feature Engineering

↓

Prepare X and y

↓

ML-Ready Dataset

Exploratory Data Analysis
Study Hours Distribution

outputs/figures/01_study_hours_distribution.png

Pass vs Fail Distribution

outputs/figures/02_pass_vs_fail.png

Correlation Matrix Before Cleaning

outputs/figures/06_correlation_before_cleaning.png

Data Cleaning

Tasks Performed:

Removed duplicate rows
Detected invalid values
Converted invalid values to NaN
Filled missing values using median imputation
Validated cleaned dataset
Feature Engineering
Feature 1

Study Hours Per Assignment

Python
1
study_hours / assignments_completed
Show more lines
Feature 2

Engagement Score

Python
1
0.60 * attendance + 0.40 * assignments_completed
Show more lines
Correlation Matrix After Feature Engineering

outputs/figures/07_correlation_after_feature_engineering.png

Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Learning Outcomes

Through this project, I practiced:

Data Analysis
Data Cleaning
Data Validation
Data Visualization
Feature Engineering
Preparing Data for Machine Learning
Next Steps

Future improvements include:

Train a classification model
Evaluate model performance
Compare multiple ML algorithms