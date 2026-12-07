# 🎬 Movies Dataset – Data Cleaning Using Power Query

## 📌 Project Overview

This project focuses on cleaning and transforming a Movies dataset using **Microsoft Excel Power Query**. The objective is to improve data quality, handle inconsistencies, manage missing values, and structure the data into meaningful tables for further analysis.

The dataset was sourced from Kaggle and contains information about movies and TV shows, including their release year, genre, ratings, descriptions, directors, cast members, votes, runtime, and gross revenue.

This project demonstrates practical data-cleaning techniques using Power Query and the preparation of structured, analysis-ready datasets.

## 🎯 Project Objectives

- Import and explore raw data using Power Query.
- Identify and handle missing values.
- Correct data types and standardize column names.
- Clean text fields by removing unnecessary spaces and characters.
- Extract Director and Cast information from a combined column.
- Identify and handle duplicate records.
- Separate movie information and genre details into two structured tables.
- Prepare clean datasets for further analysis.

## 🛠️ Tools & Technologies

- **Microsoft Excel**
- **Power Query Editor**
- **Kaggle Dataset**

## 📂 Dataset Information

**Dataset:** [Movies Dataset for Feature Extraction and Prediction](https://www.kaggle.com/datasets/bharatnatrayn/movies-dataset-for-feature-extracion-prediction)

The dataset contains the following attributes:

| Column | Description |
|---|---|
| Movie_Name | Name of the movie or TV show |
| Release_Year | Year of release |
| Genre | Genre associated with the movie or TV show |
| Rating | Average rating |
| Description | Short description or storyline |
| Stars_cast | Combined director and cast information in the raw dataset |
| Votes | Number of votes received |
| Runtime | Duration of the movie or TV show |
| Gross_Revenue | Gross revenue generated |

## 🧹 Data Cleaning & Transformation

The following operations were performed using Power Query:

### 1. Data Exploration
- Imported the CSV file into Power Query.
- Examined column names, data types, and data distribution.
- Used Column Quality, Column Distribution, and Column Profile to identify data-quality issues.

### 2. Column Standardization
- Renamed columns for better readability and consistency.
- Assigned appropriate data types to numerical and text columns.

### 3. Text Cleaning
- Used Trim to remove unnecessary leading and trailing spaces.
- Used Clean to remove non-printable characters.
- Standardized genre values to eliminate inconsistent spacing.

### 4. Data Extraction
- Extracted Director and Cast information from the combined `Stars_cast` column.
- Created two separate columns: `Director` and `Cast`.
- Removed the original combined column after validating the extracted information.

### 5. Handling Duplicate Records
- Identified repeated movie records associated with multiple genres.
- Created separate tables to retain movie-level information and genre-level details.
- Removed duplicate movie records from the Movies table.
- Removed duplicate movie–genre combinations from the Movie_Genres table.

### 6. Missing Value Analysis
- Used Column Quality to identify missing values.
- Evaluated missing values in ratings, director, cast, votes, runtime, and gross revenue.
- Retained missing values where replacing them with zero or another arbitrary value could misrepresent the original data.

## 📊 Final Dataset Structure

To avoid unnecessary repetition of movie-level information, the cleaned dataset was organized into two tables.

### Table 1: Movies

Contains one record per movie or TV show.

| Column | Description |
|---|---|
| Movie_ID | Unique identifier assigned to each movie |
| Movie_Name | Name of the movie or TV show |
| Release_Year | Year of release |
| Rating | Average rating |
| Description | Movie or TV show description |
| Director | Director's name |
| Cast | Cast members |
| Votes | Number of votes |
| Runtime | Duration |
| Gross_Revenue | Gross revenue |

### Table 2: Movie_Genres

Contains individual genre records associated with each movie.

| Column | Description |
|---|---|
| Movie_ID | Identifier linking to the Movies table |
| Genre | Genre associated with the movie |

### Relationship Between Tables

The two tables are connected through `Movie_ID`, establishing a one-to-many relationship.

- Movies: One record per movie.
- Movie_Genres: Multiple records per movie, depending on the number of genres.

This structure helps avoid repeated movie-level information when performing genre-based analysis.

## 📁 Repository Structure

```text
Movies-Data-Cleaning-Power-Query/
│
├── movies.csv
│
├── Cleaned_Movies_Data.xlsx
│
├── readme.md
```

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Exploring and profiling datasets using Power Query.
- Handling missing values and inconsistent data.
- Applying text-cleaning and data-type conversion techniques.
- Extracting meaningful information from combined text columns.
- Identifying duplicate records and understanding their context.
- Structuring data into related tables.
- Preparing datasets for further analysis.

## 🔗 Credits & References

- **Dataset Source:** [Kaggle – Movies Dataset for Feature Extraction and Prediction](https://www.kaggle.com/datasets/bharatnatrayn/movies-dataset-for-feature-extracion-prediction)
- **Tool:** Microsoft Excel Power Query

