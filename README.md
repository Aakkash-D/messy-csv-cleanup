# 🧹 Messy Dataset Cleaning with Pandas

A complete data cleaning and profiling project using **Python** and **Pandas**. This project demonstrates how to inspect a messy dataset, identify data quality issues, justify cleaning decisions, and produce a clean, analysis-ready CSV.

---

## 📌 Project Objective

The goal of this project is to:

- Profile a messy CSV dataset
- Identify all data quality issues
- Clean the dataset using Pandas
- Document every cleaning decision
- Export a final cleaned dataset ready for analysis

---

## 📂 Project Structure

```
messy-data-cleaning-pandas/
│
├── messy_data.csv            # Original dataset
├── clean_data.ipynb          # Jupyter Notebook
├── clean_messy_data.csv      # Cleaned dataset
├── data_quality_report.md    # Cleaning documentation
└── README.md
```

---

## 🛠 Technologies Used

- Python 3.x
- Pandas
- Jupyter Notebook / VS Code

---

## 🔍 Data Profiling Performed

The dataset was inspected using:

- `head()`
- `info()`
- `describe()`
- `isnull().sum()`
- `duplicated().sum()`
- `unique()`
- `dtypes`

These checks helped identify structural and data quality issues before cleaning.

---

## 🚨 Data Quality Issues Identified

### 1. Duplicate Records

Some rows were exact duplicates.

**Decision:** Removed using `drop_duplicates()`.

**Reason:** Duplicate rows do not add information and can bias analysis.

---

### 2. Inconsistent Region Names

Examples:

- North
- north
- NORTH
- North
- Sth
- E.

**Decision:** Standardized to consistent values (`North`, `South`, `East`, `West`).

**Reason:** Prevents treating the same category as multiple different values.

---

### 3. Sales Stored as Text

Sales values contained currency symbols and commas.

Example:

```
₹2,500
$1,200
```

**Decision:** Removed special characters and converted to numeric.

**Reason:** Numeric calculations require numeric data types.

---

### 4. Mixed Date Formats

Dates appeared in multiple formats.

Example:

```
2024-01-05
05/01/2024
5-Jan-24
```

**Decision:** Converted using `pd.to_datetime()`.

**Reason:** Enables proper sorting and time-based analysis.

---

### 5. Missing Customer IDs

Some transactions had missing customer IDs.

**Decision:** Filled with `"UNKNOWN"`.

**Reason:** Preserves transaction records instead of deleting useful data.

---

### 6. Missing Quantity Values

**Decision:** Imputed using the median.

**Reason:** Median is robust against outliers and preserves dataset size.

---

### 7. Missing Cost Values

**Decision:** Filled using the median.

**Reason:** Avoids unnecessary row removal while maintaining reasonable estimates.

---

### 8. Missing Discount Values

**Decision:** Filled with `0`.

**Reason:** Missing discount is assumed to represent no discount applied.

---

## 🧹 Cleaning Workflow

1. Load dataset
2. Profile data
3. Remove duplicate rows
4. Standardize categorical values
5. Convert sales to numeric
6. Parse date columns
7. Handle missing values
8. Verify data types
9. Confirm zero duplicates
10. Export cleaned CSV

---

## 📊 Final Validation

After cleaning:

- ✅ No duplicate rows
- ✅ Consistent categorical values
- ✅ Numeric sales column
- ✅ Standardized datetime format
- ✅ Missing values handled appropriately
- ✅ Dataset ready for analysis

---

## ▶️ How to Run

Install dependencies:

```bash
pip install pandas
```

Run the notebook or script:

```python
import pandas as pd

df = pd.read_csv("messy_data.csv")
```

After cleaning:

```python
df.to_csv("clean_messy_data.csv", index=False)
```

---

## 📚 Key Pandas Functions Used

- `read_csv()`
- `head()`
- `info()`
- `describe()`
- `isnull()`
- `fillna()`
- `drop_duplicates()`
- `replace()`
- `str.strip()`
- `str.lower()`
- `str.title()`
- `astype()`
- `to_datetime()`
- `to_csv()`

---

## 🎯 Learning Outcomes

This project demonstrates practical skills in:

- Data profiling
- Data quality assessment
- Missing value treatment
- Duplicate removal
- Categorical standardization
- Data type conversion
- Feature preparation
- Real-world data preprocessing with Pandas

---

## 👨‍💻 Author

Built as a hands-on data cleaning project using Python and Pandas to demonstrate industry-standard preprocessing techniques and documented decision-making.
