# Titanic Data Preprocessing Lab

**Student:** Jagrit Chaudhry  
**Roll No:** 2k23CS186  

---

## 🎯 Aim
To implement a data preprocessing pipeline on the Titanic dataset by handling missing values, testing different imputation methods, applying kNN classification, and analyzing outliers in the `Fare` field.

---

## 📘 Theory (short overview)
In machine learning, raw datasets often contain missing values and outliers that can negatively impact models. Preprocessing ensures that data is cleaned, consistent, and suitable for training.

- **Missing Values**: Common strategies include deletion, mean/median/mode filling, and probabilistic sampling.  
- **Outliers**: Detected using Z-score and IQR. These can be transformed using Winsorization or log transforms.  
- **Normalization & Encoding**: Numeric values are scaled (e.g., MinMax) and categorical values encoded (e.g., One-Hot).  
- **kNN Classifier**: A simple supervised model where the class of a data point is decided by the majority of its nearest neighbors.  

---

## 🛠️ Steps Performed
1. **Data Ingestion**  
   - Loaded dataset in CSV, JSON, and Excel formats.  

2. **EDA**  
   - `.info()`, `.describe()`  
   - Heatmap of missing values  

3. **Missing Values Handling**  
   - Methods tried: Deletion, Mean, Median, Mode, Probabilistic Imputation  
   - Each method tested with a **kNN classifier**  

4. **kNN Model Results**  
   - Reported accuracy for each imputation method (5-fold CV).  

5. **Outlier Analysis on Fare**  
   - Detected outliers using **Z-score** and **IQR**  
   - Plotted boxplots for original, winsorized, and log-transformed Fare  

6. **Skewness Report**  
   - Calculated skewness before and after Winsorization & log transform  

---

## 📊 Outputs Generated
- `imputation_accuracy.csv` → Accuracy of kNN for each imputation method  
- `outlier_report.txt` → Number of Fare outliers (Z-score & IQR)  
- `skewness_report.txt` → Skewness before/after transformations  
- Plots (in `plots/`):  
  - Missing values heatmap  
  - Fare boxplots (original, winsorized, log)  
  - https://github.com/Jagrit-09/ML-Lab-Titanic (GitHub Repository)

