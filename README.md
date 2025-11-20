📘 Housing Data Cleaning & Analysis Using Pandas

🐼 What is Pandas?

Pandas is a fast, powerful, and flexible Python library used for data cleaning, manipulation, preprocessing, and analysis.
It provides easy-to-use data structures like Series and DataFrames making it possible to work with real-world messy data efficiently.

Why Pandas is used?

* To load and explore datasets
* Handle missing or incorrect values
* Clean and transform text and numeric data
* Filter and sort rows based on conditions
* Engineer new columns for analysis
* Perform grouping and aggregation
* Prepare data for machine learning models

Pandas is widely used in data analytics, data engineering, finance, AI, and machine learning.

---

# 🏡📊 Project Overview: Housing Data Cleaning & Analysis

This project demonstrates the complete process of cleaning and preparing a real-world housing dataset using Pandas.
The dataset includes columns like:

* `area_sqft`
* `bedrooms`
* `bathrooms`
* `year_built`
* `price`
* `location`
* 
In this project, I practiced real-time data cleaning using Python and the Pandas library. 
The goal was to take a messy housing dataset and convert it into clean, structured, and usable data for analysis or machine learning.

## 📌 What I Did in This Project

* Imported Pandas to work with the dataset and handle data operations easily.
* Loaded the CSV file(`messy_housing_data.csv`) into a DataFrame for analysis.
* Explored the dataset using:

  * `head()` to view the first rows
  * `tail()` to view the last rows
  * `shape` to check number of rows & columns
  * `info()` to understand data types
  * `describe()` to see summary statistics
* Checked for missing values using `isnull().sum()` to identify which columns needed cleaning.
* Handled missing values 
* Cleaned text data by converting string columns (like location) to uppercase for consistency.
* Converted data types from object to numeric wherever required (e.g., price, area).
* Filtered rows based on conditions, such as:

  * Properties with price > 500000
  * Area between 1000 and 2000 sqft
  * Location equal to “CHICAGO”
* Ensured the dataset became **consistent, structured, and ready for analysis**.

🎯 Outcome

By the end of this project, I successfully transformed raw, messy data into a clean and analyzable format using Pandas. 
This improved the quality of insights that can be generated from the dataset.

---
🎯 Project Purpose

This project showcases:

* practical knowledge of Pandas
* Real-world data-cleaning skills
* Ability to prepare datasets for ML, dashboards, or analytics
* End-to-end data preprocessing workflow



