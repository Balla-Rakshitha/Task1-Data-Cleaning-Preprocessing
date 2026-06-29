# Task 1: Data Cleaning and Preprocessing

## Objective

The objective of this task is to clean and preprocess a raw dataset using Python and Pandas by handling missing values, removing duplicates, standardizing data, and preparing it for further analysis.

## Dataset

* Dataset Name: Customer Personality Analysis
* Source: Kaggle

## Tools Used

* Python 3.13
* Pandas
* Visual Studio Code

## Steps Performed

* Loaded the dataset using Pandas.
* Checked dataset structure using `info()`.
* Identified missing values using `isnull().sum()`.
* Filled missing values in the `Income` column using the median.
* Checked and removed duplicate records.
* Renamed column headers to lowercase.
* Converted the customer date column to a consistent date format.
* Standardized text columns.
* Saved the cleaned dataset as `marketing_campaign_cleaned.csv`.

## Results

* Total Records: 2240
* Missing Values in Income: 24 (handled)
* Duplicate Records: 0
* Cleaned dataset successfully generated.

## Files Included

* marketing_campaign.csv
* marketing_campaign_cleaned.csv
* cleaning.py
* README.md
