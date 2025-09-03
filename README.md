# Diwali Sales Analysis (EDA) — Python

A clean, reproducible exploratory data analysis (EDA) of a Diwali-season retail dataset using **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**.  
The notebook focuses on answering *who buys what, and from where* so that marketing and merchandising teams can target the right customer segments.

---

## 📌 Project Goals

- Load and inspect raw sales data.
- Clean the dataset (missing values, dropped junk columns, and outlier treatment).
- Explore **customer demographics** and **purchasing patterns**.
- Identify **top-performing states, occupations, product categories, and products**.
- Produce clear visual summaries to support business decisions.

---


> Note: The CSV file is expected to be named **`Diwali Sales Data.csv`**. The notebook reads it with `encoding="unicode_escape"` to safely handle special characters.

---



## 🗃️ Data Overview

While the full schema depends on the source file, the analysis references these key columns:

- **`Amount`** — Order amount (numeric)
- **`Age`**, **`Age Group`** — Customer age (numeric) and binned group
- **`Gender`** — Customer gender
- **`Marital_Status`** — Marital status of customer
- **`State`** — Customer state
- **`Occupation`** — Customer occupation
- **`Product_Category`** — Category of product purchased
- **`Product_ID`** — Specific product ID
- (Dropped during cleaning): **`Status`**, **`unnamed1`**

---

## 🧹 Data Cleaning Steps

The notebook performs the following cleaning operations:

1. **Load CSV with unicode-safe decoding**  
   ```python
   df = pd.read_csv("Diwali Sales Data.csv", encoding="unicode_escape")
   ```

2. **Initial inspection**: `df.info()`, `df.shape`, `df.columns`, and `df.isna().sum()`

3. **Missing value imputation** for `Amount` using **median**  
   ```python
   amount_med = df["Amount"].median()
   df["Amount"].fillna(amount_med, inplace=True)
   ```

4. **Drop junk/unused columns**  
   ```python
   df.drop(["Status", "unnamed1"], axis=1, inplace=True)
   ```

5. **Outlier detection & treatment**  
   - Visual checks using `sns.boxplot` and `sns.kdeplot`
   - **IQR capping** for:
     - `Age` (values above upper whisker replaced with the upper limit)
     - `Amount` (values above upper whisker replaced with the upper limit)

   > A helper `detect_outlier` function (Z-score approach) is also included for reference.

---

## 📊 Exploratory Data Analysis (EDA)

The notebook answers key business questions using `groupby` aggregations and Seaborn bar charts.

### 1) Who spends more by gender?
```python
sales_gen = df.groupby(["Gender"], as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False)
sns.barplot(x="Gender", y="Amount", data=sales_gen)
```
> **Insight:** In this dataset, **female** customers contribute a larger share of total sales.

### 2) Does marital status matter? (and by gender)
```python
sales_marital = df.groupby(["Marital_Status"], as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False)
sales_by_status = df.groupby(["Marital_Status", "Gender"], as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False)
```
> **Insight:** **Married women** show the **highest purchasing** tendency among the segments compared.

### 3) Which age group buys the most?
```python
sales_agegrp = df.groupby(["Age Group"], as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False)
```
> **Insight:** The **26–35** age group leads in total spending.

### 4) Which states contribute the most?
```python
sales_states = df.groupby(["State"], as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False)
```
> **Insight:** **Uttar Pradesh**, **Maharashtra**, and **Karnataka** rank at the top in this dataset.

### 5) Which occupations are most valuable?
```python
sales_occ = df.groupby(["Occupation"], as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False)
```
> **Insight:** Customers working in **IT**, **Healthcare**, and **Aviation** are strong contributors.

### 6) What categories & products perform best?
```python
sales_prod = df.groupby(["Product_Category"], as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False).head(10)
sales_id   = df.groupby(["Product_ID"],      as_index=False)["Amount"].sum().sort_values(by="Amount", ascending=False).head(10)
```
> **Insight:** **Food**, **Clothing**, and **Electronics** stand out; top **Product_IDs** are also listed.

> ⚠️ These findings are specific to the provided dataset and time window. They are intended to guide hypotheses and targeting, not to generalize to all markets.

---

## ✅ Executive Summary (What this EDA found)

- **Primary buyer person:** Married **women**, **26–35** years old.  
- **Top locations:** **Uttar Pradesh**, **Maharashtra**, **Karnataka**.  
- **High-value occupations:** **IT**, **Healthcare**, **Aviation**.  
- **Categories to prioritize:** **Food**, **Clothing**, **Electronics**.

> **Actionable takeaway:** Campaigns and inventory for the Diwali season can be optimized by focusing on the above persona, locations, and product categories.

---



## 🧭 Possible Next Steps

- **Time-series** trends (daily/weekly sales during the Diwali period).
- **Basket analysis** (which products are purchased together).
- **RFM segmentation** for customer value targeting.
- **AOV & frequency** metrics and cohort retention.
- **Geospatial** visualizations by state/city.
- **Statistical tests** to validate segment differences.
- **Predictive models** (classification/regression) for propensity or spend.

---

## 🔒 Notes on Data & Privacy

- The dataset appears anonymized; ensure no PII is included before publishing.
- If sharing the CSV publicly is not allowed, commit only the notebook and README, and add a note that data is private.

---


## 🙋‍♀️ Author

Analysis & documentation by **Vasundhara**.  
If you use or extend this work, a ⭐ on the repo would be appreciated!

---

## 🧩 Troubleshooting

- **UnicodeDecodeError** when reading the CSV: keep `encoding="unicode_escape"` in `pd.read_csv` (already done).
- **Plots not showing** in some editors: ensure `%matplotlib inline` is enabled or use Jupyter Notebook/Lab.
- **Different column names**: update the groupby and plotting sections to match your schema.
