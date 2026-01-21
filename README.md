# OULAD Data Preprocessing and Analysis Pipeline

This repository contains a comprehensive data processing pipeline for the **Open University Learning Analytics Dataset (OULAD)**. [cite_start]The primary purpose of this notebook is to merge, clean, aggregate, and visualize student data to prepare it for modeling student success[cite: 3, 4].


## 📂 Project Overview

The project processes multiple CSV files containing student information, assessments, and interaction data with the Virtual Learning Environment (VLE). It transforms raw data into a consolidated dataset suitable for machine learning algorithms.

### Key Features
* [cite_start]**Data Merging:** Combines student demographics, registration data, and course details [cite: 27-31].
* **Feature Engineering:**
    * [cite_start]Aggregates assessment scores (average and max) and submission counts per student [cite: 101-104].
    * [cite_start]Calculates total VLE interactions (clicks) and active study days [cite: 129-130].
* **Data Cleaning:**
    * [cite_start]Handles missing values and converts data types [cite: 151-152].
    * [cite_start]Standardizes column names by stripping whitespace[cite: 25].
    * [cite_start]Renames columns (e.g., `sum_click` to `clicks`) for consistency[cite: 19].
* [cite_start]**Date Logic Correction:** Fixes registration/unregistration dates relative to course start dates and calculates enrollment duration [cite: 158-175].
* [cite_start]**Outlier Management:** Applies Winsorization (clipping at 1st and 99th percentiles) to handle extreme values in numeric features [cite: 181-189].

## 🛠️ Technologies Used
* **Python**
* [cite_start]**Pandas** (Data manipulation and aggregation) [cite: 6]
* [cite_start]**NumPy** (Numerical operations) [cite: 7]
* [cite_start]**Matplotlib & Seaborn** (Data visualization) [cite: 8-9]

## 📊 Input Data
[cite_start]The pipeline requires the following OULAD CSV files [cite: 14-17]:
* `studentInfo.csv`
* `studentRegistration.csv`
* `courses.csv`
* `assessments.csv`
* `studentAssessment.csv`
* `vle.csv`
* `studentVle.csv` (Loaded from multiple parts: `studentVle_0.csv` to `studentVle_7.csv`)

## ⚙️ Processing Steps

1.  [cite_start]**Data Loading:** Imports all necessary CSV files and concatenates the VLE interaction parts [cite: 14-17].
2.  [cite_start]**Merging:** Joins `studentRegistration` with `studentInfo` on `id_student`, `code_module`, and `code_presentation` [cite: 29-31].
3.  [cite_start]**Assessment Aggregation:** Calculates the number of assessments assigned/submitted and the average/max scores for each student [cite: 98-105].
4.  [cite_start]**VLE Aggregation:** Merges VLE resource types and summarizes user activity (total clicks and active days) [cite: 126-130].
5.  **Logic & Formatting:**
    * [cite_start]Calculates the percentage of assessments submitted[cite: 154].
    * [cite_start]Converts relative dates (days) into actual calendar dates based on a reference start date (2013-01-01)[cite: 166].
6.  [cite_start]**Visualization:** Generates histograms for total clicks and boxplots comparing assessment submission percentages against final results [cite: 195-199].

## 📤 Output
The script exports the final processed dataframe to a CSV file:
* [cite_start]**File Name:** `oulad_final_cleaned.csv` [cite: 231]

## 🚀 How to Run
1.  Ensure all OULAD source CSV files are in the root directory.
2.  Install required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn
    ```
3.  Run the Jupyter Notebook.

## 📈 Sample Visualizations
The notebook includes visualizations such as:
* [cite_start]**Distribution of Total Clicks:** A histogram showing student engagement levels[cite: 195].
* [cite_start]**Assessments by Result:** A boxplot analyzing the relationship between assessment submission rates and student final results[cite: 199].
