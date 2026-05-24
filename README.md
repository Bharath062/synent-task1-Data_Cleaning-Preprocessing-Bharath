# Titanic Dataset Data Cleaning & Preprocessing

## 📌 Project Overview
This project focuses on cleaning and preprocessing the Titanic Dataset to prepare the data for analysis and machine learning tasks. Raw datasets often contain missing values, duplicate records, inconsistent data types, and unnecessary columns. This project demonstrates how to handle such issues systematically.

The project includes:
- Handling missing values
- Removing duplicates
- Converting data types
- Renaming columns
- Preparing a clean dataset for analysis

---

## 🎯 Objective
- Clean and preprocess the Titanic dataset
- Handle missing and inconsistent data
- Improve dataset quality
- Prepare data for analysis and modeling

---

## 🛠️ Technologies Used
- Python
- Pandas

---

## 📂 Dataset
Dataset Used: **Titanic Dataset**

The dataset contains passenger information such as:
- Passenger ID
- Name
- Age
- Gender
- Ticket Class
- Fare
- Cabin
- Embarked Location
- Survival Status

---

## 🔍 Steps Performed

### 1. Data Loading
- Imported dataset using Pandas
- Inspected dataset structure and column information

### 2. Handling Missing Values
Performed appropriate techniques to handle null values:
- Filled missing Age values using median
- Filled missing Embarked values using mode
- Removed columns with excessive missing values

### 3. Removing Duplicates
- Identified and removed duplicate rows

### 4. Data Type Conversion
- Converted categorical values into proper formats
- Ensured correct data types for analysis

### 5. Column Renaming
- Renamed columns for better readability and understanding

### 6. Removing Unnecessary Columns
- Dropped irrelevant columns such as Cabin, Ticket, and Name where required

---

## 📊 Data Preprocessing Techniques Used
- Missing value handling
- Duplicate removal
- Feature cleaning
- Data transformation
- Column optimization

---

## 📈 Key Improvements
- Improved data consistency
- Removed noisy and irrelevant data
- Prepared dataset for further analysis and machine learning tasks

---

## ⚙️ How to Run the Project

### 1. Install Required Libraries

pip install pandas
2. Run the Python File
python data_cleaning.py

### 📁 Project Structure
Task1-TitanicCleaning/
│
├── titanic.csv
├── data_cleaning.py
├── cleaned_titanic.csv
├── README.md

### 🎥 Output

The project generates:

Cleaned Titanic dataset
Processed data ready for analysis
Improved dataset quality and consistency
