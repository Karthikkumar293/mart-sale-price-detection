# Big Mart Sale Price Prediction 🛒

This project predicts the sale prices of products at **Big Mart outlets** using machine learning.  
The dataset contains product-level and store-level attributes, and the goal is to build a model that can accurately forecast sales.

---

## 📂 Project Structure
- `sale_price.ipynb` → Main Jupyter Notebook (data preprocessing, feature engineering, and model training).  
- `Train.csv` → Training dataset (product and outlet sales data).  
- `Test.csv` → Test dataset for predictions.  
- `README.md` → Project documentation.  

---

## ⚙️ Workflow
1. **Data Preprocessing**  
   - Handling missing values  
   - Treating outliers  
   - Normalizing/transforming skewed features  

2. **Feature Engineering**  
   - Label encoding categorical variables  
   - Combining product-level and outlet-level information  
   - Derived features for better prediction  

3. **Model Training**  
   - Regression models (Linear Regression, Random Forest, etc.)  
   - Cross-validation to avoid overfitting  

4. **Evaluation**  
   - Metrics: RMSE, MAE, R²  
   - Model comparison  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/big-mart-sale-price-prediction.git
   cd big-mart-sale-price-prediction
📌 Requirements

Python 3.8+

NumPy

Pandas

Scikit-learn

Matplotlib / Seaborn

Jupyter Notebook
