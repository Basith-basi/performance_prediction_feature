 Student Performance Prediction – Pre-Project Feature Scope & Profiling

 Project Overview

This project was completed as part of the AI/ML Developer Phase 1 Industry Immersion program. The objective is to define a machine learning problem, identify relevant features, analyze data quality, detect feature leakage, and evaluate whether the dataset is suitable for model development.

 Problem Statement

Predict whether a student will pass or fail based on academic performance indicators such as study hours, attendance, assignment scores, and internal marks.

 Success Metric

The performance of the future machine learning model will be evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score

 Dataset Description

The dataset contains information related to student academic performance.

 Features

* StudyHours
* Attendance
* AssignmentScore
* InternalMarks

 Target Variable

* Result (1 = Pass, 0 = Fail)

 Feature Profiling

The following checks were performed:

* Dataset structure analysis
* Data type verification
* Missing value analysis
* Feature quality assessment

 Leakage Analysis

Potential leakage features were identified and reviewed. Any feature that directly revealed the target variable was excluded from the modelling process.

 Class Balance Analysis

The distribution of pass and fail classes was analyzed to identify possible class imbalance issues.

 Modelling Approach

Since the target variable consists of two categories (Pass/Fail), this problem is framed as a Classification task.

 Tools Used

* Python
* Pandas
* Jupyter Notebook
* Scikit-learn

 Project Structure

Task02_Feature_Profiling/

├── data.csv

├── feature_profiling.ipynb

├── README.md

└── Task02_Report.docx

 Conclusion

The dataset contains relevant features for predicting student performance. Feature quality, class distribution, and leakage analysis indicate that the project is feasible and ready for the next stage of machine learning model development.
