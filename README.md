Data Cleaning and Preprocessing – Airbnb NYC Dataset
Project Overview

This project focuses on cleaning and preprocessing the Airbnb NYC 2019 dataset. Raw datasets often contain missing values, duplicates, inconsistent formatting, and outliers which can affect analysis results.

The goal of this project is to improve the quality, consistency, and reliability of the dataset using Python and data cleaning techniques.

This project was completed as part of the Oasis Infobyte Data Analytics Internship Program.

Dataset

Dataset used: Airbnb NYC 2019

The dataset contains information about Airbnb listings in New York City including:

Listing ID

Host information

Location

Room type

Price

Reviews

Availability

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Google Colab / Jupyter Notebook

Project Steps
1 Data Loading
import pandas as pd

df = pd.read_csv("AB_NYC_2019.csv")
df.head()
2 Dataset Information
df.info()

This helps understand:

number of rows

column types

missing values

3 Checking Missing Values
df.isnull().sum()

Missing values were found in:

name

host_name

last_review

reviews_per_month

4 Handling Missing Values
df['name'].fillna("Unknown", inplace=True)

df['host_name'].fillna("Unknown", inplace=True)

df['reviews_per_month'].fillna(0, inplace=True)

Convert date column:

df['last_review'] = pd.to_datetime(df['last_review'])
5 Removing Duplicate Records
df.duplicated().sum()

df = df.drop_duplicates()

This ensures each record is unique.

6 Standardizing Column Names
df.columns = df.columns.str.lower()
df.columns = df.columns.str.strip()

This improves consistency in column naming.

7 Outlier Detection

Outliers in the price column were detected using a boxplot.

import seaborn as sns
import matplotlib.pyplot as plt

sns.boxplot(x=df['price'])
plt.title("Price Outliers")
plt.show()
8 Removing Outliers (IQR Method)
Q1 = df['price'].quantile(0.25)
Q3 = df['price'].quantile(0.75)

IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

df = df[(df['price'] >= lower) & (df['price'] <= upper)]
9 Saving Cleaned Dataset
df.to_csv("cleaned_AB_NYC_2019.csv", index=False)
Project Structure
Airbnb-NYC-Data-Cleaning
│
├── AB_NYC_2019.csv
├── cleaned_AB_NYC_2019.csv
├── Data_Cleaning_Project.ipynb
└── README.md
Key Insights

Several listings had missing review information which were handled appropriately.

Extremely high price values were detected and removed as outliers.

Data cleaning improved dataset quality and reliability.

Conclusion

Data cleaning is an essential step in the data analysis process. By handling missing values, removing duplicates, and detecting outliers, the dataset becomes more reliable for further analysis and machine learning tasks.
