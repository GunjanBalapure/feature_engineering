# Heart Disease (UCI) Dataset — Feature Engineering

## 📘 Overview
This project demonstrates the application of **Feature Engineering** techniques on the [UCI Heart Disease dataset](https://archive.ics.uci.edu/ml/datasets/Heart+Disease), accessed directly from a GitHub mirror.

The objective is to transform raw data into informative features suitable for model training (classification of heart disease presence).

---

## ⚙️ Steps Performed

### 1️⃣ Load Dataset
The dataset was loaded directly from:
"https://raw.githubusercontent.com/sharmaroshan/Heart-UCI-Dataset/master/heart.csv"

### 2️⃣ Data Exploration
- Inspected data types, shape, and missing values.  
- Verified the presence of numerical and categorical columns.

### 3️⃣ Missing Value Handling
- **Numeric columns**: Median imputation  
- **Categorical columns**: Mode imputation  

### 4️⃣ Encoding
- **Binary categorical** columns → Label Encoded  
- **Multi-class categorical** columns → One-Hot Encoded  

### 5️⃣ Feature Scaling
- Applied **StandardScaler** to normalize numeric features.

### 6️⃣ Feature Extraction
- Applied **PCA (Principal Component Analysis)** to extract 2 principal components.

### 7️⃣ Feature Selection
- Used **SelectKBest (ANOVA F-value)** to select top 10 most informative features.

### 8️⃣ Visualization
- Generated a correlation heatmap to show relationships among features.

---

## 🧮 Summary of Transformations

| Step | Technique | Purpose |
|------|------------|----------|
| Missing Values | Median/Mode Imputation | Ensure no null entries |
| Encoding | Label + One-Hot Encoding | Convert categorical data to numeric |
| Scaling | StandardScaler | Normalize features for equal weighting |
| PCA | 2 Components | Dimensionality reduction |
| SelectKBest | f_classif | Identify top 10 features |
| Visualization | Heatmap | Examine correlation structure |

---

## ⚖️ Ethical Considerations
This dataset includes **gender (sex)**, which can introduce bias if used for model prediction.

### Mitigation Strategies:
1. Evaluate fairness across groups (e.g., male vs female).  
2. Compare model accuracy with and without sensitive attributes.  
3. Consider removing or masking sensitive columns if bias is detected.  
4. Use fairness-aware algorithms or reweighing techniques.  
5. Document fairness evaluation and mitigation in the report.

---

## 📁 Files
- `Feature_Engineering_Assignment.ipynb` — Jupyter notebook implementation  
- `heart_disease_processed_selected_from_url.csv` — processed feature set  
- `README.md` — this documentation  
- `Feature_Engineering_Report.docx` — short report for submission  

---

 
