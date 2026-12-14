# Student Academic Performance Analysis

## Project Overview

This Python portfolio project conducts an exploratory data analysis (EDA) of student academic performance. The analysis explores relationships between academic achievement, demographic characteristics, study habits, attendance, and educational support.

The project demonstrates proficiency in Python programming, data processing, statistical analysis, data visualization, and object-oriented programming.

Originally developed as an academic portfolio assignment, the Jupyter Notebook (using Google Colab) is presented in its original submitted form.

## Project Objectives

- Import, inspect, and explore a structured dataset.
- Identify missing values and duplicate records.
- Perform data processing and feature engineering.
- Calculate descriptive statistics and investigate correlations.
- Explore relationships between student characteristics and academic performance.
- Communicate analytical findings through data visualization.
- Develop reusable analytical methods using object-oriented programming.

## Technologies and Libraries

| Technology | Application |
|---|---|
| Python | Primary programming language |
| Pandas | Data manipulation and statistical analysis |
| NumPy | Numerical computing library |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analytical environment |
| Google Colab | Original development environment |

## Dataset

The project utilizes the Student Performance dataset, specifically the Portuguese language course dataset.

- **Dataset file:** `student-por.csv`
- **Observations:** 649
- **Original variables:** 33
- **Engineered variables:** 1

The dataset includes academic grades, demographic information, parental education, study time, attendance, health, and educational support.

## Methodology

### 1. Data Inspection & Handling

- Import the CSV dataset.
- Examine dataset dimensions, column names, and data types.
- Generate descriptive statistics.

### 2. Data Processing

- Identify missing values and duplicate records.
- Convert selected variables into categorical data types.
- Rename columns for improved readability.
- Categorize student health indicators.

### 3. Feature Engineering

Create an `average_grade` variable by calculating the arithmetic mean of the three academic grading periods:

`average_grade = (G1 + G2 + G3) / 3`

### 4. Exploratory Data Analysis

- Calculate measures of central tendency.
- Compare academic performance across genders.
- Investigate relationships between study time and absences.
- Examine correlations between numerical variables.
- Evaluate academic performance in relation to school and family support.

### 5. Data Visualization

The project incorporates the following visualizations:

- Histogram of average grades.
- Box plot of absences by gender.
- Bar chart of average grades by school support.
- Bar chart of average grades by family support.

### 6. Object-Oriented Programming

A reusable `Analysis` class was developed to streamline statistical analysis and data visualization.

| Method | Function |
|---|---|
| `get_statistics()` | Calculates descriptive statistics |
| `plot_histogram()` | Visualizes variable distributions |
| `plot_boxplot()` | Compares distributions across groups |
| `plot_bar()` | Visualizes group-level averages |

## Key Findings

- The dataset contained no missing values or duplicate records.
- Academic grades across the three grading periods exhibited strong positive correlations.
- Academic failures and absences exhibited negative relationships with academic grades.
- Students without additional school support exhibited higher average grades within the dataset.
- Students receiving family support exhibited slightly higher average grades.

These findings describe relationships observed within the dataset and should not be interpreted as causal conclusions or generalized to broader populations.

## Technical Competencies Demonstrated

- Python programming
- Exploratory data analysis
- Data cleaning and processing
- Feature engineering
- Descriptive statistics
- Correlation analysis
- Data aggregation and filtering
- Data visualization
- Object-oriented programming
- Reusable function and method development

## Repository Contents

| File | Description |
|---|---|
| `Portfolio_Assignment_2.ipynb` | Original Python portfolio project |
| `student-por.csv` | Supporting dataset |
| `README.md` | Project documentation |

## Running the Project

1. Download the Jupyter Notebook and supporting CSV dataset.
2. Open the notebook in Google Colab.
3. Upload `student-por.csv` to the Colab session's `/content/` directory.
4. Ensure Pandas, NumPy, and Matplotlib are available.
5. Select **Runtime > Run all** to execute the notebook.

Alternatively, the notebook and its saved outputs can be reviewed directly through GitHub.

## Dataset Attribution

Cortez, P. (2008). *Student Performance*. UCI Machine Learning Repository.

- Dataset: https://archive.ics.uci.edu/dataset/320/student+performance
- DOI: https://doi.org/10.24432/C5TG7T
- Dataset license: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)

## Author

**Christopher Copeland**

Python Programming and Data Analytics Portfolio Project.
