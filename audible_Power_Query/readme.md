# Audible Dataset – Data Cleaning Using Power Query

## 📌 Project Overview

This project focuses on cleaning and transforming a raw Audible audiobook dataset using **Microsoft Excel Power Query**.

The dataset contains audiobook information such as titles, authors, narrators, duration, release dates, language, ratings, and prices. The objective is to identify data-quality issues, handle inconsistent values, standardize data formats, and prepare the dataset for further analysis.

This project simulates a real-world data-cleaning workflow, focusing on data accuracy, consistency, and usability.

## 🎯 Project Objectives

- Inspect the raw dataset and identify data-quality issues.
- Handle missing, inconsistent, and non-standard values.
- Clean text columns and standardize formats.
- Extract meaningful information from combined columns.
- Convert columns into appropriate data types.
- Identify and investigate duplicate records.
- Validate the cleaned dataset before loading it into Excel.

## 🛠️ Tools & Technologies

- **Microsoft Excel**
- **Power Query Editor**
- **Power Query M Language**

## 📂 Dataset Description

**Dataset:** Audible Dataset (Uncleaned)

**Source:** [Kaggle – Audible Dataset](https://www.kaggle.com/datasets/snehangsude/audible-dataset)

The dataset contains approximately 87,000+ records and 8 columns.

| Column | Description |
|---|---|
| `name` | Title of the audiobook |
| `author` | Name of the audiobook's author |
| `narrator` | Name of the narrator |
| `time` | Duration of the audiobook |
| `releasedate` | Audiobook release date |
| `language` | Language of the audiobook |
| `stars` | Audiobook rating and number of ratings |
| `price` | Audiobook price |

## 🔍 Data Cleaning & Transformation Steps

### 1. Data Inspection and Profiling
- Imported the raw CSV file into Power Query.
- Examined column quality, column distribution, and column profiles.
- Checked valid, error, and empty values.
- Investigated distinct and unique values.

### 2. Duplicate Investigation
- Identified exact duplicate records across all columns.
- Investigated repeated audiobook titles separately.
- Distinguished between exact duplicates and legitimate repeated titles.

### 3. Text Cleaning
- Applied Trim and Clean transformations to remove unwanted spaces and non-printable characters.
- Investigated inconsistent formatting in author and narrator names.
- Examined audiobook titles and language values for inconsistencies.

### 4. Duration Transformation
- Identified different duration formats, such as hours and minutes.
- Converted audiobook durations into a new numeric column, `Duration_Minutes`.
- Handled the special value `Less than 1 minute` separately to avoid introducing inaccurate numeric values.
- Retained the original duration column for validation.

### 5. Date Transformation
- Converted the `releasedate` column from text to Date format.
- Used locale-based conversion to interpret dates in the correct DD-MM-YYYY format.

### 6. Rating Transformation
- Separated the combined `stars` column into two individual columns:
  - `Rating`
  - `Total_Ratings`
- Converted ratings into Decimal Number format and rating counts into Whole Number format.
- Handled `Not rated yet` as missing rating information rather than assigning a rating of zero.

### 7. Price Cleaning
- Identified audiobook prices marked as `Free`.
- Replaced `Free` with `0`, since it represents a zero-priced audiobook.
- Converted the price column into Whole Number format.

## 📊 Final Dataset Structure

The cleaned dataset is intended to contain the following fields:

| Column | Data Type |
|---|---|
| Audiobook_Name | Text |
| Author | Text |
| Narrator | Text |
| Duration_Minutes | Whole Number |
| Release_Date | Date |
| Language | Text |
| Rating | Decimal Number |
| Total_Ratings | Whole Number |
| Price_INR | Whole Number |

## 📚 Key Learnings

Through this project, I practised:

- Using Power Query for real-world data cleaning.
- Identifying and investigating data-quality issues.
- Handling duplicate records without removing legitimate entries.
- Working with inconsistent text and date formats.
- Extracting multiple attributes from a single column.
- Creating custom columns using Power Query M.
- Handling exceptional values and conversion errors.
- Validating transformed data while retaining original values.

## 📁 Repository Structure

```text
audible_Power_Query/
│
├── Dataset/
│   └── audible_uncleaned.csv
│
├── Output/
│   └── audible_cleaned_data.xlsx
│
└── README.md
```


## 🙌 Acknowledgement

Thanks to the dataset contributor for making the Audible dataset available on Kaggle.

**Dataset Reference:** [Audible Dataset – Kaggle](https://www.kaggle.com/datasets/snehangsude/audible-dataset)
