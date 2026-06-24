# Titanic---Machine-Learning-from-Disaster
Exploratory Data Analysis (EDA) of the Titanic dataset using Python, Pandas, Matplotlib, and Seaborn. Covers data cleaning, feature engineering, visualization, and survival pattern analysis.
# Titanic - Machine Learning from Disaster

## Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The analysis focuses on data cleaning, handling missing values, feature engineering, statistical analysis, and data visualization to uncover patterns that influenced passenger survival.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

## Project Workflow

### 1. Data Loading

* Loaded the Titanic training dataset using Pandas.

### 2. Data Exploration

* Examined dataset structure using:

  * `info()`
  * `head()`
  * `describe()`

### 3. Missing Value Analysis

* Identified missing values using:

  * `isnull()`
  * Heatmap visualization

### 4. Data Cleaning

* Filled missing Age values using the median.
* Filled missing Embarked values using the mode.
* Removed the Cabin column due to excessive missing values.

### 5. Feature Engineering

* Extracted passenger titles (Mr, Mrs, Miss, etc.) from the Name column.
* Created a FamilySize feature using:

  * SibSp
  * Parch
* Categorized passengers into:

  * Child
  * Adult
  * Senior

### 6. Data Analysis

* Counted passenger classes and titles.
* Filtered first-class and female passengers.
* Calculated:

  * Average age by passenger class
  * Survival rate by gender

### 7. Data Visualization

Generated the following visualizations:

* Survival by Passenger Class
* Age Distribution Histogram
* Age vs Fare Scatter Plot
* Missing Value Heatmap
* Survival by Gender
* Survival by Age Group

### 8. Data Export

* Saved the cleaned dataset as:

  * `titanic_cleaned.csv`

## Key Insights

* Female passengers had a significantly higher survival rate than males.
* First-class passengers were more likely to survive than third-class passengers.
* Passenger age and family size provided additional insights into survival patterns.
* Most missing values were concentrated in the Cabin column.

## Project Structure

```text
Titanic-Machine-Learning-from-Disaster/
│
├── titanic_machine_learning_from_disaster.py
├── titanic_cleaned.csv
├── titanic_survival_class.png
├── titanic_age_distribution.png
├── titanic_age_fare.png
├── titanic_survival_by_gender.png
├── titanic_survival_agegroup.png
└── README.md
```

## Learning Outcomes

This project helped strengthen skills in:

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Data Visualization
* Pandas Data Manipulation
* Statistical Analysis

##
