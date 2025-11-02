
# Heart Disease (UCI) Dataset — Feature Engineering

## 📘 Objective
This project implements **Feature Engineering** techniques to transform raw data into meaningful and informative features using the **Heart Disease UCI Dataset**.  
It is created as part of **Assignment No. 1 (CO3)** to demonstrate the use of preprocessing, feature scaling, encoding, and selection techniques in data science.

Dataset URL: [Heart Disease UCI Dataset](https://raw.githubusercontent.com/sharmaroshan/Heart-UCI-Dataset/master/heart.csv)

---

## 🧩 Steps Performed

### 1. Data Loading & Exploration
- Loaded dataset directly from GitHub using Pandas.
- Checked for missing values, data types, and basic structure of the dataset.

### 2. Handling Missing Data
- Used **SimpleImputer** (median strategy) for numerical columns.
- Used **mode filling** for categorical columns to handle missing values.

### 3. Encoding Categorical Variables
- **Label Encoding** for binary categorical columns.
- **One-Hot Encoding** for multi-class categorical columns.

### 4. Feature Scaling
- Applied **StandardScaler** to standardize numeric columns and normalize feature distribution.

### 5. Feature Extraction (PCA)
- Used **Principal Component Analysis (PCA)** to reduce dimensionality and extract two main components (PCA1 and PCA2).

### 6. Feature Selection
- Implemented **SelectKBest** with ANOVA F-test to select top 10 features most relevant to the target variable.

### 7. Correlation Analysis
- Visualized correlations using **Seaborn heatmap** to detect multicollinearity among features.

---

## 📊 Key Results

| Transformation | Technique Used | Description |
|----------------|----------------|--------------|
| Missing Data | Median & Mode Imputation | Handled missing numeric and categorical values |
| Encoding | Label & One-Hot Encoding | Converted categorical data into numeric form |
| Scaling | StandardScaler | Standardized numerical columns |
| PCA | 2 Components | Reduced feature space while retaining variance |
| Feature Selection | SelectKBest (ANOVA F-test) | Selected top 10 most informative features |

---

## 🧠 Ethical Considerations
Sensitive variables such as **'sex'** can introduce bias if used in model predictions.  
To mitigate such bias:
1. Evaluate fairness of model predictions across demographic groups.  
2. Train models both with and without sensitive features for comparison.  
3. Consider fairness-aware algorithms or feature removal where necessary.  
4. Document all mitigation strategies in the project report.

---

## 📂 Output Files
- `heart_disease_feature_engineering.ipynb` → Jupyter Notebook with all code
- `Heart_Disease_Feature_Engineering_Report.docx` → Detailed report of methodology
- `heart_disease_processed_selected_from_url.csv` → Processed dataset (final features)
- `README.md` → This documentation

---

## 🧰 Tools & Libraries Used
- **Python 3.10+**
- **pandas**, **numpy**
- **matplotlib**, **seaborn**
- **scikit-learn**

---

## 🧑‍💻 Author
**Name:** Gunjan Balapure  
**Division:** CS7 | **Batch:** CS73 | **Roll No.:** CS7-49 | **PRN:** 202401110027  
**Institute:** Department of CSE (AIML)

---

## 📅 Assignment Details
**Assignment No. 1 — Feature Engineering (CO3)**  
**Marks:** 10  
**Opened:** 31 October 2025 | **Due:** 3 November 2025  
